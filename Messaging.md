# Messaging API

Send private messages to other Lichess players.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.Messaging`
**Required Scope:** `msg:write`

---

## Methods

### SendAsync

Send a private message to another player.

```csharp
Task<bool> SendAsync(
    string username,
    string text,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| username | string | The recipient's username |
| text | string | The message text |

**Example:**

```csharp
using var client = new LichessClient(token);

// Send a simple message
await client.Messaging.SendAsync("opponent123", "Good game! Want to play again?");

// Send tournament reminder
await client.Messaging.SendAsync("teammate",
    "Don't forget our team tournament starts in 30 minutes!");

// Example with error handling
try
{
    var success = await client.Messaging.SendAsync("username", "Hello!");
    if (success)
    {
        Console.WriteLine("Message sent successfully");
    }
}
catch (LichessException ex)
{
    Console.WriteLine($"Failed to send message: {ex.Message}");
}
```

---

## Rate Limits

The Lichess messaging API has rate limits to prevent spam. Be mindful when sending messages programmatically:

- Don't send too many messages in quick succession
- Respect user preferences (some users disable messages from strangers)
- Automated bulk messaging may result in account restrictions

---

## Common Use Cases

### Bot Tournament Notifications

```csharp
using var client = new LichessClient(token);

var participants = new[] { "player1", "player2", "player3" };
var message = "Reminder: Our weekly tournament starts in 15 minutes! https://lichess.org/tournament/xxx";

foreach (var participant in participants)
{
    try
    {
        await client.Messaging.SendAsync(participant, message);
        // Add delay to respect rate limits
        await Task.Delay(1000);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Could not message {participant}: {ex.Message}");
    }
}
```

### Post-Game Message

```csharp
using var client = new LichessClient(token);

// After a game ends, send a friendly message
async Task SendPostGameMessageAsync(string opponentUsername, string gameId)
{
    var message = $"Thanks for the game! Here's the analysis: https://lichess.org/{gameId}";
    await client.Messaging.SendAsync(opponentUsername, message);
}
```

---

## See Also

- [Users API](Users.md) - Get user profiles
- [Relations API](Relations.md) - Follow/block users
