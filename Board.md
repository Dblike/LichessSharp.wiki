# Board API

Play on Lichess with physical boards or third-party clients using a human account.

**Namespace:** `LichessSharp.Api.Contracts`
**Access:** `client.Board`
**Required Scope:** `board:play`

> **Note:** The Board API is for human accounts. For bot accounts with engine assistance, use the [Bot API](Bot.md) instead.

---

## Quick Start: Minimal Working Client

```csharp
using LichessSharp;
using LichessSharp.Api.Contracts;

var token = Environment.GetEnvironmentVariable("LICHESS_TOKEN")
    ?? throw new InvalidOperationException("Set LICHESS_TOKEN");

using var client = new LichessClient(token);
using var cts = new CancellationTokenSource();

Console.CancelKeyPress += (_, e) => { e.Cancel = true; cts.Cancel(); };

// Main event loop - listen for challenges and game starts
await foreach (var evt in client.Board.StreamEventsAsync(cts.Token))
{
    switch (evt.Type)
    {
        case "challenge":
            Console.WriteLine($"Challenge from {evt.Challenge?.Challenger?.Name}");
            // Accept challenges from friends only, for example
            await client.Challenges.AcceptAsync(evt.Challenge!.Id);
            break;

        case "gameStart":
            Console.WriteLine($"Game started: {evt.Game!.GameId}");
            // Handle the game in a background task
            _ = PlayGameAsync(client, evt.Game.GameId!, cts.Token);
            break;

        case "gameFinish":
            Console.WriteLine($"Game finished: {evt.Game?.Status?.Name}");
            break;
    }
}

async Task PlayGameAsync(ILichessClient client, string gameId, CancellationToken ct)
{
    string? myColor = null;

    await foreach (var evt in client.Board.StreamGameAsync(gameId, ct))
    {
        switch (evt)
        {
            case GameFullEvent full:
                // Determine our color
                var me = await client.Account.GetProfileAsync(ct);
                myColor = full.White?.Id == me.Id?.ToLower() ? "white" : "black";
                Console.WriteLine($"Playing as {myColor}");
                Console.WriteLine($"Opponent: {(myColor == "white" ? full.Black?.Name : full.White?.Name)}");

                // If it's our turn, wait for user input (physical board or UI)
                break;

            case GameStateEvent state:
                if (state.Status != "started") break;

                // Count moves to determine whose turn
                var moveCount = string.IsNullOrEmpty(state.Moves)
                    ? 0
                    : state.Moves.Split(' ').Length;
                var isWhiteTurn = moveCount % 2 == 0;
                var isMyTurn = (myColor == "white") == isWhiteTurn;

                if (isMyTurn)
                {
                    Console.WriteLine("Your turn! Enter move:");
                    // In a real app, get move from physical board or UI
                }
                break;

            case ChatLineEvent chat:
                Console.WriteLine($"[{chat.Room}] {chat.Username}: {chat.Text}");
                break;

            case OpponentGoneEvent gone when gone.ClaimWinInSeconds > 0:
                Console.WriteLine($"Opponent left. Can claim win in {gone.ClaimWinInSeconds}s");
                break;
        }
    }
}
```

---

## Streaming Events

### StreamEventsAsync

Stream incoming events for your account (game starts, challenges, etc.).

```csharp
IAsyncEnumerable<BoardAccountEvent> StreamEventsAsync(
    CancellationToken cancellationToken = default)
```

**Returns:** Stream of `BoardAccountEvent` with these event types:

| Type | Description | Properties Available |
|------|-------------|---------------------|
| `gameStart` | A game has started | `Game` - game info including `GameId` |
| `gameFinish` | A game has finished | `Game` - game info including winner |
| `challenge` | Incoming challenge | `Challenge` - challenger info, time control |
| `challengeCanceled` | Challenge was canceled | `Challenge` |
| `challengeDeclined` | Challenge was declined | `Challenge` |

**Example:**

```csharp
using var client = new LichessClient(token);
using var cts = new CancellationTokenSource();

await foreach (var evt in client.Board.StreamEventsAsync(cts.Token))
{
    Console.WriteLine($"Event: {evt.Type}");

    switch (evt.Type)
    {
        case "gameStart":
            Console.WriteLine($"Game started: {evt.Game?.GameId}");
            Console.WriteLine($"Opponent: {evt.Game?.Opponent?.Username}");
            Console.WriteLine($"My turn: {evt.Game?.IsMyTurn}");
            Console.WriteLine($"My color: {evt.Game?.Color}");
            Console.WriteLine($"Time left: {evt.Game?.SecondsLeft}s");
            break;

        case "challenge":
            Console.WriteLine($"Challenge from: {evt.Challenge?.Challenger?.Name}");
            Console.WriteLine($"Time control: {evt.Challenge?.TimeControl?.Show}");
            Console.WriteLine($"Variant: {evt.Challenge?.Variant?.Name}");
            // Accept or decline...
            break;

        case "gameFinish":
            Console.WriteLine($"Game ended: {evt.Game?.Status?.Name}");
            Console.WriteLine($"Winner: {evt.Game?.Winner ?? "draw"}");
            break;
    }
}
```

