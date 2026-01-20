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

### Getting Started
- [[Getting Started]] - Installation, configuration, and basic usage
- [[Authentication]] - OAuth tokens, scopes, and security best practices
- [[Quick Reference|Quick-Reference]] - One-page cheat sheet with common patterns

### Guides
- [[Streaming Events|guides/Streaming-Events]] - IAsyncEnumerable patterns and polymorphic event handling
- [[Error Handling|guides/Error-Handling]] - Exception types, retries, and best practices

### API Reference
- [[API Reference]] - Complete endpoint listing
- [[Account API|api/Account]] | [[Users API|api/Users]] | [[Games API|api/Games]] | [[OAuth API|api/OAuth]]
- [[Bot API|api/Bot]] | [[Board API|api/Board]] | [[Challenges API|api/Challenges]]
- [[Puzzles API|api/Puzzles]] | [[Studies API|api/Studies]] | [[TV API|api/Tv]]
- [[Teams API|api/Teams]] | [[Relations API|api/Relations]] | [[Messaging API|api/Messaging]]
- [[Arena Tournaments|api/ArenaTournaments]] | [[Swiss Tournaments|api/SwissTournaments]] | [[Simuls API|api/Simuls]] | [[Broadcasts API|api/Broadcasts]]
- [[Analysis API|api/Analysis]] | [[Opening Explorer|api/OpeningExplorer]] | [[Tablebase API|api/Tablebase]]
- [[FIDE API|api/Fide]] | [[Bulk Pairings|api/BulkPairings]] | [[External Engine|api/ExternalEngine]]

## Samples

The [samples project](https://github.com/Dblike/lichess-net/tree/main/samples/LichessSharp.Samples) contains interactive examples demonstrating:

- Client setup and configuration
- User profiles and leaderboards
- Game export and streaming
- Live TV, puzzles, and tournaments
- Board API and bot development
- Error handling best practices

## Links

- [GitHub Repository](https://github.com/Dblike/lichess-net)
- [NuGet Package](https://www.nuget.org/packages/LichessSharp/)
- [Lichess API Documentation](https://lichess.org/api)
- [Lichess](https://lichess.org)
