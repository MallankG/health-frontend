# Health Frontend

The web app for a patient and doctor health platform: patients track vitals, health logs and medical reports, book visits and chat with their doctor; doctors see their patients and manage appointments.

It talks to the API in [health-backend](https://github.com/MallankG/health-backend).

## What it does

- Sign up and log in as a patient or a doctor. The login token is kept in the browser, and pages behind login send you to `/login` without it.
- Patient dashboard: line charts of blood pressure, heart rate and glucose (Chart.js), plus recent reports.
- Vitals and health logs (sleep and exercise): add and view entries.
- Reports: upload PDFs or images with a category and tags.
- Appointments: patients request a visit with a doctor; doctors accept or cancel.
- Doctor dashboard and patient list: search a patient and see their vitals and reports.
- Chat: live messages over Socket.IO (a live two-way connection to the server), with past messages loaded from the API.
- Forgot and reset password pages.
- A Notifications page exists as a placeholder for now.

## Stack

React 19, Vite 6, React Router 7, Bootstrap 5 and Bootstrap Icons, Chart.js with react-chartjs-2, Axios, socket.io-client.

## Setup and run

Start [health-backend](https://github.com/MallankG/health-backend) first, then:

```bash
npm install
npm run dev        # http://localhost:5173
```

Create a `.env` file that points to the backend:

```
VITE_BACKEND_URL=http://localhost:3000
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

## Project structure

```
src/
  main.jsx               entry, loads Bootstrap
  App.jsx                routes and the login check
  api.js                 Axios client for VITE_BACKEND_URL/api
  socket.js              Socket.IO client
  DashboardLayout.jsx    page frame with components/Navbar.jsx
  Login, Register, ForgotPassword, ResetPassword
  Dashboard, DoctorDashboard, Patients
  Vitals, HealthLogs, Reports, Appointments, Chat, Notifications
```

## Why

Health records, test reports and doctor visits are usually spread over paper, emails and different apps. I wanted one simple place where a patient and their doctor see the same data and can talk to each other.

## What I learned

- Protecting routes in React Router by checking for a saved login token, and showing different pages for patients and doctors.
- Drawing health trends with Chart.js line charts.
- Uploading files from React with `FormData` and Axios.
- Keeping a Socket.IO connection open only while the chat page is on screen, and cleaning up listeners when it closes.
- Reading the backend address from Vite env vars (`import.meta.env`) so the same code runs locally and when deployed.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
