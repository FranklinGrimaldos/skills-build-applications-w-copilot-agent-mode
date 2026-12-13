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

- Presentation tier decision: Keep React routes and components in `octofit-tracker/frontend/src`, using the shared API client for relative `/api` requests and accessible loading, empty, and error states.
- Logic tier decision: Implement Express routes and service logic in `octofit-tracker/backend/src`, separating HTTP handling from data and business rules while preserving the documented `/api/*` responses.
- Data tier decision: Complete Mongoose schemas and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts`, using MongoDB on port `27017` and preserving existing sentinels during idempotent seeding.
- Activity tracking approach: Validate required fields and ObjectIds before querying or creating, return deliberate `4xx` responses for malformed or missing references, and store `points` and `occurredAt` for valid records.
- Team management approach: Require team names and mascots, default team members to an empty array, expose submitted names and mascots in list/create responses, and reject teams missing a name with `400`.
- Leaderboard approach: Aggregate activity points by team, sort totals from highest to lowest, and assign a 1-based rank to each result.
- Workout suggestions approach: Match a seeded user by email, select suggestions aligned with the user's fitness goal or recent activity, include a relevant reason, and return a deliberate `4xx` for unknown users.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Current result: 4 failures and 1 pass.
  - Meaning: implement required Mongoose validation for `User`, `Team`, `Activity`, and `Workout`; the representative idempotent seed test currently passes.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Current result: 4 failures.
  - Meaning: implement activity and team validation/routes, leaderboard aggregation/ranking, and workout matching with explanatory reasons and unknown-email handling.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Current result: 15 failures.
  - Meaning: implement the route components and shared API client behavior for activity, team, leaderboard, and workout data, including loading, empty, and accessible error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Current result: passes.
  - Meaning: the backend currently has no TypeScript compile errors, so subsequent work should focus on contract behavior rather than build setup.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Current result: passes.
  - Meaning: the frontend currently has no TypeScript or Vite build errors, so subsequent work should focus on route behavior and contract rendering.
