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

- [[Getting Started]] - Installation, configuration, and basic usage
- [[Authentication]] - OAuth tokens, scopes, and security best practices
- [[API Reference]] - Complete endpoint coverage by API area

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
