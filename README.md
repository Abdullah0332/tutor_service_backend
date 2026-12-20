# tutor_service_backend

A REST API for a tutoring marketplace, built with Express and MongoDB. It covers accounts for tutors, parents and administrators, classes, workshops, payments and chat.

## Features

- Sign-up, login, social login, email verification and password reset with a one-time code
- Tutor profiles, schedules, and uploads of certificates and ID documents
- Parent profiles, children and purchase history
- Classes with announcements, comments and reviews
- Workshops and workshop registration
- Payments through Stripe and HyperPay
- Chat tokens and chat rooms through Twilio
- Web push and Firebase notifications
- Admin routes for user counts, blocking users and reviewing ID documents
- A scheduled job that checks for email reminders every five minutes

## Built with

- Node.js and Express
- MongoDB with Mongoose
- JSON Web Tokens and bcryptjs
- Multer for uploads, EJS for email templates
- Nodemailer with SendGrid, Twilio, Stripe, Firebase Admin, web-push and node-cron

## Project structure

```
index.js        server, scheduled job and push endpoint
config/         reads the environment variables
controllers/    request handlers
db/             MongoDB connection
libraries/      email, push notification, Twilio and query helpers
middlewares/    authentication, uploads and input sanitising
models/         Mongoose models
routes/         route definitions
services/       database access for parents, tutors and workshops
validators/     input validation
data/           uploaded files
```

## Getting started

Node.js, npm and a MongoDB database are required.

```bash
npm install
cp .env.example .env
npm run dev
```

Fill in `.env` before starting the server. `npm start` runs it without automatic restarts. The default port is 3000.

## Environment variables

| Variables | Used for |
| --- | --- |
| `PORT` | Server port |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET`, `JWT_EMAIL_VERIFICATION_SECRET`, `JWT_EXPIRE_TIME` | Login and email verification tokens |
| `SENDING_EMAIL`, `SENDGRID_API_KEY` | Outgoing email |
| `FIREBASE_SERVICE_ACCOUNT` | Firebase service account as JSON on one line |
| `publish_key`, `secret_key` | Stripe keys |
| `TWILIO_ACCOUNT_SID`, `TWILIO_API_KEY`, `TWILIO_API_SECRET`, `TWILIO_CHAT_SERVICE_SID` | Twilio chat |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Web push |
| `HYPERPAY_ENTITY_ID`, `HYPERPAY_CURRENCY`, `HYPERPAY_PAYMENT_TYPE`, `HYPERPAY_HOST`, `HYPERPAY_BEARER_TOKEN` | HyperPay |

## API

All routes start with `/api`.

| Path | Content |
| --- | --- |
| `/auth` | Sign-up, login, tokens, passwords and the current user |
| `/tutor` | Tutor list, single tutor, schedule and document uploads |
| `/parent` | Children, purchases and profile |
| `/class` | Classes, announcements, comments, reviews and earnings |
| `/workshop` | Workshop list, registration and deletion |
| `/payment` | Stripe and HyperPay checkout |
| `/twilio` | Chat token and chat rooms |
| `/mobile` | Profile updates from the mobile app |
| `/admin` | User management and ID review |
| `/subscribe` | Sends a web push notification |

## Status and limitations

- Project from 2021 and 2022. It uses older library versions and is not actively developed.
- There are no automated tests.
- The server needs valid Firebase and VAPID values to start, even if notifications are not used.
- Uploaded files are stored on the local disk.
