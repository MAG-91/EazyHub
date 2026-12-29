# EazyHub

> **Training project:** I built this during my full-stack development course at Ironhack.
> It was made for learning purposes only and is not meant for production use.

A web dashboard from 2022, built with React and TypeScript. It is based on the
Dashonic admin template by Themesbrand and uses Firebase for authentication.

The project is no longer actively developed.

## Tech stack

- React 17 and TypeScript, set up with Create React App (`react-scripts` 4)
- Redux Toolkit for state, React Router 5 for navigation
- Bootstrap 5 with Reactstrap and Sass
- Firebase 8 for authentication
- i18next for translations

## Getting started

`node-sass` 6 supports Node.js 12, 14, 15 and 16. Newer versions will most likely fail to install it.

```bash
npm install
npm start
```

The app then runs at http://localhost:3000.

## Configuration

Firebase is configured through environment variables:

| Variable | Purpose |
|---|---|
| `REACT_APP_DEFAULTAUTH` | Which authentication method to use |
| `REACT_APP_APIKEY` | Firebase API key |
| `REACT_APP_AUTHDOMAIN` | Firebase auth domain |
| `REACT_APP_DATABASEURL` | Firebase database URL |
| `REACT_APP_PROJECTID` | Firebase project ID |
| `REACT_APP_STORAGEBUCKET` | Firebase storage bucket |
| `REACT_APP_MESSAGINGSENDERID` | Firebase messaging sender ID |
| `REACT_APP_APPID` | Firebase app ID |
| `REACT_APP_MEASUREMENTID` | Google Analytics measurement ID |

## Scripts

| Command | What it does |
|---|---|
| `npm start` | Starts the development server |
| `npm test` | Runs the tests in watch mode |
| `npm run build` | Creates a production build in `build/` |

## Project structure

| Folder | Content |
|---|---|
| `src/pages` | Pages, grouped by feature |
| `src/components` | Layouts and shared components |
| `src/routes` | Route definitions and the login check |
| `src/slices` | Redux state |
| `src/helpers` | API, Firebase and authentication helpers |
| `src/locales` | Translations |
