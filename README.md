# Wi-Fi and Mobile Hotspot Data Analyzer

A lightweight, real-time, and historical network data usage monitoring system built natively for Windows environments. The system tracks bandwidth consumption across all connected devices on local Wi-Fi networks and Windows Mobile Hotspots, integrating directly with residential gateway routers (such as Huawei GPON ONTs) and Layer-2 ARP protocols to provide authentic hardware identification, dynamic connection state tracking, and granular time-based traffic analytics.

---

## Overview

Traditional operating system counters only record data consumed by the host machine itself. Wi-Fi and Mobile Hotspot Data Analyzer extends visibility across the entire local area network (LAN) and mobile tethering interfaces. By combining Win32 API network inspection, Huawei GPON ONT administrative gateway communication, and continuous adapter delta analysis, the application provides an accurate accounting of bandwidth consumption for laptops, desktop computers, mobile phones, and IoT devices.

All collected metrics are stored locally within an optimized SQLite database running in Write-Ahead Logging (WAL) mode. The system does not transmit telemetric data to third-party cloud services, ensuring total user privacy.

---

## Key Capabilities

### 1. Hardware Gateway and Router Integration
- Direct administrative session management with Huawei GPON EchoLife / OptiXstar optical network terminals (default gateway: 192.168.18.1).
- Automated challenge-token extraction via GetRandCount endpoints and Base64 authentication protocols.
- Extraction of genuine device hostnames directly from router kernel tables (for example: realme-Note-50, Galaxy-J7-Prime, Galaxy-Note9, HUAWEI_nova_2, hp, Lenovo, DESKTOP-QB4O65F, WIN-UB3VLTV1ATK).
- Live interrogation of active WLAN stations to extract physical link metrics, including Received Signal Strength Indicator (RSSI in dBm) and negotiated PHY transmission rates (Rx/Tx Mbps).
- Hardware-level byte and packet counters retrieved directly from router WAN and WLAN interface statistics.

### 2. Full-Subnet Layer-2 Device Discovery
- Multi-threaded Win32 SendARP engine scanning all 254 subnet hosts simultaneously across 80 concurrent worker threads.
- Bypasses mobile operating system ICMP ping firewalls (Android and iOS devices frequently drop ICMP echo requests when idle or locked; Layer-2 ARP queries cannot be blocked).
- IEEE Organizationally Unique Identifier (OUI) vendor resolution identifying device manufacturers (Samsung, Apple, Xiaomi, Realme, HP, Lenovo, Intel, Realtek, and Huawei).

### 3. Dynamic Connection State Engine
- Continuous verification of active subnet presence.
- Real-time state classification: active devices display an Online indicator with live metrics, while disconnected hosts transition immediately to Offline status while preserving historical traffic records.
- Prevents stale ARP cache pollution through periodic validation sweeps.

### 4. Flexible Time-Range Filtering
- Last 1 Hour: Near real-time consumption analysis for monitoring active high-bandwidth processes.
- Today (Past 24 Hours): Daily network consumption totals and device breakdowns.
- Last 7 Days: Rolling weekly bandwidth utilization.
- Past Month (Last 30 Days): Comprehensive monthly usage metrics matching standard Internet Service Provider billing cycles.
- All Time: Complete historical cumulative accounting since initialization.
- Custom Date Range: User-specified date boundaries (From / To) for forensic network auditing.

### 5. Windows Mobile Hotspot Monitoring
- Programmatic detection of Windows Mobile Hotspot state changes through tethering service queries.
- Granular tracking of hotspot session duration (hours, minutes, seconds).
- Isolation of bandwidth consumed specifically through the virtual Wi-Fi Direct adapter.
- Session history table documenting start timestamps, end timestamps, connected client counts, and session download/upload volume.

### 6. Real-Time Network Speedometer
- Background polling of Windows Network Interface Card (NIC) I/O deltas every 1.5 to 3 seconds.
- Live download speed (KB/s or MB/s) and upload speed (KB/s or MB/s) indicators displayed persistently in the navigation header.

---

## System Architecture

```text
wifi-data-analyzer/
│
├── backend/
│   ├── app.py                 # FastAPI application server and REST endpoints
│   ├── database.py            # SQLite schema, WAL mode, queries, and time filters
│   ├── network_scanner.py     # Win32 SendARP scanner and OUI vendor identifier
│   ├── router_service.py      # Huawei GPON ONT administrative gateway integration
│   ├── traffic_monitor.py     # Background adapter delta and state sync worker
│   ├── hotspot_service.py     # Windows tethering status and session management
│   └── requirements.txt       # Python dependencies
│
├── frontend/
│   ├── index.html             # Responsive dashboard layout
│   ├── css/
│   │   └── style.css          # Dark glassmorphism stylesheet
│   └── js/
│       └── app.js             # Client-side state, polling engine, and DOM renderer
│
├── start.bat                  # Automated launch script for Windows
├── README.md                  # System documentation
└── .gitignore                 # Version control exclusions
```

---

## Technology Stack

- Language: Python 3.11+
- Web Framework: FastAPI (Asynchronous REST API)
- ASGI Server: Uvicorn
- Database: SQLite3 with Write-Ahead Logging (WAL) and busy timeout handlers
- Network Inspection: Win32 Iphlpapi (SendARP), psutil, socket, struct
- Router Integration: Requests (HTTP session handling, cookie management, token extraction)
- Frontend: Semantic HTML5, Vanilla JavaScript (ES6+ Fetch API), Responsive Modern CSS

