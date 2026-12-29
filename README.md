# Work hours and leave management: web client

Employees log the hours they spend on each project and ask for leave. The administrator manages the team, sees everyone's week in one calendar, and approves or rejects the requests.

![The week of an employee: logged hours in blue, approved leave in green](docs/screenshots/employee-calendar.png)

Bachelor's final project at FinlogiK, February to June 2024. Built by Eya Guirat with [maissa23-cloud](https://github.com/maissa23-cloud).

**Angular 15 · TypeScript · Angular Material · angular-calendar · RxJS · JWT**

The API is in its own repository: [work-hours-leave-backend](https://github.com/eyaguirat10/work-hours-leave-backend)

## How a leave request goes

```mermaid
flowchart LR
  a[Employee asks for leave] --> b[Pending]
  b --> c{Administrator}
  c -->|approves| d[Approved]
  c -->|rejects| e[Disapproved]
  d --> f[Shown in both calendars]
  e --> f
```

## For the employee

- **Calendar:** hours and leave together, by week or by day
- **Projects:** create, edit and delete
- **Tickets:** the work done on a project, with its date, duration, description and status (to do, doing, done)
- **Leave:** ask, edit or cancel while the request is pending
- **Profile:** see and update personal details

| Tickets | Leave requests |
| --- | --- |
| ![The list of tickets with project, duration and status](docs/screenshots/tickets.png) | ![Leave requests, one approved, one pending and one rejected](docs/screenshots/leave.png) |
| **Projects** | **New ticket** |
| ![The list of projects](docs/screenshots/projects.png) | ![The form to log a ticket](docs/screenshots/new-ticket.png) |

## For the administrator

- **Team calendar:** pick an employee and see their week
- **Leave requests:** approve or reject
- **Employees:** create, edit and delete accounts

![The administrator sees the week of the chosen employee](docs/screenshots/admin-calendar.png)

| Leave requests | Employees |
| --- | --- |
| ![Requests of the team with an action on each one](docs/screenshots/admin-leave.png) | ![The list of employee accounts](docs/screenshots/employees.png) |

The people and projects in the pictures are sample data.

## How it works inside

1. The user signs in and the API returns a JWT and the user's role.
2. The token and user details are kept in `localStorage`.
3. Route guards send each role to its own area.
4. The Admin and Employee areas are lazy-loaded modules.

## Where things are

```
src/app/
├── auth/              login, route guards, auth and storage services
├── modules/
│   ├── admin/         administrator pages and API service
│   └── employee/      employee pages and API service
├── main-header/       layout
├── main-sidebar/
└── main-footer/
```

## Run it

**Requirements:** Node.js 16 or 18, npm, and the backend running on `http://localhost:8080`.

```bash
git clone https://github.com/eyaguirat10/work-hours-leave-frontend.git
cd work-hours-leave-frontend
npm install
npm start
```

Open `http://localhost:4200`.

The API address is currently written in `auth.service.ts`, `admin.service.ts` and `employee.service.ts`. Change it there if the backend runs elsewhere.

## Build

```bash
npm run build -- --configuration development
```
