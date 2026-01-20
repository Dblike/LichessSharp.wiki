# Swiss Tournaments API

Access Swiss tournaments played on Lichess.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.SwissTournaments`

---

## Getting Tournaments

### GetAsync

Get info about a Swiss tournament.

```csharp
Task<SwissTournament> GetAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var tournament = await client.SwissTournaments.GetAsync("tournamentId");

Console.WriteLine($"Name: {tournament.Name}");
Console.WriteLine($"Round: {tournament.Round}/{tournament.NbRounds}");
Console.WriteLine($"Players: {tournament.NbPlayers}");
Console.WriteLine($"Status: {tournament.Status}");
Console.WriteLine($"Clock: {tournament.Clock?.Limit / 60}+{tournament.Clock?.Increment}");

if (tournament.NextRound != null)
    Console.WriteLine($"Next round in: {tournament.NextRound.In} seconds");

if (tournament.Stats != null)
{
    Console.WriteLine($"Stats: {tournament.Stats.Games} games, {tournament.Stats.WhiteWins}W/{tournament.Stats.BlackWins}B/{tournament.Stats.Draws}D");
}
```

---

## Creating and Managing

### CreateAsync

Create a new Swiss tournament for a team. You can create up to 12 tournaments per day.

```csharp
Task<SwissTournament> CreateAsync(
    string teamId,
    SwissCreateOptions options,
    CancellationToken cancellationToken = default)
```

**SwissCreateOptions:**

| Property | Type | Description |
|----------|------|-------------|
| Name | string | **Required.** Tournament name (2-30 chars) |
| ClockLimit | int | **Required.** Time in seconds (0-86400) |
| ClockIncrement | int | **Required.** Increment in seconds (0-600) |
| NbRounds | int | **Required.** Number of rounds (3-100) |
| StartsAt | long? | Unix timestamp to start |
| RoundInterval | int? | Seconds between rounds (99999999 for manual) |
| Variant | string? | Chess variant |
| Description | string? | Description (max 400 chars, Markdown) |
| Rated | bool? | Whether rated (default: true) |
| Password | string? | Password to join |
| ForbiddenPairings | bool? | Forbid late pairings |
| ManualPairings | bool? | Allow manual pairings |
| ChatFor | bool? | Enable chat |
| Position | string? | Starting FEN for thematic |
| MinRating | int? | Minimum rating |
| MaxRating | int? | Maximum rating |
| MinRatedGames | int? | Minimum rated games |
| OnlyLeaders | bool? | Only team leaders can join |
| MinAccountAge | int? | Minimum account age in days |
| OnlyTitled | bool? | Titled players only |

**Example:**

```csharp
using var client = new LichessClient(token);

var tournament = await client.SwissTournaments.CreateAsync("my-team", new SwissCreateOptions
{
    Name = "Club Championship 2024",
    ClockLimit = 900,      // 15 minutes
    ClockIncrement = 10,   // 10 seconds
    NbRounds = 7,
    Rated = true,
    Description = "Annual club championship. 7 rounds of rapid chess.",
    RoundInterval = 300    // 5 minutes between rounds
});

Console.WriteLine($"Created: {tournament.Id}");
```

---

### UpdateAsync

Update an existing Swiss tournament.

```csharp
Task<SwissTournament> UpdateAsync(
    string id,
    SwissUpdateOptions options,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var updated = await client.SwissTournaments.UpdateAsync("tournamentId", new SwissUpdateOptions
{
    Description = "Updated: Prizes for top 3!"
});
```

---

### ScheduleNextRoundAsync

Manually schedule the next round.

```csharp
Task<bool> ScheduleNextRoundAsync(
    string id,
    long date,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var nextRoundTime = DateTimeOffset.UtcNow.AddMinutes(10).ToUnixTimeMilliseconds();
await client.SwissTournaments.ScheduleNextRoundAsync("tournamentId", nextRoundTime);
Console.WriteLine("Next round scheduled");
```

---

### JoinAsync

Join a Swiss tournament.

```csharp
Task<bool> JoinAsync(
    string id,
    string? password = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.SwissTournaments.JoinAsync("tournamentId");
Console.WriteLine("Joined tournament");

// With password
await client.SwissTournaments.JoinAsync("tournamentId", password: "secret");
```

---

### PauseOrWithdrawAsync

Leave or take a break from a tournament.

```csharp
Task<bool> PauseOrWithdrawAsync(string id, CancellationToken cancellationToken = default)
```

---

### TerminateAsync

Terminate a tournament.

```csharp
Task<bool> TerminateAsync(string id, CancellationToken cancellationToken = default)
```

---

## Exporting Data

### ExportTrfAsync

Export TRF (FIDE) data of a tournament.

```csharp
Task<string> ExportTrfAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var trf = await client.SwissTournaments.ExportTrfAsync("tournamentId");
await File.WriteAllTextAsync("tournament.trf", trf);
Console.WriteLine("TRF exported");
```

---

### StreamGamesAsync

Export games of a tournament.

```csharp
IAsyncEnumerable<GameJson> StreamGamesAsync(
    string id,
    SwissGamesExportOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var game in client.SwissTournaments.StreamGamesAsync("tournamentId"))
{
    Console.WriteLine($"{game.Id}: {game.Players?.White?.User?.Name} vs {game.Players?.Black?.User?.Name}");
}
```

---

### StreamResultsAsync

Get player results sorted by rank.

```csharp
IAsyncEnumerable<SwissPlayerResult> StreamResultsAsync(
    string id,
    int? nb = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var result in client.SwissTournaments.StreamResultsAsync("tournamentId"))
{
    Console.WriteLine($"{result.Rank}. {result.Username}: {result.Points} pts (TB: {result.TieBreak})");
}
```

---

### StreamTeamTournamentsAsync

Get Swiss tournaments for a team.

```csharp
IAsyncEnumerable<SwissTournament> StreamTeamTournamentsAsync(
    string teamId,
    int? max = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var tournament in client.SwissTournaments.StreamTeamTournamentsAsync("my-team", max: 10))
{
    Console.WriteLine($"{tournament.Name}: {tournament.NbPlayers} players, {tournament.NbRounds} rounds");
}
```

---

## See Also

- [Arena Tournaments API](ArenaTournaments.md) - Arena format tournaments
- [Teams API](Teams.md) - Team management
- [Bulk Pairings API](BulkPairings.md) - Create games manually
