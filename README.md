# PrimeShelter

PrimeShelter is a front-end real estate marketplace prototype focused on helping people discover property listings and estate agents in Nigeria. It brings property search, listing previews, agent discovery, and a property-request form together in a responsive web interface.

> **Project status:** This is a demonstration application. Listings and agents are local sample data; forms and account pages are not connected to a backend, and submitted information is not stored or sent.

## Features

- **Property discovery:** Browse featured homes and search listings by keyword, location, advert type, property type, and maximum price.
- **Search results:** View matching listings, sort by most recent or price, and open listing photos in a lightbox.
- **Agent discovery:** Browse sample agents and filter them by company name or location.
- **Property requests:** Complete a form describing the property, budget, location, and contact details you are looking for. In this demo, submitting the form displays a confirmation but does not transmit the information.
- **Account screens:** Preview registration and sign-in interfaces. Authentication is not implemented.
- **Marketplace landing page:** Explore the home page, featured listings, project information, and calls to action for property seekers and agents.

## Technology

- **React 19** and **React DOM** for the user interface.
- **React Router 7** for client-side page routing.
- **Create React App** (`react-scripts` 5) for the development server, test runner, and production build.
- **CSS** for application styling.
- **React Icons** for interface icons.
- **React CountUp** and **React Intersection Observer** for animated statistics triggered as they enter view.
- **Yet Another React Lightbox** for property photo galleries.

Property and agent examples are maintained in local JavaScript modules under `src/data/`. The project currently has no API, database, or server-side application.

## Getting started

### Prerequisites

- Node.js and npm

### Install and run

```bash
npm install
npm start
```

The development server opens the app at [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Run the app in development mode. |
| `npm test` | Run the Create React App test runner in watch mode. |
| `npm run build` | Create an optimized production build in `build/`. |
| `npm run eject` | Eject the Create React App configuration. This is a one-way operation. |


## Prospective features

The following are prospective enhancements and are not part of the current implementation:

- Connect listings, agents, and property requests to a secure backend and database.
- Implement real account registration, sign-in, and user profiles.
- Allow agents and property owners to create, edit, and manage property listings.
- Deliver property requests and enquiries to agents, with saved searches and email alerts.
- Add listing verification, moderation, and reporting workflows.
- Provide map-based search, richer filters, and expanded listing details.
- Improve the experience with automated tests, accessibility refinements, and production deployment documentation.

## Authorship

- **Author:** Abiodun Ojo
- **Company:** PHENOMENAL SOFTWARES NIG. LTD (RC 9615166)
- **Website:** https://phenomenalproductions.com.ng
- **Date:** August 17, 2025
