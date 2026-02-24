# Users API

Access registered users on Lichess.

**Namespace:** `LichessSharp.Api.Contracts`, `LichessSharp.Models.Users`
**Access:** `client.Users`

---

## Methods

### GetAsync

Get the public profile of a user.

```csharp
Task<UserExtended> GetAsync(
    string username,
    GetUserOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| username | string | The username |
| options | GetUserOptions? | Optional request options |

**Example:**

```csharp
using var client = new LichessClient();

var user = await client.Users.GetAsync("DrNykterstein");

Console.WriteLine($"Username: {user.Username}");
Console.WriteLine($"Title: {user.Title}");
Console.WriteLine($"Online: {user.Online}");
Console.WriteLine($"Playing: {user.Playing}");
Console.WriteLine($"Patron: {user.Patron}");

if (user.Profile != null)
{
    Console.WriteLine($"Country: {user.Profile.Country}");
    Console.WriteLine($"Bio: {user.Profile.Bio}");
    Console.WriteLine($"FIDE Rating: {user.Profile.FideRating}");
}

// Ratings
if (user.Perfs?.Blitz != null)
    Console.WriteLine($"Blitz: {user.Perfs.Blitz.Rating} ({user.Perfs.Blitz.Games} games)");
if (user.Perfs?.Bullet != null)
    Console.WriteLine($"Bullet: {user.Perfs.Bullet.Rating} ({user.Perfs.Bullet.Games} games)");
