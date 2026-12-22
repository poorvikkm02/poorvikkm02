## Hi, I'm Poorvik 👋

Junior web developer from Bengaluru. I design and build products end to end: research, UX, frontend and backend.

---

<div align="center">

# Bengaluriga · ಬೆಂಗಳೂರಿಗ

**Your daily Bengaluru info, in one place.**
Namma Metro timings, BMTC bus routes, places to visit, weather and who to call in your ward.
Free, no login, no ads.

### [🌐 bengaluriga.in](https://bengaluriga.in)

![Next.js](https://img.shields.io/badge/Next.js-App_Router-000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000?logo=vercel)
![PWA](https://img.shields.io/badge/Works_offline-PWA-5A0FC8)

<img src="screenshots/desktop-home.jpg" alt="Bengaluriga home page on desktop" width="900">

</div>

### Why I built it

Bengaluru's everyday information is spread across many apps, PDFs and social media accounts. Bengaluriga brings the basics together on one fast page that works on a cheap phone with a slow connection, with no sign-up and nothing to install.

An independent community project. Not affiliated with BMRCL, BMTC or the Government of Karnataka.

### What it does

| | |
|---|---|
| 🚇 **Namma Metro** | All 4 lines and 88 station pages: next trains, first and last train, directions with landmarks, a network map and the metro's history. |
| 🚌 **BMTC buses** | 1,100+ route pages with stops and timetables, clearly labelled *Timetable, not live*. |
| 🧭 **Where to?** | Plan a trip by metro, bus, or both together, with fares. |
| 📍 **Places** | Hand-picked places near metro stations, with walking times and the date they were last checked. |
| 🌦️ **Weather and air** | Temperature, rain chance, air quality, and alerts for spots that flooded before. |
| 🏛️ **Your area** | Pick a problem (garbage, potholes, power cut, water…) and see who to call. |
| 💾 **Saved trips** | Your station and up to 3 daily trips, stored only on your phone. |
| 📴 **Offline** | Pages and timetables you've opened keep working without internet. Installable as an app. |
| ಕ **Kannada** | Kannada names throughout and a Kannada word of the day. Dark mode too. |

### Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/mobile-home.jpg" width="200" alt="Home"><br><sub>Home</sub></td>
    <td align="center"><img src="screenshots/mobile-metro.jpg" width="200" alt="Metro"><br><sub>Metro</sub></td>
    <td align="center"><img src="screenshots/mobile-station.jpg" width="200" alt="Station page"><br><sub>Station: next trains</sub></td>
    <td align="center"><img src="screenshots/mobile-line.jpg" width="200" alt="Purple Line"><br><sub>Line page</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/mobile-bus.jpg" width="200" alt="Buses"><br><sub>BMTC buses</sub></td>
    <td align="center"><img src="screenshots/mobile-journey.jpg" width="200" alt="Where to"><br><sub>Trip planner</sub></td>
    <td align="center"><img src="screenshots/mobile-area.jpg" width="200" alt="Your area"><br><sub>Your area</sub></td>
    <td align="center"><img src="screenshots/desktop-metro.jpg" width="200" alt="Metro on desktop"><br><sub>Desktop</sub></td>
  </tr>
</table>

### How it's built

- **Static first:** pages and timetables are built ahead of time from open data and served from a CDN. No database.
- **Next train is worked out on your phone** from its clock, so pages stay fast and cacheable.
- **One small server route** for weather and air quality, cached, so API keys stay private.
- **Mobile first, fast on slow networks, accessible.** Heavy parts load only when asked.
- **Honest data:** every page shows its source and date. Timetables are never called live.
- **Private by default:** no accounts, no ads, no tracking cookies.

### Data and credits

Built on open data: BMRCL and BMTC timetables via [Vonter](https://github.com/Vonter)'s GTFS feeds (ODbL), © OpenStreetMap contributors (ODbL), Open-Meteo (CC BY 4.0), WAQI/CPCB, BBMP flood data via OpenCity, ward officers via Vonter/city-officials (CC BY 4.0) and the Alar Kannada dictionary (ODbL). Full credits: [bengaluriga.in/credits](https://bengaluriga.in/credits).

### Feedback

Spotted a wrong time or a closed place? Tell me at [bengaluriga.in/suggest](https://bengaluriga.in/suggest).

<sub>The source code is private. Screenshots taken from the live site, December 2026.</sub>

---

<div align="center">
Made in Bengaluru, for Bengaluru 💜💚💛
</div>
