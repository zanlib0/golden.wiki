# tournament.js

tournament.js is the file where the entire tournament logic for Golden lives.

## Classes

### `Player`

Player is the basic class for a player in a tournament.

#### `constructor(obj Object)`

The constructor takes a single argument which is a player creation object from which all of the initial properties are derived. The object properties are as follows:

- `name (String)` - required, the player nick or actual name to be used throughout the tournament.
- `id (String)` - the UUID of the player to be used during serialisation, if empty it will be created.
- `corpfaction (String)` - the player's Corp faction, if empty becomes `undefined`.
- `corpid (String)` - the player's Corp identity, if empty becomes `undefined`.
- `runnerfaction (String)` - the player's Runner faction, if empty becomes `undefined`.
- `runnerid (String)` - the player's Runner identity, if empty becomes `undefined`.
- `points (Number)` - the Swiss (elimination round) points which the player has accumulated, if empty defaults to 0.
- `sos (Number)` - the player's strength of schedule, if empty defaults to 0.
- `esos (Number)` - the player's extended strength of schedule, if empty defaults to 0.
- `opponents (Array[Player])` - An array of `Player` objects representing the players the player has played in the Swiss rounds.  If empty, becomes an empty array.
- `bye (Boolean)` - stores whether the player has already received a bye during this tournament, if empty defaults to `false`.
- `superbye (Boolean)` - stores whether the player should receive a first round award bye, if empty defaults to `false`.
- `drop (Boolean)` - stores whether the player has dropped out of the tournament, if empty defaults to `false`.

#### `addPoints(points Number)`

Adds `points` Swiss round points to the player.

#### `calculateSos()`

Calculates the strength of schedule of the player and stores it in `this.sos`.

#### `calculateExtendedSos()`

Calculates the extended strength of schedule of the player and stores it in `this.esos`.

#### `awardBye()`

Gives the player a bye for the current round.

#### `drop()`

Drops the player from the tournament.

### `Match`

Match is the class representing a single match between two players.

#### `constructor(obj Object)`

The constructor takes a single argument which is a match creation object from which all of the initial properties are derived. The object properties are as follows:

- `player1 (Player)` - required, sets the first player of the match.
- `player2 (Player)` - required, sets the second player of the match.
- `table (Number)` - required, the table number on which the match will take place.
- `score1 (Number)` - score of the first player for the match, if empty will be set to 0.
- `score2 (Number)` - score of the second player for the match, if empty will be set to 0.
- `scored (Boolean)` - stores whether the match has already been scored, if empty will be set to `false`.

#### `outcome(pointsForFirst Number, pointsForSecond Number)`

Scores the match if it hasn't already been scored, the arguments note the number of points to award to each player.

### `Round`

Round is a class representing a number of matches which are currently in progress.

#### `constructor(playerArray Array[Player], matchesArray Array[Match])`

Note that only one of these arguments should be used. If `playerArray` is not falsey, it will award superbyes, if the number of players is odd it will award a single bye, it will pair up the remaining players and generate an array of `Match`es for each pair. If `playerArray` is undefined, it will just create a `Round` instance with the matches provided in the `matchesArray`.

### `Cut`

#### `constructor(players Array[Player])`

Create a top cut with the number of players provided. Note that this **has** to be a valid number of players to construct an elimination tree (that is, 4, 8, 16, 32 etc.), otherwise it might cause errors.

The constructor sets the property `this.bracket` to the generated bracket of a [Duel](https://www.npmjs.com/package/duel) double elimination tournament. It also gives each player from the `players` array a property `this.seed` which determines their seed in the tournament.

#### `roundUpper()`

Returns the matches awaiting scoring for the upper bracket.

#### `roundLower()`

Returns the matches awaiting scoring for the lower bracket.

#### `declareWinner(match Object, player Number)`

This method scores the `match` (usually returned from one of the two previous methods), giving the win to the `player` (the seed of the winner). There can be no ties.

## Functions

### `shuffle(a Array)`

Shuffles the specified array.

### `removeDropped(a Array[Player])`

Removes all the dropped players from the array.