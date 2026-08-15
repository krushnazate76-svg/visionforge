# CitySync — Smart Civic Issue Platform

CitySync is the React + Vite prototype rebuilt from the latest VisionForge prototype.

## Stack
- React + TypeScript
- Vite
- React Router
- Lucide React
- CSS variables for light/dark themes
- LocalStorage for prototype authentication and report workflow

## Run locally

```bash
npm install
npm run dev
```

Open the URL Vite prints in the terminal (normally `http://localhost:5173`).

## Demo accounts

The sign-in screen provides working demo buttons:

- Citizen — `demo.citizen@citysync.local`
- Municipal Officer — `demo.officer@citysync.local`
- System Admin — `demo.admin@citysync.local`

No real backend/authentication is connected yet; this is a frontend prototype. Report data is persisted in browser LocalStorage.

## Main prototype areas

- CitySync sign-in / sign-up
- Citizen dashboard
- 8-step civic issue reporting workflow
- Photo upload + simulated AI visual analysis
- Issue category images
- My Reports
- Issue Map
- Notifications
- Profile
- Municipal Officer dashboard
- Officer report workflow: Submitted → AI Analysis → Officer Review → Inspection → Action Taken → Resolved
- Admin dashboard
- Admin report console
- Analytics
- System Health
- Working light/dark mode toggle
- Responsive desktop/tablet/mobile layouts

## Notes

The supplied VisionForge issue SVG assets are retained under `public/issues` and `public/report-samples`, while branding and UI copy have been changed to CitySync.