```

---

### GetManyAsync

Get multiple users by their IDs in a single request.

```csharp
Task<IReadOnlyList<User>> GetManyAsync(
    IEnumerable<string> userIds,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| userIds | IEnumerable<string> | User IDs (up to 300) |

**Example:**

```csharp
using var client = new LichessClient();

var userIds = new[] { "DrNykterstein", "Hikaru", "FairChess_on_YouTube" };
var users = await client.Users.GetManyAsync(userIds);

foreach (var user in users)
{
    Console.WriteLine($"{user.Username}: {user.Perfs?.Blitz?.Rating} Blitz");
}
```

---

### GetRealTimeStatusAsync

Get real-time status of users (online/playing).

```csharp
Task<IReadOnlyList<UserStatus>> GetRealTimeStatusAsync(
    IEnumerable<string> userIds,
    GetUserStatusOptions? options = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| userIds | IEnumerable<string> | User IDs (up to 100) |
| options | GetUserStatusOptions? | Optional - include game IDs |

**Example:**

```csharp
using var client = new LichessClient();

var userIds = new[] { "DrNykterstein", "Hikaru", "penguingm1" };
var statuses = await client.Users.GetRealTimeStatusAsync(userIds);

foreach (var status in statuses)
{
    var state = status.Online ? "Online" : "Offline";
    if (status.Playing)
    {
        state = $"Playing ({status.PlayingId})";
    }
    Console.WriteLine($"{status.Name}: {state}");
}
```

---

### GetRatingHistoryAsync

Get rating history of a user over time.

```csharp
Task<IReadOnlyList<RatingHistory>> GetRatingHistoryAsync(
    string username,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var history = await client.Users.GetRatingHistoryAsync("DrNykterstein");

foreach (var perf in history)
{
    Console.WriteLine($"\n{perf.Name}:");
    foreach (var point in perf.Points.TakeLast(5))
    {
        Console.WriteLine($"  {point.Year}-{point.Month + 1:D2}-{point.Day:D2}: {point.Rating}");
    }
}
```

---

### GetPerformanceAsync

Get detailed performance statistics for a user in a specific variant.

```csharp
Task<UserPerformance> GetPerformanceAsync(
    string username,
    string perfType,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| username | string | The username |
| perfType | string | Variant: `bullet`, `blitz`, `rapid`, `classical`, `chess960`, etc. |

**Example:**

```csharp
using var client = new LichessClient();

var perf = await client.Users.GetPerformanceAsync("DrNykterstein", "blitz");

Console.WriteLine($"Games: {perf.Count}");
Console.WriteLine($"Rating: {perf.Perf?.Glicko?.Rating}");
Console.WriteLine($"Progress: {perf.Perf?.Progress}");
Console.WriteLine($"Rank: {perf.Rank}");
Console.WriteLine($"Highest: {perf.Stat?.Highest?.Int}");
Console.WriteLine($"Lowest: {perf.Stat?.Lowest?.Int}");
```

---

### GetActivityAsync

Get the activity feed of a user.

```csharp
Task<IReadOnlyList<UserActivity>> GetActivityAsync(
    string username,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var activities = await client.Users.GetActivityAsync("DrNykterstein");

foreach (var activity in activities)
{
    Console.WriteLine($"Period: {activity.Interval?.Start} to {activity.Interval?.End}");

    if (activity.Games != null)
    {
        foreach (var (perf, stats) in activity.Games)
        {
            Console.WriteLine($"  {perf}: {stats.Win}W/{stats.Loss}L/{stats.Draw}D");
        }
    }

    if (activity.Puzzles != null)
    {
        Console.WriteLine($"  Puzzles: {activity.Puzzles.Score?.Win} solved");
    }
}
```

---

### GetAllTop10Async

Get the top 10 players for each speed and variant.

```csharp
Task<Dictionary<string, List<User>>> GetAllTop10Async(
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var top10 = await client.Users.GetAllTop10Async();

foreach (var (perf, players) in top10)
{
    Console.WriteLine($"\n{perf}:");
    for (int i = 0; i < players.Count; i++)
    {
        var player = players[i];
        Console.WriteLine($"  {i + 1}. {player.Username} ({player.Perfs?[perf]?.Rating})");
    }
}
```

---

### GetLeaderboardAsync

Get the leaderboard for a single speed or variant.

```csharp
Task<IReadOnlyList<User>> GetLeaderboardAsync(
    string perfType,
    int count = 100,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| perfType | string | Variant: `bullet`, `blitz`, `rapid`, `classical`, `chess960`, etc. |
| count | int | Number of players (1-200, default 100) |

**Example:**

```csharp
using var client = new LichessClient();

var leaders = await client.Users.GetLeaderboardAsync("blitz", count: 20);

for (int i = 0; i < leaders.Count; i++)
{
    var player = leaders[i];
    Console.WriteLine($"{i + 1}. {player.Username} - {player.Perfs?.Blitz?.Rating}");
}
```

---

### GetCrosstableAsync

Get head-to-head statistics between two users.

```csharp
Task<Crosstable> GetCrosstableAsync(
    string user1,
    string user2,
    bool matchup = false,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| user1 | string | First username |
| user2 | string | Second username |
| matchup | bool | Include current match data if playing |

**Example:**

```csharp
using var client = new LichessClient();

var crosstable = await client.Users.GetCrosstableAsync("DrNykterstein", "Hikaru", matchup: true);

Console.WriteLine($"Total games: {crosstable.NbGames}");
Console.WriteLine($"Scores:");
foreach (var (user, score) in crosstable.Users)
{
    Console.WriteLine($"  {user}: {score}");
}

if (crosstable.Matchup != null)
{
    Console.WriteLine($"\nCurrent match:");
    foreach (var (user, score) in crosstable.Matchup.Users)
    {
        Console.WriteLine($"  {user}: {score}");
    }
}
```

---

### AutocompleteAsync / AutocompletePlayersAsync

Search for usernames.

```csharp
Task<IReadOnlyList<string>> AutocompleteAsync(
    string term,
    bool asObject = false,
    string? friend = null,
    CancellationToken cancellationToken = default)

Task<IReadOnlyList<AutocompletePlayer>> AutocompletePlayersAsync(
    string term,
    string? friend = null,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

// Simple username search
var usernames = await client.Users.AutocompleteAsync("Magnus");
Console.WriteLine($"Matching usernames: {string.Join(", ", usernames)}");

// With player details
var players = await client.Users.AutocompletePlayersAsync("Magnus");
foreach (var player in players)
{
    Console.WriteLine($"{player.Name} ({player.Title}) - {player.Rating}");
}
```

---

### GetLiveStreamersAsync

Get currently live streamers on Lichess.

```csharp
Task<IReadOnlyList<Streamer>> GetLiveStreamersAsync(
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var streamers = await client.Users.GetLiveStreamersAsync();

Console.WriteLine($"{streamers.Count} live streamers:");
foreach (var streamer in streamers)
{
    Console.WriteLine($"  {streamer.Name} ({streamer.Title})");
    Console.WriteLine($"    Service: {streamer.Stream?.Service}");
    Console.WriteLine($"    Status: {streamer.Stream?.Status}");

    if (streamer.StreamerDetails != null)
    {
        Console.WriteLine($"    Twitch: {streamer.StreamerDetails.Twitch}");
        Console.WriteLine($"    YouTube: {streamer.StreamerDetails.YouTube}");
    }
}
```

---

### WriteNoteAsync / GetNoteAsync

Write or read private notes about other users.

**Required Scope:** `follow:write` (write), `follow:read` (read)

```csharp
Task<bool> WriteNoteAsync(
    string username,
    string text,
    CancellationToken cancellationToken = default)

Task<string?> GetNoteAsync(
    string username,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

// Write a note
await client.Users.WriteNoteAsync("opponent123", "Plays the Sicilian, weak in endgames");

// Read a note
var note = await client.Users.GetNoteAsync("opponent123");
Console.WriteLine($"Note: {note ?? "No note found"}");
```

---

## Options

### GetUserOptions

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| Trophies | bool? | false | Include user trophies |
| Profile | bool? | true | Include user profile data |
| Rank | bool? | false | Include global Lichess ranking for each perf |
| FideId | bool? | false | Include public FIDE ID if any |

**Example:**

```csharp
using var client = new LichessClient();

var user = await client.Users.GetAsync("DrNykterstein", new GetUserOptions
{
    Trophies = true,
    FideId = true
});
```

---

## See Also

- [Account API](Account.md) - Get your own profile
- [Relations API](Relations.md) - Follow/block users
- [Games API](Games.md) - Get user's games
- [FIDE API](Fide.md) - FIDE player data
