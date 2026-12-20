# Alumni Hub

Alumni Hub puts everything from a coding bootcamp in one place. Each lesson has one page with its handbook notes, lecture recordings, code from class and extra resources. It's for graduates who need to recap a topic months later, for example setting up authentication in a new job, without searching through the handbook, a Miro board, YouTube and GitHub.

It was built as a group project at Dev Academy Aotearoa (Kārengo 2026) by Hannah, Lance, Sam and Josh.

> The code is private because it contains course material. The screenshots use made-up demo data.

![Home page with "Continue where you left off" and the course units](screenshots/home.png)

## What it does

- **Browse by unit.** The sidebar lists each unit, and expands to show its lessons in teaching order.
- **One page per lesson.** The handbook page, lectures, code from class and matching resources sit together.
- **Read and watch in place.** Handbook pages and lecture videos open in a side panel, so you never leave the lesson. Press Esc to close it.
- **Search.** Find lessons by words in their name or description.
- **Resources and guides.** Docs, guides, cheat sheets, videos and challenges, filtered by unit and type.
- **Continue where you left off.** Home remembers the last lesson you opened in this browser.

## Screenshots

| Lesson page | Handbook in a side panel |
| --- | --- |
| ![Lesson page with handbook, lectures, code and resources](screenshots/lesson.png) | ![Handbook page open in the side panel](screenshots/handbook-panel.png) |
| **Lecture in a side panel** | **A unit's lessons** |
| ![Lecture video playing in the side panel](screenshots/lecture-panel.png) | ![Unit page listing its lessons](screenshots/unit.png) |
| **Resources & guides** | **Search** |
| ![Resources grouped by unit, with filters](screenshots/resources.png) | ![Search results for "data"](screenshots/search.png) |

<img src="screenshots/tablet-lesson.png" alt="Lesson page on a tablet" width="360">

*The lecture video in the demo is Big Buck Bunny (© Blender Foundation, CC BY 3.0), standing in for the real recordings.*

## Tech

| Part | Tools |
| --- | --- |
| Client | React 18, TypeScript, Vite, React Router 7, TanStack Query 5 |
| Styling | Tailwind CSS 4, with shared theme styles in one stylesheet |
| Server | Node, Express 4, TypeScript |
| Database | SQLite through Knex (migrations and seeds) |
| Auth | Auth0: `express-jwt` and `jwks-rsa` check tokens on the route that adds resources |
| Tests | Vitest, React Testing Library, Supertest |
| CI | GitHub Actions: lint, tests, build, type check, `npm audit` and Prettier on every pull request |

## How it's built

### 1. Where the content lives

The app doesn't copy the course material. It stores where each piece lives, and shows it in place.

```mermaid
flowchart LR
  sheet["Content spreadsheet<br/>(every link mapped by hand)"] -->|"written into"| seeds["Knex seed files"]
  seeds --> db[("SQLite")]
  db --> api["Express API<br/>/api/v1"]
  api --> app["React app"]
  app -->|"iframe in side panel"| hb["Student Handbook pages"]
  app -->|"embedded player"| yt["YouTube lectures"]
  app -->|"opens in a new tab"| gh["GitHub: code from class"]
  app -.->|"sign in to add a resource"| auth0["Auth0"]
```

### 2. How a request flows

Opening a lesson, for example `/lessons/21`:

```mermaid
sequenceDiagram
  participant P as LessonPage
  participant H as useLesson(21)
  participant C as API client (superagent)
  participant R as Express lessons route
  participant D as Knex and SQLite
  P->>H: render
  H->>C: query key ['lesson', 21]
  C->>R: GET /api/v1/lessons/21
  R->>D: lesson, then resources, lectures and unit
  D-->>R: rows
  R-->>C: lesson, resources, lectures and unit
  C-->>H: cached by TanStack Query
  H-->>P: data
  P->>P: save lastLessonId to localStorage
```

Each piece has one job. Pages call hooks, hooks call the API client, routes check the input and call database functions, and only the database functions know SQL.

### 3. The API

