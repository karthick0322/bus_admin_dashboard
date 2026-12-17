# RouteFlow Bus Admin Dashboard

A responsive React + Vite admin dashboard for bus operations.

## Features
- Summary cards for buses, daily bookings, passengers, available seats, booked seats and cancelled tickets
- Daily revenue overview chart and seat occupancy visualization
- Upcoming bus schedule table with departure, arrival, capacity and status
- Recent bookings table with status tabs and live text search
- CSV export for the currently filtered bookings
- Responsive desktop, tablet and mobile layouts

## Run locally
1. Install Node.js 18 or newer.
2. Unzip this project and open a terminal in the project folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
Run `npm run build`. The production site is generated in `dist/`.

## Demo data
All data is currently mock/demo data defined in `src/main.jsx`. Replace it with your backend/API data before production use. The add bus, filter and navigation controls are UI placeholders; CSV export, booking tabs, search and chart period selection are functional.
