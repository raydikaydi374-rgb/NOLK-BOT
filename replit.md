# Minecraft AFK Bot

A Node.js bot for keeping a Minecraft account connected to an Aternos server, preventing it from being kicked for inactivity.

## Architecture

- **index.js** - Main entry point. Creates the Mineflayer bot, sets up Express server on port 8000, and handles all bot logic.
- **settings.json** - Configuration file for server IP, port, version, bot credentials, and feature toggles.
- **keep_alive.js** - Helper Express server module (not currently imported in index.js).

## Features

- Auto-reconnect on disconnect
- Anti-AFK (jumping/sneaking)
- Auto-authentication (`/register` and `/login`)
- Chat message automation (repeating messages at interval)
- Pathfinding to a target position
- Express HTTP server on port 8000 for keep-alive

## Configuration (settings.json)

- `bot-account`: username, password, auth type (offline/microsoft)
- `server`: ip, port, minecraft version
- `position`: optional target coordinates for pathfinding
- `utils.auto-auth`: auto login/register on cracked servers
- `utils.anti-afk`: jump/sneak to prevent AFK kick
- `utils.chat-messages`: send repeating chat messages
- `utils.auto-reconnect`: reconnect automatically on disconnect
- `utils.auto-recconect-delay`: delay in ms before reconnecting

## Dependencies

- **mineflayer** - Minecraft bot API
- **mineflayer-pathfinder** - Pathfinding plugin (v2.x - Movements takes only `bot` as argument)
- **express** - HTTP server for keep-alive

## Workflow

- Command: `node index.js`
- Port: 8000 (console output type)

## Notes

- ECONNRESET errors are normal when the Aternos server is offline
- Aternos servers shut down automatically when no players are connected
