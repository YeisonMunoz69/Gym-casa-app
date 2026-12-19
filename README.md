<p align="right"><strong>English</strong> · <a href="README.es.md" lang="es">Español</a></p>

<p align="center"><img src="public/icons/icon-192.png" width="92" alt="GYM-YJMG dumbbell"></p>
<h1 align="center">GYM-YJMG</h1>
<p align="center">Plan home workouts, log sets and track progress</p>
<p align="center"><strong>Web app in production and under active development</strong></p>
<p align="center"><a href="https://gym-casa-app.vercel.app/dashboard">Open dashboard</a> · <a href="#a-workout-from-start-to-finish">Walkthrough</a> · <a href="#moongym-for-android">Android</a> · <a href="#local-setup">Local setup</a></p>

I started this app to plan my home workouts and share routines with my family. During a workout, I wanted to check the weight I used last time, log my reps and pick up where I left off after a rest. Sign in to open your training dashboard.

<p align="center">
  <a href="docs/images/routines.png"><img src="docs/images/routines.png" width="31%" alt="The Fuerza routine with scheduled days and four exercises for Monday"></a>
  <a href="docs/images/session.png"><img src="docs/images/session.png" width="31%" alt="Squat log with two completed sets and one still to go"></a>
  <a href="docs/images/dashboard.png"><img src="docs/images/dashboard.png" width="31%" alt="Dashboard showing sessions, active time and weekly training load"></a>
</p>

<p align="center"><em>Mobile views of the web app with sample data. The interface is in Spanish.</em></p>

## A workout from start to finish

In **Rutinas**, pick training days and arrange the exercises for each day. An exercise can include warm-up sets, a rep range or a duration, rest intervals and notes. To share the plan, generate a [link or QR code](src/features/routines/components/ShareRoutineModal.tsx) for a snapshot of the routine. You can also [download it as Markdown](src/services/routines.export.service.ts).

In **Entrenar**, the middle screenshot shows two sets of squats at 10 kg. The first set has 12 reps and the second has 10. Logging a third set of 9 reps at the same weight with one rep in reserve (RIR 1) brings the total training volume for this exercise to **310 kg**.

[![A third set of 9 reps at 10 kg. The app updates the local copy, sends the set to Supabase and adds up training volume at the end of the workout.](docs/images/set-en.svg)](docs/images/set-en.svg)

In **Inicio**, review sessions, active time, changes in volume and consistency over the last 28 days. Open the [workout history](src/features/dashboard/components/HistoryScreen.tsx) to revisit a session or check [personal records](src/features/dashboard/components/RecordsScreen.tsx) to compare performance by exercise.

## What happens when the page reloads

Switching apps on a phone during a rest can cause the browser to reload the workout tab. The app saves the current session and the time when the rest period ends separately.

| Action | How the web app responds |
| --- | --- |
| Edit a set | When a field loses focus, [autosave](src/features/session/hooks/useSetAutoSave.ts) updates local state. If the entry contains a weight or rep count, the app sends it to Supabase. |
| Complete or correct a set | The [session service](src/services/sessions.service.ts) uses the exercise within the session and the set number to update the same row. |
| Return to the tab | [Zustand](src/stores/sessionStore.ts) restores the session from browser storage. The [timer](src/features/session/hooks/useTimerPersistence.ts) works out how much rest time remains from the saved end time. |
| Finish the workout | The [session hook](src/features/session/hooks/useActiveSession.ts) collects the logged sets, submits them together and calculates duration and volume. |

The [app](src/App.tsx) discards active sessions that started more than six hours ago. Recovery depends on the browser retaining local data. Saving to the remote database requires a connection.

## MoonGym for Android

The native Android app, **MoonGym, is in development**. It uses Kotlin and Jetpack Compose for the interface and Room for local storage. There is no public download yet. The link at the top opens the web app.

Both guides will link to each other once the Android repository is published.

## Local setup

The web app uses React 19, TypeScript, Vite, Zustand and Supabase. You need Git, Node.js 22.12 or later and npm.

```sh
git clone https://github.com/YeisonMunoz69/Gym-casa-app.git
cd Gym-casa-app
npm ci
```

Create `.env.local` in the repository root using the URL and public client key from your development project.

```dotenv
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

The app needs email and password authentication and a **compatible Supabase schema**. The [available migrations](supabase/migrations/) extend an existing database and expect tables such as `routines`, `exercises_catalog`, `sessions` and `session_sets`. The [activity dashboard](supabase/rpc_dashboard.sql) also calls `get_dashboard_stats`. A fresh database requires the initial schema and appropriate access policies.

```sh
npm run dev
```

Run `npm run build` to check TypeScript and build the production web app. To try a sample workout, log two sets, reload the tab and check the weight and reps before finishing the third set.

## Author

[Yeison Javier Muñoz Gómez](https://github.com/YeisonMunoz69)
