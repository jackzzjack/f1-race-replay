# CLAUDE.md — F1 Race Replay

This file gives AI assistants and contributors a fast, accurate mental model of the codebase.

---

## Project Overview

F1 Race Replay is a Python 3.11+ desktop application that downloads Formula 1 telemetry via the FastF1 API and replays it as an interactive 2D visualization. Users can watch race/qualifying sessions with live leaderboards, driver positions on the rendered track, and real-time HUD overlays. A built-in telemetry streaming server lets developers attach custom analysis windows alongside the replay.

**Core tech stack:**
- **FastF1** — F1 telemetry data source
- **Arcade** (OpenGL) — race and qualifying replay rendering
- **PySide6** (Qt) — GUI menus, settings dialogs, and insight windows
- **numpy / pandas / scipy** — data processing and interpolation
- **matplotlib** — charts inside insight windows

---

## Quick Start

```bash
# Install dependencies (Python 3.11+ required)
pip install -r requirements.txt

# GUI mode (default) — opens race selector
python main.py

# CLI mode — interactive terminal menu
python main.py --cli

# Direct replay — specific year/round
python main.py --viewer --year 2025 --round 12
python main.py --viewer --year 2025 --round 12 --sprint
python main.py --viewer --year 2025 --round 12 --qualifying
python main.py --viewer --year 2025 --round 12 --sprint-qualifying
python main.py --viewer --year 2025 --round 12 --no-hud

# Force re-download and reprocess telemetry (bypass pickle cache)
python main.py --viewer --year 2025 --round 12 --refresh-data

# List available rounds / sprints for a year
python main.py --list-rounds 2025
python main.py --list-sprints 2025
```

A FastF1 cache folder (`.fastf1-cache/`) and computed data folder (`computed_data/`) are created automatically on first run.

---

## Architecture

The application has two distinct rendering contexts that run concurrently and must not share threads:

```
┌─────────────────────────────────┐     ┌──────────────────────────────────┐
│  Arcade (OpenGL) process        │     │  PySide6 (Qt) processes          │
│                                 │     │                                  │
│  F1RaceReplayWindow             │─TCP─▶  InsightsMenu                    │
│  (race_replay.py)               │9999 │  DriverTelemetryWindow           │
│  QualifyingWindow               │     │  TelemetryStreamViewer           │
│  (qualifying.py)                │     │  [custom PitWallWindow subclass] │
└─────────────────────────────────┘     └──────────────────────────────────┘
```

### Data pipeline

```
1. FastF1 API                        load_session() in f1_data.py
      │
2. Multiprocessing (one worker       _process_single_driver() per driver
   per driver)                       extracts x/y/speed/DRS/throttle/brake/tyres
      │
3. Resample to 25 FPS timeline       numpy interpolation across all drivers
      │
4. Pickle cache                      computed_data/{event}_{type}_telemetry.pkl
      │
5. Arcade replay window              F1RaceReplayWindow — renders track + cars
      │  TCP broadcast (port 9999)
6. Insight windows                   PitWallWindow subclasses receive JSON frames
```

---

## Directory Structure

