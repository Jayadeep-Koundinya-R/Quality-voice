# QualityVoice

QualityVoice is a full-stack shop review and rating platform. Users can discover and add shops, write reviews and reports, follow users and shops, receive notifications, earn badges, and use search and location-aware views.

## Features

- User authentication with JWT
- Shop discovery and detail pages
- Reviews, ratings, comments, and reports
- User follows and notifications
- Badges and review feeds
- User profiles and dashboard views
- Location context and PWA installation support
- Light and dark themes

## Tech Stack

### Frontend

- React 19
- React Router
- Axios
- Lucide React

### Backend

- Node.js
- Express 5
- MongoDB and Mongoose
- bcryptjs
- JSON Web Tokens
- Multer

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB local instance or MongoDB Atlas

## Setup

```bash
git clone https://github.com/Jayadeep-Koundinya-R/Quality-voice.git
cd Quality-voice
npm run install-all
```

Create `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/qualityvoice
JWT_SECRET=replace-with-a-long-random-secret
ALLOWED_ORIGINS=http://localhost:3000
```

For the React client, optionally set `REACT_APP_API_URL=http://localhost:5000`.

## Run Locally

```bash
npm run dev
```

Or run separately:

```bash
npm run server
npm run client
```

- Backend: `http://localhost:5000`
- Frontend: `http://localhost:3000`

## Build

```bash
npm run build
npm start
```

## Project Structure

```text
client/src/components/
client/src/context/
client/src/pages/
client/src/utils/
server/middleware/
server/models/
server/routes/
server/index.js
```

## Security

- Keep `MONGO_URI` and `JWT_SECRET` out of source control.
- Use a long, random JWT secret in production.
- Restrict `ALLOWED_ORIGINS` to trusted frontend origins.
- Rotate credentials that were previously committed.

## License

No license is currently specified.
