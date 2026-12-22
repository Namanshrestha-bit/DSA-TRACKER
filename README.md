# AlgoNindo — Naman's Practice Tracker

**AlgoNindo** combines algorithms with the idea of a personal path: a steady journey of practice, revision, and growth.

A personal DSA practice and revision workspace for Naman, with a Naruto-inspired interface. Keep problem links, approaches, revision notes, and progress together while preparing for coding interviews.

## What you can do

- View solved, unsolved, and revisiting problem counts on the dashboard.
- Organize problems by topic and create custom topics.
- Save problem links, approaches, and priorities.
- Add dated revision notes when you revisit a problem.
- Track a streak based on days when problems were added.
- Send Gmail reminders for eligible problems, manually or on a daily schedule.

## Tech stack

- **Frontend:** React 18, Vite 5, Tailwind CSS, React Router, TanStack React Query, Axios, Lucide icons.
- **Backend:** Node.js, Express, Prisma 5, Nodemailer, node-cron.
- **Database:** PostgreSQL.
- **Optional Docker setup:** PostgreSQL 15, Node.js 20, and Nginx.

The local Windows setup was verified with Node.js **22.20.0** and PostgreSQL **19**.

## Start on Naman's Windows setup

Project folder: `D:\Project\Dsa-tracker-main`.

The local database and `backend/.env` were configured during setup. For everyday use, make sure the PostgreSQL Windows service is running, then open two PowerShell terminals.

**Terminal 1 — backend:**

```powershell
cd D:\Project\Dsa-tracker-main\backend
npm.cmd run dev
```

**Terminal 2 — frontend:**

```powershell
cd D:\Project\Dsa-tracker-main\frontend
npm.cmd run dev
```

Keep both terminals open. Press `Ctrl+C` in each to stop the app. If a server is already running, use it or stop it before launching another copy.

