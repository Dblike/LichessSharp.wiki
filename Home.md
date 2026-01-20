# LichessSharp

A fully-featured .NET client library for the [Lichess API](https://lichess.org/api).

[![NuGet](https://img.shields.io/nuget/v/LichessSharp.svg)](https://www.nuget.org/packages/LichessSharp/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/Dblike/lichess-net/blob/main/LICENSE)

## Features

- **Complete API coverage** - 23 API areas with 176 endpoints fully implemented
- **Async-first design** - All methods return `Task<T>` with full `CancellationToken` support
- **Real-time streaming** - `IAsyncEnumerable<T>` for NDJSON streams (games, TV, tournaments, events)
- **Strong typing** - Comprehensive models and enums matching Lichess semantics
- **Resilient by default** - Built-in retry logic for rate limits (HTTP 429) and transient network failures
- **DI-friendly** - Works seamlessly with `HttpClientFactory` and dependency injection
- **Modern .NET** - Targets .NET 10.0, uses `System.Text.Json` with AOT preparation

## Quick Start

```bash
dotnet add package LichessSharp
```

```csharp
using LichessSharp;

// Create a client (unauthenticated for public API)
using var client = new LichessClient();

// Or with an access token for authenticated endpoints
using var authenticatedClient = new LichessClient("your-access-token");

// Access different API areas
var user = await client.Users.GetAsync("DrNykterstein");
var game = await client.Games.GetAsync("q7ZvsdUF");
var puzzle = await client.Puzzles.GetDailyAsync();
```

## Documentation

Use the sidebar to navigate documentation by section:

**Overview** - Start here for installation, setup, and quick reference

**Guides** - In-depth guides for streaming, error handling, and patterns

**API Reference** - Detailed documentation for each API area, organized by category:
- User & Account (Account, Users, Relations, Teams, Messaging)
- Games (Games, TV, Board, Bot, Challenges)
- Competitions (Arena/Swiss Tournaments, Simuls, Broadcasts)
- Analysis & Learning (Puzzles, Studies, Analysis, Opening Explorer, Tablebase)
- Other (OAuth, FIDE, Bulk Pairings, External Engine)

## Samples

The repository includes several sample applications:

| Sample | Description |
|--------|-------------|
| [LichessSharp.Samples](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.Samples) | Interactive demos covering all API areas |
| [LichessSharp.SimpleBot](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.SimpleBot) | Complete bot implementation |
| [LichessSharp.PuzzleSolver](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.PuzzleSolver) | Puzzle dashboard and solver CLI |
| [LichessSharp.GameArchiver](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.GameArchiver) | Export games to PGN files |
| [LichessSharp.TvViewer](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.TvViewer) | Live TV streaming viewer |
| [LichessSharp.UserStats](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.UserStats) | Player statistics tool |
| [LichessSharp.PositionAnalyzer](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.PositionAnalyzer) | Position analysis with cloud eval, opening explorer, tablebase |

## Links

- [GitHub Repository](https://github.com/Dblike/lichess-net)
- [NuGet Package](https://www.nuget.org/packages/LichessSharp/)
- [Lichess API Documentation](https://lichess.org/api)
- [Lichess](https://lichess.org)
