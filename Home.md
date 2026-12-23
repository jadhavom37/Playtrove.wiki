Welcome to the Playtrove wiki!
# Playtrove

Playtrove is a full-stack game discovery platform. Browse 342 games, play eight arcade games in the browser, and guess a new mystery game every day.

## Features

| Feature | What it does |
|---|---|
| Browse | Search by title, studio, genre or tag, then sort by critic score, player rating or year |
| Arcade | Ludo, Snakes and Ladders, Snake, 2048, Four in a Row, Tic-tac-toe, Cover Match and Minesweeper |
| Guess the game | One blurred screenshot, six guesses, and a clue after every wrong one |
| Game of the day | The same featured game for everyone, changing at midnight New York time |
| Library and reviews | Save games and write, edit or delete your own reviews |

## Tech stack

- **Client:** React, React Router, Vite, CSS Modules
- **Server:** Node.js, Express
- **Database:** PostgreSQL
- **Setup:** Docker Compose

## Run it on your computer

You need Docker Desktop and Node.js.

1. Clone the project:

   ```bash
   git clone https://github.com/jadhavom37/Playtrove.git
   cd Playtrove
   ```

2. Create a `.env` file with random secrets:

   ```bash
   node server/scripts/setupSecrets.js
   ```

3. Start everything:

   ```bash
   docker compose up --build
   ```

4. Open http://localhost:3000

## Project structure

| Folder | What's inside |
|---|---|
| `client/src/pages` | One file per page |
| `client/src/components` | Shared parts such as game cards and the header |
| `client/src/arcade` | The built-in games, with rules kept separate from screens |
| `client/src/content` | Profile, studio, arcade and FAQ text |
| `server/routes` | The API: games, reviews, library, login and guessing game |
| `server/data/catalog.json` | The starting game catalogue |

## Login security

- Passwords are hashed with bcrypt
- Sessions use an HttpOnly cookie that page scripts can't read
- Five wrong passwords block that visitor from the account for 15 minutes
- The server won't start with a weak login secret

## Good to know

- There is no password reset yet
- Game names and artwork belong to their owners. Steam is not affiliated with this project.

## Author

Built by **Om Jadhav**, a game developer with AI and full-stack experience.
[GitHub](https://github.com/jadhavom37) | [LinkedIn](https://www.linkedin.com/in/jadhavom37/) | [itch.io](https://omyy37.itch.io/)

Partner studio: [Blood Nexus Studio](https://play.google.com/store/apps/developer?id=Blood+Nexus+Studio)