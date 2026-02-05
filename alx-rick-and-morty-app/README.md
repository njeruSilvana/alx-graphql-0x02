# alx-graphql-0x02 — Rick and Morty Episode Explorer (Full App)

## Project Description

This repository is the completed, fully functional **Rick and Morty Episode Explorer** application. It builds directly on top of `alx-graphql-0x01` by adding TypeScript interfaces, a reusable episode card component, and a fully interactive home page that fetches, displays, and paginates episodes live from the Rick and Morty GraphQL API.

---

## What Was Done

### 1. TypeScript Interfaces (`interfaces/index.ts`)
Strongly typed interfaces were defined to describe the shape of data returned by the GraphQL API:

- **`InfoProps`** — Describes the pagination metadata returned by the API, including `pages` (total number of pages), `next`, `prev`, and `count` (total number of episodes).
- **`EpisodeProps`** — Describes the full shape of an episode object, including its `id`, `name`, `air_date`, `episode` code, and nested `info` object.
- **`EpisodeCardProps`** — A derived type created using TypeScript's `Pick` utility. It extracts only the fields needed by the episode card component (`id`, `name`, `air_date`, `episode`), keeping components decoupled from the full data model.

### 2. Episode Card Component (`components/common/EpisodeCard.tsx`)
A reusable, presentational React component was created to display a single episode. It receives episode data as props and renders:
- The **episode name** as a heading.
- The **episode code** (e.g., `S01E01`) as a styled badge.
- The **air date** as a subtitle.
- A subtle **hover scale animation** to add interactivity.

### 3. Home Page with Live Data & Pagination (`pages/index.tsx`)
The main page of the application was built with the following features:

- **Data fetching** — The `useQuery` hook from Apollo Client executes the `GET_EPISODES` query, which was defined in the previous phase. It returns `loading`, `error`, `data`, and a `refetch` function.
- **Pagination state** — A `useState` hook manages the current `page` number. A `useEffect` hook watches for changes to `page` and calls `refetch()` to reload data from the API whenever the page changes.
- **Responsive grid layout** — Episodes are displayed in a responsive CSS grid (1 column on mobile, up to 4 columns on large screens) using Tailwind CSS utility classes.
- **Previous / Next buttons** — Two styled buttons allow the user to navigate between pages. They are bounded by `1` and `info.pages` so the user cannot go below page 1 or beyond the last page.
- **Header and Footer** — A clean, styled header displays the app title and a tagline. A footer sits at the bottom of the page.
- **Loading and error states** — If data is still being fetched, a "Loading..." message is shown. If the query fails, an "Error" message is displayed.

### 4. Styling
The entire UI is styled using **Tailwind CSS** with a custom teal and light-grey color palette. Buttons and cards include smooth hover transitions and scale effects for a polished, modern feel.

---

## Project Structure

```
alx-graphql-0x02/
└── alx-rick-and-morty-app/
    ├── components/
    │   └── common/
    │       └── EpisodeCard.tsx       # Reusable episode card component
    ├── graphql/
    │   ├── apolloClient.ts           # Apollo Client instance (from 0x01)
    │   └── queries.ts                # GET_EPISODES query (from 0x01)
    ├── interfaces/
    │   └── index.ts                  # TypeScript interfaces & types
    ├── pages/
    │   ├── _app.tsx                  # ApolloProvider wrapper (from 0x01)
    │   └── index.tsx                 # Main page — fetches & displays episodes
    ├── public/
    ├── styles/
    │   └── globals.css
    ├── package.json
    ├── tsconfig.json
    ├── next.config.js
    ├── tailwind.config.js
    └── README.md
```

---

## How It Works (Data Flow)

1. The app loads and `pages/index.tsx` renders.
2. `useQuery` fires the `GET_EPISODES` query with `page: 1` as the default variable.
3. Apollo Client sends the query to `https://rickandmortyapi.com/graphql`.
4. The API responds with a list of episodes and pagination info.
5. The component maps over `results` and renders one `EpisodeCard` per episode.
6. When the user clicks **Next**, `setPage` increments the page number.
7. `useEffect` detects the change and calls `refetch()`, which re-executes the query with the new page number.
8. The grid updates with the new set of episodes.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **Next.js** | React framework with routing and SSR |
| **TypeScript** | Static typing for interfaces and type safety |
| **Apollo Client** | Executes GraphQL queries and caches results |
| **Tailwind CSS** | Utility-first styling framework |
| **React Hooks** | `useState`, `useEffect`, and `useQuery` manage state and side effects |

---

## How to Run

```bash
cd alx-rick-and-morty-app
npm install
npm run dev
```

Open `http://localhost:3000` in your browser. You should see a styled page titled **"Rick and Morty Episodes"** displaying episode cards with working Previous and Next pagination.

---

## API Endpoint

```
https://rickandmortyapi.com/graphql
```

## Author

[Your Name]