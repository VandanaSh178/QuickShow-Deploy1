# QuickShow — Movie Ticket Booking Platform

QuickShow is a full-stack movie ticket booking application built with React, Node.js, Express and MongoDB. The repository includes separate frontend and backend applications.

## Features

### User experience
- Browse movies and view movie details
- Explore show timings and select seats
- Book tickets and view booking history
- Authentication through Clerk
- Payment processing integration with Stripe

### Administration
- Manage movies and shows
- Review booking information

## Technology

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | Clerk |
| Payments | Stripe |
| Other services | Cloudinary, Inngest, Nodemailer |

## Repository structure

```text
QuickShow-Deploy1/
├── client/       # React + Vite frontend
└── server/       # Express API and integrations
```

## Prerequisites

- Node.js and npm
- A MongoDB connection string
- Clerk application credentials
- Stripe credentials for payment functionality
- Any additional credentials required by configured integrations

## Setup

Clone the repository:

```bash
git clone https://github.com/VandanaSh178/QuickShow-Deploy1.git
cd QuickShow-Deploy1
```

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

Configure the environment variables expected by the backend and frontend integrations in local environment files. Use the source code to confirm the exact variable names for each integration. Never commit real credentials.

## Run locally

Start the backend from the `server/` directory:

```bash
npm run server
```

Start the frontend in a second terminal from the `client/` directory:

```bash
npm run dev
```

The frontend uses Vite's development server. The backend currently listens on port `3000` as configured in `server/server.js`.

## Frontend scripts

Run from `client/`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Build frontend for production |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview production build |

## Backend scripts

Run from `server/`:

| Command | Description |
| --- | --- |
| `npm run server` | Start server with Nodemon |
| `npm start` | Start server with Node.js |

## API route groups

The Express application mounts route groups for shows, bookings, administration and users under `/api`. Stripe webhook handling is mounted at `/api/stripe`.

## Security

- Keep API keys, database URLs and signing secrets in local environment files.
- Do not commit `.env` files or expose secret values in client-side code.
- Configure production CORS origins and provider credentials for the deployment environment.

## Author

**Vandana Sharma**

- GitHub: https://github.com/VandanaSh178
- LinkedIn: https://www.linkedin.com/in/vandana-sharma-2baba6205
