# SignalR Real-time Sample

ASP.NET Core MVC application demonstrating real-time communication with **SignalR**.

## Features

- **Live visitors counter** — shows how many users are connected right now, updated instantly for everyone
- **Total page views** — incremented and broadcast to all clients in real time
- **Live voting race** — clients vote and see the results update live without refreshing
- ASP.NET Core Identity for user accounts

## How it works

- `Hubs/UserHub.cs` tracks connections in `OnConnectedAsync` / `OnDisconnectedAsync` and broadcasts counts with `Clients.All.SendAsync(...)`.
- `wwwroot/js/userCount.js` connects to the hub with the SignalR JavaScript client and updates the page when events arrive.

## Tech stack

C# · ASP.NET Core MVC (.NET 8) · SignalR · Entity Framework Core · SQL Server (LocalDB) · JavaScript

## Getting started

```bash
git clone https://github.com/hasandex/SignalRSample.git
cd SignalRSample
dotnet ef database update
dotnet run
```

Open the app in two browser windows to see the counters update live.
