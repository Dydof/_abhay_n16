# Orbit CRM — Sales Workspace

A responsive, browser-based sales CRM starter built with HTML, CSS and vanilla JavaScript. It helps a small sales team manage leads, contacts, deals, tasks and pipeline reporting.

## Features

- Dashboard with sales KPIs, pipeline stages, recent leads and activity.
- Create and remove leads, contacts, deals and tasks.
- Search/filter records in list views.
- Track deal stages, expected close dates and values.
- Task priorities, due dates and completion status.
- Reports for pipeline value, won revenue and lead conversion.
- Responsive desktop and mobile layout.
- Local persistence with browser `localStorage`; seeded demo records on first launch.

## Run locally

No build tools or package installation are required.

1. Clone or download this repository.
2. Open `projects/sales-crm/index.html` in a modern browser.

For a local development server, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/projects/sales-crm/](http://localhost:8000/projects/sales-crm/).

## Data and limitations

This first version stores data in the current browser using `localStorage`. It is a front-end demo, not a multi-user or production CRM. Records do not sync between devices or users. Authentication, a server API, a shared database, role-based access and automated tests are planned next.

## Project structure

```text
projects/sales-crm/
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Roadmap

- [ ] Add backend API and database persistence.
- [ ] Add authentication and team roles.
- [ ] Add edit/detail screens and CSV export.
- [ ] Add automated tests and CI checks.
