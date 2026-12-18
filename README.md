# HomelyHub

**HomelyHub** is a full-stack property-rental web application. It allows users to discover accommodations, view property details, manage their own listings, and make bookings. The application also includes AI-assisted trip planning and property-description generation.

## Project Overview

HomelyHub brings property discovery and trip planning together in one application. Users can browse available properties, search and filter listings, create an account, manage their profile, publish accommodations, and view their bookings. The AI trip planner generates a travel plan and returns matching properties based on the user's destination, budget, trip duration, and group size.

## Main Features

- User registration, login, logout, and profile management
- Password update and password-reset flow
- Browse, search, filter, and view property listings
- Add and manage accommodation listings
- Property image upload and hosting through ImageKit
- Booking history and booking detail pages
- Booking/payment flow
- AI trip planning using Groq
- AI-generated property descriptions
- Map-based property information

## Technology Stack

### Frontend
- React 18
- Vite
- React Router
- Redux Toolkit / React Redux
- Axios
- Ant Design
- Leaflet / React Leaflet
- GSAP

### Backend
- Node.js
- Express
- MongoDB and Mongoose
- JWT and bcrypt
- Groq SDK
- ImageKit
- Nodemailer and Mailgen

## Repository Structure

Place the frontend and backend folders together in the project root:

```text
HomelyHub/
├── Frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── src/
│   ├── package.json
│   └── README.md
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- Groq API key for AI features
- ImageKit credentials for property image uploads
- SMTP credentials for password-reset emails