---

### StreamGameAsync

Stream the state of a game being played. **This is the core method for playing games.**

```csharp
IAsyncEnumerable<BoardGameEvent> StreamGameAsync(
    string gameId,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| gameId | string | The game ID (8 characters) |
| cancellationToken | CancellationToken | Cancellation token |

**Returns:** Stream of polymorphic `BoardGameEvent` objects. Use pattern matching to handle each type:

| Type | Class | When | Key Properties |
|------|-------|------|----------------|
| `gameFull` | `GameFullEvent` | First event - full game state | `White`, `Black`, `InitialFen`, `State`, `Clock` |
| `gameState` | `GameStateEvent` | After each move | `Moves`, `WhiteTime`, `BlackTime`, `Status` |
| `chatLine` | `ChatLineEvent` | Chat message | `Username`, `Text`, `Room` |
| `opponentGone` | `OpponentGoneEvent` | Opponent disconnected | `Gone`, `ClaimWinInSeconds` |

**Example - Pattern Matching (Recommended):**

```csharp
await foreach (var evt in client.Board.StreamGameAsync(gameId, cancellationToken))
{
    switch (evt)
    {
        case GameFullEvent full:
            // Game just started - initialize your board
            Console.WriteLine($"Game ID: {full.Id}");
            Console.WriteLine($"White: {full.White?.Name} ({full.White?.Rating})");
            Console.WriteLine($"Black: {full.Black?.Name} ({full.Black?.Rating})");
            Console.WriteLine($"Time Control: {full.Clock?.Initial / 60000}+{full.Clock?.Increment / 1000}");
            Console.WriteLine($"Initial FEN: {full.InitialFen ?? "startpos"}");
            Console.WriteLine($"Rated: {full.Rated}");

            // The State property contains the current game state
            if (full.State != null)
            {
                Console.WriteLine($"Moves so far: {full.State.Moves}");
            }
            break;

        case GameStateEvent state:
            // A move was made - update your board
            Console.WriteLine($"Moves: {state.Moves}");
            Console.WriteLine($"White time: {state.WhiteTime}ms");
            Console.WriteLine($"Black time: {state.BlackTime}ms");
            Console.WriteLine($"Status: {state.Status}");

            // Check for draw offers
            if (state.WhiteOfferingDraw == true)
                Console.WriteLine("White is offering a draw");
            if (state.BlackOfferingDraw == true)
                Console.WriteLine("Black is offering a draw");

            // Check for takeback proposals
            if (state.WhiteProposingTakeback == true)
                Console.WriteLine("White wants to take back a move");
            if (state.BlackProposingTakeback == true)
                Console.WriteLine("Black wants to take back a move");

            // Check if game ended
            if (state.Status != "started")
            {
                Console.WriteLine($"Game over! Winner: {state.Winner ?? "draw"}");
            }
            break;

        case ChatLineEvent chat:
            Console.WriteLine($"[{chat.Room}] {chat.Username}: {chat.Text}");
            break;

        case OpponentGoneEvent gone:
            Console.WriteLine($"Opponent gone: {gone.Gone}");
            if (gone.ClaimWinInSeconds.HasValue && gone.ClaimWinInSeconds > 0)
            {
                Console.WriteLine($"Can claim victory in {gone.ClaimWinInSeconds} seconds");
            }
            break;
    }
}
```

**Example - Filtering by Type:**

```csharp
// Only process game state updates
await foreach (var state in client.Board.StreamGameAsync(gameId)
    .OfType<GameStateEvent>())
{
    UpdateBoard(state.Moves);
}
```

---

## Finding Opponents

### SeekAsync

Create a public seek to find a random opponent.

```csharp
IAsyncEnumerable<SeekResult> SeekAsync(
    SeekOptions options,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| options | SeekOptions | Seek configuration |
| cancellationToken | CancellationToken | Cancellation token |

**SeekOptions Properties:**

| Property | Type | Description |
|----------|------|-------------|
| Rated | bool | Whether the game should be rated |
| Time | int | Initial time in minutes (0-180) |
| Increment | int | Increment in seconds (0-180) |
| Days | int? | Days per turn for correspondence (1, 2, 3, 5, 7, 10, or 14) |
| Variant | string? | Chess variant (default: "standard") |
| Color | ChallengeColor? | Color preference |
| RatingMin | int? | Minimum opponent rating |
| RatingMax | int? | Maximum opponent rating |

**Example:**

```csharp
// Seek a 5+3 blitz game
var options = new SeekOptions
{
    Rated = true,
    Time = 5,
    Increment = 3,
    RatingMin = 1500,
    RatingMax = 2000
};

Console.WriteLine("Seeking opponent...");

await foreach (var result in client.Board.SeekAsync(options, cts.Token))
{
    Console.WriteLine($"Game found: {result.Id}");
    // Start playing the game
    _ = PlayGameAsync(client, result.Id!, cts.Token);
}
```

**Example - Correspondence game:**

```csharp
var options = new SeekOptions
{
    Rated = true,
    Days = 3,  // 3 days per move
    Variant = "standard"
};

await foreach (var result in client.Board.SeekAsync(options))
{
    Console.WriteLine($"Correspondence game started: {result.Id}");
}
```

---

## Making Moves

### MakeMoveAsync

Make a move in a game.

```csharp
Task<bool> MakeMoveAsync(
    string gameId,
    string move,
    bool? offeringDraw = null,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| gameId | string | The game ID |
| move | string | Move in UCI format (e.g., "e2e4", "e7e8q" for promotion) |
| offeringDraw | bool? | `true` to offer/accept draw, `false` to decline, `null` to ignore |
| cancellationToken | CancellationToken | Cancellation token |

**Returns:** `true` if successful.

**Example:**

```csharp
// Simple move
await client.Board.MakeMoveAsync(gameId, "e2e4");

// Pawn promotion to queen
await client.Board.MakeMoveAsync(gameId, "e7e8q");

// Castling kingside
await client.Board.MakeMoveAsync(gameId, "e1g1");

// Make move and offer draw
await client.Board.MakeMoveAsync(gameId, "d4d5", offeringDraw: true);

// Make move and decline draw offer
await client.Board.MakeMoveAsync(gameId, "c2c4", offeringDraw: false);
```

---

## Chat

### WriteChatAsync

Write a message in the game chat.

```csharp
Task<bool> WriteChatAsync(
    string gameId,
    ChatRoom room,
    string text,
    CancellationToken cancellationToken = default)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| gameId | string | The game ID |
| room | ChatRoom | `ChatRoom.Player` or `ChatRoom.Spectator` |
| text | string | Message text |

**Example:**

```csharp
// Say hi to opponent
await client.Board.WriteChatAsync(gameId, ChatRoom.Player, "Good luck, have fun!");

// Message spectators
await client.Board.WriteChatAsync(gameId, ChatRoom.Spectator, "Thanks for watching!");
```

### GetChatAsync

Get the messages posted in the private player chat of a game (between the 2 players). For the public spectator chat, use [`Games.GetSpectatorChatAsync`](Games.md#getspectatorchatAsync).

```csharp
Task<IReadOnlyList<ChatMessage>> GetChatAsync(
    string gameId,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
var messages = await client.Board.GetChatAsync(gameId);
foreach (var msg in messages)
{
    Console.WriteLine($"{msg.User}: {msg.Text}");
}
```

---

## Game Control

### AbortAsync

Abort a game (only possible before both players have moved).

```csharp
Task<bool> AbortAsync(string gameId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
await client.Board.AbortAsync(gameId);
```

### ResignAsync

Resign a game.

```csharp
Task<bool> ResignAsync(string gameId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
await client.Board.ResignAsync(gameId);
```

### HandleDrawAsync

Offer, accept, or decline a draw.

```csharp
Task<bool> HandleDrawAsync(
    string gameId,
    bool accept,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
// Offer or accept a draw
await client.Board.HandleDrawAsync(gameId, accept: true);

// Decline a draw offer
await client.Board.HandleDrawAsync(gameId, accept: false);
```

### HandleTakebackAsync

Accept or decline a takeback proposal.

```csharp
Task<bool> HandleTakebackAsync(
    string gameId,
    bool accept,
    CancellationToken cancellationToken = default)
```

**Example:**

```csharp
// Accept takeback
await client.Board.HandleTakebackAsync(gameId, accept: true);

// Decline takeback
await client.Board.HandleTakebackAsync(gameId, accept: false);
```

### ClaimDrawAsync

Claim a draw by 50-move rule or threefold repetition.

```csharp
Task<bool> ClaimDrawAsync(string gameId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
// Claim draw when position repeats 3 times or 50 moves without capture/pawn move
await client.Board.ClaimDrawAsync(gameId);
```

### ClaimVictoryAsync

Claim victory when opponent has left the game.

```csharp
Task<bool> ClaimVictoryAsync(string gameId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
// When you receive OpponentGoneEvent with ClaimWinInSeconds > 0
await foreach (var evt in client.Board.StreamGameAsync(gameId))
{
    if (evt is OpponentGoneEvent { ClaimWinInSeconds: > 0 } gone)
    {
        // Wait for the timeout, then claim
        await Task.Delay(TimeSpan.FromSeconds(gone.ClaimWinInSeconds.Value + 1));
        await client.Board.ClaimVictoryAsync(gameId);
    }
}
```

### BerserkAsync

Go berserk on a tournament game (halve your clock for +1 point if you win).

```csharp
Task<bool> BerserkAsync(string gameId, CancellationToken cancellationToken = default)
```

**Example:**

```csharp
// In a tournament game, go berserk for extra points
await client.Board.BerserkAsync(gameId);
```

---

## Event Types Reference

### BoardAccountEvent

Event from `StreamEventsAsync()`.

| Property | Type | Description |
|----------|------|-------------|
| Type | string | Event type: `gameStart`, `gameFinish`, `challenge`, `challengeCanceled`, `challengeDeclined` |
| Game | BoardAccountGameInfo? | Game information (for game events) |
| Challenge | ChallengeJson? | Challenge information (for challenge events) |

### BoardAccountGameInfo

Game information in account events.

| Property | Type | Description |
|----------|------|-------------|
| FullId | string? | Full game ID (includes player color suffix) |
| GameId | string? | Game ID |
| Fen | string? | Current FEN position |
| Color | string? | Your color in the game |
| LastMove | string? | Last move in UCI format |
| IsMyTurn | bool | Whether it's your turn |
| SecondsLeft | int? | Seconds left on your clock |
| Opponent | BoardOpponent? | Opponent information |
| Status | BoardGameStatus? | Game status |
| Rated | bool | Whether the game is rated |
| TournamentId | string? | Tournament ID if applicable |
| SwissId | string? | Swiss tournament ID if applicable |

### GameFullEvent

First event from `StreamGameAsync()`, contains complete game information.

| Property | Type | Description |
|----------|------|-------------|
| Id | string? | Game ID |
| Variant | BoardVariant? | Variant info (standard, chess960, etc.) |
| Clock | BoardClock? | Clock settings (initial, increment) |
| Speed | string? | Game speed (bullet, blitz, rapid, classical) |
| Rated | bool | Whether the game is rated |
| White | BoardPlayer? | White player info |
| Black | BoardPlayer? | Black player info |
| InitialFen | string? | Starting position (null = standard) |
| State | GameStateEvent? | Current game state |
| TournamentId | string? | Tournament ID if in a tournament |
| SwissId | string? | Swiss ID if in a swiss tournament |
| DaysPerTurn | int? | Days per turn for correspondence |

### GameStateEvent

Move update from `StreamGameAsync()`.

| Property | Type | Description |
|----------|------|-------------|
| Moves | string? | All moves in UCI format, space-separated |
| WhiteTime | long? | White's remaining time (ms) |
| BlackTime | long? | Black's remaining time (ms) |
| WhiteIncrement | int? | White's increment (ms) |
| BlackIncrement | int? | Black's increment (ms) |
| Status | string? | Game status (`started`, `mate`, `resign`, `draw`, etc.) |
| Winner | string? | Winner color if game over (`white`, `black`, or null) |
| WhiteOfferingDraw | bool? | White is offering a draw |
| BlackOfferingDraw | bool? | Black is offering a draw |
| WhiteProposingTakeback | bool? | White is proposing a takeback |
| BlackProposingTakeback | bool? | Black is proposing a takeback |
| Rematch | string? | Rematch game ID if rematching |

### ChatLineEvent

Chat message from `StreamGameAsync()`.

| Property | Type | Description |
|----------|------|-------------|
| Room | string? | Chat room: `player` or `spectator` |
| Username | string? | Sender's username |
| Text | string? | Message text |

### OpponentGoneEvent

Opponent disconnection from `StreamGameAsync()`.

| Property | Type | Description |
|----------|------|-------------|
| Gone | bool | Whether opponent is currently disconnected |
| ClaimWinInSeconds | int? | Seconds until you can claim victory (-1 if not applicable) |

---

## Board API vs Bot API

| Feature | Board API | Bot API |
|---------|-----------|---------|
| Account type | Human accounts | Bot accounts only |
| Engine assistance | Not allowed | Required |
| Manual play | Allowed | Not allowed |
| Rated games | Yes | Yes |
| Use case | Physical boards, mobile apps | Automated chess engines |

---

## See Also

- [Bot API](Bot.md) - Similar API for bot accounts with engine assistance
- [Challenges API](Challenges.md) - Creating and accepting challenges
- [Streaming Guide](../guides/Streaming-Events.md) - Patterns for handling streaming events
