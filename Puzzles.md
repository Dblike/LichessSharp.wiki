# Puzzles API

Access Lichess puzzle history and dashboard.

**Namespace:** `LichessSharp.Api.Contracts`, `LichessSharp.Models.Puzzles`
**Access:** `client.Puzzles`

---

## Getting Puzzles

### GetDailyAsync

Get the daily puzzle.

```csharp
Task<PuzzleWithGame> GetDailyAsync(CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var daily = await client.Puzzles.GetDailyAsync();

Console.WriteLine($"Daily Puzzle: {daily.Puzzle?.Id}");
Console.WriteLine($"Rating: {daily.Puzzle?.Rating}");
Console.WriteLine($"Themes: {string.Join(", ", daily.Puzzle?.Themes ?? [])}");
Console.WriteLine($"FEN: {daily.Game?.Fen}");
Console.WriteLine($"Solution: {string.Join(" ", daily.Puzzle?.Solution ?? [])}");
```

---

### GetAsync

Get a specific puzzle by ID.

```csharp
Task<PuzzleWithGame> GetAsync(string id, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var puzzle = await client.Puzzles.GetAsync("5ryPB");

Console.WriteLine($"Puzzle ID: {puzzle.Puzzle?.Id}");
Console.WriteLine($"Rating: {puzzle.Puzzle?.Rating}");
Console.WriteLine($"Plays: {puzzle.Puzzle?.Plays}");
Console.WriteLine($"From Game: {puzzle.Game?.Id}");
```

---

### GetNextAsync

Get the next puzzle for the authenticated user.

```csharp
Task<PuzzleWithGame> GetNextAsync(
    string? angle = null,
    string? difficulty = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| angle | string? | Theme or opening to filter (e.g., "mateIn2", "fork") |
| difficulty | string? | Difficulty: "easiest", "easier", "normal", "harder", "hardest" |

**Example:**

```csharp
using var client = new LichessClient(token);

// Get random puzzle
var puzzle = await client.Puzzles.GetNextAsync();

// Get a mateIn2 puzzle
var mate = await client.Puzzles.GetNextAsync(angle: "mateIn2");