---

## Installation and Setup

### Prerequisites
- Operating System: Windows 10 or Windows 11
- Python: Version 3.10 or higher installed and accessible via PATH (`py` or `python`)
- Network: Connected to local Wi-Fi network (default gateway: 192.168.18.1 or standard Class C subnet)

### Step 1: Clone the Repository
```bash
git clone https://github.com/shahid08569/wifi-data-analyzer.git
cd wifi-data-analyzer
```

### Step 2: Install Python Dependencies
```bash
cd backend
py -m pip install -r requirements.txt
```

### Step 3: Run the Server

#### Option A: One-Click Launcher
Execute the batch script located in the project root:
```cmd
start.bat
```

#### Option B: Manual Command Line
```cmd
cd backend
set PORT=9000
py app.py
```

### Step 4: Access the Dashboard
Open any modern web browser and navigate to:
```text
http://localhost:9000
```
or
```text
http://127.0.0.1:9000
```

---

## REST API Reference

The backend exposes a comprehensive set of REST endpoints for programmatic access:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/health` | Returns service health status and application metadata. |
| GET | `/api/network-info` | Returns local network configuration, SSID, gateway IP, hotspot state, and router status. |
| GET | `/api/speed` | Returns real-time download and upload transfer rates in KB/s. |
| GET | `/api/devices` | Returns connected device profiles, hardware details, live status, and filtered data usage. Query parameters: `filter` (`1hour`, `today`, `7days`, `30days`, `all`, `custom`), `start_date`, `end_date`. |
| GET | `/api/summary` | Returns aggregate bandwidth consumption (total, download, upload) and device counts for the selected time filter. |
| GET | `/api/hotspot` | Returns current Windows Mobile Hotspot state and historical session logs. |
| GET | `/api/router` | Returns Huawei GPON gateway connectivity and authentication status. |
| POST | `/api/router/login` | Authenticates with the router gateway using provided credentials (`username`, `password`). |
| POST | `/api/router/sync` | Directly triggers a hardware synchronization with the router to update device hostnames, WLAN stations, and packet statistics. |
| POST | `/api/scan` | Initiates a full Layer-2 ARP sweep across the entire /24 subnet and syncs router hardware tables. |
| POST | `/api/hotspot/open-settings` | Launches the Windows native Mobile Hotspot settings panel (`ms-settings:network-mobilehotspot`). |

---

## Database Architecture

The SQLite database (`backend/wifi_analyzer.db`) consists of three primary relational tables:

### 1. `devices`
Stores persistent hardware profiles for all detected network entities:
- `mac` (TEXT, Primary Key): Normalized colon-delimited MAC address (`AA:BB:CC:DD:EE:FF`).
- `ip` (TEXT): Last known IPv4 address.
- `hostname` (TEXT): Authentic hardware name or NetBIOS name.
- `vendor` (TEXT): Hardware manufacturer resolved via OUI lookup.
- `device_type` (TEXT): Category classification (`Mobile Phone`, `Laptop / PC`, `Gateway Router`, `Network Device`).
- `is_hotspot_client` (INTEGER): Flag indicating whether the device connected via Windows Mobile Hotspot.
- `is_active` (INTEGER): Live connection indicator (`1` for Online, `0` for Offline).
- `first_seen` (TEXT): ISO 8601 creation timestamp.
- `last_seen` (TEXT): ISO 8601 update timestamp.

### 2. `traffic_logs`
Chronological time-series entries recording data transfer intervals:
- `id` (INTEGER, Primary Key, Autoincrement)
- `mac` (TEXT, Indexed): Target device hardware address.
- `ip` (TEXT): Target device IP address at the time of transmission.
- `timestamp` (TEXT, Indexed): ISO 8601 timestamp.
- `bytes_down` (INTEGER): Inbound byte volume within the polling interval.
- `bytes_up` (INTEGER): Outbound byte volume within the polling interval.
- `is_hotspot` (INTEGER, Indexed): Binary flag distinguishing standard Wi-Fi traffic from hotspot traffic.

### 3. `hotspot_sessions`
Log of discrete mobile hotspot operational periods:
- `id` (INTEGER, Primary Key, Autoincrement)
- `started_at` (TEXT): Session start timestamp.
- `ended_at` (TEXT): Session termination timestamp.
- `duration_seconds` (INTEGER): Total operational duration in seconds.
- `bytes_down` (INTEGER): Inbound bytes routed through the virtual adapter.
- `bytes_up` (INTEGER): Outbound bytes routed through the virtual adapter.
- `clients_count` (INTEGER): Peak concurrent connected clients during the session.
- `status` (TEXT): Session state (`active` or `closed`).

---

## Git Branch Structure

The project repository maintains synchronized branches for separation of concerns:

- `main`: Production-ready fullstack deployment containing backend services and frontend static distribution.
- `backend`: Backend development branch housing FastAPI endpoints, database migrations, network scanners, and router service modules.
- `frontend`: Frontend UI branch containing the dashboard HTML structure, styling rules, and client-side JavaScript controllers.

---

## License

This project is developed for personal and administrative network monitoring. All code is distributed under the MIT License.
