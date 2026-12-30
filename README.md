# Hangman

A browser-based Hangman game built with React 19 and Vite 8. The
application uses React Router for client-side routing and is deployed to
GitHub Pages using GitHub Actions.

This project was developed in the Fundamental Web Technologies course at BCIT.

## Tech Stack

-   **Node.js**
-   **React**
-   **Vite**
-   **React Router**
-   **ESLint**
-   **Deployment:** GitHub Pages
-   **CI/CD:** GitHub Actions

## Prerequisites

Before getting started, ensure you have the following installed:

-   [Node.js 24](https://nodejs.org/)
-   npm (included with Node.js)
-   Git

Verify your Node.js and npm versions:

``` bash
node --version
npm --version
```

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/miguelcapaz7/hangman.git
```

Navigate into the project directory:

``` bash
cd hangman
```

### 2. Install dependencies

Install the project dependencies:

``` bash
npm install
```

### 3. Start the development server

Run the following command:

``` bash
npm run dev
```

Vite will start the local development server. Open the URL displayed in
your terminal (typically `http://localhost:5173`) to access the
application.

## Available Scripts

  Command             Description
  ------------------- --------------------------------------------------
  `npm run dev`       Starts the local development server.
  `npm run build`     Builds the application for production.
  `npm run preview`   Serves the production build locally for testing.
  `npm run lint`      Runs ESLint to check code quality.

## Production Build

To generate a production-ready build:

``` bash
npm run build
```

The compiled application will be generated in the `dist/` directory.

To preview the production build locally:

``` bash
npm run preview
```

## Deployment

The application is deployed to **GitHub Pages** using GitHub Actions.

The deployment workflow automatically runs when changes are pushed to
the `master` branch. Manual deployments can also be triggered through
the GitHub Actions tab using `workflow_dispatch`.

### Deployment Workflow

1.  Checks out the repository.
2.  Sets up Node.js 24.
3.  Installs dependencies using `npm ci`.
4.  Builds the application using `npm run build`.
5.  Uploads the production build as a GitHub Pages artifact.
6.  Deploys the artifact to GitHub Pages.

## Project Structure

``` text
hangman/
├── public/             # Static assets
├── src/                # Application source code
├── .gitignore          # Ignored files
├── index.html          # Application entry point
├── package.json        # Project dependencies and scripts
├── package-lock.json   # Dependency lockfile
├── vite.config.js      # Vite configuration
├── eslint.config.js    # ESLint configuration
└── README.md
```