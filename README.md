# weather2 — ESP32 Weather Station

ESP32 (C++/PlatformIO/Arduino) port of the Go `weather/` Raspberry Pi Zero
weather station. It reads atmospheric, rain and wind sensors, publishes readings
over MQTT (TLS), uploads to the WOW MetOffice API, exposes an HTTP dashboard +
Prometheus metrics, and supports OTA firmware updates.

The Go project (`../weather/`) is the **reference implementation** — sensor
behaviour, calculations and data output match it exactly. See [AGENTS.md](AGENTS.md)
for the governing rules.

## Build

```bash
# Use the explicit PlatformIO path (the bash `pio` on PATH may be an older core)
C:/Users/butlerg/AppData/Roaming/Python/Python313/Scripts/platformio.exe run            # build (default: esp32 / Olimex POE)
C:/Users/butlerg/AppData/Roaming/Python/Python313/Scripts/platformio.exe run -t upload  # flash
```

Two firmware environments are defined in `platformio.ini`:

| Env        | Board                  | Networking            | Use                                         |
|------------|------------------------|-----------------------|---------------------------------------------|
| `esp32`    | Olimex ESP32-POE-ISO   | Ethernet + WiFi fallback | Production (default)                      |
| `esp32dev` | Any standard ESP32 dev | WiFi only             | Bench testing without the PoE/Ethernet board |

Both share all sensor/CAN/LED pins, so wiring carries over. Build/flash the
bench target with `platformio.exe run -e esp32dev -t upload`. The `esp32dev`
build omits the `USE_ETHERNET` flag, so [src/net.cpp](src/net.cpp) compiles
WiFi-only — everything except the wired link and PoE is exercised.

Secrets (WiFi, MQTT, WOW) live in the gitignored `private.ini` `[secrets]`
section and are injected as build flags by `platformio.ini`. Leave `wow_site_id`
blank to disable WOW uploads.

## Hardware

Target board: **Olimex ESP32-POE-ISO** (ESP32 + LAN8720 RMII Ethernet + isolated
802.3af PoE). The same firmware also runs on the non-isolated **ESP32-POE** —
change only `board` in `platformio.ini`.

| Function            | Interface | GPIO        | Notes                                              |
|---------------------|-----------|-------------|----------------------------------------------------|
| Temperature         | I²C 0x18  | SDA 13, SCL 16 | MCP9808 (primary)                              |
| Pressure + humidity | I²C 0x76  | SDA 13, SCL 16 | BME280 (also temperature fallback)             |
| Rain bucket         | GPIO IRQ  | 14          | Falling edge, 500 ms debounce                      |
| Wind (speed/dir)    | CAN/TWAI  | TX 5, RX 4  | Remote masthead node — see [docs/MASTHEAD_CAN_SPEC.md](docs/MASTHEAD_CAN_SPEC.md) |
| Heartbeat LED       | GPIO      | 33          | Flashes every 60 s                                 |
| Rain-tip LED        | GPIO      | 32          | Flashes on each bucket tip                         |
| Ethernet (LAN8720)  | RMII      | power 12, MDC 23, MDIO 18, clock-out 17 (+ 0,19,21,22,25,26,27) | Pins fixed by the PoE board |

> RMII consumes GPIO 0, 17, 18, 19, 21, 22, 23, 25, 26, 27 (+ GPIO12 = PHY
> power), so the sensor/LED pins above are placed clear of them. Pin assignments
> are build flags in `platformio.ini`.

## Networking

Wired **Ethernet is the primary link**; **WiFi is an automatic fallback** (and
the convenient path for initial setup / bench testing). Both are lwIP netifs, so
MQTT/TLS, the HTTP server, OTA and the WOW upload run unchanged over whichever
link is active. The abstraction lives in [include/net.h](include/net.h) /
[src/net.cpp](src/net.cpp):

- At boot both interfaces start; the device waits briefly for either to get an IP.
- Ethernet is preferred for the active IP whenever its link is up.
- WiFi auto-reconnects in the background and is nudged if the supplicant stalls.
- A last-resort watchdog reboots the device only if **both** links stay down for
  ~2 minutes — a healthy wired link never triggers a reboot when WiFi is absent.

## MQTT

The broker connection uses **TLS** (port 8883) with username/password auth and a
CA certificate ([include/mqtt_ca_cert.h](include/mqtt_ca_cert.h)).

### Data topic