All routes start with `/api/v1` and return JSON. Errors that the route handles itself return `{ "message": "..." }` with a 400 or 401. An unknown id returns an empty 404. Anything unexpected goes to Express's error handler as a 500.

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/units` | All units, in order |
| GET | `/units/:id` | One unit with its lessons |
| GET | `/lessons/search?q=` | Lessons whose name or description matches |
| GET | `/lessons/:id` | The lesson, its unit, lectures and resources |
| GET | `/resources` | All resources |
| POST | `/resources` | Adds a resource. Needs an Auth0 token, and checks the title, URL (http or https only), type and unit and lesson ids |

### 4. The database

```mermaid
erDiagram
  units ||--o{ lessons : has
  lessons ||--o{ lectures : has
  units |o--o{ resources : "groups (null = General)"
  lessons ||--o{ lesson_resources : ""
  resources ||--o{ lesson_resources : ""

  units {
    int id PK
    string number "e.g. 01, unique"
    string name
  }
  lessons {
    int id PK
    int unit_id FK
    int lesson_number "unique within a unit"
    string name
    string description
    string source "handbook or miro"
    string handbook_url "null for Miro extras"
    string code_from_class_url
  }
  lectures {
    int id PK
    int lesson_id FK
    int lecture_number "watch order"
    string title
    string youtube_id
    string length
  }
  resources {
    int id PK
    int unit_id FK "nullable"
    string type "Docs, Handbook, Guide, Cheatsheet, Video or Challenge"
    string title
    string url
    string added_by "Auth0 id, null if seeded"
    timestamp created_at
  }
  lesson_resources {
    int lesson_id PK
    int resource_id PK
  }
```

Some things that aren't obvious from the diagram:

- **Lessons have two numbers.** `id` is used in URLs. `lesson_number` is the position within the unit, shown as `01`, `02`. Mixing them up once sent the Resume button to the wrong lesson, so the app keeps them apart.
- **A resource can fit many lessons**, so the `lesson_resources` join table links them, with each pair only once.
- **Resource types are a database CHECK constraint.** Adding the Challenge type meant changing the migration, the seeds, the shared model, the route's validation, the form and the styles. That's why the team agreed shared contracts like this one together before anyone changed them.
- **Deleting is safe.** Deleting a unit deletes its lessons, lectures and links. A resource whose unit is deleted becomes General.

### 5. The side panel

The lesson page shows at most one panel at a time.

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Handbook: click the handbook row
  Closed --> Lecture: click a lecture
  Closed --> Resource: click a guide, video or cheat sheet
  Lecture --> Lecture: pick another lecture
  Handbook --> Closed: X or Esc
  Lecture --> Closed: X or Esc
  Resource --> Closed: X or Esc
```

Docs and challenges open in a new tab instead.

### 6. Front-end state

| State | Where it lives | Key or name |
| --- | --- | --- |
| Units, and one unit's lessons | TanStack Query cache | `['units']`, `['units', id]` |
| A lesson's full detail | TanStack Query cache | `['lesson', id]` |
| Search results | TanStack Query cache, only runs with text | `['lessons', 'search', term]` |
| Resources | TanStack Query cache, refetched after adding one | `['resources']` |
| Last lesson opened | `localStorage`, this browser only | `lastLessonId` |
| Which panel is open | `useState` in the lesson page | `activePanel` |
| Which units are expanded | `useState` per sidebar unit | `open` |
| Resource filters | `useState` in the resources page | `selectedUnit`, `selectedType` |

## How we worked

- **Four owners.** Each person owned one slice from database to page: units, lessons, lectures or resources. The slices overlap (the lesson page shows nearly everything), so changes to shared models and types were agreed as a team first.
- **Content first.** Before any code, every handbook page, lecture video and code-from-class link was mapped into a spreadsheet. That became the seed data.
- **Design to code.** Screens were mocked up in Figma, then built from one shared set of Tailwind theme styles, so everyone's pages matched.
- **Pull requests and CI.** Work went through pull requests, with CI checking lint, tests, types and the build.

### My part (Hannah)

- Planned the MVPs and tickets, and designed the screens in Figma
- Mapped the course content into the spreadsheet, and wrote the migrations and seeds
- Built the units slice: database functions, routes, API client, hooks, the unit page and the sidebar
- Built the Home page, including "Continue where you left off"
- Set up the shared Tailwind theme styles

## What's next

- Wire the sign-in and "Add resource" form into the app. The protected route and the form are built and tested, but not on a page yet.
- A layout for phones. The sidebar doesn't collapse yet, so phone screens are cut off.
- Save progress to an account instead of one browser.
- Open the current lesson's unit in the sidebar automatically.
