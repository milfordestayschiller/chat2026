# elchatcam — Live WebRTC Video-Chat Platform

<p align="center">
  <img src="screenshot.png" alt="elchatcam live chat platform" width="90%"/>
</p>

**elchatcam.com** is a multi-user video-chat platform that I built, deployed and operate **in production**. Users join public channels, talk over direct messages, and broadcast their webcam to each other using peer-to-peer WebRTC video.

The server is built on top of the excellent open-source [BareRTC](https://github.com/kirsle/BareRTC) project (GPLv3) and is customized, integrated and operated by me for the live service at [elchatcam.com](https://elchatcam.com).

## What I own in production

- **Deployment & operations**: containerized deployment with Docker Compose, nginx reverse proxy with WebSocket forwarding, TLS and Linux server administration.
- **Authentication integration**: JWT-based single sign-on between the site and the chat server, plus Python utility scripts for token management.
- **Chatbot integration**: a Go chatbot (`client/`) with a RiveScript conversation brain that connects to the chat as a user for moderation and engagement.
- **Ongoing operations**: configuration, upgrades and monitoring of the live platform since launch.

## Features

- Multiple public channels plus one-on-one direct messages.
- Peer-to-peer webcam broadcasting via WebRTC (cheap to host: video streams directly between users).
- Real-time messaging over WebSockets with no long-term server-side message storage.
- Image and GIF sharing directly between connected users.
- JWT-based authentication to plug into an existing user base.
- Moderator toolkit: kick, ban, NSFW tagging, camera cut commands.
- Integrated chatbot for fun, games and auto-moderation.

## Architecture

| Path | What lives there |
|---|---|
| `cmd/` + `pkg/` | Go back end: WebSocket hub, WebRTC signaling, JSON APIs, JWT auth |
| `client/` | Go chatbot client with RiveScript brain |
| `src/` + `index.html` | Vue 3 + Vite chat front end |
| `web/` | Server-rendered templates and static assets |
| `Dockerfile` + `docker-compose.yml` | Production deployment |

## Run it

```bash
docker compose up -d
```

For local development, build the front end and run the Go server:

```bash
npm install
npm run dev     # Vue 3 front end (Vite)
make run        # Go server
```

## Documentation

- [Install.md](./Install.md) — installation guide
- [Configuration](./docs/Configuration.md) — settings explained in depth
- [Authentication](./docs/Authentication.md) — JWT integration with your user base
- [API](./docs/API.md) — JSON endpoints
- [Chatbot](./docs/Chatbot.md) — how the chatbot works

## License

GPLv3. Derived from [BareRTC](https://github.com/kirsle/BareRTC) by Noah Petherbridge.
