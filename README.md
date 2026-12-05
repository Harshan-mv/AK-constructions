# Adiyapuram Kannan (AK) Constructions

Website & Admin Portal for **AK Constructions** (`https://www.akconstructionbyraju.com/`), Kannur, Kerala.

## Tech Stack
- **Frontend:** React 18, Vite 5, Bootstrap 5, Lucide Icons, Swiper, React Helmet (`frontend/`)
- **Backend:** Express, MongoDB / Mongoose, Cloudinary, Multer, JWT, express-rate-limit (`backend/`)
- **Hosting:** Vercel (frontend) + Render (backend)

## How to Add / Edit a Project
1. Sign in at `/admin/login`.
2. Open the **Projects** tab in `/admin/dashboard`.
3. Fill in the title, status (`completed` / `ongoing`), service category, description, location, client name, timeline, and scope.
4. Upload a cover photo (auto-cropped by the backend to `1200×800`) and optional multi-photo gallery images.
5. Click **Add Project** (or click the edit icon on an existing project to update it).

## How Publish / Snapshot Works
Because the backend runs on a free tier with cold starts:
1. Public pages load cached snapshot data immediately from `localStorage` (`ak_snapshot`) and refresh quietly in the background (stale-while-revalidate), while sending a silent warm-up ping on load.
2. In the admin top bar, clicking **Publish Snapshot** calls `POST /api/snapshot` to generate a fresh snapshot of all published projects, team members, and testimonials and saves it to the local cache.
3. Enquiry form submissions (`POST /api/enquiries`) include a honeypot field, rate limiting, automatic retry during server wake-up, and direct WhatsApp / click-to-call fallbacks.

## Environment Variables

### Frontend (`frontend/.env`)
- `VITE_API_URL` — Backend base URL (e.g. `https://api.akconstructionbyraju.com`)

### Backend (`backend/.env`)
- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — Secret for signing admin JWT tokens
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — Cloudinary credentials
- `EMAIL_USER`, `EMAIL_PASS` — SMTP credentials for password-reset OTP emails

## Deployment
- **Frontend (Vercel):** Set root directory to `frontend`, build command `npm run build`, output directory `dist`, and configure `VITE_API_URL`.
- **Backend (Render):** Set root directory to `backend`, start command `npm start`, and configure the backend environment variables above.
- **Uptime Pinger:** Point a free cron/uptime monitor (e.g. UptimeRobot) at `GET https://api.akconstructionbyraju.com/api/projects` every 5–10 minutes to minimize cold starts.

## Design Credits
UI design decisions guided by the [Unslop](https://github.com/heydamir/unslop) skill (CC BY 4.0).
