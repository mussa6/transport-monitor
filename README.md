# Transport Monitor

Bachelor project — **Food Transport Environment Monitoring** platform built at UiA (University of Agder).

A web app for monitoring food transport conditions across vehicles (trucks, boats, trains, planes, containers). Track sensor data, view routes on interactive maps, manage EMS units and vehicles, and export reports — with role-based access via Firebase Auth.

## Features

- User authentication and role-based dashboards
- Real-time sensor and transport data visualization (Chart.js)
- Vehicle and EMS management
- Interactive route tracking with Mapbox maps
- PDF report export

## Tech stack

- React (Create React App)
- Firebase (Auth + Firestore)
- Mapbox GL
- Chart.js / react-chartjs-2
- jsPDF

## Setup

1. Clone the repo
2. Install dependencies:

```bash
npm install
```

3. Copy `.env.example` to `.env` and fill in your Firebase and Mapbox credentials

4. Start the dev server:

```bash
npm start
```

## Author

Mustafa Darnakhla — Software Engineering graduate, UiA
