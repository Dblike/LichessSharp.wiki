# Arena Tournaments API

Access Arena tournaments played on Lichess.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.ArenaTournaments`

---

## Getting Tournaments

### GetCurrentAsync

Get upcoming, ongoing, and recently finished Arena tournaments.

```csharp
Task<ArenaTournamentList> GetCurrentAsync(CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var tournaments = await client.ArenaTournaments.GetCurrentAsync();

Console.WriteLine("Created:");
foreach (var t in tournaments.Created.Take(5))
    Console.WriteLine($"  {t.FullName} - {t.NbPlayers} players");

Console.WriteLine("\nStarted:");
foreach (var t in tournaments.Started.Take(5))
    Console.WriteLine($"  {t.FullName} - {t.NbPlayers} players");

Console.WriteLine("\nFinished:");
foreach (var t in tournaments.Finished.Take(5))
    Console.WriteLine($"  {t.FullName} - Winner: {t.Winner?.Name}");
```

---

### GetAsync

Get info about a specific Arena tournament.

```csharp
Task<ArenaTournament> GetAsync(
    string id,
    int page = 1,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var tournament = await client.ArenaTournaments.GetAsync("tournamentId");

Console.WriteLine($"Name: {tournament.FullName}");
Console.WriteLine($"Players: {tournament.NbPlayers}");
Console.WriteLine($"Status: {tournament.Status}");
Console.WriteLine($"Clock: {tournament.Clock?.Limit / 60}+{tournament.Clock?.Increment}");
Console.WriteLine($"Berserkable: {tournament.Berserkable}");

if (tournament.Podium != null)
{
    Console.WriteLine("Podium:");
    foreach (var player in tournament.Podium)
        Console.WriteLine($"  {player.Rank}. {player.Name} - {player.Score} pts");
}
```

---

## Creating and Managing

### CreateAsync

Create a new Arena tournament.

```csharp
Task<ArenaTournament> CreateAsync(
    ArenaCreateOptions options,
    CancellationToken cancellationToken = default)
```

**ArenaCreateOptions:**

| Property | Type | Description |
|----------|------|-------------|
| ClockTime | int | **Required.** Time in minutes (0-60) |
| ClockIncrement | int | **Required.** Increment in seconds (0-180) |
| Minutes | int | **Required.** Duration in minutes (20-720) |
| Name | string? | Tournament name (2-30 chars, auto-generated if empty) |
| WaitMinutes | int? | Minutes before start (0-60) |
| StartDate | long? | Unix timestamp to start (overrides WaitMinutes) |
| Variant | string? | Chess variant |
| Rated | bool? | Whether rated (default: true) |
| Position | string? | Starting FEN for thematic tournament |
| Berserkable | bool? | Allow berserk (default: true) |
| Streakable | bool? | Enable streaks |
| HasChat | bool? | Enable chat room |
| Description | string? | Description (max 400 chars, Markdown) |
| Password | string? | Password to join |
| TeamId | string? | Restrict to team members |
| MinRating | int? | Minimum rating |
| MaxRating | int? | Maximum rating |
| MinRatedGames | int? | Minimum rated games |

**Example:**

```csharp
using var client = new LichessClient(token);

var tournament = await client.ArenaTournaments.CreateAsync(new ArenaCreateOptions
{
    Name = "Friday Night Blitz",
    ClockTime = 3,
    ClockIncrement = 0,
    Minutes = 60,
    Rated = true,
    Berserkable = true,
    Description = "Weekly community tournament. All skill levels welcome!"
});

Console.WriteLine($"Created: {tournament.Id}");
Console.WriteLine($"Starts at: {tournament.StartsAt}");
```

---

### UpdateAsync

Update an existing Arena tournament.

```csharp
Task<ArenaTournament> UpdateAsync(
    string id,
    ArenaUpdateOptions options,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var updated = await client.ArenaTournaments.UpdateAsync("tournamentId", new ArenaUpdateOptions
{
    Description = "Updated description with new rules!"
});
```

---

### JoinAsync

Join an Arena tournament.

```csharp
Task<bool> JoinAsync(
    string id,
    string? password = null,
    string? team = null,
    bool? pairMeAsap = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

// Join a public tournament
await client.ArenaTournaments.JoinAsync("tournamentId");

// Join a private tournament
await client.ArenaTournaments.JoinAsync("tournamentId", password: "secret");

// Join a team battle for a specific team
await client.ArenaTournaments.JoinAsync("tournamentId", team: "my-team");
```

---

### PauseOrWithdrawAsync

Leave or take a break from a tournament.

```csharp
Task<bool> PauseOrWithdrawAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.ArenaTournaments.PauseOrWithdrawAsync("tournamentId");
Console.WriteLine("Paused/withdrawn from tournament");
```

---

### TerminateAsync

Terminate a tournament (creator or admin only).

```csharp
Task<bool> TerminateAsync(string id, CancellationToken cancellationToken = default)
```

---

## Team Battles

### UpdateTeamBattleAsync

Update teams in a team battle tournament.

```csharp
Task<ArenaTournament> UpdateTeamBattleAsync(
    string id,
    string teams,
    int? nbLeaders = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var updated = await client.ArenaTournaments.UpdateTeamBattleAsync(
    "tournamentId",
    teams: "team1,team2,team3",
    nbLeaders: 5
);
```

---

### GetTeamStandingAsync

Get team standings in a team battle.

```csharp
Task<ArenaTeamStanding> GetTeamStandingAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var standings = await client.ArenaTournaments.GetTeamStandingAsync("tournamentId");

foreach (var team in standings.Teams ?? [])
{
    Console.WriteLine($"{team.Rank}. {team.Id}: {team.Score} pts");
}
```

---

## Streaming Results

### StreamGamesAsync

Export games of a tournament.

```csharp
IAsyncEnumerable<GameJson> StreamGamesAsync(
    string id,
    ArenaGamesExportOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var game in client.ArenaTournaments.StreamGamesAsync("tournamentId"))
{
    Console.WriteLine($"{game.Id}: {game.Players?.White?.User?.Name} vs {game.Players?.Black?.User?.Name}");
}
```

---

### StreamResultsAsync

Get player results sorted by rank.

```csharp
IAsyncEnumerable<ArenaPlayerResult> StreamResultsAsync(
    string id,
    int? nb = null,
    bool sheet = false,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var result in client.ArenaTournaments.StreamResultsAsync("tournamentId", nb: 100))
{
    Console.WriteLine($"{result.Rank}. {result.Username}: {result.Score} pts (perf: {result.Performance})");
}
```

---

### StreamCreatedByAsync

Get tournaments created by a user.

```csharp
IAsyncEnumerable<ArenaTournamentSummary> StreamCreatedByAsync(
    string username,
    ArenaStatusFilter? status = null,
    CancellationToken cancellationToken = default)
```

---

### StreamPlayedByAsync

Get tournaments played by a user.

```csharp
IAsyncEnumerable<ArenaPlayedTournament> StreamPlayedByAsync(
    string username,
    int? nb = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

await foreach (var played in client.ArenaTournaments.StreamPlayedByAsync("DrNykterstein", nb: 10))
{
    Console.WriteLine($"{played.Tournament?.FullName}: Rank {played.Player?.Rank}");
}
```

---

### StreamTeamTournamentsAsync

Get tournaments for a team.

```csharp
IAsyncEnumerable<ArenaTournamentSummary> StreamTeamTournamentsAsync(
    string teamId,
    int? max = null,
    CancellationToken cancellationToken = default)
```

---

## See Also

- [Swiss Tournaments API](SwissTournaments.md) - Swiss format tournaments
- [Teams API](Teams.md) - Team management
- [Games API](Games.md) - Export games
