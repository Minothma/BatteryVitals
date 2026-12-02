
# 🔋 BatteryVitals — IoT-Based Battery Health Monitoring System

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## 📌 Project Overview

BatteryVitals is an IoT-based battery health monitoring and evaluation system designed to monitor battery charging and discharging sessions, measure actual battery capacity, and evaluate State of Health (SOH).

The system integrates ESP32-based embedded hardware with a Next.js web application and Firebase Realtime Database to provide real-time battery telemetry, session management, performance visualization, and intelligent charging parameter recommendations.

This project was developed as a collaborative university hardware project at the Faculty of Information Technology, University of Moratuwa.

## ✨ Key Features

- **Real-Time Battery Monitoring** — Live voltage and current measurements.
- **Battery Capacity Measurement** — Current integration during discharge sessions.
- **State of Health Evaluation** — Battery health estimation based on measured and rated capacity.
- **Multi-Port Monitoring** — Individual monitoring interfaces for four battery ports.
- **Charging and Discharging Management** — Monitoring of charging, discharging, and resting states.
- **Live Data Visualization** — Interactive voltage and current charts.
- **Session History** — Historical battery performance and session records.
- **ESP32 Integration** — Real-time communication between embedded hardware and Firebase.
- **AI-Assisted Optimization** — Intelligent charging parameter recommendations.
- **Capacity Data Synchronization** — Dedicated Firebase data structure for embedded device access.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 14, React, TypeScript |
| UI Components | Radix UI |
| Styling | Tailwind CSS |
| Database | Firebase Realtime Database |
| Data Visualization | Recharts |
| State Management | React Hooks |
| Embedded System | ESP32 |
| AI Integration | Google Gemini API |
| Data Simulation | Python |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Battery Under Test] --> B[Voltage and Current Monitoring]
    B --> C[ESP32 Microcontroller]
    C <-->|Real-time Data| D[Firebase Realtime Database]
    D <-->|Data Synchronization| E[Next.js Web Application]
    E --> F[Monitoring Dashboard]
    E --> G[Capacity and SOH Evaluation]
    E --> H[Session History]
    E <-->|AI Recommendations| I[Google Gemini API]
```

The ESP32 collects battery measurements and communicates with Firebase Realtime Database. The web application retrieves and visualizes battery telemetry while providing capacity calculations, health evaluation, and historical session management.

## 🔌 Multi-Port Battery Monitoring

The system supports four battery monitoring ports.

| Port | Battery Type |
|---|---|
| Port 1 | LiPo / Li-ion |
| Port 2 | LiPo / Li-ion |
| Port 3 | LiPo / Li-ion |
| Port 4 | Lead Acid |

Each port provides an individual monitoring interface for battery measurements, session status, and performance metrics.

## ⚙️ System Workflow

1. Connect the battery to the monitoring system.
2. Configure the battery type and rated capacity.
3. Monitor the charging session.
4. Transition through the resting state as applicable.
5. Begin the discharging session.
6. Collect real-time voltage and current measurements.
7. Measure battery capacity until the configured cutoff voltage is reached.
8. Calculate the State of Health (SOH).
9. Review session history and performance metrics.

## 📊 Battery Health Evaluation

### Battery Capacity Calculation

Measured battery capacity is calculated by integrating discharge current over time.

```text
Measured Capacity (Ah) = Σ(Current (A) × Time Interval (s)) / 3600
```

Capacity measurement is performed during discharging sessions until the configured cutoff voltage is reached.

### State of Health (SOH)

```text
SOH (%) = (Measured Capacity / Rated Capacity) × 100
```

The calculated SOH represents the battery's measured capacity relative to its rated capacity.

SOH may exceed 100% when the measured capacity exceeds the manufacturer's rated capacity.

### Battery Operating States

| State | Description | Capacity Measurement |
|---|---|---|
| Charging | Battery is being charged | Inactive |
| Discharging | Battery is being discharged | Active |
| Resting | Battery is not actively charging or discharging | Inactive |

### Configured Cutoff Voltages

| Battery Type | Cutoff Voltage |
|---|---|
| LiPo / Li-ion | 3.0 V per cell |
| Lead Acid | 10.5 V per 12 V battery |
| NiMH / NiCd | 0.9 V per cell |

These values represent the project's configured thresholds. Actual operating limits must follow the battery manufacturer's specifications and appropriate protection requirements.

## 🗄️ Data Management

### Session Data

Each battery session maintains the following information:

| Attribute | Description |
|---|---|
| `startTime` | Session start timestamp |
| `status` | Charging, discharging, completed, or error |
| `type` | Current battery operating state |
| `batteryType` | Battery chemistry |
| `ratedCapacity` | Manufacturer-rated capacity in Ah |
| `logs` | Historical voltage and current measurements |
| `currentVoltage` | Latest voltage measurement |
| `currentCurrent` | Latest current measurement |

### Battery Capacity Backup System

A dedicated Firebase data structure provides ESP32 devices with convenient access to rated battery capacity information.

```text
/batteryCapacityBackup/{port_id}/ratedCapacity
```

The backup system supports:

- Real-time capacity synchronization
- Multi-port capacity management
- Capacity input during discharge sessions
- Historical capacity updates
- Automatic cleanup of completed session entries
- Automatic conversion between mAh and Ah

For additional implementation details, refer to the [Battery Capacity Documentation](./BACKUP_BATTERY_CAPACITY_README.md).

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Firebase project with Realtime Database
- Python for optional data simulation
- Gemini API key for AI-assisted features
- ESP32 hardware for physical battery monitoring

### 1. Clone the Repository

```bash
git clone https://github.com/Minothma/BatteryVitals.git
cd BatteryVitals
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a local `.env` file using the provided `.env.example` template.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

For Linux or macOS:

```bash
cp .env.example .env
```

Replace the placeholder values with your own authorized Firebase and Gemini configuration.

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
NEXT_PUBLIC_FIREBASE_DATABASE_URL=your_firebase_database_url
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
GEMINI_API_KEY=your_gemini_api_key
```

### 4. Run the Application

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

### 5. Optional Data Simulation

Configure authorized Firebase service account credentials locally before running the simulation scripts.

Simulate charging data:

```bash
python send_sample_data.py
```

Simulate discharging data:

```bash
python send_discharge_data.py
```

## 📚 Additional Documentation

- [ESP32 Integration Guide](./ESP32_INTEGRATION.md)
- [Battery Capacity Backup Documentation](./BACKUP_BATTERY_CAPACITY_README.md)
- [Project Documentation](./docs)

## 🔐 Security and Configuration

- Environment-specific configuration is managed through a local `.env` file.
- The repository provides an `.env.example` template containing placeholder values.
- Local environment files must not be committed to version control.
- Firebase service account credentials must remain private.
- Gemini API credentials must be handled securely and must not be exposed in client-side code.
- Firebase access should be protected through appropriate authentication, API restrictions, and database security rules.

## 🎓 Academic Project

**University:** University of Moratuwa  
**Faculty:** Faculty of Information Technology  
**Project Type:** Collaborative Hardware and IoT Development Project

The project combines embedded systems, web application development, cloud-based data synchronization, and battery performance analysis to demonstrate an integrated hardware-software solution.

## 🤝 Contributing

Contributions should follow established TypeScript and React development practices, including proper type definitions, input validation, error handling, and secure configuration management.

---

<p align="center">
  Developed as a collaborative university project at the University of Moratuwa.
</p>
