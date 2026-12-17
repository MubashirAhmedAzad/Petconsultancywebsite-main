# Pet Consultancy Website

A responsive, multi-page frontend for a pet consultancy. Visitors can explore pet-care services, browse sample pet profiles, and try an appointment-booking flow.

## Features

- Browse services such as training, grooming, health check-ups, nutrition, and behavioral consultations.
- Open individual pet profiles from the pet directory.
- Try a booking form with required-field validation, a date picker, a time slot, and a confirmation dialog.
- Explore About, Testimonials, and Contact pages.

## Demo screenshots

**Homepage** · Explore the consultancy and its services.

![Pet Consultancy homepage with service navigation](docs/screenshots/homepage.png)

| Pet directory | Consultation booking |
| --- | --- |
| ![Pet directory with sample pet profiles](docs/screenshots/pet-directory.png) | ![Demo booking page with the consultation form](docs/screenshots/booking.png) |
| Browse sample profiles and open individual pet pages. | Try the form without sending a real appointment request. |


## Tech stack

React, TypeScript, Vite, React Router, Motion, Radix UI, React Hook Form, and Zod.

## Run locally

Prerequisites: Git, Node.js, and npm. No API keys or `.env` file are needed to run the frontend.

```sh
git clone https://github.com/MubashirAhmedAzad/Petconsultancywebsite-main.git
cd Petconsultancywebsite-main
npm ci
npm run dev
```

Open the local URL Vite prints. The configured default is **http://localhost:3000**. If you want a specific port, run `npm run dev -- --port 5173`.

`npm ci` installs the versions in `package-lock.json`. The generated `node_modules/` folder is ignored by Git.

## Build

```sh
npm run build
```

Vite writes the static build to `build/`. If you deploy it, configure the host to serve `index.html` for client-side routes such as `/pets` and `/booking`.

## Project structure

- `src/App.tsx`: routing and shared layout
- `src/pages/`: page-level views, including the pet directory and individual pet profiles
- `src/components/`: booking form and reusable site sections
- `src/components/ui/`: shared UI components
- `vite.config.ts`: development and build settings

## Demo limitations

- The booking form validates inputs and shows a simulated confirmation. It does not send, store, or reserve an appointment. Use sample details when testing.
- Pet profiles and testimonials are demo content. The live-chat button is a placeholder.
- There is no backend or database. A production version would need server-side booking, availability checks, and confirmed contact details.
