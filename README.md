<div align="center">
  <h1>🚕 Equinox EcoSystem: Full-Stack Ride Hailing Platform</h1>
  <p>A production-grade, event-driven ride-hailing ecosystem featuring a Node.js WebSocket backend and a cross-platform Flutter mobile client.</p>

  <!-- TECH STACK BADGES -->
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"></a>
  <a href="https://flutter.dev/"><img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"></a>
  <a href="https://supabase.com/"><img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"></a>
  <a href="https://project-osrm.org/"><img src="https://img.shields.io/badge/OSRM-000000?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="OSRM"></a>
</div>

<br/>

## 📖 Overview
**Equinox EcoSystem** is a complete, end-to-end ride-hailing architecture housed in a single monorepo. It seamlessly connects riders and drivers in real-time through a scalable backend and a highly responsive native-like mobile interface.

By leveraging **WebSockets** for sub-second location updates and **OSRM** for dynamic route calculation, Equinox provides a robust, production-ready foundation for modern dispatch systems.

## 🏗️ Monorepo Architecture
This repository contains both the server infrastructure and the mobile client:

```text
Equinox-EcoSystem/
│
├── 📂 backend/         (Node.js, Express, WebSockets, Supabase)
│   ├── Handles driver dispatching, fare calculations, and OSRM routing.
│   └── Maintains live WebSocket streams for geospatial tracking.
│
└── 📂 mobile-app/      (Flutter, Dart)
    ├── The "Orbit Mobility" cross-platform client for iOS and Android.
    └── Features live map interpolation, ride requesting, and digital wallets.
```

## ✨ Key Features
- **🌐 Real-Time Dispatching:** Instant, bi-directional WebSocket communication between the server and active clients.
- **📍 Live Geospatial Tracking:** Smooth, 60fps map interpolation of driver coordinates rendered natively on the mobile client.
- **🗺️ Dynamic Routing (OSRM):** Intelligent backend calculation of optimal routes, ETAs, and dynamic fare pricing based on real-world road networks.
- **📱 Cross-Platform UI:** A single Flutter codebase delivering blazing fast performance across both iOS and Android ecosystems.
- **🔐 Secure Authentication:** Seamless integration with Supabase Auth for rider and driver management.

## 🚀 Getting Started

To run the full ecosystem locally, you will need to start both the backend server and the mobile application.

### 1. Starting the Backend
```bash
cd backend
npm install
npm run start
```
*(Requires a valid `.env` file with Supabase credentials)*

### 2. Starting the Mobile Client
Ensure you have the Flutter SDK installed and an Android/iOS emulator running.
```bash
cd mobile-app
flutter pub get
flutter run
```

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