Topics follow the estate-wide tree `<site>/<class>/<id>/<channel>`
(see [Standard-Patterns.md](../Standard-Patterns.md) §1); base =
`culverhay/weather/weatherstation`.

| Topic               | Direction | Cadence       | Payload |
|---------------------|-----------|---------------|---------|
| `culverhay/weather/weatherstation/telemetry` | publish   | every 30 s    | Core JSON (below) |
| `culverhay/weather/weatherstation/telemetry/app` | publish | every 30 s | App JSON (same shape; wind is 30 s summary) |
| `culverhay/weather` | publish   | every 30 s    | **Legacy** dual-publish of the core JSON, kept for existing dashboards during migration |

```json
{
  "name": "weather_station",
  "ip_address": "0.0.0.0",
  "time": "HH:MM:SS DD/MM/YYYY",
  "rain": "0.00",
  "temp": "0.00",
  "windspeed": "0.00",
  "windgust": "0.00",
  "winddir": "0.00",
  "humidity": "0.00",
  "pressure": "0.00",
  "rain_mm_hr": "0.00",
  "rain_day": "0.00",
  "river_level": "0.000",
  "chip_temp_c": "0.0"
}
```

> All data-payload field names are consumed by downstream dashboards and **must
> not change** (AGENTS.md Rule 1). Values are 2-dp strings, matching the Go
> reference `dataMap`.
>
> Rain fields: `rain` is the rainfall (mm) accumulated **since the last WOW
> report** (cleared on each successful upload, ~every 15 min — mirrors the Go
> `RainMM` / WOW `rainin`). `rain_mm_hr` is the last-hour rate (mm/hr).
> `rain_day` is the running **9am–9am day total** (mm).
>
> `chip_temp_c` is the ESP32 internal die temperature (°C, diagnostic only —
> coarse and uncalibrated, not an ambient/weather reading).

`culverhay/weather/weatherstation/telemetry/app` keeps the same payload shape
for app compatibility but uses app-facing wind values:
- `windspeed`: mean over the last 30 s
- `winddir`: circular mean over the last 30 s
- `windgust`: peak 3-second average found within the last 30 s

This app-only topic does not change Prometheus metrics or WOW Met Office
reporting logic.

### Control plane

| Topic                       | Direction | Cadence    | Purpose |
|-----------------------------|-----------|------------|---------|
| `culverhay/weather/weatherstation/command` | subscribe | on demand  | Inbound commands (see below) |
| `culverhay/weather/weatherstation/command/ack` | publish | on demand | Command acknowledgements / replies |
| `culverhay/weather/weatherstation/status`  | publish   | on (re)connect + on demand | **Retained** health snapshot: seeded on every MQTT (re)connect (incl. startup) and refreshed by the `status` command |
| `beacon/weatherstation`     | publish   | on (re)connect + every 30 s | **Retained** root discovery-registry entry (payload below) |

The beacon is the one topic outside the `<site>/<class>/<id>` tree: it lives at
the root as `beacon/<id>`, so subscribing to `beacon/#` lists every device on
the estate (see [Standard-Patterns.md](../Standard-Patterns.md) §1.6). The
station registers an empty retained last-will on the same topic, so the broker
removes the entry if the connection is lost; the `reset` command clears it the
same way before restarting.

`beacon` payload:

```json
{
  "id": "weatherstation",
  "class": "weather",
  "base": "culverhay/weather/weatherstation",
  "ip": "0.0.0.0",
  "command_topic": "culverhay/weather/weatherstation/command",
  "version": "1.2.3",
  "mac": "AA:BB:CC:DD:EE:FF",
  "boot_reason": "power-on",
  "uptime": 12345
}
```

`uptime` is seconds since boot.

### Commands

Publish one of these strings to `culverhay/weather/weatherstation/command`
(case-insensitive):

| Command                         | Action |
|---------------------------------|--------|
| `status`                        | Publish the device status snapshot to the status topic |
| `report` / `report-now`         | Force an immediate sensor refresh, MQTT publish and WOW upload |
| `ip` / `address`                | Publish the current IP address |
| `version`                       | Publish the firmware version |
| `reset-rain`                    | Reset the daily rain accumulation total |
| `recover` / `recovery`          | Enter recovery mode (MQTT + OTA only; sensor processing suspended) |
| `resume` / `normal`             | Leave recovery mode and resume normal operation |
| `reset` / `reboot` / `restart`  | Reboot the device |

**Recovery mode** keeps the device remotely reachable (MQTT control + OTA) while
suspending all sensor processing and reporting — use it to recover a misbehaving
unit without a physical visit, then `resume` or `reset`.

