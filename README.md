# INNAX Paris Proof Monitor Prototype 2025

## About the Project

**What is this?**

This is only the readme file from a proprietary project. Since the ownership lays with INNAX, I can only show this public overview of the project.

The **Paris Proof Monitor** is a dashboard application designed to help building managers and product owners track sustainability goals (KPIs) and manage building portfolios effectively. It serves as a control tower for visualizing energy data, maintenance plans (MJOP), and investment roadmaps to achieve "Paris Proof" status.

**Who is it for?**

This tool is built for Real Estate professionals, Sustainability Managers, and Product Owners who need a clear, high-level view of their portfolio's performance while retaining the ability to drill down into specific building details.

**Key Features:**

- **Configurable Dashboard:** A personalized view of portfolio performance with customizable widgets.
- **Portfolio Map & Overview:** An interactive map and data-rich table to explore all complexes in the portfolio.
- **Complex Details:** Detailed insights into specific buildings, including energy distribution, applied measures, and physical characteristics.
- **Roadmap Planning:** A timeline view for planning sustainability measures and tracking progress against budget and carbon reduction targets.
- **Settings & Configuration:** Tools to manage user preferences, permissions, and application settings.

**Note on Data:**
This prototype currently runs on **mock data** (simulated information). It demonstrates the functionality and user experience without connecting to a live database. This makes it safe to explore and test features without risk to actual data.

---

## Technical Overview

This project is built using modern web technologies to ensure performance, reliability, and a great user experience.

### Core Technologies & Packages

The following are the most critical components powering this application, along with their versions:

- **React (v19.2.0):** The fundamental library for building the user interface. It handles how the application looks and responds to user interactions.
- **Vite (v7.1.5):** A modern build tool that makes the development process extremely fast and efficient.
- **TypeScript (v5.9.2):** A programming language that adds structure to JavaScript, helping to prevent errors and improve code quality.
- **Tailwind CSS (v4.1.16):** A utility-first framework used to style the application, ensuring a modern, responsive, and consistent design.
- **Shadcn UI:** A set of re-usable, accessible components that give the application its polished look and feel (based on Radix UI).
- **Recharts (v2.15.4):** The library responsible for rendering the beautiful charts and graphs seen in the dashboard.
- **Mapbox GL (v3.14.0):** The technology behind the interactive maps used to visualize building locations.
- **React Router (v6.30.1):** Manages navigation between different pages of the application.
- **TanStack Query (v5.87.1):** Handles data fetching and synchronization, even with the simulated data.
- **React Hook Form (v7.62.0) & Zod (v3.25.76):** Used for building robust forms and validating user input.

## Detailed Project Overview Documentation

For a comprehensive overview of the page structure, components, and production readiness, please refer to the [Project Overview](overview.md).

---

## How to install

The only requirement is having Git, Node.js & npm installed

### For Windows

#### Install Git

1. Browse to [https://git-scm.com/install/windows]()
2. Download the Standalone Installer for Windows/x64
3. Install the executable

#### Install NodeJS

1. Browse to [https://nodejs.org/en/download]()
2. Download a prebuild version by clicking on the button [Windows Installer (.msi)]
3. Install the executable

### For Linux or Mac

1. You probably already know how to do this

## Setup and install

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm install

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

## How can I deploy this project?

Create a build with `npm run build` and/or set up a CI/CD pipeline that builds and publishes the code to a server.
