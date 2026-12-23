# React Mini Projects

Three small React 19 and TypeScript practice projects, each built with Vite. I made them while learning React fundamentals: state and lifting state up, calling a REST API, and styling with styled-components. Each folder is its own app with its own `package.json`.

| Project | What it does | Concepts practiced |
| --- | --- | --- |
| [MovieSearchApp](MovieSearchApp) | Search movies by name with the TMDB API and show poster cards with release date, rating and overview | Controlled form, `fetch` with async and await, environment variables in Vite, rendering lists |
| [TicTacToe](TicTacToe) | Two player tic tac toe with winner detection and a move history you can jump back through | Lifting state up, immutable updates, time travel through history (based on the classic React tutorial) |
| [StyledComponents](StyledComponents) | A small styled page with a fade in title, a spinning card, buttons with variants and a weekly progress tracker | styled-components, props driven styles, `keyframes` animations, TypeScript props |

## Run a project

```bash
git clone https://github.com/Junaid7200/React-Mini-Projects.git
cd React-Mini-Projects/TicTacToe   # or MovieSearchApp, StyledComponents
npm install
npm run dev
```

MovieSearchApp needs a free TMDB API key. Create `MovieSearchApp/.env` with:

```
VITE_MOVIE_API_KEY=
```

## Scripts (same in each project)

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type check and build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

## Author

Syed Junaid Jaffery ([@Junaid7200](https://github.com/Junaid7200))
