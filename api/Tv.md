# TV API

Access Lichess TV channels and games.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.Tv`

---

## Methods

### GetCurrentGamesAsync

Get current TV games for all channels.

```csharp
Task<TvChannels> GetCurrentGamesAsync(CancellationToken cancellationToken = default)
```

**Example:**

```csharp
using var client = new LichessClient();

var channels = await client.Tv.GetCurrentGamesAsync();

Console.WriteLine($"Best: {channels.Best?.GameId} - {channels.Best?.User?.Name}");
Console.WriteLine($"Bullet: {channels.Bullet?.GameId} - {channels.Bullet?.User?.Name}");
Console.WriteLine($"Blitz: {channels.Blitz?.GameId} - {channels.Blitz?.User?.Name}");
Console.WriteLine($"Rapid: {channels.Rapid?.GameId} - {channels.Rapid?.User?.Name}");
Console.WriteLine($"Classical: {channels.Classical?.GameId} - {channels.Classical?.User?.Name}");
Console.WriteLine($"Chess960: {channels.Chess960?.GameId} - {channels.Chess960?.User?.Name}");
Console.WriteLine($"Bot: {channels.Bot?.GameId} - {channels.Bot?.User?.Name}");
```

---

### StreamCurrentGameAsync

Stream positions and moves of the current TV game in real-time.

```csharp
IAsyncEnumerable<TvFeedEvent> StreamCurrentGameAsync(CancellationToken cancellationToken = default)
```

**Returns:** Stream of `TvFeedEvent` with:
- `Type = "featured"` - New game started (contains full game info)
- `Type = "fen"` - Position update (contains FEN, last move, clocks)

**Example:**

```csharp
using var client = new LichessClient();
using var cts = new CancellationTokenSource();

await foreach (var evt in client.Tv.StreamCurrentGameAsync(cts.Token))
{
    if (evt.Type == "featured")
    {
        Console.WriteLine($"\nNew game: {evt.Data?.Id}");
        foreach (var player in evt.Data?.Players ?? [])
        {
            Console.WriteLine($"  {player.Color}: {player.User?.Name} ({player.Rating})");
        }
    }
    else if (evt.Type == "fen")
    {
        Console.WriteLine($"FEN: {evt.Data?.Fen}");
        Console.WriteLine($"Last move: {evt.Data?.LastMove}");
        Console.WriteLine($"White: {evt.Data?.WhiteClock}s, Black: {evt.Data?.BlackClock}s");
    }
}
```

---

### StreamChannelAsync

Stream positions and moves of a specific TV channel's current game.

```csharp
IAsyncEnumerable<TvFeedEvent> StreamChannelAsync(
    string channel,
    CancellationToken cancellationToken = default)
```

**Channels:** `bullet`, `blitz`, `rapid`, `classical`, `ultraBullet`, `chess960`, `crazyhouse`, `antichess`, `atomic`, `horde`, `kingOfTheHill`, `racingKings`, `threeCheck`, `bot`, `computer`

**Example:**

```csharp
using var client = new LichessClient();
using var cts = new CancellationTokenSource();

// Stream only blitz games
await foreach (var evt in client.Tv.StreamChannelAsync("blitz", cts.Token))
{
    if (evt.Type == "featured")
    {
        Console.WriteLine($"New blitz game: {evt.Data?.Id}");
    }
    else
    {
        Console.WriteLine($"Move: {evt.Data?.LastMove} | {evt.Data?.Fen}");
    }
}
```

---

### StreamChannelGamesAsync

Get the best ongoing games of a TV channel.

```csharp
IAsyncEnumerable<GameJson> StreamChannelGamesAsync(
    string channel,
    TvChannelGamesOptions? options = null,
    CancellationToken cancellationToken = default)
```

**TvChannelGamesOptions:**

| Property | Type | Description |
|----------|------|-------------|
| Count | int? | Number of games (1-30, default 10) |
| Moves | bool? | Include PGN moves |
| PgnInJson | bool? | Include full PGN in response |
| Tags | bool? | Include PGN tags |
| Clocks | bool? | Include clock times |
| Evals | bool? | Include analysis evaluations |
| Opening | bool? | Include opening info |

**Example:**

```csharp
using var client = new LichessClient();

var options = new TvChannelGamesOptions
{
    Count = 5,
    Moves = true,
    Opening = true
};

await foreach (var game in client.Tv.StreamChannelGamesAsync("blitz", options))
{
    Console.WriteLine($"Game: {game.Id}");
    Console.WriteLine($"  {game.Players?.White?.User?.Name} vs {game.Players?.Black?.User?.Name}");
    Console.WriteLine($"  Opening: {game.Opening?.Name}");
}
```

---

## See Also

- [Games API](Games.md) - Export and stream games
- [Streaming Guide](../guides/Streaming-Events.md) - Patterns for handling streams
