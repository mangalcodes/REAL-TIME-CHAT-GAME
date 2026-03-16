# Random Anonymous Chat + Tic-Tac-Toe

A full-stack real-time anonymous chat app where users are randomly matched with strangers and can play multiplayer Tic-Tac-Toe inside the same chat room.

## Tech Stack

- Backend: Node.js, Express, Socket.io
- Frontend: HTML, CSS, Vanilla JavaScript
- Real-time communication: WebSockets via Socket.io

## Project Structure

```text
project-root
│
├── server
│   └── server.js
│
├── client
│   ├── index.html
│   ├── style.css
│   ├── chat.js
│   └── game.js
│
├── package.json
└── README.md
```

## Features

- Anonymous users connect instantly (no login, no database)
- Queue-based matchmaking using `Find Stranger`
- Private room chat between matched users
- `Next Stranger` support with safe room cleanup and requeue
- Disconnect-safe handling for queue and active rooms
- Built-in multiplayer Tic-Tac-Toe panel in chat UI
- Server-assigned `X` and `O` roles on game start
- Real-time synchronized moves with win/draw detection
- Reset game support

## Installation and Run

```bash
npm install
node server/server.js
```

Open in browser:

- http://localhost:3000

## Notes

- Open two browser tabs or two different browsers to simulate two users.
- All chat and game communication is room-scoped via Socket.io events.

## Environment Variables

Copy `.env.example` to `.env` for local customization.

- `PORT` (default: `3000`)
- `HOST` (default: `localhost`)
- `TRUST_PROXY` (`1` to enable Express trust proxy)

## Push to GitHub

Run these commands from project root:

```bash
git init
git add .
git commit -m "Initial commit: anonymous chat + Tic-Tac-Toe"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Deploy Option 1: Render

1. Push code to GitHub.
2. In Render dashboard, create a new `Web Service` from your repo.
3. Use these settings:
	- Build command: `npm install`
	- Start command: `npm start`
	- Environment: `Node`
4. (Optional) Set `TRUST_PROXY=1` in environment variables.
5. Deploy and open your Render service URL.

## Deploy Option 2: Railway

1. Push code to GitHub.
2. In Railway, create a new project from your GitHub repo.
3. Railway auto-detects Node and runs install/build.
4. Ensure start command is `npm start` (usually auto-detected).
5. Deploy and open your Railway public URL.

## Docker Deployment

Build image:

```bash
docker build -t realtimechatgame .
```

Run container:

```bash
docker run --name realtimechatgame -p 3000:3000 -e PORT=3000 -d realtimechatgame
```

Open in browser:

- http://localhost:3000

Push image to registry (optional):

```bash
docker tag realtimechatgame <dockerhub-username>/realtimechatgame:latest
docker push <dockerhub-username>/realtimechatgame:latest
```

Run on VPS with Docker:

```bash
docker pull <dockerhub-username>/realtimechatgame:latest
docker run --name realtimechatgame -p 80:3000 -e PORT=3000 -d <dockerhub-username>/realtimechatgame:latest
```

## Important Deployment Note

- Do not deploy this app on GitHub Pages.
- GitHub Pages serves static files only and cannot run Node.js/Socket.io server logic.
