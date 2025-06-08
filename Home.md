# Eckles Wiki
--
 
This repository hosts the course website for **COMP6080 - Web Front End Programming** at UNSW. The project is split into a Node.js backend and a React frontend.
 
## Repository Layout
 
- `backend/` – Express server that exposes API endpoints and fetches course content.
- `frontend/` – React application providing the website UI.
 
## Getting Started
 
1. Start the backend:
```bash
cd backend
npm install
npm start
```
2. In a new terminal start the frontend:
```bash
cd frontend
npm install --legacy-peer-deps
npm start
```
 
The site will then be available on <http://localhost:3000>.
 
## Features
 
- Weekly lecture and tutorial content served via the backend API.
- Integration with Airtable and CSE systems to display announcements and grades.
- React-based frontend styled with Material UI.
 
Refer to `README.md` for quick setup instructions.