The `status` topic carries device **state only** (identity, firmware, boot
reason, reboot history, recovery flag, per-sensor health) — never live weather
readings, which stay on the telemetry topic. It is **retained** and republished
**only when the state changes** (a reboot, a recovery toggle, or a sensor going
online/offline); the `status` command re-emits it on demand. Command replies
(e.g. `reporting now`, IP, version) go to the `command/ack` topic, not `status`.

`status` payload:

```json
{
  "id": "weatherstation",
  "ip": "0.0.0.0",
  "version": "1.2.3",
  "boot_reason": "power-on",
  "reboots": "01,04,02,01,03",
  "crash": "task=loopTask pc=0x400d1234 cause=28 vaddr=0x00000000 bt=0x400d1234 0x400d5678",
  "heap_min": 91234,
  "recovery": false,
  "atmosphere": true,
  "rain": true,
  "wind": true,
  "river": true
}
```

`reboots` is the last five restarts, most-recent first, as 2-digit reason codes:

| Code | Reason |
|------|--------|
| `01` | Power cycle (power applied) |
| `02` | Firmware upgrade (OTA) |
| `03` | Crash / exception (panic) |
| `04` | Self-heal (network watchdog reboot) |
| `05` | User command (MQTT `reset`/`reboot`) |
| `06` | Watchdog hang (task / interrupt watchdog) |
| `07` | Brownout |
| `08` | External reset / other |
| `09` | Software reboot (no recorded cause) |
| `00` | Unknown |

`boot_reason` remains the human-readable cause of the **current** boot; `reboots`
adds the persisted short-code history across power cycles.

`crash` is a decoded summary of the **most recent panic**, extracted from the
ESP32 core dump the panic handler writes to the `coredump` flash partition
(enabled by default in arduino-esp32). It is empty until a crash occurs and then
persists across reboots. `task` is the crashing FreeRTOS task, `pc` the program
counter, `cause`/`vaddr` the Xtensa exception cause and faulting address (e.g.
`cause=28` LoadProhibited with `vaddr=0x00000000` = a NULL-pointer read), and
`bt` a short backtrace. Turn the PCs into file:line with the build's ELF:

```
xtensa-esp32-elf-addr2line -pfiaC -e .pio/build/esp32/firmware.elf 0x400d1234 0x400d5678
```

`heap_min` is the lowest free-heap watermark (`esp_get_minimum_free_heap_size()`,
bytes) seen since boot. It only ever falls, so the retained status is re-sent
whenever a new low is hit — a steadily shrinking `heap_min` points to a memory
leak, and values approaching zero explain `abort()` crashes in the `async_tcp`
web-handler task (a failed allocation becomes `abort()` because the Arduino build
disables C++ exceptions). Per-minute `Heap: free=… min=… largest=…` lines on the
Logs tab show the live trend and fragmentation (`largest` ≪ `free`).

## HTTP endpoints (port 80)

| Method | Path           | Response | Description |
|--------|----------------|----------|-------------|
| GET    | `/`            | HTML / JSON | Web UI in a browser; the readings JSON for any other client (see below) |
| GET    | `/data.json`   | JSON     | Current readings (the payload below) |
| GET    | `/system.json` | JSON     | Device state shown on the Settings tab |
| GET    | `/settings.json` | JSON   | User-adjustable settings (wind direction offset) |
| POST   | `/settings.json` | JSON   | Change a setting (see below) |
| GET    | `/logs.json`   | JSON     | Buffered log lines (`?after=<seq>&limit=<n>`) |
| GET    | `/logs`        | redirect | Old log-viewer URL; redirects to the Logs tab (`/#logs`) |
| GET    | `/metrics`     | text     | Prometheus exposition |
| —      | `/update`      | —        | ElegantOTA firmware update UI |

### Web UI (`GET /`)

Opening `http://<station>/` in a browser shows a single page with three tabs
(deep links: `/#live`, `/#logs`, `/#settings`):

