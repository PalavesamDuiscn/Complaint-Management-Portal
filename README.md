# CivicResolve - Complaint Management Portal

A self-contained, responsive front-end prototype for complaint submission, tracking, and role-aware portal workflows. It uses browser local storage for demo persistence and is structured so an API can replace the mock data layer later.

## Run

Open `index.html` in a modern browser, or serve the folder with any static HTTP server.

## Demo capabilities

- Complaint submission with validation, routing suggestion, anonymous mode, upload validation, generated tracking ID and downloadable receipt
- Complaint tracking with timeline, status badges and SLA display
- User, department, and admin dashboard modes, tables, searching, analytics visuals and notifications
- Light/dark theme, responsive layout, persistent demo complaints, and realistic sample data

The data layer is in `app.js` (`complaints`, `departments`, and `save`) and can be replaced with REST or GraphQL API calls.
