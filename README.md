<div align="center">

# Equinox EcoSystem

**Production-ready ride-hailing monorepo featuring a WebSocket dispatch server, OpenStreetMap routing, and Flutter mobile applications.**

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Socket.io](https://img.shields.io/badge/Socket.io-4.8-010101?logo=socketdotio&logoColor=white)](https://socket.io)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)

[Report Bug](https://github.com/Justinvcj/Equinox-EcoSystem/issues) Â· [Request Feature](https://github.com/Justinvcj/Equinox-EcoSystem/issues)

</div>

---

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”                           â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚     Rider Flutter App   â”‚                           â”‚    Driver Flutter App   â”‚
â”‚  (Booking â€¢ Live Track) â”‚                           â”‚  (Dispatch â€¢ Turn-By)   â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜                           â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
             â”‚                                                     â”‚
             â”‚           â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”           â”‚
             â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º â”‚ Socket.io WebSocket Server  â”‚ â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                         â”‚ (Sub-Second Telemetry Sync) â”‚
                         â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                        â”‚
                         â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                         â”‚ Express 5 Dispatch Core     â”‚
                         â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                                â”‚               â”‚
                                â–¼               â–¼
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                    â”‚ OSRM Map Routing â”‚  â”‚ Supabase Cloud DBâ”‚
                    â”‚ & Fare Engine    â”‚  â”‚ (Auth & Rides)   â”‚
                    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

> Building scalable ride-hailing platforms requires coordinating high-frequency location updates, calculating real-time routes, and synchronizing multi-client state without latency lag.
> Equinox EcoSystem provides a complete monorepo solution pairing an event-driven Node.js/WebSocket backend with cross-platform Flutter clients for riders, drivers, and administrators.

---

## Features

- **Sub-Second Telemetry Streaming** â€” Broadcasts bidirectional driver and rider location coordinates in real time over Socket.io.
- **Dynamic Route Optimization** â€” Calculates turn-by-turn routes, accurate ETAs, and dynamic fares using Open Source Routing Machine (OSRM).
- **Dedicated Multi-Role Clients** â€” Includes full Flutter applications tailored for Riders (booking, tracking) and Drivers (dispatch, fulfillment).
- **Proximity Dispatch Engine** â€” Matches incoming ride requests to nearby active drivers automatically based on distance heuristics.
- **Cloud State Synchronization** â€” Synchronizes user profiles, ride histories, and vehicle states with Supabase PostgreSQL.
- **Administrative "God Mode"** â€” Includes a web-based command dashboard (`/god-mode`) with basic authentication for live vehicle fleet monitoring.

---

## WebSocket Event Architecture

| Event Name | Direction | Payload | Description |
|---|---|---|---|
| `join` | Client âž” Server | `{ role: "rider" \| "driver", id }` | Authenticates socket connection to role room |
| `location_update` | Driver âž” Server | `{ driverId, lat, lng, heading }` | Broadcasts high-frequency vehicle telemetry |
| `request_ride` | Rider âž” Server | `{ pickup: [lat, lng], dropoff: [lat, lng] }` | Initiates proximity driver dispatch search |
| `driver_response` | Driver âž” Server | `{ rideId, accept: boolean }` | Confirms or rejects dispatched ride offer |
| `ride_status` | Server âž” Both | `{ rideId, status: "arrived" \| "in_progress" }` | Synchronizes lifecycle milestone events |

---

## How It Works

```mermaid
graph TD
    A[Rider App: Request Ride] -->|Socket.io Event| B[WebSocket Dispatch Server]
    B --> C[Fetch Nearby Active Drivers]
    B --> D[OSRM Engine: Compute Route & ETA]
    C -->|Dispatch Offer| E[Driver App: Incoming Order]
    E -->|Accept Ride| B
    B -->|Driver Matched & Live Tracking| A
    B -->|Persist Trip State| F[(Supabase PostgreSQL)]
```

---

## Quick Start

### Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| [Node.js](https://nodejs.org/) | 18+ | Backend runtime |
| [Flutter SDK](https://flutter.dev/) | 3.x+ | Cross-platform mobile development |
| [Supabase](https://supabase.com/) | Cloud / Local | Authentication and database |

### Installation

1. Clone the monorepo:
   ```bash
   git clone https://github.com/Justinvcj/Equinox-EcoSystem.git
   cd Equinox-EcoSystem
   ```

2. Set up and start the backend dispatch server:
   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run dev
   ```

3. Launch the Rider mobile client:
   ```bash
   cd ../mobile-app/rider_app
   flutter pub get
   flutter run
   ```

4. Launch the Driver mobile client (separate terminal):
   ```bash
   cd ../mobile-app/driver_app
   flutter pub get
   flutter run
   ```

---

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | No | `3000` | WebSocket / Express server port |
| `SUPABASE_URL` | Yes | â€” | Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | â€” | Supabase anonymous / public API key |
| `ADMIN_USER` | No | `admin` | Admin dashboard basic auth username |
| `ADMIN_PASS` | No | `equinox2026` | Admin dashboard basic auth password |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend Server | Node.js, Express 5, Socket.io, Express-Basic-Auth, Dotenv, CORS |
| Mobile Applications | Flutter (Dart), Supabase Flutter SDK, Geolocation |
| Routing & Geodata | OSRM (Open Source Routing Machine), OpenStreetMap |
| Database & Auth | Supabase (PostgreSQL) |

---

## Monorepo Layout

```text
Equinox-EcoSystem/
â”œâ”€â”€ backend/                  # Node.js, Express 5, Socket.io dispatch server
â”‚   â”œâ”€â”€ index.js              # Core WebSocket gateway & REST handlers
â”‚   â””â”€â”€ views/admin.html      # God Mode fleet overview GUI
â””â”€â”€ mobile-app/
    â”œâ”€â”€ driver_app/           # Flutter driver client with dispatch & navigation
    â”œâ”€â”€ rider_app/            # Flutter rider client with ride booking & live tracking
    â””â”€â”€ equinox_admin/        # Flutter management client
```

---

## Contributing

Contributions are welcome. Please open an issue first to discuss your proposed changes.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feat/EquinoxFeature`)
3. Commit your Changes (`git commit -m 'feat: add equinox feature'`)
4. Push to the Branch (`git push origin feat/EquinoxFeature`)
5. Open a Pull Request

---

## License

Distributed under the ISC License. See [LICENSE](LICENSE) for details.
