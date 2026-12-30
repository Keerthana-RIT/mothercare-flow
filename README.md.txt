# MOTHERCARE FLOW

**A Location-Based Antenatal Appointment Scheduling and Government Hospital Capacity Management System**

> **Prototype Disclaimer:** This is an academic engineering prototype built with seeded mock data for participating government hospitals around Chennai, Tamil Nadu. It is not affiliated with or connected to live government healthcare portals (PICME, PMSMA, ABDM, or ORS).

## Problem Statement
Pregnant women visiting government hospitals for routine antenatal checkups (ANC) often face overcrowding and wasted travel when their regular hospital reaches daily capacity. **MOTHERCARE FLOW** introduces capacity-capped online slot scheduling with **home-first, location-based fallback discovery** so mothers can see open slots at nearby participating government hospitals before leaving home.

## Key Features
- **Home-First Fallback Logic:** Checks the patient's regular government hospital first and displays nearby participating hospitals with open ANC slots when capacity is full.
- **Interactive Dual Map View:** Switch between **OpenStreetMap (Leaflet.js)** custom markers with live slot popups/Google Maps directions and an embedded **Google Maps View**.
- **Role-Based Dashboards (Demo Auth):**
  - **Patient (`lakshmi / 1234`):** Book ANC slots, generate ticket IDs (`MCF-2026-XXXX`), and view booked history.
  - **Hospital Admin (`admin / 1234`):** View and update daily online capacity caps (prevents lowering below already-booked counts).
  - **Clinician (`doctor / 1234`):** Manage patient risk flags (`STANDARD` ↔ `HIGH-RISK`) with a mandatory clinical note and **zero AI diagnosis**.
- **Emergency Safeguard:** Persistent **108 Emergency Banner** across all screens so urgent symptoms are never routed into routine booking queues.
- **Multi-Language Support:** Instant UI switching between **English (EN)**, **Tamil (தமிழ்)**, and **Hindi (हिंदी)**.
- **System Audit Log:** Tracks logins, bookings, capacity updates, and risk flag changes with timestamps.
- **Local AI Assistant Widget:** Built-in query helper (keyword/intent matching in JavaScript, no API key required) for live slot availability, booking steps, demo credentials, and emergency guidance.

## Participating Mock Hospitals (Chennai)
- GH Hospital A (Poonamallee PHC)
- GH Hospital B (Avadi CHC)
- GH Hospital C (Porur / Thiruvallur GH)
- GH Hospital D (Ambattur GH)

## How to Run Locally
1. Download or clone this repository.
2. Open `index.html` directly in Google Chrome or Microsoft Edge (no server or build tools required).
3. Use an active internet connection so the Tailwind CSS and Leaflet/OpenStreetMap CDN assets load properly.

## Demo Login Credentials
| Role | Username | Password |
| :--- | :--- | :--- |
| Patient | `lakshmi` | `1234` |
| Hospital Admin | `admin` | `1234` |
| Clinician | `doctor` | `1234` |