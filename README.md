# Evergreen High — School Management Website

A modern, responsive multi-page school website built with Bootstrap 5. Includes Home, About, Admissions, Academics, Gallery, Contact, and portals for Students, Teachers, and Admin (demo UI only).

## Features
- Home with hero, notice board, upcoming events, quick access dashboard
- About: vision, mission, history, principal’s message, faculty
- Admissions: eligibility, fee structure, online form (demo)
- Academics: timetable sample, syllabus links, subjects & teachers
- Student/Teacher/Admin portals: login forms + dashboard cards (demo)
- Gallery: responsive grid with curated images
- Contact: form (demo) + Google Map embed
- Dark/Light mode toggle (persisted in localStorage)
- Bootstrap-based, fully responsive
- Toast notifications on form submissions

## Structure
- `index.html` — Home
- `about.html`, `admissions.html`, `academics.html`
- `student.html`, `teacher.html`, `admin.html`
- `gallery.html`, `contact.html`
- `assets/css/style.css` — Theme variables and custom styles
- `assets/js/main.js` — Theme toggle, toast helper, demo form handlers

## How to run
- Option 1: Double-click `index.html` to open in your browser.
- Option 2 (recommended): Serve via a simple local server for consistent asset loading:
  - Python 3: `python -m http.server 8080` then open http://localhost:8080
  - Node: `npx serve .` then open the printed URL

## Notes
- This is a front-end demo only. No real authentication or database.
- Replace placeholder content (images, text, fees) as required by your institution.

## Customization
- Colors: Edit CSS variables in `assets/css/style.css` under `:root` and `[data-theme="dark"]`.
- Notices/Events: Update lists in `index.html`.
- Map: Replace the Google Maps iframe `src` in `contact.html` with your location.

## Future Enhancements
- Connect portals to a backend (Node/Express, Django, or Firebase)
- Role-based auth and dashboards
- CRUD for students, teachers, notices, fees, timetable
- File uploads (assignments, marks CSV)
- Real-time notifications
