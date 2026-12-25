# Technical Details

How Playtrove is built, and why it works the way it does.

## Architecture

```mermaid
flowchart LR
  B[Browser: React app] -->|JSON over /api| E[Express server]
  E -->|SQL| P[(PostgreSQL)]
  E -->|puzzle picture| S[Steam image servers]
  B -->|covers and screenshots| S
```

| Setup | How it runs |
|---|---|
| Development | Vite on port 3000, the API on port 5000, PostgreSQL in Docker |
| Production | One Express server sends the built client and the API, on port 8080 |

## Tech stack

| Part | Technology |
|---|---|
| Client | React 18, React Router 7, Vite 6, CSS Modules |
| Server | Node.js 24, Express 4 |
| Database | PostgreSQL 16, using `pg` with hand-written SQL |
| Login | JSON Web Tokens in an HttpOnly cookie, bcrypt |

## Database

```mermaid
erDiagram
  users ||--o{ reviews : writes
  users ||--o{ saved_games : saves
  games ||--o{ reviews : receives
  games ||--o{ saved_games : "saved in"
  users ||--o{ review_reports : sends
  reviews ||--o{ review_reports : receives
  games ||--o{ daily_games : "picked for"
  games ||--o{ daily_guesses : "picked for"
```

- A unique index allows one review per user and game.
- Tags and screenshots are stored as PostgreSQL arrays.
- The server adds missing tables, columns and catalogue games when it starts.

## API

| Endpoint | Purpose |
|---|---|
| `GET /api/games` | Search, filter, sort and page through games |
| `GET /api/games/:id` | One game with its newest 100 reviews and similar games |
| `GET /api/games/today` | Game of the day |
| `GET /api/guess`, `POST /api/guess` | Today's puzzle, and checking guesses |
| `POST /api/auth/register`, `/login`, `/logout` | Accounts |
| `POST /api/auth/recover` | Set a new password with a recovery code |
| `POST /api/auth/recovery-code` | Make a new recovery code |
| `DELETE /api/auth/account` | Delete your account |
| `POST /api/reviews`, `PUT` and `DELETE /api/reviews/:id` | Your own reviews |
| `POST /api/reviews/:id/report` | Report a review |
| `/api/moderation` | Moderators: see reported reviews, then delete or keep them |
| `GET /api/health` | Whether the server can reach its database |
| `GET /api/library`, `PUT` and `DELETE /api/library/:gameId` | Saved games |

## Daily games

The first request of the day picks a game and stores it under that date. The date is the primary key, so two simultaneous requests can't create two picks. Games that haven't been featured go first. Days change at midnight in New York, including daylight saving.

## Guessing game

- The mystery game has a critic score of 80 or more and is never the game of the day.
- The browser sends all its guesses each time, and the server returns the results and clues.
- The answer is only sent when the game ends.
- The screenshot passes through the server, because its original address contains the game's Steam ID.

## Arcade

Rules live in `client/src/arcade/logic` as plain functions, separate from the React screens, so they can be tested without a browser.

| Game | How the computer plays |
|---|---|
| Tic-tac-toe | Searches every possible move, so it never loses |
| Four in a Row | Looks five moves ahead with alpha-beta search |
| Ludo | Scores each possible move and picks the best |
| Snakes and Ladders | Just rolls the die |

## 3D shelf

The boxes are HTML elements placed in a ring with CSS 3D transforms. A small script handles dragging, throwing and settling, so no 3D library is downloaded. It stays still for people who prefer less motion.

## Security

- Login cookies are HttpOnly and SameSite=Strict, and HTTPS-only when the site uses HTTPS.
- Changes sent from other websites are refused.
- Login attempts are limited by account and by address. A whole IPv6 network counts as one address.
- Each visitor can make 300 requests a minute.
- Recovery codes work once, and only their hash is stored.
- The app uses a limited database account, not the superuser.
- Database queries pass user input as parameters, which prevents SQL injection.
- A Content Security Policy limits what pages can load.

## SEO

In production, the server adds a title, description, JSON-LD structured data and readable text to each page before React loads. It also creates `/sitemap.xml` and `/robots.txt`.

## Reliability

- A query that gets stuck fails after 10 seconds instead of keeping visitors waiting.
- `/api/health` answers 503 when the database can't be reached, for uptime monitors.
- Errors and crashes can send a message to Discord or Slack.
- The production setup saves the database every day and keeps two weeks.

## Tests

GitHub Actions runs the server tests against a real PostgreSQL database, the arcade and browser tests, a check for known holes in the packages, and a production build on every push. Dependabot suggests updates.

## Known limits

- Login limits are kept in memory, so they reset when the server restarts.
- Accounts have no email address, so a password can only be reset with the recovery code.
- Scroll effects need a browser that supports scroll-driven animations. Others show a still page.