```
f1-race-replay/
├── main.py                            # Entry point — arg parsing, session orchestration
├── requirements.txt                   # Python dependencies
├── README.md                          # User-facing documentation
├── roadmap.md                         # Feature roadmap
├── telemetry.md                       # Telemetry stream protocol docs
├── docs/
│   ├── PitWallWindow.md               # Developer guide: creating custom insight windows
│   └── InsightsMenu.md                # Developer guide: registering insights in the menu
├── images/                            # Tyre, control, and weather icon assets
├── resources/                         # Screenshots and preview images
└── src/
    ├── f1_data.py                     # Data loading, multiprocessing, resampling, caching
    ├── ui_components.py               # All Arcade HUD components (2,313 lines)
    ├── run_session.py                 # Session runner helpers, insight menu launcher
    ├── bayesian_tyre_model.py         # Bayesian state-space tyre degradation model
    ├── tyre_degradation_integration.py# Wrapper integrating tyre model with replay
    ├── interfaces/
    │   ├── race_replay.py             # F1RaceReplayWindow (Arcade) — main race viewer
    │   └── qualifying.py              # QualifyingWindow (Arcade) — qualifying viewer
    ├── gui/
    │   ├── race_selection.py          # RaceSelectionWindow (PySide6) — main GUI menu
    │   ├── insights_menu.py           # InsightsMenu (PySide6) — insight launcher
    │   ├── pit_wall_window.py         # PitWallWindow base class for custom insights
    │   ├── settings_dialog.py         # Settings configuration dialog
    │   ├── telemetry_stream_viewer.py # Raw telemetry JSON browser window
    │   ├── example_pit_wall_window.py # Minimal example insight (use as template)
    │   └── pit_wall_window_template.py# Blank template for new insight windows
    ├── insights/
    │   └── driver_telemetry_window.py # Live speed/gear/throttle/brake charts
    ├── services/
    │   └── stream.py                  # TelemetryStreamServer + TelemetryStreamClient
    ├── cli/
    │   └── race_selection.py          # CLI race selector (questionary/rich)
    └── lib/
        ├── settings.py                # SettingsManager singleton + get_settings()
        ├── time.py                    # Time formatting utilities
        └── tyres.py                   # Tyre compound name/color mappings
```

---

## Key Modules

| Module | Purpose |
|--------|---------|
| `main.py` | Parses CLI args, calls `load_session()`, dispatches to race or qualifying replay, launches insights menu |
| `src/f1_data.py` | Core data pipeline — FastF1 session loading, per-driver multiprocessing, 25 FPS resampling, pickle cache read/write |
| `src/interfaces/race_replay.py` | `F1RaceReplayWindow` — Arcade window; KD-tree track projection; playback state machine; telemetry broadcast |
| `src/interfaces/qualifying.py` | Arcade window for qualifying sessions; lap time leaderboard; segment-based telemetry charts |
| `src/ui_components.py` | All HUD components drawn by Arcade: `LeaderboardComponent`, `WeatherComponent`, `LegendComponent`, `RaceControlsComponent`, `SessionInfoComponent`, `RaceProgressBarComponent` |
| `src/gui/race_selection.py` | PySide6 race selector — fetches seasons/rounds from FastF1, spawns `main.py --viewer` subprocess with a ready-file IPC signal |
| `src/gui/pit_wall_window.py` | `PitWallWindow` — Qt base class that auto-connects to the telemetry stream; subclasses implement `setup_ui()` and `on_telemetry_data()` |
| `src/gui/insights_menu.py` | `InsightsMenu` — floating PySide6 window that groups and launches insight windows |
| `src/services/stream.py` | `TelemetryStreamServer` (runs in Arcade process); `TelemetryStreamClient` (QThread used by insight windows) |
| `src/lib/settings.py` | `SettingsManager` singleton; JSON persistence; `get_settings()` convenience function |
| `src/bayesian_tyre_model.py` | State-space Kalman-style tyre degradation model with compound-specific parameters and track-condition penalties |

---

## Conventions

### Naming
- **Functions and variables:** `snake_case`
- **Classes:** `CamelCase`
- **Driver codes:** 3-character uppercase strings — `"VER"`, `"LEC"`, `"HAM"`
- **Common abbreviations:** `tel` (telemetry), `pos` (position), `comp` (component), `lat`/`lon`, `x`/`y`

### Imports
- Standard library → third-party → local, separated by blank lines
- Intra-`src/` references use relative imports: `from src.lib.settings import get_settings`
- Top-level `main.py` uses absolute imports

