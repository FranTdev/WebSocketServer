# WebSocketServer

A multiplayer game server in C# (.NET 10) that uses plain WebSockets and SQLite.
The repo also has the Unity client scripts that talk to it.

I wrote it to understand what a game server does under the hood, without SignalR or a game
networking library. It uses `HttpListener` and `System.Net.WebSockets` from .NET, and
`Microsoft.Data.Sqlite` is the only package.

## What it does

- Players log in with a username. If the name is new, the server creates the user.
  There are no passwords. A new user cannot pick the Admin role.
- When a player joins, the server sends the list of online players and the last 30 chat
  messages, and tells the other players.
- Players send their 3D position and the server sends it to everyone else.
- Chat messages are saved in SQLite and sent to all players.
- The server answers `Ping` with `Pong`, and refuses new connections over a limit (1000 by default).
- A message over 64 KB closes the connection.
- SQLite runs in WAL mode. Queries use parameters.

Every message is a JSON packet with an op code:

| Op code | Name | Direction |
|---|---|---|
| 1 / 2 | Ping / Pong | client to server / server to client |
| 100 / 101 | AuthRequest / AuthResponse | client to server / server to client |
| 200 / 201 / 202 | UserJoined / UserLeft / UserListSync | server to clients |
| 300 | PositionUpdate | both ways |
| 400 / 401 / 402 | ChatSendMessage / ChatBroadcast / ChatHistory | client to server / server to clients |
| 500 / 501 | ErrorNotification / SystemAnnouncement | server to clients |

## Code layout

- `Program.cs`: creates every part and starts the server.
- `Network/`: WebSocket listener, client sessions, packet router.
- `Services/`: users, chat, and one handler for each kind of packet.
- `Persistence/`: SQLite setup and repositories.
- `Protocol/`: op codes, packets and JSON serializer.
- `Core/`: models and interfaces.
- `Assets/Scripts/Networking/`: the Unity client. It is not compiled with the server.

## How to run it

You need the .NET 10 SDK.

```bash
dotnet run
```

The server listens on `http://localhost:8080/` and creates `GameServerData.db` with the tables
`Users` and `ChatMessages`. Stop it with Ctrl+C.

With Docker:

```bash
docker compose up -d
```

The image runs as a non-root user on Alpine. The database is saved in `./data`. The compose
file limits the container to 1 CPU and 256 MB of RAM.

Settings come from environment variables: `LISTENER_PREFIX` (or `PORT`), `DATABASE_PATH`,
`MAX_CONCURRENT_CONNECTIONS`, `KEEP_ALIVE_SECONDS`, `RECEIVE_BUFFER_SIZE`, `SEND_BUFFER_SIZE`.

## What is missing

- No passwords or tokens. Anyone who knows a username can log in as that user.
- No tests.
- `SystemAnnouncement` has an op code, but nothing sends it yet.
