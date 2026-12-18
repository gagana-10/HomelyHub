# HomelyHub Frontend

Frontend application for **HomelyHub**, a property-rental platform where users can explore accommodations, manage listings, make bookings, and use an AI trip planner.

## Tech Stack

- React 18
- Vite 6
- React Router
- Redux Toolkit and React Redux
- Axios
- Ant Design
- Leaflet and React Leaflet
- GSAP
- React Hot Toast
- Moment.js

## Features

- Browse and view property listings
- Search and filter accommodations
- View property details and map information
- User signup, login, profile management, and password recovery
- Add and manage accommodation listings
- View bookings and booking details
- Booking/payment flow screens
- AI trip-planning interface
- AI-assisted property-description interface
- Responsive UI components

## Project Structure

```text
Frontend/
├── public/                 # Static images and public assets
├── src/
│   ├── ai/                 # Frontend AI-related helpers
│   ├── components/         # UI components grouped by feature
│   ├── css/                # Component and page styles
│   ├── data/               # Static data
│   ├── store/              # Redux slices and actions
│   ├── utils/              # Shared utilities, including Axios setup
│   ├── App.jsx             # Application routes
│   └── main.jsx            # React entry point
├── index.html
├── vite.config.js
└── package.json
```

## Requirements

- Node.js and npm
- The HomelyHub backend running locally or deployed


## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Backend Connection

The Axios instance is configured in `src/utils/axios.js`. It reads `VITE_API_BASE_URL` and sends requests with `withCredentials: true`, allowing credential cookies to be included.

For local development, ensure the backend is running and that its CORS configuration permits the frontend origin. When deploying, configure the backend CORS origin and frontend API base URL to match your deployment.

## Build

```bash
npm run build
```

The production-ready files are generated in the `dist/` directory.