### Error handling
- Use specific exception types (`json.JSONDecodeError`, `ConnectionRefusedError`, etc.)
- Gracefully degrade on missing data (log a warning and continue); the app should not crash on a missing driver's telemetry
- Print statements are used throughout for debug output — this project does not use Python's `logging` module

### Performance patterns
- Multiprocessing (`multiprocessing.Pool`) for per-driver telemetry extraction in `f1_data.py`
- Numpy vectorized operations for sorting, resampling, and coordinate transforms
- `scipy.spatial.KDTree` for closest-point projection of driver positions onto the track centerline
- Track geometry (rotation, cos/sin) is precomputed once at window init, not per-frame
- Expensive computations are pickled to `computed_data/` and reused on subsequent runs

### Threading model
- **Arcade runs on the main thread.** Never call Qt/PySide6 from the Arcade main loop.
- **Qt runs in a separate process** (spawned by `run_session.py` via `subprocess` with daemon threads, or in the same process for the GUI launcher).
- **`TelemetryStreamClient`** is a `QThread` — it emits Qt signals; UI updates must happen in slots connected to those signals, not directly in `run()`.
- The TCP server (`TelemetryStreamServer`) uses a `threading.Lock` to guard the client list.

---

## Extension Guide: Adding a Custom Insight Window

Custom insight windows receive live telemetry from the replay via TCP. The `PitWallWindow` base class handles all connection logic.

**Step 1 — Create the window class** in `src/insights/`:

```python
# src/insights/my_insight_window.py
from src.gui.pit_wall_window import PitWallWindow
from PySide6.QtWidgets import QWidget, QVBoxLayout, QLabel

class MyInsightWindow(PitWallWindow):
    def setup_ui(self):
        """Build the Qt UI. Called before the telemetry client starts."""
        self.setWindowTitle("My Insight")
        central = QWidget()
        self.setCentralWidget(central)
        layout = QVBoxLayout(central)
        self.label = QLabel("Waiting for data...")
        layout.addWidget(self.label)

    def on_telemetry_data(self, data):
        """Called on every telemetry frame received from the stream."""
        frame = data.get("frame", {})
        drivers = frame.get("drivers", {})
        self.label.setText(f"Drivers on track: {len(drivers)}")

    def on_connection_status_changed(self, status):
        """Optional — react to Connected / Connecting... / Disconnected."""
        pass

    def on_stream_error(self, error_msg):
        """Optional — react to stream errors."""
        pass
```

**Step 2 — Register in `InsightsMenu`** (`src/gui/insights_menu.py`):

```python
from src.insights.my_insight_window import MyInsightWindow

# Inside InsightsMenu.setup_ui(), add to a category section:
content_layout.addWidget(self.create_category_section(
    "My Category",
    [
        ("My Insight", "Description shown in the menu", self.launch_my_insight),
    ]
))

# Add the launcher method:
def launch_my_insight(self):
    win = MyInsightWindow()
    win.show()
    self.opened_windows.append(win)
```

**Step 3 — Test** by running `python main.py --viewer --year 2025 --round 12` and clicking the button in the Insights Menu.

For a full example see `src/gui/example_pit_wall_window.py`. Run it standalone with:
```bash
python -m src.gui.example_pit_wall_window
```

---

## Telemetry Stream API

The replay window hosts a TCP server on `localhost:9999`. Messages are newline-delimited JSON.

### Message schema

```json
{
  "frame_index": 1234,
  "frame": {
    "t": 3712.4,
    "drivers": {
      "VER": {
        "x": -123.4,
        "y": 567.8,
        "gap": 0.0,
        "lap": 42,
        "status": "OnTrack"
      }
    },
    "track_status": "1",
    "weather": {
      "air_temp": 28.5,
      "track_temp": 42.1,
      "humidity": 40.0,
      "rainfall": false
    }
  },
  "playback_speed": 1.0,
  "is_paused": false,
  "total_frames": 45000
}
```

