# Arctronic API

Express API that receives Arctronic contact-form submissions and sends them by SMTP.

Live service: https://arctronic-com-br-backend.vercel.app

## Screenshot

TODO: add a screenshot or request example image if you want one on the repo page.

## Features

- `GET /` health-style response
- `POST /email` contact submission

## Tech Stack

- Node.js, Express 5
- Nodemailer
- CORS, Morgan, dotenv

## Getting Started

```bash
npm install
npm start
```

For reload during development:

```bash
npm run dev
```

`server.js` listens on port 3000. SMTP settings are currently in `controllers/EmailController.js`. Move those values to environment variables before sharing the repo as a portfolio piece.

## Project Status

The API is deployed on Vercel and is called by `arctronic.com.br-frontend`.
