# pHPerfect

A wearable scalp health monitor that measures pH in real time and delivers personalized hair care product recommendations.

## Demo

https://github.com/user-attachments/assets/c4ddc7f9-5018-483f-8bc7-94a4d21fc040

---

## Motivation

Nearly 50% of North Americans are affected by scalp conditions like dandruff, often caused by an overgrowth of the yeast *Malassezia*, which thrives when scalp pH is imbalanced. An optimal scalp pH is around **5.5** — deviations cause dryness, irritation, and fungal or bacterial infections.

Existing solutions lack real-time monitoring and personalized insight. pHPerfect integrates a custom-built wearable sensor with a mobile app to give users continuous, actionable data about their scalp health.

> University of Waterloo ECE Capstone — Group 2025.27  
> [Official project listing — UWaterloo 2025 ECE Capstone Designs](https://uwaterloo.ca/capstone-design/project-abstracts/2025-capstone-design-projects/2025-electrical-and-computer-engineering-capstone-designs#27)

---

## System Overview

Two subsystems work together:

**Wearable Hardware** — Custom pH sensor reads the electrochemical potential at the scalp. An analog signal conditioning circuit amplifies and scales the signal, then an ESP32 microcontroller processes the voltage and transmits pH readings to the app via Bluetooth.

**Smartphone App** — React Native app (iOS + Android) visualizes pH trends over time, surfaces AI-powered product recommendations via OpenAI GPT and Open Beauty Facts, and hosts a community forum for scalp health discussion.

---

## Hardware Design

### pH Probe

Two custom-built electrodes measure the electrochemical potential at the scalp:

- **Glass electrode** — Borosilicate glass test tube filled with saturated KCl solution and a AgCl-coated silver wire. The glass membrane allows H⁺ ion exchange, producing a voltage proportional to pH (~59 mV/pH unit).
- **Reference electrode** — AgCl wire in KCl solution, encased in agar-agar (porous medium). Produces a stable ~0V reference voltage.

### Signal Conditioning Circuit

| Stage | Component | Purpose |
|-------|-----------|---------|
| Voltage follower | OPA333 op-amp (Texas Instruments) | Isolates the high-impedance glass electrode; max 10μV offset voltage, near-zero drift |
| Differential amplifier | OPA333, R1=R2=10kΩ, R3=R4=41.3kΩ | Amplifies voltage difference between electrodes; gain ≈ 4.13 maps ±400mV → 0–3.3V |
| Reference offset | Voltage divider (2× 10kΩ), Vr=1.65V | Shifts output range from -1.65V–1.65V to 0V–3.3V for ESP32 ADC compatibility |
| Low-pass filter | R=10kΩ, C=15.9nF, fc=1kHz | Removes high-frequency noise; cutoff below ESP32 Nyquist frequency (1MHz) |

### Microcontroller

**ESP32** — selected over Arduino Uno and STM32 for built-in WiFi/Bluetooth (no external module needed), compact form factor, and 2 Msps ADC with 0–3.3V input range. Calibration uses pH 4–8 buffer solutions to correct electrode drift over time.

**Sensor accuracy target:** ±1 pH unit vs. a reference pH strip.  
**Transmission:** Hourly readings sent to the app within 1 minute via Bluetooth.  
**Hardware size target:** ≤10cm × 10cm × 10cm, ≤50g.

---

## Software Design

### Mobile App — React Native + Expo (TypeScript)

Four screens:

| Screen | Description |
|--------|-------------|
| **Home** | Interactive pH timeline graph with adjustable time period; current statistics summary |
| **Suggestions** | AI product recommendations from OpenAI GPT + Open Beauty Facts, tailored to the user's pH profile |
| **Community Forum** | Anonymous chat groups where users share experiences and advice |
| **Settings** | Change username, password, account management |

Authentication via **Firebase** — supports login/logout with session persistence across devices so users can track pH history over years.

### Backend

| Service | Stack | Responsibility |
|---------|-------|---------------|
| pH data API | Node.js + Express + MySQL | `POST /api/ph-data` (ingest readings), `GET /api/ph-history` (fetch timeline) |
| Recommendations API | Python + Flask | Calls OpenAI GPT to analyze pH trends, fetches matched products from Open Beauty Facts |

### External APIs

- **OpenAI GPT** — analyzes pH levels and trends, generates personalized scalp health and hair care suggestions
- **Open Beauty Facts** — open-source hair products database; fetches real-time product info matched to the user's pH, hair type, and conditions (dry scalp, dandruff, etc.)

### Database Schema (MySQL)

Designed using knowledge from ECE 356 (Database Systems):

| Table | Key Columns |
|-------|-------------|
| `Users` | UserID (PK), Username, Email, Date |
| `ScalpMeasurements` | MeasurementID (PK), UserID (FK), pHValue, MeasurementDate |
| `ProductRecommendations` | ProductRecID (PK), UserID (FK), ProductName, RecommendationDate |
| `CommunityForum` | CommunityForumID (PK), UserCreatorID (FK), CreateDate |
| `Post` | PostID (PK), UserID (FK), CommunityForumID (FK), PostDate, Message |

---

## Project Structure

```
pHPerfect/
  arduino/                  ESP32 firmware — pH sensor + Bluetooth TX
  backend/
    server.js               pH readings API (Node.js/Express + MySQL)
    server.py               Product recommendations API (Python/Flask)
    productRecommendations.py  OpenAI + Open Beauty Facts integration
    requirements.txt        Python deps
    package.json            Node deps
  mobile-app/               React Native app (Expo)
    App.tsx                 Root — Firebase auth gating, stack navigation
    app/
      (tabs)/               Home, Suggestions, Settings, Chat screens
      context/AuthContext.tsx   Firebase auth state
      utils/firebaseConfig.ts   Firebase init
```

---

## Getting Started

### Prerequisites

- Node.js 18+, Python 3.9+, MySQL
- Expo CLI: `npm install -g expo-cli`

### Environment Variables

Create `backend/.env`:

```
DB_HOST=localhost
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=phperfect
OPENAI_API_KEY=your_key
SEPHORA_API_KEY=your_key
```

### Run

```bash
# Start both backends
./start-backend.sh

# Or individually:
cd backend && node server.js                                   # pH API on :3000
cd backend && source ../venv/bin/activate && python server.py  # Recommendations API

# Mobile app
cd mobile-app && npx expo start
```

---

## API Reference

| Method | Endpoint | Body / Response |
|--------|----------|----------------|
| `POST` | `/api/ph-data` | `{ "ph": 5.4 }` → saves reading |
| `GET` | `/api/ph-history` | Returns array of `{ id, ph_value, timestamp }` |

---

## ECE Coursework Applied

| Course | Application |
|--------|-------------|
| ECE 318 (Analog Circuits) | Low-pass filter design using Nyquist theorem to determine cutoff frequency and component values |
| ECE 340 (Electronics) | Differential amplifier design — gain calculation, resistor selection, voltage offset |
| ECE 356 (Database Systems) | ER schema design, relational vs. non-relational tradeoffs, MySQL selection |
| ECE 358 (Computer Networks) | HTTPS/SSL for secure app-server communication |
| ECE 458 (Computer Security) | User authentication security — hashing, session management, OWASP practices |

---

## Team

Sussan Alam · Riya Anadkat · Ghangka Shanmugeswaran · Adiba Uddin  
Consultant: Mike Cooper-Stachowsky  
University of Waterloo, Faculty of Engineering — ECE 498A/B (2024–2025)  
[UWaterloo 2025 ECE Capstone Designs #27](https://uwaterloo.ca/capstone-design/project-abstracts/2025-capstone-design-projects/2025-electrical-and-computer-engineering-capstone-designs#27)
