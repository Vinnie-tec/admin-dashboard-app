# Vinnie Dashboard

A multi-page admin dashboard UI built in 2022 as a front-end project. It brings common business views—sales metrics, data grids, charts, and productivity tools—together in a responsive interface with switchable themes.

**[Live demo](https://vinnie-dashboard.netlify.app/)**

## Features

- **Dashboard overview** with revenue, earnings, and sales summary cards and charts.
- **Business pages** for orders, employees, and customers, with interactive data grids.
- **Productivity apps** including a calendar, Kanban board, rich-text editor, and color picker.
- **Eight chart views:** area, bar, color mapping, financial, line, pie, pyramid, and stacked.
- **Theme controls** for light/dark mode and selectable accent colors.
- **Sample data** to make the UI browsable without connecting a backend.

## Screenshots

The screenshots below are included in the repository under [`public/`](public/).

<table>
  <tr>
    <td><img src="public/Screenshot%20%28112%29.png" alt="Dashboard overview" width="100%"><br><sub>Dashboard overview</sub></td>
    <td><img src="public/Screenshot%20%28113%29.png" alt="Dashboard in a compact viewport" width="100%"><br><sub>Compact viewport</sub></td>
  </tr>
  <tr>
    <td><img src="public/Screenshot%20%28114%29.png" alt="Theme settings panel" width="100%"><br><sub>Theme settings</sub></td>
    <td><img src="public/Screenshot%20%28115%29.png" alt="Revenue updates chart" width="100%"><br><sub>Revenue updates</sub></td>
  </tr>
  <tr>
    <td><img src="public/Screenshot%20%28116%29.png" alt="Customers data grid" width="100%"><br><sub>Customers</sub></td>
    <td><img src="public/Screenshot%20%28117%29.png" alt="Customers data grid with pagination" width="100%"><br><sub>Customers and pagination</sub></td>
  </tr>
  <tr>
    <td><img src="public/Screenshot%20%28118%29.png" alt="Calendar week view" width="100%"><br><sub>Calendar</sub></td>
    <td><img src="public/Screenshot%20%28119%29.png" alt="Food comparison pyramid chart" width="100%"><br><sub>Pyramid chart</sub></td>
  </tr>
  <tr>
    <td><img src="public/Screenshot%20%28120%29.png" alt="Project cost breakdown pie chart" width="100%"><br><sub>Pie chart</sub></td>
    <td><img src="public/Screenshot%20%28121%29.png" alt="Inflation rate line chart" width="100%"><br><sub>Line chart</sub></td>
  </tr>
  <tr>
    <td><img src="public/Screenshot%20%28122%29.png" alt="Olympic medal counts bar chart" width="100%"><br><sub>Bar chart</sub></td>
    <td><img src="public/Screenshot%20%28123%29.png" alt="Monthly temperature color-mapping chart" width="100%"><br><sub>Color-mapping chart</sub></td>
  </tr>
</table>

## Built with

- React 17
- React Router 6
- Syncfusion Essential JS 2 React components
- Tailwind CSS
- React Icons

## Run locally

You’ll need [Node.js](https://nodejs.org/) and npm.

```bash
git clone <repository-url>
cd admin-dashboard-app-master
npm install
npm start
```

The development server opens the app at `http://localhost:3000`.

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create a production build |
| `npm test` | Run tests in watch mode |

## Project structure

```text
src/
  components/   Shared navigation, widgets, and chart components
  contexts/     Shared dashboard and theme state
  data/         Demo data and image assets
  pages/        Dashboard, business tools, apps, and chart views
public/         Static assets and project screenshots
```