// Get an easier puzzle
var easy = await client.Puzzles.GetNextAsync(difficulty: "easier");
```

---

### GetBatchAsync

Get a batch of puzzles to solve offline.

**Required Scope:** `puzzle:read`

```csharp
Task<PuzzleBatch> GetBatchAsync(
    string angle,
    int? nb = null,
    string? difficulty = null,
    string? color = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| angle | string | Theme/opening filter. Use "mix" for random puzzles |
| nb | int? | Number of puzzles (1-50) |
| difficulty | string? | Difficulty level |
| color | string? | "white" or "black" (only when nb=1) |

**Example:**

```csharp
using var client = new LichessClient(token);

// Get 10 random puzzles
var batch = await client.Puzzles.GetBatchAsync("mix", nb: 10);

Console.WriteLine($"Your puzzle rating: {batch.Glicko?.Rating}");

foreach (var puzzle in batch.Puzzles ?? [])
{
    Console.WriteLine($"  {puzzle.Id}: {puzzle.Rating} - {string.Join(", ", puzzle.Themes ?? [])}");
}
```

---

### SolveBatchAsync

Submit solutions for a batch of puzzles.

**Required Scope:** `puzzle:write`

```csharp
Task<PuzzleBatchResult> SolveBatchAsync(
    string angle,
    IEnumerable<PuzzleSolution> solutions,
    int? nb = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var solutions = new[]
{
    new PuzzleSolution { Id = "puzzle1", Win = true, Rated = true },
    new PuzzleSolution { Id = "puzzle2", Win = false, Rated = true }
};

// Submit solutions and get 5 new puzzles
var result = await client.Puzzles.SolveBatchAsync("mix", solutions, nb: 5);

Console.WriteLine($"New rating: {result.Glicko?.Rating}");
```

---

## Activity and Dashboard

### StreamActivityAsync

Stream puzzle activity for the authenticated user.

```csharp
IAsyncEnumerable<PuzzleActivity> StreamActivityAsync(
    int? max = null,
    DateTimeOffset? before = null,
    DateTimeOffset? since = null,
    CancellationToken cancellationToken = default)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| max | int? | How many entries to download (leave null for all) |
| before | DateTimeOffset? | Only entries before this timestamp. Use with `max` for pagination. |
| since | DateTimeOffset? | Only entries since this timestamp. Defaults to account creation date. |

**Example:**

```csharp
using var client = new LichessClient(token);

// Get last 50 puzzle attempts
await foreach (var activity in client.Puzzles.StreamActivityAsync(max: 50))
{
    var result = activity.Win ? "Solved" : "Failed";
    var date = DateTimeOffset.FromUnixTimeMilliseconds(activity.Date);
    Console.WriteLine($"{date:g}: {activity.Puzzle?.Id} ({activity.Puzzle?.Rating}) - {result}");
}

// Get activity from the last 30 days
var since = DateTimeOffset.UtcNow.AddDays(-30);
await foreach (var activity in client.Puzzles.StreamActivityAsync(since: since))
{
    Console.WriteLine($"Puzzle {activity.Puzzle?.Id}: {(activity.Win ? "Solved" : "Failed")}");
}
```

---

### GetDashboardAsync

Get the puzzle dashboard for the authenticated user.

```csharp
Task<PuzzleDashboard> GetDashboardAsync(
    int days = 30,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var dashboard = await client.Puzzles.GetDashboardAsync(days: 30);

Console.WriteLine($"Last {dashboard.Days} days:");
Console.WriteLine($"Puzzles solved: {dashboard.Global?.Count}");
Console.WriteLine($"First-try wins: {dashboard.Global?.FirstWins}");
Console.WriteLine($"Performance: {dashboard.Global?.Performance}");

Console.WriteLine("\nBy theme:");
foreach (var (theme, results) in dashboard.Themes ?? [])
{
    Console.WriteLine($"  {theme}: {results.Results?.Count} puzzles, {results.Results?.Performance} perf");
}
```

---

### GetReplayAsync

Get puzzles to replay (review incorrect puzzles).

**Required Scope:** `puzzle:read`

```csharp
Task<PuzzleReplay> GetReplayAsync(
    int days,
    string theme,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var replay = await client.Puzzles.GetReplayAsync(days: 30, theme: "mix");

Console.WriteLine($"Puzzles to replay: {replay.Nb}");
// Use replay.Puzzles to get the puzzle IDs
```

---

## Storm

### GetStormDashboardAsync

Get the Storm dashboard for a user.

```csharp
Task<StormDashboard> GetStormDashboardAsync(
    string username,
    int days = 30,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var storm = await client.Puzzles.GetStormDashboardAsync("DrNykterstein", days: 30);

Console.WriteLine($"High Scores:");
Console.WriteLine($"  All-time: {storm.High?.AllTime}");
Console.WriteLine($"  Month: {storm.High?.Month}");
Console.WriteLine($"  Week: {storm.High?.Week}");
Console.WriteLine($"  Day: {storm.High?.Day}");

Console.WriteLine("\nDaily history:");
foreach (var day in storm.Days?.Take(7) ?? [])
{
    Console.WriteLine($"  {day.Id}: {day.Score} (best), {day.Runs} runs");
}
```

---

## Puzzle Races

### CreateRaceAsync

Create and join a puzzle race.

```csharp
Task<PuzzleRace> CreateRaceAsync(CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var race = await client.Puzzles.CreateRaceAsync();

Console.WriteLine($"Race created: {race.Id}");
Console.WriteLine($"Join at: {race.Url}");
// Share the URL with friends to join
```

---

### GetRaceAsync

Get information about a puzzle race.

```csharp
Task<PuzzleRaceResults> GetRaceAsync(
    string raceId,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var results = await client.Puzzles.GetRaceAsync("raceId");

// Display race results
foreach (var player in results.Players ?? [])
{
    Console.WriteLine($"{player.Name}: {player.Score} points");
}
```

---

## See Also

- [Users API](Users.md) - Get user profiles
- [Account API](Account.md) - Get your profile
