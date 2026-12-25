Welcome to the Playtrove wiki!
# Playtrove

Playtrove is a full-stack game discovery platform. Browse 342 games, play eight arcade games in the browser, and guess a new mystery game every day.

It's also where I show my own games from itch.io, along with games from my partner studio, Blood Nexus Studio. Playtrove is how I bring my passion for gaming together with my computer science background.

## Features

| Feature | What it does |
|---|---|
| Browse | Search by title, studio, genre or tag, then sort by critic score, player rating or year |
| Arcade | Ludo, Snakes and Ladders, Snake, 2048, Four in a Row, Tic-tac-toe, Cover Match and Minesweeper |
| Guess the game | One blurred screenshot, six guesses, and a clue after every wrong one |
| Spin the shelf | Ten game boxes in 3D to drag, throw and turn over |
| Game of the day | The same featured game for everyone, changing at midnight New York time |
| Library and reviews | Save games, write, edit or delete your own reviews, and report other people's |
| Your account | Recover your password with a code, or delete your account |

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
| `client/src/content` | Profile, studio, arcade, FAQ and privacy text |
| `server/routes` | The API: games, reviews, library, accounts, moderation and guessing game |
| `server/data/catalog.json` | The starting game catalogue |
| `client/test`, `server/test` | Automated tests |
| `.github` | Checks that run on every push, and weekly package updates |

## Login security

- Passwords are hashed with bcrypt
- Sessions use an HttpOnly cookie that page scripts can't read
- Five wrong passwords block that visitor from the account for 15 minutes
- Each account gets a recovery code for setting a new password. It works once
- One visitor can make 300 requests a minute
- The server won't start with a weak login secret

## Good to know

- Accounts have no email address, so keep your recovery code somewhere safe. Without it, a forgotten password can't be reset
- Game names and artwork belong to their owners. Steam is not affiliated with this project.

## Author

Built by **Om Jadhav**, a game developer with AI and full-stack experience.
[GitHub](https://github.com/jadhavom37) | [LinkedIn](https://www.linkedin.com/in/jadhavom37/) | [itch.io](https://omyy37.itch.io/)

Partner studio: [Blood Nexus Studio](https://play.google.com/store/apps/developer?id=Blood+Nexus+Studio)