# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: React components fetch from `/api/*` endpoints; Vite proxies to Express backend. Each route (Activities, Teams, Leaderboard, Workouts) renders data from API or displays loading/error states.
- Logic tier decision: Express routes validate input and return 4xx for client errors (malformed IDs, missing required fields), 5xx only for server failures. Services handle business logic (points calculation, ranking, suggestion matching).
- Data tier decision: Mongoose schemas enforce validation at model level; all models require specific fields (User: name/email/fitnessGoal; Team: name/mascot; Activity: type/user/team/minutes/points/occurredAt; Workout: focus/minutes/difficulty).
- Activity tracking approach: POST accepts userId, teamId, type, minutes; validates that IDs reference existing documents; calculates points based on activity type; stores with auto-generated occurredAt timestamp.
- Team management approach: POST accepts name, mascot, optional members array; validates name is required; GET returns teams with member IDs populated.
- Leaderboard approach: Aggregates activities by team, sums points, orders descending, adds 1-based rank field, returns as array.
- Workout suggestions approach: Matches user's fitnessGoal and recent activity type against Workout.focus field; returns sorted suggestions with reason explaining the match.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — Tests Mongoose schema validation; currently 4/5 fail because User, Team, Activity, and Workout models lack required field validators.
- API command: `npm run test:api --prefix octofit-tracker/backend` — Tests Express route contracts; currently 4/4 fail: POST /api/activities and /api/teams return 501 (not implemented), GET /api/leaderboard returns empty array, GET /api/workouts/suggestions returns wrong suggestion (focus mismatch).
- Frontend command: `npm test --prefix octofit-tracker/frontend` — Tests React component rendering; currently 15/15 fail because all pages show placeholder "Implementation pending" instead of calling API and rendering data.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — Transpiles TypeScript to JavaScript; must pass before API tests run.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — Bundles React app with Vite; must pass before frontend deployment.
