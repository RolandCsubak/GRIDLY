<div align="center">

<img src="./gridly-banner.svg" alt="GRIDLY — Personal project management" width="100%">

**A local-first desktop project and task organiser.**

</div>

## Overview

GRIDLY is a personal software project designed to bring project planning, task management and progress tracking into one desktop workspace. I started the project to organise my own development, hardware and personal projects without relying on multiple separate tools.

**Status:** Prototype in development · Public portfolio showcase

## Features

| Area | Functionality |
| --- | --- |
| Dashboard | Project overview, status counters, recently created projects and search |
| Projects | Create and edit projects, assign categories and status, add descriptions and images |
| Tasks | Standalone and project-linked tasks with priorities, start dates, due dates and completion tracking |
| Timeline | Daily, weekly and monthly schedule views, draggable task date ranges and activity history |
| Calendar | Monthly and agenda views, deadline visibility and date-based task creation |
| Archives | Complete, archive and restore projects |
| Personalisation | Light, dark and system themes, six colour palettes, custom accent and font options |
| Data management | Local data persistence and JSON backup export and restore |

## Application Screenshots

The screenshots below have been edited to replace private project information with fictional sample data.

### Dashboard & Projects

<table>
  <tr>
    <td align="center"><b>Dashboard</b></td>
    <td align="center"><b>Projects</b></td>
  </tr>
  <tr>
    <td><img src="./screenshots/dashboard.png" width="100%"></td>
    <td><img src="./screenshots/projects.png" width="100%"></td>
  </tr>
</table>

### Task Management & Timeline

<table>
  <tr>
    <td align="center"><b>Tasks</b></td>
    <td align="center"><b>Timeline</b></td>
  </tr>
  <tr>
    <td><img src="./screenshots/tasks.png" width="100%"></td>
    <td><img src="./screenshots/timeline.png" width="100%"></td>
  </tr>
</table>

### Calendar & Personalisation

<table>
  <tr>
    <td align="center"><b>Calendar</b></td>
    <td align="center"><b>Themes</b></td>
  </tr>
  <tr>
    <td><img src="./screenshots/calendar.png" width="100%"></td>
    <td><img src="./screenshots/themes.png" width="100%"></td>
  </tr>
</table>

## Technical design

| Layer | Technology / approach |
| --- | --- |
| User interface | React, TypeScript and CSS |
| Development tooling | Vite |
| Desktop application | Tauri |
| State management | React hooks and typed project, task and timeline models |
| Local persistence | WebView local storage |
| Backup format | JSON |

The interface uses a shared navigation sidebar and application state. Projects may contain linked tasks, while changes to projects and tasks generate timestamped timeline events. The calendar and timeline derive their views from stored dates.

```mermaid
flowchart TD
    UI[React interface] --> STATE[Application state]
    STATE --> PROJECTS[Projects]
    STATE --> TASKS[Tasks]
    STATE --> EVENTS[Timeline events]
    PROJECTS --> DEADLINES[Calendar and timeline]
    TASKS --> DEADLINES
    STATE --> STORAGE[Local storage]
    STORAGE --> BACKUP[JSON backup and restore]
```

## Development approach

I define requirements, iterate on the user interface, test workflows and refine the application through AI-assisted development. This project explores:

- Desktop application architecture and React state management
- Typed data modelling and project-task relationships
- Date-based scheduling and activity tracking
- User interface customisation and local data persistence

## Current limitations and next steps

GRIDLY currently targets personal use. The reviewed implementation stores data locally; account-based synchronisation and multi-user collaboration are not connected. Notification preferences are present, but delivery has not been verified.

Future improvements may include more robust data validation, automated tests, improved localisation and packaged desktop releases.

Real application screenshots and release information will be added as they become available. The application source code is not published in this showcase.

---

Created by Roland Csubak.
