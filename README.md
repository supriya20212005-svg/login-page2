# Server (Express + MongoDB API)

Single-file backend (`app.js`) for OTP-based signup and verification (Express + MongoDB + Nodemailer).

## Run

```bash
npm install
npm run dev
```

The API listens on `http://localhost:5050` by default (override with `PORT`).

Create a `.env` file (copy from `.env.example`) and set:

- `MONGO_URI`
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (for email)

## Endpoints

- `POST /api/signup`
  - body: `{ "name": string, "email": string, "password": string }`
  - response: `{ "message": "OTP sent to your email" }`

- `POST /api/verify-otp`
  - body: `{ "email": string, "otp": string }`
  - response: `{ "message": "Account verified successfully" }`

- `GET /api/health`
