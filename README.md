# Last War: Survival — Windows 10/11 Map & Boss Scanner

Passive network scanner for **Last War: Survival** on Windows 10/11. It listens to incoming game traffic via Wireshark (`tshark.exe` + Npcap), decodes SmartFoxServer 2X (`SFS2X`) + Zstandard (`zstd`) world-map packets, resolves monster IDs against your local game catalog (`lw_world_monster`), and displays live bosses on a Web UI dashboard (with an interactive 2D minimap) or in the terminal.

> **Passive & Read-Only:** The scanner only reads incoming network packets. It does **not** inject into `LastWar.exe`, read/write game memory, send packets to the game server, or automate mouse/keyboard input.

---

## Included Tools

| File | Description |
| :--- | :--- |
| `lastwar_scanner_ui.py` | **Web UI Dashboard (Recommended)** at `http://127.0.0.1:8765` with interactive 2D minimap, separate `X` / `Y` copy buttons, live zoom indicator, filters, and CSV export. |
| `lastwar_map_scanner_windows.py` | **Terminal / CLI Scanner** with a live refreshing console table (or `--log` stream) and full CSV/SQLite exports. |

---

## Prerequisites (Windows 10 / 11)

1. **Last War: Survival PC Client**
   - Installed and running (`LastWar.exe`), logged in and open on the **World Map**.
