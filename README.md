<div align="center">

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black"/>
<img src="https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=google-maps&logoColor=white"/>

# PitStop

### Real-time campus parking availability — know before you go.

[Live Demo](https://pitstop-parking.tech/#/login)

</div>

---

## About

PitStop started as a final project and grew into a personal product I actively maintain. It solves a real problem on my campus: students wasting 10–15 minutes circling lots looking for an open space.

The app gives you:
- **Live availability** across 4 parking lots and 2,000+ spaces, updated in real time
- **Find My Car** — save your exact parking location and get turn-by-turn directions back
- **Light/dark mode** for early mornings and late nights

---

## ✨ Features

| Feature | Description |
|---|---|
|  Auth | Email/password sign-up and login via Firebase Authentication |
|  Live Map | Interactive map with real-time parking markers showing availability |
|  Find My Car | Saves your parked GPS location; guides you back when you return |
|  Light / Dark Mode | System-aware theme that switches automatically |
|  Real-time Sync | Firestore listeners push availability updates instantly — no refresh needed |
|  Web Accessible | Deployed via Firebase Hosting; works on mobile and desktop browsers |

---

## Tech Stack

Flutter (Dart)          → Cross-platform UI framework
Firebase Authentication → Secure user sign-up / login
Cloud Firestore         → Real-time NoSQL database for parking state
Google Maps API         → Live map, markers, and navigation
Firebase Hosting        → Zero-config public web deployment


## Architecture Overview

```
lib/
├── main.dart
├── screens/
│   ├── login_screen.dart
│   ├── map_screen.dart          ← live parking map
│   └── find_my_car_screen.dart  ← saved location + nav
```

> **Note:** Full source code is in a private repository (academic integrity / security). This repo is a portfolio showcase. Contact me if you'd like a walkthrough.

## 🗺️ Roadmap

- [ ] Push notifications when a nearby lot opens up
- [ ] Historical heatmap — see which lots fill up at which times
- [ ] Permit-type filtering (Staff, Student, ADA)

## 👩‍💻 Author

**Amy S. Gomez**
CS Student · California Baptist University · ML/AI Concentration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amy-gomez-cs/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://amy020.github.io/Profile/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amys.gomez777@gmail.com)

<div align="center">
<sub>Built with coffee and wanting to give a real world solution</sub>
</div>