**`track_status` values:** `"1"` (clear), `"2"` (yellow), `"4"` (safety car), `"5"` (red flag), `"6"` (VSC)

**`status` values per driver:** `"OnTrack"`, `"Pit"`, `"Out"`, `"Retired"`

### Connection pattern
`TelemetryStreamClient` (a `QThread`) automatically reconnects every 2 seconds on disconnect. Use it instead of raw sockets:

```python
from src.services.stream import TelemetryStreamClient

client = TelemetryStreamClient()  # defaults: localhost:9999
client.data_received.connect(my_slot)
client.connection_status.connect(status_slot)
client.start()
```

---

## Settings

Settings are managed by `SettingsManager` (singleton) in `src/lib/settings.py`.

**Access anywhere:**
```python
from src.lib.settings import get_settings

settings = get_settings()
print(settings.cache_location)         # ".fastf1-cache"
print(settings.computed_data_location) # "computed_data"

settings.cache_location = "/data/f1-cache"
settings.save()
```

**Storage locations:**
- Linux/macOS: `~/.config/f1-race-replay/settings.json`
- Windows: `%APPDATA%\F1RaceReplay\settings.json`

**Adding a new setting:** Add a key/default to `SettingsManager.DEFAULTS` and optionally a typed property.

---

## Caching

The app uses two cache layers:

| Cache | Location | Contents | Cleared by |
|-------|----------|----------|------------|
| FastF1 API cache | `settings.cache_location` (default `.fastf1-cache/`) | Raw F1 telemetry from the API | Manual deletion |
| Computed telemetry | `settings.computed_data_location` (default `computed_data/`) | Processed 25 FPS frames as `.pkl` files | `--refresh-data` flag or manual deletion |

Pickle filenames follow the pattern `{EventName}_{session_type}_telemetry.pkl` (spaces replaced with underscores).

Pass `--refresh-data` to bypass the pickle cache and reprocess from FastF1.

---

## Testing

There are no automated tests. Manual testing means running the application:

```bash
# Quickest way to verify a change works
python main.py --viewer --year 2024 --round 1
```

When adding new insight windows, test standalone first:
```bash
python -m src.gui.example_pit_wall_window   # no replay needed, shows connection status
python -m src.gui.insights_menu             # test the menu UI
python -m src.gui.telemetry_stream_viewer   # inspect raw stream data
```

---

## Common Pitfalls

**Do not cross Arcade/Qt threads.** The Arcade window runs on the main thread. Calling any Qt/PySide6 API from inside the Arcade `on_update` or `on_draw` callbacks will cause crashes or undefined behavior. Communication between the two must go through the TCP telemetry stream.

**DRS detection falls back to speed-based heuristics.** The app prefers a qualifying lap for track layout (it has DRS column data). If the qualifying session cannot be loaded, the fastest race lap is used and DRS zone detection switches to a speed-based fallback. This is intentional — do not treat the missing `DRS` column as a bug.

**Leaderboard accuracy.** The leaderboard ordering is computed from driver x/y positions projected onto the track centerline. It is known to be inaccurate for the first few corners, during pit stops, and at race end. This is a known limitation of the telemetry source data, not a code bug.

**Pickle cache can go stale.** If you change `f1_data.py`'s frame structure, delete existing `.pkl` files in `computed_data/` or run with `--refresh-data` to regenerate.

**Multiprocessing on Windows.** `f1_data.py` uses `multiprocessing.Pool`. On Windows the entry point must be guarded by `if __name__ == "__main__":` — `main.py` already does this. Do not call `get_race_telemetry()` from a module-level scope on Windows.

**`InsightsMenu` launches in a daemon thread.** The insights menu subprocess is started as a daemon thread from `run_session.py`. It will be killed when the Arcade window closes — this is by design.

**Settings singleton is process-scoped.** Each spawned subprocess gets its own `SettingsManager` instance. Changes made in one process are not automatically visible to others until `save()` is called and the other process reloads.
