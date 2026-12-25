# Airline Booking

A flight booking web app built with Next.js and MongoDB. Browse flight schedules, book a seat, view your bookings, and cancel a booking.

## Features

- Browse flight schedules (flight number, route, departure and arrival times, price, capacity)
- Book a flight with passenger details
- Generated booking reference (2 letters and 4 digits) with a confirmation screen
- View and cancel existing bookings
- Seed script that loads sample schedules

## Tech stack

- Next.js (App Router) and React, written in TypeScript
- MongoDB with the official Node.js driver
- PostCSS for styling

## Project structure

```
app/api/        Route handlers: schedules, book, mybookings, cancel, test
app/page.tsx    Main page
components/     BookingModal, BookingConfirmation, Icons
lib/mongodb.ts  MongoDB connection
models/         Schedule and Passenger types
scripts/        Seed and check scripts
```

## Getting started

**Prerequisites:** Node.js 20+ and a MongoDB database (local or MongoDB Atlas)

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env.local` in the project root:
   ```
   MONGODB_URI=your-mongodb-connection-string
   ```
3. Load sample flight schedules (optional):
   ```bash
   npm run seed
   ```
4. Start the development server and open http://localhost:3000:
   ```bash
   npm run dev
   ```

## API routes

| Route | Purpose |
|---|---|
| `/api/schedules` | List flight schedules |
| `/api/book` | Create a booking |
| `/api/mybookings` | List a passenger's bookings |
| `/api/cancel` | Cancel a booking |

## Available scripts

| Command | Action |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm run seed` | Load sample schedules |

## Author

Arnt Htoo Ko: Bachelor of Information Science (CS and IT double major), Massey University
