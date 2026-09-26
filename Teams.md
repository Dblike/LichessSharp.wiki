# Teams API

Access and manage Lichess teams and their members.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.Teams`
**Required Scope:** Varies by method

---

## Getting Team Information

### GetAsync

Get information about a team.

```csharp
Task<Team> GetAsync(string teamId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var team = await client.Teams.GetAsync("lichess-swiss");

Console.WriteLine($"Team: {team.Name}");
Console.WriteLine($"Members: {team.NbMembers}");
Console.WriteLine($"Open: {team.Open}");
Console.WriteLine($"Description: {team.Description}");

foreach (var leader in team.Leaders ?? [])
{
    Console.WriteLine($"Leader: {leader.Name}");
}
```

---

### GetPopularAsync

Get the most popular teams (paginated).

```csharp
Task<TeamPaginator> GetPopularAsync(int page = 1, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var popular = await client.Teams.GetPopularAsync(page: 1);

Console.WriteLine($"Page {popular.CurrentPage} of {popular.NbPages}");
Console.WriteLine($"Total teams: {popular.NbResults}");

foreach (var team in popular.CurrentPageResults ?? [])
{
    Console.WriteLine($"  {team.Name}: {team.NbMembers} members");
}

// Get next page if available
if (popular.NextPage.HasValue)
{
    var nextPage = await client.Teams.GetPopularAsync(popular.NextPage.Value);
}
```

---

### SearchAsync

Search for teams.

```csharp
Task<TeamPaginator> SearchAsync(
    string text,
    int page = 1,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var results = await client.Teams.SearchAsync("chess club", page: 1);

Console.WriteLine($"Found {results.NbResults} teams:");
foreach (var team in results.CurrentPageResults ?? [])
{
    Console.WriteLine($"  {team.Name} ({team.NbMembers} members)");
}
```

---

### GetUserTeamsAsync

Get teams a user is a member of. **Requires OAuth.**
Teams that hide their player list are only included if you also belong to the team.

```csharp
Task<IReadOnlyList<Team>> GetUserTeamsAsync(
    string username,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(new HttpClient(), new LichessClientOptions
{
    AccessToken = "your-oauth-token"
});

var teams = await client.Teams.GetUserTeamsAsync("DrNykterstein");

Console.WriteLine($"User is in {teams.Count} teams:");
foreach (var team in teams)
{
    Console.WriteLine($"  {team.Name}");
}
```

---

### StreamMembersAsync

Stream members of a team.

```csharp
IAsyncEnumerable<TeamMember> StreamMembersAsync(
    string teamId,
    bool full = false,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| teamId | string | The team ID |
| full | bool | Include full user info with ratings (limited to 1,000 users) |

**Example:**

```csharp
using var client = new LichessClient();

// Get basic member info
await foreach (var member in client.Teams.StreamMembersAsync("lichess-swiss"))
{
    Console.WriteLine($"{member.Name} (joined {DateTimeOffset.FromUnixTimeMilliseconds(member.JoinedTeamAt ?? 0)})");
}

// Get full member info with ratings
await foreach (var member in client.Teams.StreamMembersAsync("lichess-swiss", full: true))
{
    Console.WriteLine($"{member.Name}: Blitz {member.Perfs?.Blitz?.Rating}, Rapid {member.Perfs?.Rapid?.Rating}");
}
```

---

## Membership Management

### JoinAsync

Join a team.

**Required Scope:** `team:write`

```csharp
Task<bool> JoinAsync(
    string teamId,
    string? message = null,
    string? password = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| teamId | string | The team ID |
| message | string? | Required if team reviews admissions (30-2000 chars) |
| password | string? | Required if team has a password |

**Example:**

```csharp
using var client = new LichessClient(token);

// Join an open team
await client.Teams.JoinAsync("open-team");

// Join a team that reviews requests
await client.Teams.JoinAsync("moderated-team",
    message: "Hi, I'd like to join your team because I enjoy playing blitz games!");

// Join a password-protected team
await client.Teams.JoinAsync("private-team", password: "secret123");
```

---

### LeaveAsync

Leave a team.

**Required Scope:** `team:write`

```csharp
Task<bool> LeaveAsync(string teamId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.Teams.LeaveAsync("some-team");
Console.WriteLine("Left the team");
```

---

## Team Leadership

### GetJoinRequestsAsync

Get pending join requests for a team you lead.

**Required Scope:** `team:read`

```csharp
Task<IReadOnlyList<TeamRequestWithUser>> GetJoinRequestsAsync(
    string teamId,
    bool declined = false,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

// Get pending requests
var pending = await client.Teams.GetJoinRequestsAsync("my-team");

foreach (var req in pending)
{
    Console.WriteLine($"Request from {req.User.Username}:");
    Console.WriteLine($"  Message: {req.Request.Message}");
    Console.WriteLine($"  Blitz rating: {req.User.Perfs?.Blitz?.Rating}");
}

// Get declined requests
var declined = await client.Teams.GetJoinRequestsAsync("my-team", declined: true);
```

---

### AcceptJoinRequestAsync

Accept a user's request to join your team.

**Required Scope:** `team:lead`

```csharp
Task<bool> AcceptJoinRequestAsync(
    string teamId,
    string userId,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.Teams.AcceptJoinRequestAsync("my-team", "newmember");
Console.WriteLine("User accepted");
```

---

### DeclineJoinRequestAsync

Decline a user's request to join your team.

**Required Scope:** `team:lead`

```csharp
Task<bool> DeclineJoinRequestAsync(
    string teamId,
    string userId,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.Teams.DeclineJoinRequestAsync("my-team", "spammer");
Console.WriteLine("Request declined");
```

---

### KickMemberAsync

Kick a member from your team.

**Required Scope:** `team:lead`

```csharp
Task<bool> KickMemberAsync(
    string teamId,
    string userId,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.Teams.KickMemberAsync("my-team", "rulebreaker");
Console.WriteLine("Member kicked");
```

---

### MessageAllMembersAsync

Send a team update to all team members. Since Lichess API v2.0.174 these are the "team updates" that members read with [`GetUpdatesAsync`](#getupdatesasync) / [`GetTeamUpdatesAsync`](#getteamupdatesasync).

**Required Scope:** `team:lead` (with "Updates" permission)

```csharp
Task<bool> MessageAllMembersAsync(
    string teamId,
    string message,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

await client.Teams.MessageAllMembersAsync("my-team",
    "Reminder: Team tournament starts at 8 PM UTC tonight!");
Console.WriteLine("Message sent to all members");
```

---

## Team Updates

### GetUpdatesAsync

Get the most recent updates posted by the leaders of the teams you have joined (paginated), plus a per-team unread summary.

**Required Scope:** `team:read`

```csharp
Task<TeamUpdates> GetUpdatesAsync(
    int page = 1,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var updates = await client.Teams.GetUpdatesAsync();

Console.WriteLine($"Page {updates.Updates.CurrentPage} of {updates.Updates.NbPages}");
foreach (var update in updates.Updates.CurrentPageResults)
{
    var msg = update.Message;
    Console.WriteLine($"[{msg.Date:g}] {msg.Team?.Name}: {msg.Sender.Name} wrote: {msg.Text}{(update.Seen ? "" : " (new)")}");
}

foreach (var entry in updates.ByTeam)
{
    Console.WriteLine($"{entry.Team.Name}: {entry.Unread} unread, last {entry.Last:g}");
}
```

---

### GetTeamUpdatesAsync

Get the most recent updates posted by the leaders of one team you have joined (paginated).

**Required Scope:** `team:read`

```csharp
Task<TeamUpdatesOfTeam> GetTeamUpdatesAsync(
    string teamId,
    int page = 1,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient(token);

var teamUpdates = await client.Teams.GetTeamUpdatesAsync("open-chess-club");

Console.WriteLine($"{teamUpdates.Team.Name} (subscribed: {teamUpdates.Subscribed})");
foreach (var update in teamUpdates.Updates.CurrentPageResults)
{
    Console.WriteLine($"{update.Message.Sender.Name}: {update.Message.Text}");
}
```

---

## See Also

- [Users API](Users.md) - Get user profiles
- [Arena Tournaments API](ArenaTournaments.md) - Team tournaments
- [Swiss Tournaments API](SwissTournaments.md) - Team swiss tournaments
