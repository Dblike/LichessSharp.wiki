# Bulk Pairings API

Create many games for other players. Intended for tournament organizers.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.BulkPairings`
**Required Scope:** `challenge:bulk`

---

## Methods

### GetAllAsync

Get a list of bulk pairings you created.

```csharp
Task<IReadOnlyList<BulkPairing>> GetAllAsync(CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var pairings = await client.BulkPairings.GetAllAsync();

foreach (var pairing in pairings)
{
    Console.WriteLine($"ID: {pairing.Id}");
    Console.WriteLine($"  Games: {pairing.Games.Count}");
    Console.WriteLine($"  Variant: {pairing.Variant}");
    Console.WriteLine($"  Paired: {pairing.PairedAt.HasValue}");
}
```

---

### CreateAsync

Schedule many games at once, up to 24h in advance. You can schedule up to 500 games every 10 minutes.

```csharp
Task<BulkPairing> CreateAsync(
    BulkPairingCreateOptions options,
    CancellationToken cancellationToken = default)
```

**BulkPairingCreateOptions:**

| Property | Type | Description |
|----------|------|-------------|
| Players | string | **Required.** Format: `"white1Token:black1Token,white2Token:black2Token"` |
| ClockLimit | int? | Initial time in seconds (0-10800) |
| ClockIncrement | int? | Increment in seconds (0-60) |
| Days | int? | Days per turn for correspondence (1, 2, 3, 5, 7, 10, 14) |
| PairAt | long? | Unix timestamp (ms) when games are created (up to 7 days ahead) |
| StartClocksAt | long? | Unix timestamp (ms) when clocks start |
| Rated | bool? | Whether games are rated |
| Variant | string? | Chess variant |
| Fen | string? | Custom starting position |
| Message | string? | Message sent to players. Use `{opponent}` and `{game}` placeholders |
| Rules | string? | Extra rules: `noAbort`, `noRematch`, `noGiveTime`, `noClaimWin`, `noEarlyDraw` |

**Example - Create immediate pairing:**

```csharp
using var client = new LichessClient(token);

// Tokens must have challenge:write scope
var pairing = await client.BulkPairings.CreateAsync(new BulkPairingCreateOptions
{
    Players = "player1Token:player2Token,player3Token:player4Token",
    ClockLimit = 300,     // 5 minutes
    ClockIncrement = 3,
    Rated = true,
    Message = "Tournament round 1: Your game with {opponent} is ready: {game}"
});

Console.WriteLine($"Created bulk pairing: {pairing.Id}");
foreach (var game in pairing.Games)
{
    Console.WriteLine($"  Game {game.Id}: {game.White} vs {game.Black}");
}
```

**Example - Schedule for later:**

```csharp
var startTime = DateTimeOffset.UtcNow.AddHours(1).ToUnixTimeMilliseconds();

var pairing = await client.BulkPairings.CreateAsync(new BulkPairingCreateOptions
{
    Players = "token1:token2",
    ClockLimit = 600,
    ClockIncrement = 0,
    PairAt = startTime,
    StartClocksAt = startTime,
    Rules = "noAbort,noRematch"
});
```

---

### GetAsync

Get a single bulk pairing by ID.

```csharp
Task<BulkPairing> GetAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var pairing = await client.BulkPairings.GetAsync("bulkId");

Console.WriteLine($"Status: {(pairing.PairedAt.HasValue ? "Paired" : "Scheduled")}");
Console.WriteLine($"Clock: {pairing.Clock?.Limit / 60}+{pairing.Clock?.Increment}");
```

---

### StartClocksAsync

Immediately start all clocks of games in a bulk pairing.

```csharp
Task<bool> StartClocksAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.BulkPairings.StartClocksAsync("bulkId");
Console.WriteLine("All clocks started");
```

---

### CancelAsync

Cancel and delete a bulk pairing that hasn't started yet.

```csharp
Task<bool> CancelAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.BulkPairings.CancelAsync("bulkId");
Console.WriteLine("Bulk pairing cancelled");
```

---

### ExportGamesAsync

Export games of a bulk pairing in PGN format.

```csharp
Task<string> ExportGamesAsync(
    string id,
    BulkPairingExportOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var pgn = await client.BulkPairings.ExportGamesAsync("bulkId", new BulkPairingExportOptions
{
    Moves = true,
    Clocks = true,
    Opening = true
});

await File.WriteAllTextAsync("tournament-round1.pgn", pgn);
```

---

### StreamGamesAsync

Stream games of a bulk pairing in NDJSON format.

```csharp
IAsyncEnumerable<GameJson> StreamGamesAsync(
    string id,
    BulkPairingExportOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await foreach (var game in client.BulkPairings.StreamGamesAsync("bulkId"))
{
    Console.WriteLine($"Game {game.Id}: {game.Winner ?? "ongoing"}");
}
```

---

## See Also

- [Challenges API](Challenges.md) - Create individual challenges
- [Arena Tournaments API](ArenaTournaments.md) - Create arena tournaments
- [Swiss Tournaments API](SwissTournaments.md) - Create swiss tournaments