- **Live** — dials for temperature, wind speed (with a gust marker), wind
  direction (compass, direction the wind is coming *from*), rain in the last
  hour (with a marker for the current rate, plus today's total), river level,
  humidity and pressure, and a health chip per sensor. A sensor that is
  offline shows `–` rather than a zero.
- **Logs** — the live log viewer (filter, autoscroll, pause, clear).
- **Settings** — firmware version, the link to the OTA update page, device
  state (uptime, network, MQTT, heap, boot reason, reboot history), and the
  wind direction correction (below).

The page is self-contained (no external resources) and is served straight from
flash. Only the tab on screen polls the device (Live every 3 s, Logs every 1 s,
Settings every 5 s), and polling stops while the browser tab is in the
background.

`GET /` chooses by the request's `Accept` header: a client that asks for
`text/html` (a browser) gets the UI; anything else (`curl`, scripts) gets the
readings JSON, exactly as `GET /` always has. `/data.json` returns that JSON
regardless of `Accept`.

### `GET /data.json` payload

```json
{
  "time": "30 Jun 26 12:00 BST",
  "hiResTemp_C": 0.00,
  "humidity_RH": 0.00,
  "pressure_hPa": 0.00,
  "rain_mm_hr": 0.00,
  "rain_rate": 0.00,
  "rain_day": 0.00,
  "wind_dir": 0.00,
  "wind_speed": 0.00,
  "wind_gust": 0.00,
  "river_level": 0.000,
  "rain_recent_mm_hr": 0.00,
  "status": {
    "pressure_humidity": true,
    "temperature": true,
    "wind": true,
    "rain": true,
    "river": true
  }
}
```

The `status` object reports each sensor's live health — `true` = active/working,
`false` = inactive/not working. `pressure_humidity` and `temperature` come from
the atmospheric sensors (BME280 / MCP9808), `wind` is the masthead CAN node,
`rain` is the tipping-bucket meter, and `river` reflects the last EA API scrape.

`river_level` is the last known river level in metres. It keeps its last good
value when a scrape fails, so read it together with `status.river`. Like
`status`, it is an addition to the Go reference payload; the original field
names and units are unchanged.

`rain_recent_mm_hr` is the current rain intensity: the rain in the last 5
completed minutes, scaled to the hourly rate it would give if it continued
(mm/hr), where `rain_mm_hr` is the rain that actually fell in the last hour.
It is also an addition to the reference payload. One bucket tip in the window
reads as 4.2 mm/hr, so it moves in steps of that size, and it updates once a
minute, so it trails a tip by up to a minute. It is the marker on the Live
tab's rain dial; it is not published to MQTT, Prometheus or the Met Office.

### `GET /system.json` payload

```json
{
  "version": "1.2.3",
  "build": 92,
  "git": "768036d",
  "uptime_s": 12345,
  "iface": "eth",
  "ip": "0.0.0.0",
  "rssi": 0,
  "mqtt": true,
  "recovery": false,
  "heap_free": 62200,
  "heap_min": 41000,
  "heap_largest": 57332,
  "boot_reason": "power-on",
  "reboots": "01,04,02,01,03"
}
```

`iface` is `eth`, `wifi` or `none`; `rssi` is in dBm and is 0 unless WiFi is
connected. Heap figures are in bytes (`heap_min` is the lowest free heap since
boot, `heap_largest` the largest free block). `boot_reason` and `reboots` have
the same meaning as in the MQTT `status` payload.

### Wind direction offset (`/settings.json`)

If the masthead vane is no longer aligned to north, set an offset instead of
climbing the pole. The offset (whole degrees, clockwise positive) is added to
the wind direction inside the anemometer, so **every** output is corrected: the
web UI, `/data.json`, the `winddirection` metric, both MQTT telemetry topics,
the Met Office upload and the telnet console. It is stored in NVS and survives
reboots and firmware updates. An offset of `0` (the default) leaves the
direction exactly as the Go reference calculates it.

The offset is applied to the filtered direction, not to the buffered samples:
the spin-scatter filter relies on those being the vane's 16 discrete bearings.

Set it on the **Settings** tab, which shows the live sensor bearing and what it
will be reported as, so the value can be adjusted until it matches the real
wind. Or use the API:

```json
{
  "wind_dir_offset": 30,
  "wind_dir_raw": 167.5,
  "wind_dir": 197.5,
  "wind_online": true
}
```

`GET /settings.json` returns the document above: the stored offset, the
direction before (`wind_dir_raw`) and after (`wind_dir`) the offset, and whether
the wind sensor is online.

`POST /settings.json` takes a form-encoded `wind_dir_offset` from `-360` to
`360` and replies with the same document. The value is stored normalised to
`-179`…`180`, so `330` is stored as `-30`. The request must carry an
`X-Requested-With` header (any value), which stops another web page changing
settings through the browser:

```bash
curl -X POST -H "X-Requested-With: curl" -d "wind_dir_offset=30" http://<station>/settings.json
```

The web UI and this endpoint have no login; anyone on the LAN can change the
offset, as they already can use `/update` and the telnet console.

### `GET /logs.json`

Returns the buffered log lines with a sequence number greater than `after`,
oldest first: `{"seq":<latest>,"lines":[{"n":<seq>,"t":"<text>"}]}`. The device
keeps the last 200 lines. `limit` caps the lines per response; to page through
the buffer, repeat with `after` set to the `n` of the last line received until
it reaches `seq`. The Logs tab uses `limit=50`, because the whole buffer is
about 15 KB of JSON and the device holds two copies of a response while sending
it. Without `limit` every matching line is returned.

### `GET /metrics` (Prometheus — names locked, AGENTS.md Rule 1)

| Metric                 | Type    | Unit          |
|------------------------|---------|---------------|
| `atmospheric_pressure` | gauge   | hPa           |
| `rain_min_rate`        | gauge   | mm/min        |
| `rain_day`             | counter | mm (9am–9am)  |
| `relative_humidity`    | gauge   | % RH          |
| `temperature`          | gauge   | °C            |
| `windspeed`            | gauge   | mph           |
| `windgust`             | gauge   | mph           |
| `winddirection`        | gauge   | degrees       |

#### River metrics (ported from the `riverMonitor` reference — names locked)

The device also polls the UK Environment Agency flood-monitoring API (station
`RIVER_STATION_ID`, default `53125`) every 7 minutes and exposes the result on
the same `/metrics` endpoint. Names match the `riverMonitor` Go service so
existing Prometheus/Grafana dashboards keep working.

| Metric                                   | Type    | Unit / meaning              |
|------------------------------------------|---------|-----------------------------|
| `riverlevel`                             | gauge   | metres                      |
| `period`                                 | gauge   | measurement period          |
| `river_monitor_api_fetch_errors_total`   | counter | total fetch/parse errors    |
| `river_monitor_api_fetch_success_total`  | counter | total successful fetches    |
| `river_monitor_last_scrape_success`      | gauge   | 1 = last scrape OK, else 0  |

### Prometheus scrape config

Weather **and** river metrics are served from the single `/metrics` endpoint on
port 80, so one scrape job covers everything (the standalone `riverMonitor`
service and its `:50000` port are no longer needed):

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    monitor: culverhay

alerting:
  alertmanagers:
  - follow_redirects: true
    scheme: http
    timeout: 10s
    api_version: v2
    static_configs:
    - targets: []

scrape_configs:
- job_name: weather
  honor_timestamps: true
  metrics_path: /metrics
  scheme: http
  static_configs:
  - targets:
    - 192.168.3.200:80
    labels:
      instance: weather-station
```

## Reporting schedule

- **Every 30 seconds:** refresh sensor values, publish a **retained** message to
  `culverhay/weather/weatherstation/telemetry` (dual-published to the legacy
  `culverhay/weather` topic) so the mobile app gets the latest reading
  immediately on subscribe.
- **Every 15 minutes (`ReportFreqMin`):** upload to WOW MetOffice + persist rain
  totals to NVS.
- **09:00 local:** reset the daily rain total (WOW 9am–9am convention).

## Project layout

| Path                       | Contents |
|----------------------------|----------|
| `src/main.cpp`             | Setup + cooperative main loop |
| `src/net.cpp`              | Ethernet-primary / WiFi-fallback networking |
| `src/reporting.cpp`        | MQTT data + control plane, WOW upload, scheduling |
| `src/webserver.cpp`        | HTTP routes: `/`, `/data.json`, `/system.json`, `/settings.json`, `/logs.json`, `/metrics` |
| `src/web_ui.cpp`           | The tabbed web UI page (HTML + CSS + JS, served from flash) |
| `src/anemometer.cpp`       | CAN/TWAI wind ingestion |
| `src/atmosphere.cpp`       | MCP9808 + BME280 |
| `src/rainmeter.cpp`        | Rain bucket + tip LED |
| `src/river.cpp`            | Environment Agency river-level poller (Prometheus) |
| `include/constants.h`      | All tunable constants + topic names |
| `include/*.h`              | Pure logic (buffer, wind maths, conversions) |
| `docs/MASTHEAD_CAN_SPEC.md`| CAN frame contract for the remote wind node |
| `AGENTS.md`                | Governing rules (locked metrics, calc fidelity, doc rule) |