2. **Python 3.9 or newer** (from [python.org](https://www.python.org/downloads/windows/))
   - During setup, check **"Add python.exe to PATH"** and install the **py launcher**.
   - *(If you get `Python was not found` / `Python bulunamadı`, see [Troubleshooting](#troubleshooting).)*
3. **Python `zstandard` package** (required unless running Python 3.14+ or `zstd` CLI in `PATH`):
   ```powershell
   py -m pip install zstandard
   ```
4. **Wireshark + Npcap** (provides `tshark.exe` and the Windows packet capture driver)
   - Download and install from [wireshark.org](https://www.wireshark.org/download.html).
   - Keep **Npcap** checked during installation.
   - Tip: In the Npcap installer, unchecking *"Restrict Npcap driver's access to Administrators only"* lets you run the scanner from a normal PowerShell window. Otherwise, run PowerShell as **Administrator**.

---

## Quick Start (Web UI — Recommended)

1. Open **Last War** and go to the **World Map**.
2. Open **PowerShell** in the folder containing the scripts (e.g. `cd ~\Desktop\lastwar`) and run:
   ```powershell
   py lastwar_scanner_ui.py --server 2241
   ```
   *(Replace `2241` with your own server/kingdom number if different. Both the game server IP/port and active network adapter are auto-detected.)*
3. Your browser will open `http://127.0.0.1:8765/` automatically.
4. Pan slowly across the world map in-game. Detected bosses populate in real time on both the table and the minimap.
5. Press `Ctrl+C` in PowerShell when done to stop cleanly and save `scanner-output\zombie_bosses.csv`.

---

## How to Scan Effectively

- **Use the right zoom level:** Last War stops sending monster/tile block packets (`world.get.block`) if you zoom out into strategic/overview mode. Zoom out until zombies disappear on the map, then zoom back in **one notch**—this covers the maximum tiles per swipe while keeping the top bar's **Zoom badge** green (`View L... · W×H (N pts)`). If the badge turns amber (`0 pts — zoom in`), zoom in closer.
- **Pan past cached tiles:** Last War caches your current screen in RAM. If you open the scanner while already looking at a boss, pan ~50 tiles away and back to force a fresh server query.
- **Avoid double-scanning:** The minimap shades visited sectors that returned valid map points (`Scanned`). Sweep in horizontal/vertical passes using the shaded overlay.
- **Cleared / killed bosses:** Removed automatically if a delete push packet arrives while in view, or when you pan back over a boss's area (`>5s` after it was last seen) and it is no longer present on the server.

---

## Web UI Features (`lastwar_scanner_ui.py`)

- **Filter Tabs:**
  - `Zombie Boss Only` — Zombie Invasion Bosses (`category = 22`)
  - `World Boss (Doom Walker)` — World Bosses (`category = 5`, excluding Doom Elites)
  - `+ Doom Elites` — All bosses (`Zombie Boss`, `World Boss`, `Doom Elite`)
  - `All Mobs` — Includes regular Small Zombies (`category = 4`)
- **Filters:** `Open Only`, `Current Session` (uncheck to include older unexpired bosses from `map.sqlite3`), `Min/Max Level`, `Seen <= 5m/10m/30m`, and text search (`finder`, `[alliance tag]`, coordinates, monster ID).
- **Separate Coordinate Copy:** Every row provides **`X:<val>`**, **`Y:<val>`**, and **`📋`** (`X Y`) buttons so you can paste `X` and `Y` individually into the game's coordinate search box.
- **Interactive 2D Minimap (`0–999 × 0–999`):**
  - Scroll wheel to zoom (`1.0×`–`16.0×`), drag to pan, **Reset View**, or **Hide Map**.
  - Enter **My Base (`X`, `Y`)** (saved in `localStorage`) to plot your base as a cyan diamond and sort the table by **Dist** (tiles).
  - Hover any marker for details; click a marker to highlight/scroll to its table row and expose quick **Copy X** / **Copy Y** buttons under the map.
- **Export CSV & Clear DB:** Download filtered CSVs anytime or wipe `map.sqlite3` immediately with **Clear DB**.

---

## Command-Line Options

### `lastwar_scanner_ui.py`

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--server <NUM>` | `2241` | Your in-game server/kingdom number. |
| `--ui-port <PORT>` | `8765` | Web UI HTTP port (`http://127.0.0.1:8765`). |
| `--ui-host <IP>` | `127.0.0.1` | Web UI bind host (`0.0.0.0` to view from another device on LAN). |
| `--no-browser` | `False` | Do not auto-open the browser on launch. |
| `--ui-only` | `False` | Open the Web UI using existing `map.sqlite3` without live capture. |
| `--pcap <FILE>` | `None` | Read an existing `.pcap` / `.pcapng` capture file instead of live traffic. |
| `--interface <ID>` | Auto | Override capture interface (number or name from `tshark -D`). |
| `--host <IP>` | Auto | Override game server IP. |
| `--port <PORT>` | Auto | Override game server TCP port (auto-detects `12241` or `12xxx`). |
| `--output <DIR>` | `.\scanner-output` | Directory for `map.sqlite3`, `monster_catalog.json`, and CSVs. |
| `--clear-db` | `False` | Clear database tables before starting. |

### `lastwar_map_scanner_windows.py` (Terminal Scanner)

```powershell
# Live console table (Zombie Bosses only)
py lastwar_map_scanner_windows.py --live --only-zombie-bosses --server 2241

# Scrolling real-time log instead of live table, including small mobs
py lastwar_map_scanner_windows.py --live --log --include-mobs --server 2241

# List Windows capture adapters
py lastwar_map_scanner_windows.py --list-interfaces
```

Additional CLI flags: `--min-level <N>`, `--max-age <MINUTES>`, `--all-history`, `--clear-db`, `--pcap <FILE>`, `--interface <ID>`, `--host <IP>`, `--port <PORT>`, `--output <DIR>`.

---

## Output Files (`scanner-output\`)

- `map.sqlite3` — Persistent SQLite database (`WAL` mode) storing active bosses and map points.
- `monster_catalog.json` — Cached monster definitions decoded from your local game files (`%USERPROFILE%\AppData\LocalLow\FunFly\Last War-Survival Game\table\table_*.data`).
- `zombie_bosses.csv` — Exported boss detections (written on CSV export or `Ctrl+C` shutdown).
- *(CLI scanner also writes `all_bosses_and_mobs.csv`, `plunder_tasks.csv`, `world_objects.csv`, `all_points.csv`, `subtype_counts.csv`, and `debug_trace.log`.)*

---

## Troubleshooting

- **`Python was not found` / `Python bulunamadı` when running `python` or `python3`**
  - Windows Store app execution aliases are intercepting `python.exe` / `python3.exe`.
  - **Fix 1:** Use `py` (e.g. `py lastwar_scanner_ui.py`).
  - **Fix 2:** Open **Windows Settings → Apps → Advanced app settings → App execution aliases** and turn **off** `python.exe` and `python3.exe`, then ensure your Python install folder is on `PATH`.
- **`Zstandard support is required`**
  - Run `py -m pip install zstandard` (make sure you install it into the same Python version you launch with `py`).
- **`tshark not found`**
  - Install Wireshark (with Npcap) into the default `C:\Program Files\Wireshark` directory or add it to `PATH`.
- **`No active LastWar.exe game connection found yet`**
  - Launch Last War and log in so the world map connection is established. If using a VPN or custom setup, check the active connection and pass `--host <IP> --port <PORT>`.
- **Packets stay at `0 / 0` while panning (wrong network adapter)**
  - In the Web UI, pick your active internet adapter (Ethernet / Wi-Fi / VPN) from the top-right dropdown and click **Reconnect**.
  - In the CLI scanner, run `--list-interfaces` and pass `--interface <NUMBER>`.
- **`tshark` permission denied / capture error**
  - Run PowerShell as **Administrator**, or reinstall Npcap without admin-only capture restriction.
- **Monsters stopped appearing after zooming out**
  - Check the top-bar **Zoom** badge—if it says `0 pts — zoom in`, zoom closer in-game until tile points resume (`> 0 pts`).
