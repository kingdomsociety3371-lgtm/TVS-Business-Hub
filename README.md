# Tech Visionary Solutions Support Website

A simple Node.js and Express website prepared for deployment on Render.

## Render configuration
- Runtime: Node
- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/health`

## Current limitations
- This first deployment contains public information pages only.
- Contribution and feedback forms, private admin dashboard, persistent database, visitor analytics, and M-Pesa collection/verification are not implemented yet.
- Do not send money through this site until an official payment flow is implemented and tested.
- Never commit Daraja credentials or other secrets to this repository. Store secrets only as private Render environment variables after secure server-side payment integration is ready.

## Run locally
`npm install`
`npm start`