- App: [http://localhost:5173](http://localhost:5173)
- Backend health: [http://localhost:3001/api/health](http://localhost:3001/api/health)
- PostgreSQL: `localhost:5432`

`npm.cmd` and `npx.cmd` work in PowerShell without changing script execution policy.

## First-time setup on another Windows computer

Install Node.js and PostgreSQL, then extract or clone your copy of the project. Adjust the paths below if the project folder differs.

### 1. Create the database

Use pgAdmin to create a database named `dsa_tracker`, or run this in PowerShell for the PostgreSQL 19 installation:

```powershell
& "C:\Program Files\PostgreSQL\19\bin\psql.exe" -h localhost -U postgres -d postgres -W -c "CREATE DATABASE dsa_tracker;"
```

Enter the password chosen during PostgreSQL installation when prompted. Skip this step if `dsa_tracker` already exists. For another PostgreSQL version, adjust the executable path.

### 2. Configure the backend environment

Create `backend/.env` with the following content. If the file already exists, edit it instead of overwriting it.

```env
DATABASE_URL="postgresql://postgres:YOUR_POSTGRES_PASSWORD@localhost:5432/dsa_tracker"
PORT=3001

# Optional: fill these to enable email reminders
EMAIL_USER=
EMAIL_APP_PASSWORD=
MY_EMAIL=
```

- Replace `YOUR_POSTGRES_PASSWORD` with your PostgreSQL password.
- Replace the username `postgres` if you use a different database user.
- URL-encode special characters in the username or password, such as `@` as `%40` and `#` as `%23`.
- `PORT=3001` matches the frontend's development proxy.
- Save the file as `.env`, not `.env.txt`.

### 3. Install dependencies and create tables

```powershell
cd D:\Project\Dsa-tracker-main\backend
npm.cmd install
npx.cmd prisma generate
npx.cmd prisma db push
npm.cmd run dev
```

In a second PowerShell terminal:

```powershell
cd D:\Project\Dsa-tracker-main\frontend
npm.cmd install
npm.cmd run dev
```

The frontend forwards `/api` requests to the backend at port `3001`.

## Which .env file should I edit?

- **Local development with npm:** edit `backend/.env`. It contains `DATABASE_URL`, `PORT`, and optional Gmail settings.
- **Docker Compose:** edit `.env` in the project root. Compose reads `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and the Gmail settings, then builds `DATABASE_URL` automatically.
- **Frontend on your computer:** no `.env` file is needed.
- **Frontend hosted separately:** set `VITE_API_URL=https://your-backend-domain.com/api` before building. This value is included in the frontend build and is not a place for secrets.

The root and backend `.env` files are independent. Editing the root file does not change the settings loaded by `npm.cmd run dev` inside `backend/`. Restart the backend after changing its `.env`.

## Gmail reminders

Set these values in the environment file for your chosen run mode:

```env
EMAIL_USER=your-address@gmail.com
EMAIL_APP_PASSWORD=YOUR_GOOGLE_APP_PASSWORD
MY_EMAIL=recipient@example.com
```

- `EMAIL_USER`: Gmail account that sends reminders.
- `EMAIL_APP_PASSWORD`: a Google App Password, not your regular Gmail password.
- `MY_EMAIL`: address that receives reminders; it can be the same as `EMAIL_USER`.

Enable 2-Step Verification in your Google Account, then create an App Password named `AlgoNindo` on the [App Passwords page](https://myaccount.google.com/apppasswords). Paste the generated password without display spaces. See [Google's App Password guide](https://support.google.com/accounts/answer/185833) if the option is unavailable.

The scheduler runs at **9:00 AM in the backend process's timezone**, while the backend is running. It is not explicitly configured for India time; a hosted server or container may use a different timezone.

A problem qualifies only when it:

- Is not marked `solved`.
- Was created at least five days ago.
- Has not already been marked as reminded.

The manual reminder button uses the same criteria. Adding a new problem and immediately clicking it will not send a reminder for that problem. After a successful send, the current implementation marks the problem as reminded rather than emailing it every day.

Without Gmail settings, problem tracking still works, but sending reminders for eligible problems will fail.

## Optional: run with Docker Compose

With Docker installed and running, create a root `.env` if needed:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=YOUR_DOCKER_DATABASE_PASSWORD
POSTGRES_DB=dsa_tracker
EMAIL_USER=
EMAIL_APP_PASSWORD=
MY_EMAIL=
```

Then run:

```powershell
cd D:\Project\Dsa-tracker-main
docker compose up -d --build
```

Open [http://localhost:5173](http://localhost:5173). Compose creates the database tables on startup and stores database data in the `pgdata` volume.

This uses a separate container database; your local PostgreSQL records are not automatically copied into it. If local PostgreSQL is already using port `5432`, stop the local service or change the Compose database host-port mapping before starting Docker. Local frontend/backend processes can also conflict with ports `5173` and `3001`.

```powershell
# View logs
docker compose logs -f

# Stop containers while keeping database data
docker compose down
```

Changing `POSTGRES_PASSWORD` in `.env` does not update the password of an already initialized Docker database. Do not use `docker compose down -v` unless you intend to delete that database's stored data.

## Project layout

```text
Dsa-tracker-main/
|-- README.md
|-- docker-compose.yml
|-- .env.example             # Docker environment template
|-- .env                     # Your private Docker configuration
|-- backend/
|   |-- .env                 # Your private local backend configuration
|   |-- .env.example
|   |-- package.json
|   |-- prisma/schema.prisma
|   `-- src/
|       |-- index.js
|       |-- routes/
|       |-- services/
|       `-- middleware/
`-- frontend/
    |-- package.json
    |-- vite.config.js
    |-- nginx.conf
    `-- src/
        |-- components/
        |-- pages/
        |-- hooks/
        `-- lib/
```

## Useful checks

From `frontend/`, check the production build:

```powershell
npm.cmd run build
```

With both servers running, check the API and frontend proxy:

```powershell
Invoke-RestMethod http://localhost:3001/api/health
Invoke-RestMethod http://localhost:5173/api/problems
Invoke-RestMethod http://localhost:5173/api/problems/stats
Invoke-RestMethod http://localhost:5173/api/topics
```

From `backend/`, inspect database records with Prisma Studio:

```powershell
npm.cmd run db:studio
```

During local setup, the frontend build, API reads, problem creation/update/deletion, and revision notes were verified. Temporary test records were removed. Email delivery has not been tested.

## Troubleshooting

- **Database authentication failed:** check the username and password in `backend/.env`, encode special characters, and restart the backend.
- **Database missing or Prisma schema engine error:** confirm the PostgreSQL service is running and `dsa_tracker` exists. Create it with pgAdmin or the command above, then run `npx.cmd prisma db push` from `backend/`.
- **Tables missing:** run `npx.cmd prisma generate` and `npx.cmd prisma db push` from `backend/`.
- **Health check passes but problems fail to load:** `/api/health` only checks that Express responds. Check `/api/problems` to verify database access too.
- **Port already in use:** check whether the app is already running. Stop only the conflicting process, or coordinate port changes with `frontend/vite.config.js`.
- **PowerShell blocks npm.ps1:** use the documented `npm.cmd` and `npx.cmd` commands.
- **Email not received:** check Gmail settings and whether any problem meets the reminder criteria. The backend must stay running for scheduled reminders.

## Sharing and deployment

Keep actual passwords and email credentials out of the README and `.env.example` files. `.env` is ignored by Git, but `.env.example` is intended to be shared and should contain placeholders only. Replace any real credentials in those templates before publishing; rotate credentials if they were already exposed.

For separate frontend/backend hosting, supply the backend's database and Gmail variables in the hosting environment, set `VITE_API_URL` for the frontend build, and configure SPA routing to serve `index.html` for frontend routes. Database setup must run before the backend serves requests.

This app currently has no user login or per-user data separation. Keep a public deployment behind access controls if you want your practice data to remain private.

## Credits

Personal setup and documentation customized for Naman. Based on the [original DSA Tracker project](https://github.com/Abhinavgupta2025/Dsa-tracker).
