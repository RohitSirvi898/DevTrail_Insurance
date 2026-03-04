# GigGuard | Parametric Insurance for Food Delivery Partners

[![Guidewire DEVTrails 2026](https://img.shields.io/badge/Guidewire-DEVTrails%202026-blueviolet)](https://www.guidewire.com/)
[![Platform](https://img.shields.io/badge/Platform-React%20Native-61DAFB)](https://reactnative.dev/)
[![Status](https://img.shields.io/badge/Phase-1%20Idea%20Document-green)](#)

## 📌 Overview
**GigGuard** is an AI-enabled parametric insurance platform designed specifically for the gig economy. Our solution provides instant income protection for food delivery partners (e.g., Zomato, Swiggy) against uncontrollable external disruptions like extreme weather and social lockdowns.

> [!IMPORTANT]
> **Coverage Boundary:** This platform covers **LOSS OF INCOME ONLY**. It strictly excludes coverage for health, life, accidents, or vehicle repairs in adherence to challenge guidelines.

---

## 🚀 The Problem & Persona
**Target Persona:** Food Delivery Partners.

Delivery partners often lose **20-30% of their monthly earnings** due to waterlogging, heatwaves, or sudden zone closures. Currently, they bear these losses alone. **GigGuard** provides a digital safety net that triggers payouts automatically when disruptions occur.

---

## 🛠 How It Works (The Parametric Workflow)

1.  **Onboarding:** Rider registers via the React Native app and links their Delivery Zone + Platform ID.
2.  **Weekly Policy:** A personalized policy is generated every Monday to match the gig-worker payout cycle.
3.  **Real-time Monitoring:** The backend monitors **OpenWeatherMap** and Traffic APIs.
4.  **Automated Trigger:** If the API detects threshold-breaking events (e.g., >30mm rain/hour), a claim is initiated.
5.  **Instant Payout:** The system verifies the rider's location and pushes an instant payout to their digital wallet.



---

## 💰 Financial & AI Model

### Dynamic Weekly Premium
We utilize **Machine Learning** to adjust premiums based on hyper-local predictive modeling.
* **Low Risk (Clear Skies):** ₹25/week
* **High Risk (Monsoon Forecast):** ₹40/week

### AI/ML Integration
* **Predictive Risk Assessment:** Drives the dynamic pricing engine.
* **Intelligent Fraud Detection:** Cross-references real-time GPS data with weather telemetry to prevent spoofing or "fake weather" claims.

---

## 🏗 Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | **React Native** (Cross-platform Mobile) |
| **Backend** | Node.js / Express |
| **Real-time Data** | OpenWeatherMap API |
| **Payments** | Sandbox Gateway (Stripe/Razorpay) |
| **Automation** | Cron Jobs for weekly policy cycling |

---

## 🛡 Parametric Triggers
* **Environmental:** Extreme heatwaves, heavy rain, or flash floods.
* **Social (Simulated):** Unplanned local curfews or zone closures.

---

## 📺 Phase 1 Video Pitch
[**Watch the 2-Minute Strategy Video here**](Insert your YouTube/Drive Link Here)

---

## 📝 Development Roadmap
- [x] Phase 1: Idea & Strategy Document
- [ ] Phase 2: Prototype Development (React Native UI + Node.js Mock Server)
- [ ] Phase 3: API Integration & ML Model Refinement
- [ ] Phase 4: Final Submission

---
*Created for Guidewire DEVTrails 2026.*