# Rule & Composition Vocabulary

Reference for Cardz `.cardz` game files: cards, board layout, rules, deals, and goals.

---

## Game files

A `.cardz` file is JSON. Open it (double-click it, or tap it in Files on the iPad), or use **Import…** in *Your games*, to add it
to Cardz. It holds either the game object itself or the export wrapper
`{ "schemaVersion": 1, "setup": { … } }`.

This complete four-column Klondike variant uses most of the vocabulary; each part is
explained below.

```json
{
  "name": "Pocket Patience",
  "description": "Build each suit up from Ace on the foundations. Columns build down in alternating colours, and only a King fills an empty column.",
  "depotOnly": true,
  "rules": {
    "foundation": { "seed": "Ace", "build": { "direction": "Up", "step": 1 }, "suit": "Same" },
    "column": { "seed": "King", "build": { "direction": "Down", "step": 1 }, "suit": "AlternateColor" }
  },
  "depots": [
    { "name": "stock", "type": "Stock", "col": 0, "row": 0,
      "draw": { "to": "waste", "count": 1, "recycle": true },
      "landFace": "Down", "ejectRule": "locked" },
    { "name": "waste", "type": "Waste", "col": 1, "row": 0,
      "acceptRule": "none", "ejectRule": "topOnly" },
    { "name": "foundation", "type": "Foundation", "col": 3, "row": 0, "repeat": 4,
      "acceptRule": "$foundation", "ejectRule": "locked" },
    { "name": "column", "type": "Tableau", "col": 0, "row": 1, "repeat": 4, "autoFlipTop": true,
      "acceptRule": "$column", "ejectRule": "faceUp" }
  ],
  "dealRules": [
    { "kind": "dealGroup", "to": "column", "faceDown": 2, "faceUp": 1 }
  ],
  "winCondition": { "kind": "allCardsIn", "depots": "Foundation" }
}
```

---

## JSON format

- Property names are camelCase; enum values are capitalized and spelled out
  (`"Tableau"`, `"AlternateColor"`, `"King"`). Both are read case-insensitively, but
  Cardz writes these forms.
- Deal steps and win/loss conditions name their variant in `kind` (both explained below).
- Omitted properties take the defaults listed below.
- Some fields accept a short form, noted with the field. Cardz exports the full form.

---

## Top-level properties

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | required | the game's name |
| `description` | string | — | player-facing rules in Markdown; not read by the engine |
| `text`, `translations` | object | — | user-facing text, in English and in other languages; see **Text and translations** below |
| `family` | string | — | exact-string grouping key, e.g. `"Klondike"` |
| `aliases` | list of strings | — | other names the game is known by, e.g. `["Demon", "Demon Patience"]`; found by search, not translated |
| `decks` | list of packs | one 52-card deck | the cards; see **Deck composition** below |
| `depots` | list of depots | required | the places that hold cards; see **Depots** below |
| `rules` | object | — | named rules that depots share; see **Depot rules** below |
| `dealRules`, `redealRules`, `redealWhen`, `maxRedeals` | | | the deal and redeals; see **Deal steps** below |
| `winCondition`, `lossCondition` | | | see **Win & loss conditions** below |
| `values` | object | pip value | what each card is worth to expressions; see **Values and scoring** below |
| `properties` | object | — | calculated values, used in expressions; see **Properties** below |
| `scoring` | object | — | how a deal is scored; see **Values and scoring** below |
| `state` | object | — | counters and flags the game keeps besides its cards; see **State** below |
| `readouts` | list of readouts | — | the state and properties the table shows; see **Readouts** below |
| `planner` | `true`, `false` or object | by how the game is written | whether Cardz's own player may play the game, and how it values a board; see **Teaching Cardz to play** below |
| `aids` | object | — | marks on the cards to help play this game; see **Card aids** below |
| `depotOnly` | bool | `false` | a card dropped on open table, not on a depot, bounces back. Usually on for ruled games. |
| `compoundMoves` | `Free`, `Staged` | `Free` | `Free` moves any valid run as a unit; `Staged` limits runs to `(1 + free cells) × 2^(empty columns)`, as in FreeCell |
| `shuffle` | `Cardz`, `Microsoft` | `Cardz` | how a deal number shuffles the cards: `Cardz` is Cardz's own shuffle; `Microsoft` is Windows FreeCell's |
| `tools` | `Unset`, `Free`, `None` | `Unset` | `None` hides the table modes, the free-handling tools (Fish, Grab, Order, Spread…) |
| `anchor` | `TopCenter`, `TopLeft` | `TopCenter` | where the board sits when it is smaller than the window |
| `fanOffsetFaceUp`, `fanOffsetFaceDown` | number | built-in | fan step in px for face-up / face-down cards; depots may override it |

Players can switch a game's rules off: every depot then accepts and releases cards
freely, `depotOnly` stops applying, and the table modes return.

---

## Deck composition

`decks` is a list of packs. Cardz expands each pack, combines them, then shuffles.

| Field | Type | Default | Notes |
|---|---|---|---|
| `suits` | `["Clubs","Diamonds","Hearts","Spades"]` | all four | narrow for single- or two-suit packs |
| `ranks` | `["Ace","Two"…"Ten","Jack","Queen","King"]` | Ace–King | drop entries for stripped decks |
| `count` | integer | `1` | identical copies of this pack |
| `jokers` | integer | `0` | jokers per copy. A joker has no rank or suit, so ruled depots refuse it unless they set `wildJoker` (see **`acceptRule`** below). |
| `to` | depot name | the stock | the depot this pack is shuffled into. |
| `back` | `1`, `2` | alternating | the card back every copy of this pack shows |

A pack holds `(suits × ranks + jokers) × count` cards; a game holds at most **208**.

- **Standard**: leave `decks` out, or write `[ {} ]` → 52. Two decks: `[ { "count": 2 } ]` → 104.
- **Spider 1-suit**: `[ { "suits": ["Spades"], "count": 8 } ]` → 104 spades.
- **Spider 2-suit**: `[ { "suits": ["Spades","Hearts"], "count": 4 } ]`.
- **Stripped 32-card** (7–Ace): `"ranks": ["Seven","Eight","Nine","Ten","Jack","Queen","King","Ace"]`.
- **A separated deck**: `[ { "ranks": ["Jack","Queen","King"], "to": "monsters", "back": 1 }, { "ranks": ["Ace", … ,"Ten"], "back": 1 } ]`
  puts the court cards on the `monsters` depot and the rest in the stock, each shuffled.

Copies alternate between two card backs. A pack that sets `back` shows that back on every copy.

---

## Depots

`depots` is a list of depot objects: the places that hold cards.

| Field | Values | Notes |
|---|---|---|
| `name` | string | unique id other fields use to refer to this depot |
| `label` | string | text written at the foot of the depot's slot |
| `type` | `Stock`, `Waste`, `Foundation`, `Tableau`, `Cell`, `Reserve`, `Hand`, `Layout` | required. Decks without a `to` start on a `Stock`. `Layout` is a rule-free spot for unruled tables. A `Hand` holds a player's cards: unless it says otherwise, its cards land face up and leave one at a time. |
| placement | `col`/`row` (grid, fractional) or `x`/`y` (px); `angle` (radians) | `x`/`y` win over `col`/`row` |
| `vw`, `vh` | number, 0 to 100; `vh` on a `repeat` also a list | a place on the screen, by viewport width (`vw`) and viewport height (`vh`): how far across (`vw`) or down (`vh`) the visible table the depot starts, in percent. Its `col`/`row` is the least it may be. On a `repeat`, `vh` places its first row, and the rows it wraps into follow; a list gives one per row: `[0, 60]` keeps the first row at its `row`, and starts the second 60 percent down. Ignored where `x`/`y` is set. |
| `scale` | number, 0.25 to 4 | the size of the depot's cards, as a multiple of the table's: `0.5` is a pile of half-size cards. Its `col`/`row` is where the smaller card's top-left corner sits, so it lines up with full-size piles in the same column. Every other distance on the depot takes its scale into account. Default 1. |
| `repeat` | integer | create N copies, named with 1-based suffixes (`column-1` … `column-7`), each one grid column right of the last |
| `perRow` | integer | with `repeat`, wrap the copies: this many to a row, each row one grid row below the last, numbered in reading order |
| `rowStep` | number | with `perRow`, put each wrapped row this many rows below the last, leaving room for the fans above. Default 1. |
| `perColumn` | integer | with `repeat`, instead of `perRow`: put the copies in columns, each copy one grid row below the last, and a new column to the right after this many. A row is then one place down every column: `vh` places the top of every column, and a list gives one value for each place down. |
| `portrait` | `{ "col", "row", "perRow", "rowStep", "perColumn", "vw", "vh", "angle", "scale", "fanOffsetFaceUp", "fanOffsetFaceDown" }` | the depot layout properties on a phone held upright: each field declared overrides the depot's field. A `perRow` or `perColumn` there replaces the depot's wrapping; with neither, a `repeat` wraps as it does on a wide screen. To turn off a depot's own `vw` or `vh`, use 0. |
| `offTable` | bool | keep the depot off the visible table, e.g. a stock that only deals |
| `fanDirection` | `None`, `Down`, `Up`, `Left`, `Right`, `Radial` | `None` is a squared pile; `Radial` is a held-hand arc. Default `Down` for a `Tableau`, `Radial` for a `Hand`, `None` otherwise. |
| `fanWindow` | integer | fan only the top N cards; ignored by `Radial` |
| `fanAnchor` | `Base`, `Center`, `Top` | which fan card stays on the depot's spot: bottom, middle or top. Default `Base`, or `Center` for `Radial`. |
| `fanOffsetFaceUp`, `fanOffsetFaceDown` | number | this depot's fan step in px; defaults to the top-level value |
| `looseOrder` | bool | a drag reorders cards along the fan, and a pickup takes only the selected card. For hands and fanned reserves. Default `true` for a `Hand`, `false` otherwise. |

---

## Depot patterns

Some fields name a set of depots: `acceptFrom`, `autoSend`, `autoRefill`, and the
`depots` of win/loss conditions (all below). A pattern is either `{ "ofType": "Foundation" }`
(every depot of that type) or `{ "names": ["reserve"] }` (the named depots); set exactly
one. Either may be written bare: `"Foundation"` or `["reserve"]`.

---

## Depot rules

Besides its layout, a depot says how it handles cards, what may land on it
(`acceptRule`), what may leave it (`ejectRule`), what a tap does (`draw`) and what moves
by itself (`autoSend`, `autoRefill`). An `acceptRule` or `ejectRule` may be written
`"$name"` to use a rule from the top-level `rules`.

### Card handling

| Field | Values | Meaning |
|---|---|---|
| `landFace` | `Up`, `Down`, `Keep` | dropped cards land this side up; `Keep` leaves them as they arrived. Default `Up` for a `Hand`, `Keep` otherwise. |
| `landUnder` | bool | dropped cards go beneath the pile |
| `autoFlipTop` | bool | turn the new top card face-up after a card leaves |
| `uncoveredBy` | list of names | the top card can't be picked up until these depots are empty; a single name may be a string |
| `uncoveredByAny` | bool | one listed depot being empty is enough |
| `autoFlipUncovered` | bool | turn the top card face-up once `uncoveredBy` frees it |

### `acceptRule` — what may land

`acceptRule` is `"any"` or omitted (no restriction), `"none"` (reject all drops),
`"emptyOnly"` (only into an empty depot), or an object with the fields below, all of
which must pass. Fields shown without a type are `true`/`false`.

| Field | Meaning |
|---|---|
| `rejectsAll` | never a drop target |
| `emptyOnly` | accept only into an empty depot |
| `single` | reject piles of more than one card |
| `minCount` (integer) | reject piles smaller than N, e.g. `13` for a Spider foundation. A depot with `minCount` checks the pile's own order against its `build` and `suit`, even when the cards come from an any-order unit |
| `acceptFrom` (depot pattern) | accept only from matching depots |
| `seed` (rank) | a drop onto an empty depot must start with this rank. The depot shows that rank in its slot. |
| `seed` (rule expression) | the deal or the play sets the seed: see **A seed the game decides** below |
| `seedNone` | reject drops while empty |
| `rankIs` (rank) | accept only this rank, empty or not; every card of a dropped pile must match |
| `build` | rank relation to the top card; see **Build and suit rules** below |
| `suit` | suit relation to the top card; see **Build and suit rules** below |
| `follow` | match the top card's rank **or** suit; no effect while empty |
| `wildRank` (rank) | this rank lands on any top card, ignoring `rankIs`, `build`, `suit` and `follow`; other checks still apply |
| `wildJoker` | jokers are wild, like `wildRank` |
| `wildDeclares` | what may follow a wild card left on top: `none` (default) follows it as printed, so only another wild follows a joker; `suit` follows a suit the player calls; `free` takes any card; `transparent` reads the wild as the card the pile needed. `true` means `"suit"`. |
| `allowFaceDown` | accept face-down drops; they skip the checks on what the card is (`seed`, `rankIs`, `build`, `suit`, `follow`) |
| `when`, `reason` | an expression the drop must also satisfy, and the reason text if it fails; see **Rule expressions** below |
| `checks` | more expressions the drop must satisfy, each with its own reason; see **Checks** below |
| `swap` | `true`, or an expression for a card already on the depot that the arriving card swaps with; see **Swapping a card** below |

### A seed the game decides

A `seed` may be an expression that gives a rank, for a game whose deal or play decides
where its piles start. It is read when the opening deal ends and, until it gives a rank,
again after each move. Once it gives one, it is not read again: from then on the seed is
that rank, as if the rank had been written, whatever becomes of the card it was read from,
and the slot shows it. Undoing the move that set it unsets it, and the expression is read
again after each move until it gives a rank once more.

- Canfield's foundations read the card its deal puts on the first of them:
  `"seed": "bottom(found).rank"`.
- Terrace's foundations read the first card on any of them, so the base the player
  chooses seeds all eight: `"seed": "bottom(first(Foundation, !empty(it))).rank"`.

Until the expression gives a rank, the seed asks nothing, and the rest of the rule decides
what lands. A rank's name, such as `"Ace"`, is a rank, not an expression.

### Checks

`checks` is a list of conditions, each an object with a `when` and a `reason`, for a rule
whose refusals need different words. Every check must hold, and they are judged in order,
after the rule's own `when`. The first that fails gives its `reason`. Terrace's foundations
have two:

```
"checks": [
  { "when": "chosen || source != terrace", "reason": "Choose the base from the valley" },
  { "when": "count(depot) < 13", "reason": "A foundation holds thirteen cards" }
]
```

Here `chosen` is a property of the game (see **Properties** below), whether any foundation
holds a card yet.

### Swapping a card

`swap` is used to exchange places between a dropped card and a card on the depot.

**`"swap": true`** picks the wild card standing in for the dropped card. It needs wild
cards (`wildJoker` or `wildRank`) set as `"transparent"`. A Klondike with Jokers foundation
looks like this:

```
"acceptRule": { "seed": "A", "buildUp": true, "suit": "same",
                "wildJoker": true, "wildDeclares": "transparent", "swap": true }
```

On A♠, Joker, 3♠, the Joker stands for the 2♠, so a 2♠ dropped on the foundation takes its
place, and the Joker goes back where the 2♠ came from.

**An expression** can also be used to pick a card on the depot.

Either way:

- `swap` only works with a single face-up card dropped from another depot (one that
  `acceptFrom`, if set, allows).
- The picked card goes to the dropped card's depot regardless of that depot's own `acceptRule`,
  as a trigger's move does.

### Build and suit rules

`build` and `suit` compare a card with the one it lands on. `acceptRule` uses them, and
so does an eject `Run` unit (below).

- **`build`**: `direction` is `Up`, `Down` or `Either`. `step` is 0–12,
  default 1 (0 matches equal ranks). `wrap` builds through King↔Ace. Cards that pair
  by a total, as in Pyramid, use an expression instead (see "Rule expressions").
- A `step` counts the ranks the deck holds, not all thirteen. On a piquet pack
  (`"ranks": ["Ace","Seven","Eight","Nine","Ten","Jack","Queen","King"]`) a Seven builds
  up on an Ace, and `wrap` goes from King to Ace after eight ranks.
- **`suit`**: `Any` (default), `Same`, `AlternateColor` or `SameColor`.

### `ejectRule` — what may leave

`ejectRule` decides what the player may pick up from this depot. It has two parts:

- **`gate`**: which card may be picked up. `Any` (default): any card. `FaceUp`: any
  face-up card. `TopOnly`: only the top card. `Locked`: nothing. A rule that is only a
  gate may be written as its name: `"any"`, `"faceUp"`, `"topOnly"`, `"locked"`.
- **`unit`**: which cards leave with it.
  - Omitted: the picked card and every card above it. The receiving depot's
    `acceptRule` checks the whole group, each card against the one beneath it.
  - `Single`: only the picked card; the cards above it stay.
  - `Any`: the picked card and every card above it, in any order.
  - `Run`: the picked card and every card above it, if they follow the unit's own
    `build` and, optionally, `suit`.
  - `Pile`: the whole pile, whichever card is picked, as in Accordion.

  Write it `{ "kind": "Run", "build": …, "suit": … }`. `"single"`, `"any"` and `"pile"` may
  be written bare, and `{}` means `Any`.

A declared `unit` vouches for the group, so the receiving depot's `acceptRule` checks
only the group's bottom card. A foundation fed by an `Any` unit should therefore set
`single: true`, or it will take an unordered pile, unless it takes whole runs with
`minCount`, which checks the pile's own order.

### `draw` — tapping a stock

`draw` makes a depot a stock the player taps. Drawn cards skip the target's
`acceptRule`. A depot with `draw` takes no drops; make its eject `"locked"` so cards
leave only by tapping.

- `to`: the depot drawn cards land on, face-up.
- `count`: cards per tap, default 1; a short stock draws what is left.
- `recycle`: tapping the empty stock brings the whole `to` pile back, reversed and face-down.
- `maxRecycles`: how many recycles are allowed; omitted means unlimited, `0` none.

### `autoSend` and `autoRefill` — automatic moves

Both take a depot pattern. An automatic move is one you could make by hand: the source's
`ejectRule` decides what lifts, the target's `acceptRule` what lands.

- `autoSend`: move this depot's largest legal top group to the first matching depot that
  accepts it.
- `autoRefill`: while this depot is empty, move one card into it from the first matching
  depot that releases one.

They run whenever cards land, including draws and redeals (below), and cascade until the
board settles; one undo takes back the lot. The opening deal does not trigger them.

Give the target a strict rule: `autoSend` onto a depot that accepts anything empties its
source, and two depots refilling from each other loop until the cascade limit.

---

## Deal steps

`dealRules` is the opening deal: a list of steps run in order. Without it, every card
starts in the stock. `redealRules` is a second list the player runs during play by
tapping the stock it deals from; each run deals from what is left there.

| `kind` | Fields | Meaning |
|---|---|---|
| `dealGroup` | `to`, `faceDown`, `faceUp`, `roundRobin`, `from`, `when` | deal `faceDown` then `faceUp` cards to each `to` depot. `roundRobin: true` deals one per depot per pass; otherwise each depot is filled before the next. `to` may be a single name, and the name of a repeated depot (`column`) means all its copies in order; `from` defaults to the first stock. Stops when the stock runs out. |
| `move` | `from`, `to` | move one card, keeping its face |
| `flipTop` | `depot` | turn the depot's top card face-up |
| `place` | `rank`, `suit`, `to`, `joker`, `when` | pull the first matching card out of the stock and place it face-up. Needs `rank` and `suit`, or `joker: true`, or `when`: a rule expression that picks the card. |
| `gather` | `from`, `to`, `when` | move every card from the `from` depots onto `to`, face-down; a repeated depot's name in `from` means all its copies. Each pile is turned over. A redeal that gathers into a stock is tapped from that stock once it is empty, like a recycle. |
| `shuffle` | `depot` | randomly reorder the depot's cards |
| `compact` | `group`, `from` | in a trigger or action only: close up a repeated depot's gaps. Each copy's pile slides down to the lowest empty copy, keeping its order and faces; with `from`, each copy left empty then takes one card from its top, face-up. `group` is the copies' shared name (`cell` for `cell-1` …). |
| `each` | `depots`, `while`, `do` | run the steps in `do` for each of `depots` in turn, as a trigger runs its steps; see **Rearranging the deal** below. `depots` may be a single name, and a repeated depot's name means all its copies. |

A `dealGroup` or a `gather` may add `when`, a rule expression (see **Rule expressions**
below) that keeps only the depots it holds for: the deal skips the other `to` depots, and
the gather leaves the other `from` depots where they are. In the expression, `depot` names
each one in turn, and every depot is judged before the step moves a card. Gaps deals the
Aces out with one, then takes them away with
`{ "kind": "gather", "from": ["cell"], "to": "aces", "when": "top(depot).rank == Ace" }`.

### Rearranging the deal

A game sometimes changes its deal once the cards are out: Baker's Dozen moves each King to
the bottom of its column, since a King can never move and would trap what lies under it.
An `each` step does this, in `dealRules` or `redealRules`:

```
{ "kind": "each", "depots": "tab", "while": "depot.loose.rank == King",
  "do": [ { "kind": "move", "from": "@self", "to": "@self", "skip": "count(above(depot, depot.loose))", "under": true },
          { "kind": "move", "from": "@self", "to": "@self", "skip": "count(depot) - depot.sunk", "count": "depot.sunk - 1", "under": true } ] }
```

Here `loose` is a depot property naming a column's lowest King with a card that isn't a King
beneath it, and `sunk` counts the Kings with only Kings beneath them (see **Depot
properties** below). The first move sends the loose King beneath everything; the second
sends the Kings already sunk back beneath it, so the Kings keep the order they were dealt in.

- For each depot, the steps in `do` run with `depot` and `@self` naming it, as in a
  trigger. They run all at once, not card by card, so a `move` may use `count`, `skip` and
  `under`, which the deal's own moves may not. An `each` whose steps are all `place`s
  is the exception: in a deal, its cards are dealt one at a time, as any `place` deals.
- With `while`, the steps repeat for that depot while the condition holds, so a column with
  several Kings sinks them all. Without it, they run once per depot.
- It belongs to the deal, so nothing changes during play. It can also be used in a trigger
  or an action.

`redealWhen` is a condition that must hold for a redeal to run, written like
`winCondition` (see **Win & loss conditions** below). Written as an `expr`, it can take a
`reason`: the message a player sees when a tap on the stock is refused. Without one, the
player reads that the rules don't allow a deal yet. Spider deals a row only while every
column holds a card:

```
"redealWhen": { "kind": "expr", "when": "all(Tableau, !empty(it))",
  "reason": "Deal a row only when no column is empty" }
```

`maxRedeals` caps the redeals after the opening deal: omitted means unlimited, `0` none.
Every run counts once, even a short one, and all the stocks a redeal deals from share
the cap.

Any expression can read `redeals`, the number of redeals run so far, whether or not the
game caps them. It is 0 until the first redeal, and a redeal's own steps already count
it. A game whose second pass plays differently from its first asks `redeals > 0`, for
instance in an accept rule's `when`.

---

## Win & loss conditions

`winCondition` and `lossCondition` describe the board that ends the game. Cardz checks
them after each move and declares a win or a loss as soon as one holds. Both are
optional: leave one out and the game never ends that way.

Fields named `depots` take a depot pattern.

**`winCondition`**:

- `allCardsIn` (`depots`): every card is on a matching depot.
- `allCardsFaceUp`: every card is face-up.
- `depotsEmpty` (`depots`): every matching depot is empty.
- `allOf` / `anyOf` (`of`): all / any of the listed conditions.
- `expr` (`when`): the rule expression holds; see **Rule expressions** below.

**`lossCondition`**:

- `noLegalMoves`: no card can move and no tap does anything. Needs `depotOnly`. A
  `landUnder` move counts only if it reveals a card. Suits games that really run out of
  moves; with unlimited recycles or easy shuttling it rarely fires.
- `expr` (`when`): the game is lost as soon as the rule expression holds. Unlike
  `noLegalMoves` it doesn't need `depotOnly`.

---

## Rule expressions

A rule expression is a condition written as text, which Cardz checks against the board.
It can only read the board, never change it, and it always gives an answer.

| Where | What it decides | What it can name |
|---|---|---|
| `acceptRule.when` | whether a drop lands. Checked after the depot's other accept fields, so it can only narrow what the depot takes. Add `reason` for the message a refused player sees. | `card` (the bottom card of the arriving pile), `pile` (all of it), `depot` (where it would land), `source` (where it came from), `top` (the depot's top card) |
| `acceptRule.swap`, when not `true` | which card already on the depot a dropped card swaps with: a card, or nothing | the same as `when` |
| `acceptRule.seed`, when not a rank | the rank an empty depot starts with: a rank, read when the opening deal ends and after each move until it gives one | `depot` (the depot the rule is on) |
| `draw.when` | whether tapping the stock does anything, recycles included | the depots |
| a deal step's `when` | whether a `dealGroup` deals to a depot, or a `gather` takes from it | `depot` (the one tested) |
| a `place`'s `when` | which stock card the step pulls | `card` (the stock card asked about, read as if face-up) |
| win, loss and `redealWhen` with `"kind": "expr"` | whether the condition holds | the depots |

This game uses some of them:

```json
{
  "name": "Climb to Ten",
  "description": "Draw three cards at a time, and play them all before drawing again. A tower takes a higher card than its top, or a card that makes ten with it. Discard what you can't play. Five discards lose; play out the deck with fewer to win.",
  "depotOnly": true,
  "decks": [ { "ranks": ["Ace","Two","Three","Four","Five","Six","Seven","Eight","Nine","Ten"] } ],
  "depots": [
    { "name": "stock", "type": "Stock", "col": 0, "row": 0,
      "draw": { "to": "hand", "count": 3, "when": "empty(hand)" },
      "landFace": "Down", "acceptRule": "none", "ejectRule": "locked" },
    { "name": "hand", "type": "Waste", "col": 1, "row": 0, "fanDirection": "Right", "looseOrder": true,
      "acceptRule": "none", "ejectRule": { "gate": "Any", "unit": "Single" } },
    { "name": "tower", "type": "Foundation", "col": 0, "row": 1, "repeat": 3,
      "acceptRule": { "single": true, "acceptFrom": ["hand"],
        "when": "empty(depot) || card.value > top.value || card.value + top.value == 10",
        "reason": "Climb higher, or make ten with the top card" },
      "ejectRule": "locked" },
    { "name": "discard", "type": "Reserve", "col": 4, "row": 0, "fanDirection": "Down",
      "acceptRule": { "single": true, "acceptFrom": ["hand"] }, "ejectRule": "locked" }
  ],
  "winCondition": { "kind": "expr", "when": "empty(stock) && empty(hand) && count(discard) < 5" },
  "lossCondition": { "kind": "expr", "when": "count(discard) >= 5" }
}
```

### Values

Every part of an expression resolves to a value: a literal number, a word like `Hearts`,
a depot's name, or what a function returns. Each value is of one kind: numbers can be added,
cards have properties, lists can be counted. The kinds are:

- **Numbers** (`7`), **conditions** (`true`, `false`), **cards**, **lists of cards**,
  **depots** and **lists of depots**.
- **Ranks** (`Ace` … `King`), **suits** (`Clubs` … `Spades`) and **colours** (`Red`,
  `Black`), written capitalised.
- A **depot type** (`Tableau`) means every depot of that type. The name of a repeated depot
  (`tower` for `tower-1` … `tower-3`) means all its copies.
- **A depot name** means that depot. Names can't contain `-`, so a depot can also be written
  `depot("tower-2")`.
- Wherever cards are wanted, a depot stands for the cards on it, bottom first, and a list
  of depots stands for all their cards.

### Operators

Operators join values into a larger expression, much as in a spreadsheet formula: arithmetic
for numbers, comparisons for conditions, and `&&`, `||` and `!` combine conditions.
The whole expression must end up as a condition, except where a number is expected,
as in a `move`'s `count` or a game's `scoring`, or a rank, as in a seed the game decides.

`||` (or), `&&` (and), `!` (not), `==`, `!=`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, `%`, and
parentheses. `&&` binds tighter than `||`, and `%` binds like `*`. `%` is the remainder, never
negative for a positive divisor, so `(top.value - card.value) % 13` counts round the corner
from King to Ace; anything `% 0` is 0. Only numbers and ranks can be ordered, and
comparisons don't chain. `let name = …; rest` names a part so the rest can use it:
`let monster = base(depot); monster.value >= 11`.

### Card properties and functions

A card has the properties `rank`, `suit`, `color`, `value` (Ace 1 … King 13, a joker 0,
unless the game's `values` change it), `faceUp` and `joker`.

There are also the following functions:

| Function | Result |
|---|---|
| `count(x)` | how many cards, or how many depots |
| `count(list, condition)` | how many items satisfy the condition |
| `all(list, condition)`, `any(list, condition)` | whether every item, or some item, does |
| `min(a, b)`, `max(a, b)` | the smaller or larger of two numbers |
| `min(list, expression)`, `max(list, expression)` | the smallest or largest number the expression gives for an item; 0 for none |
| `empty(x)` | whether there are no cards |
| `sum(cards)` | the cards' values added up |
| `sum(list, expression)` | the numbers the expression gives for each item, added up; 0 for none |
| `value(card)` | the same as `card.value` |
| `top(cards)`, `bottom(cards)` | the last or first card |
| `base(cards)` | the first card of the face-up run on top |
| `above(cards, card)` | the cards after that card |
| `faceUp(cards)`, `faceDown(cards)` | only the face-up, or only the face-down, cards |
| `depot("name")` | the depot of that name |
| `first(list, condition)`, `last(list, condition)` | the first or last item that satisfies the condition, or nothing |
| `index(depot)` | a copy's number: 3 for `cell-3`, and 0 for a depot that isn't a copy |
| `neighbour(depot, k)` | the copy `k` places after or before the depot: `neighbour(depot("cell-3"), 1)` is `cell-4` |
| `adjacent(a, b)` | whether two depots touch on the grid, diagonals included. A depot placed with `x`/`y` touches nothing. |
| `coveredBy(depot)` | the depots its `uncoveredBy` names, the ones lying over it. |
| `cameFrom(depot)` | the depot its top card was last moved from. |
| `step(rank, k)` | the rank `k` steps above it, or below it for a negative `k`, going round from King to Ace: `step(King, 1)` is `Ace`. It counts the ranks the deck holds, as a build does: on a piquet pack `step(Seven, -1)` is `Ace`. |
| `if(condition, a, b)` | Short-circuiting conditional expression. `a` and `b` must be of the same kind: `if(empty(depot), 0, top(depot).value)`. |

The functions that iterate over a list (`count`, `all`, `any`, `first`, `last`, `min`, `max`, `sum`)
work out their second argument once for each item, calling the item `it`. That argument is an
expression: a condition for `count`, `all`, `any`, `first` and `last`, a number for `min`, `max` and
`sum`. So `sum(column, top(it).value)` adds up the columns' top cards.
A repeated depot's name lists its copies in order, so `first(cell, empty(it))` is the
lowest-numbered empty cell, and `last(cell, empty(it))` the highest. A depot lists its cards
from the bottom up, so `last(c in depot, c.rank == King)` is the topmost King.
To ask about two lists at once, name the items instead: `c in discard` in place of the list.
`any(c in discard, count(d in discard, d.rank == c.rank) >= 4)` is true once four cards of
one rank are in the discard.

### Properties

Reusable custom properties can be defined once under `properties`. A property is an
expression, worked out each time it is read. One about a depot calls that depot `it`, and
expressions read it like a card's property: `depot.column`, `d.inPlace`. For example, Gaps
defines these properties:

```
"properties": {
  "column": "(index(it) - 1) % 13",
  "lead": "neighbour(it, 0 - it.column)",
  "fits": "top(it).value == it.column + 2 && top(it).suit == top(it.lead).suit",
  "inPlace": "all(k in cell, index(k) < index(it.lead) || index(k) > index(it) || k.fits)"
}
```

Here `column` counts a cell's place in its row of thirteen from 0, `lead` is the row's
first cell, `fits` determines if the cell holds the card wanted by its column in the row's suit,
and `inPlace` checks if the row fits from its first cell up to this one. The game's rules then read
`"when": "!depot.inPlace"` and `"value": "count(d in cell, d.inPlace)"`.

- A property may use only the properties listed **before** it, never itself or a later one.
  Order them so each builds on the ones above.
- Inside a property about a depot, a function that iterates over a list must name its item
  (`all(k in cell, …)`), since `it` is already the property's depot.
- A property's name can't be one a rule already uses: a card's property (`value`, `suit`…),
  a function, a word like `Hearts` or `Tableau`, or a depot's name.

A property that never reads `it` (a depot) is about the whole board, and expressions refer
to it by its name alone: `"left": "2 - redeals"` is used as `left`. An `it` used in an iterator
doesn't count as a depot property, so `"open": "count(cell, empty(it))"` is about the board too.
Such a property may read the game's state (see **State** below).

A property may also be written in full, with its expression as its `value`:
`"total": { "value": "sum(it)", "type": "counter", "min": 0, "max": 21 }`. `type` is
`counter`, a whole number; or `flag`, true or false; and is checked against the expression;
left out, the property is what its `value` gives, which may also be a card or a depot. The
number reads as no less than `min` and no more than `max`.

### What an expression can't see

An expression always gives an answer. Where a value is missing or hidden, it reads as blank
rather than causing an error. An empty pile or a face-down card never breaks a rule, but it
may not give the answer you expect, so check for it with `empty` or `faceUp`
where that matters:

- **No card** is an answer, not an error: `top` of an empty pile is no card. Its `faceUp`
  and `joker` are false, its `value` is 0, and it has no rank, suit or colour. A comparison
  with something it lacks is false, and `!=` is true. So `top.suit == Hearts` on an empty
  depot is simply false.
- **No depot** is an answer too: `neighbour` past the end of a row, or a `first` that finds
  nothing. It holds no cards, so it is also `empty`.
- **Face-down cards are counted but not read**: they have no rank, suit or colour and are
  worth 0. A rule can't look at the stock's order.
- **State**: the entries a game keeps in its `state` are available (see **State** below).

A game that uses expressions, triggers or actions offers no hints and can't be auto-played,
and the buttons are hidden, unless it opts in with `planner` (see **Teaching Cardz to
play** below).

Cardz checks every expression when a game is imported or played from the editor. A misspelt
name, a property a card doesn't have, or a suit compared with a number are errors, and are
indicated as such. An expression may be at most 2000 characters long.

---

## Triggers and actions

Expressions decide whether something may happen. **Triggers** and **actions** make things
happen. Both are a condition and a list of steps, declared on a depot:

- **`triggers`**: `[{ "when": …, "do": [steps] }]`. Whenever cards land anywhere, each
  trigger whose `when` holds runs its steps, until the board settles. Triggers rest while
  the rules are off, and don't fire during the opening deal or on undo.
- **`actions`**: `[{ "name": …, "when": …, "do": [steps] }]`. Tapping the depot performs the
  first action whose `when` holds (no `when` means always). While an action is available the
  depot works like a stock: pressing its cards acts instead of picking them up. A draw on the
  same depot comes first.

The steps are deal steps (see **Deal steps** above). In a step, `@self` names the depot the
trigger or action is on. Conditions see that depot as `depot`. A step's depot may also be an
expression, read when the step runs: `neighbour(depot, 1)` is the next copy along, and
`first(cell, empty(it))` the first empty cell. Extra step fields that can be used on a `move`:

- `count`: how many cards move together, keeping their order and faces. It
  is a number or an expression, read when the step runs.
- `under`: the cards go beneath the target's cards instead of on top. A move
  from a depot to itself with `under` cycles it.
- `skip`: how many top cards stay where they are; the cards that move are
  taken from under them. It is a number or an expression, read when the step runs.
  `"skip": 1` lifts the card under the top one; `"skip": 3` with
  `"count": "count(depot) - 3"` trims a pile to its top three cards from the bottom.

The following game is played entirely through one depot, the loop. Its two actions take turns:
`look` turns the top card up, and `travel` uses that card's value as a `count`, cycling that many
cards to the bottom with `under`. A trigger watches for an Ace on top and moves it to `aces`.
Moving the Ace away also makes the trigger's `when` false, so it stops firing.

```json
{
  "name": "Round the Loop",
  "description": "Tap the loop to turn its top card up, or to travel: a face-up card sends that many cards from the top of the loop to the bottom. An Ace that comes to the top is taken. Take all four.",
  "depotOnly": true,
  "decks": [ { "ranks": ["Ace","Two","Three","Four","Five"], "to": "loop" } ],
  "depots": [
    { "name": "loop", "type": "Reserve", "col": 0, "row": 0,
      "acceptRule": "none", "ejectRule": "locked",
      "actions": [
        { "name": "look", "when": "!empty(depot) && !top(depot).faceUp",
          "do": [ { "kind": "flipTop", "depot": "@self" } ] },
        { "name": "travel", "when": "!empty(depot) && top(depot).faceUp",
          "do": [ { "kind": "move", "from": "@self", "to": "@self", "count": "top(depot).value", "under": true } ] }
      ],
      "triggers": [
        { "when": "!empty(depot) && top(depot).faceUp && top(depot).rank == Ace",
          "do": [ { "kind": "move", "from": "@self", "to": "aces" } ] }
      ] },
    { "name": "aces", "type": "Foundation", "col": 2, "row": 0,
      "acceptRule": "none", "ejectRule": "locked" }
  ],
  "winCondition": { "kind": "expr", "when": "count(aces) == 4" }
}
```

---

## State

Some games need something the cards don't show: health, coins, an allowance that can be
used once. **`state`** names what the game keeps. Each entry is a **counter** or a **flag**,
which begins at its `start` and changes only when a `set` step changes it:
`"health": { "type": "counter", "start": 20, "min": 0, "max": 20 }`,
`"pardon": { "type": "flag", "start": true }`. What the game can work out from the board
instead, like how many redeals are left, is a property (see **Properties** above).

| Field | Default | Meaning |
|---|---|---|
| `type` | read off `start` | `counter`, a whole number, or `flag`, true or false. Left out, an entry whose `start` is `true` or `false` is a flag and any other is a counter |
| `start` | `0`, or `false` for a flag | what the entry is when a deal begins |
| `min` | no floor | the least a counter can be |
| `max` | no ceiling | the most a counter can be |

An entry has two short forms. A number is a counter's `start` (`"purse": 60`), and `true` or
`false` a flag's (`"pardon": true`).

- Every expression reads an entry by its name, like `redeals`. A counter reads as a number,
  `health > 0` or `card.value <= purse`, and a flag as a condition, `pardon` or `!pardon`.
- A **`set`** step changes an entry: `{ "kind": "set", "name": "health", "to": "health - 3" }`.
  `to` is an expression read when the step runs.
- A `set` step is valid wherever a deal step is: in a trigger, an action, an `each`, the deal or
  a redeal. In the deal or a redeal it reads the whole board, with no `depot`.
- Use readouts to show an entry on the table (see **Readouts** below).

In the following game each discard costs 3 from a purse of 60. The trigger fires while more cards
lie on the discard than have been paid for, and counts each one in `paid` as it charges for it. A
readout shows the purse under the discard; `paid` is bookkeeping, and stays off the table.

```json
{
  "name": "Toll Road",
  "description": "Tap the stock to turn up a card, then play it to a pile or discard it. A pile takes a card higher than its top card. Each discard costs 3 from your purse of 60. Play out the deck before the purse is empty.",
  "depotOnly": true,
  "decks": [ { "ranks": ["Ace","Two","Three","Four","Five","Six","Seven","Eight","Nine","Ten"] } ],
  "depots": [
    { "name": "stock", "type": "Stock", "col": 0, "row": 0,
      "draw": { "to": "hand", "count": 1, "when": "empty(hand)" },
      "landFace": "Down", "acceptRule": "none", "ejectRule": "locked" },
    { "name": "hand", "type": "Waste", "col": 1, "row": 0,
      "acceptRule": "none", "ejectRule": { "gate": "Any", "unit": "Single" } },
    { "name": "pile", "type": "Foundation", "col": 0, "row": 1, "repeat": 4,
      "acceptRule": { "single": true, "acceptFrom": ["hand"],
        "when": "empty(depot) || card.value > top.value", "reason": "A pile climbs" },
      "ejectRule": "locked" },
    { "name": "discard", "type": "Reserve", "col": 5, "row": 1,
      "acceptRule": { "single": true, "acceptFrom": ["hand"] }, "ejectRule": "locked",
      "triggers": [
        { "when": "count(depot) > paid",
          "do": [ { "kind": "set", "name": "purse", "to": "purse - 3" },
                  { "kind": "set", "name": "paid", "to": "paid + 1" } ] }
      ] }
  ],
  "state": { "purse": { "type": "counter", "start": 60, "min": 0 }, "paid": 0 },
  "readouts": [ { "show": "purse", "label": "Purse", "at": "discard", "side": "below" } ],
  "winCondition": { "kind": "expr", "when": "empty(stock) && empty(hand) && purse > 0" },
  "lossCondition": { "kind": "expr", "when": "purse == 0" }
}
```

---

## Readouts

**`readouts`** puts the state on the table. A readout shows one state entry or one property
beside a depot or in a place of its own. The readouts are listed in the order they are read aloud:

```
"readouts": [
  { "show": "health", "label": "Health", "at": "hero", "side": "below" },
  { "show": "potion", "label": "Potion", "at": "hero", "side": "below" },
  { "show": "cards", "at": "stock", "side": "below", "aid": true }
]
```

| Field | Default | Meaning |
|---|---|---|
| `show` | required | the state entry or property to show. It must be a number or a condition |
| `label` | none | the words before the value, at most 24 characters. A condition needs one |
| `at` | — | the depot it sits beside. For a depot property, the name of a repeated depot puts one beside each copy, showing that copy's own value |
| `side` | `auto` | `above`, `below`, `left` or `right` of the depot, or `auto` |
| `col`, `row` | — | a place of its own, centred where a depot in that cell would be |
| `x`, `y` | — | a place of its own, in the same units as a depot's `x` and `y` |
| `width` | what it needs | how wide it is, in card widths, more than 0 and at most 4 |
| `aid` | `false` | `true` for help to play, like how many cards a pile holds. A player can hide aids with **Card aids** in the settings |

A readout rendering depends on its source data:

- A number with both a `min` and a `max` is a **gauge**: a bar, and a display like `17 / 20`.
- Any other number is the **number** alone: `60`.
- A condition is a **mark**, filled when true and hollow when false, beside its label.

---

## Values and scoring

**`values`** determines what cards are worth, for when a game counts them differently from their
pips: `{ "J": 10, "Q": 10, "K": 10, "joker": 10 }`. A rank is written as in a deck
(`A`, `2` … `10`, `J`, `Q`, `K`) and `joker` is any joker. A rank left out keeps its pip
value. Every expression in the game reads cards by these values: `card.value`, `sum`.

**`scoring`** gives a solitaire a score: `{ "value": …, "better": …, "keep": … }`.

| Field | Default | Meaning |
|---|---|---|
| `value` | required | the score, an expression that gives a number, read on the whole board |
| `better` | `High` | `High` or `Low`: which way a score is better |
| `keep` | `Won` | `Won` keeps the score of a won deal only; `Over` keeps a lost deal's too |

A score can also read four facts about the game; `redeals`, unlike the other three, may be
read by any expression:

| Name | What it counts |
|---|---|
| `moves` | moves made, a deal from the stock included; undoing one doesn't take it back |
| `undos` | moves undone |
| `recycles` | times the waste went back into the stock |
| `redeals` | redeals used |

So Spider's classic score is `500 - moves + 100 * count(Foundation, !empty(it))`: 500 to start, one
off for every move, and 100 for each completed run on the foundations.

The player sees the score as they play. Depending on `keep`, a deal keeps its score when it ends,
unless rules were turned off at any time or automatic moves were made. A game with no `winCondition`
keeps no scores.

The following game uses both. `values` makes court cards worth 10, so `sum` and `card.value` count
them that way, both in the columns' accept rule and in the score. `scoring` leaves `better`
and `keep` at their defaults: a higher total is better, and only a won deal keeps its score.

```json
{
  "name": "Under Twenty-One",
  "description": "Tap the stock to turn up a card, then play it to a column or the discard. A column takes a card while its total stays at 21 or under. Court cards are worth 10 and an Ace 1. Play out the deck to win. Your score is the three columns' total, 63 at best.",
  "depotOnly": true,
  "depots": [
    { "name": "stock", "type": "Stock", "col": 0, "row": 0,
      "draw": { "to": "hand", "count": 1, "when": "empty(hand)" },
      "landFace": "Down", "acceptRule": "none", "ejectRule": "locked" },
    { "name": "hand", "type": "Waste", "col": 1, "row": 0,
      "acceptRule": "none", "ejectRule": { "gate": "Any", "unit": "Single" } },
    { "name": "column", "type": "Tableau", "col": 0, "row": 1, "repeat": 3,
      "acceptRule": { "single": true, "acceptFrom": ["hand"],
        "when": "sum(depot) + card.value <= 21", "reason": "A column holds 21 at most" },
      "ejectRule": "locked" },
    { "name": "discard", "type": "Reserve", "col": 4, "row": 0, "fanDirection": "Down",
      "acceptRule": { "single": true, "acceptFrom": ["hand"] }, "ejectRule": "locked" }
  ],
  "values": { "J": 10, "Q": 10, "K": 10 },
  "winCondition": { "kind": "expr", "when": "empty(stock) && empty(hand)" },
  "scoring": { "value": "sum(column)" }
}
```

The game could also show each column's total. A property names it once,
`"properties": { "total": { "value": "sum(it)", "min": 0, "max": 21 } }`, so the accept
rule reads `depot.total`, and `"readouts": [ { "show": "total", "at": "column", "side": "below" } ]`
puts it under each column, as a gauge from 0 to 21 that moves down as the column grows.

---

## Teaching Cardz to play

The Hint, Play best move and Play for me buttons need a player that understands the game. A
game written in rule expressions, triggers or actions doesn't offer them unless it opts in:

```
"planner": true
```

With `true`, Cardz makes its usual choices: it sends cards to the foundations, completes
pairs, and taps the stock when nothing else helps. Opt in when those choices play your game
sensibly; Monte Carlo's win about a third of its deals.

`"planner": false` does the opposite: it takes the buttons away from any game, even one
written without expressions, for a game where Cardz's usual choices would mislead. Leave
`planner` out for the default: the buttons for a game written in fixed fields, none for one
that uses expressions, triggers or actions.

A game can also say what it is aiming for:

```
"planner": { "value": "20 * count(clear) - 15 * count(damage)" }
```

`value` is a rule expression that gives a number, read on the whole board: higher for a
board closer to a win. To choose a move, Cardz tries each legal move on a copy of the board
and takes the one that leaves the highest value. A move that wins comes first, and one that
loses comes last. If no move raises the value, Cardz falls back on its usual choices, such
as tapping the stock.

The copy is the board as the player sees it: face-down cards stay hidden, so the planner can't
see anything a player couldn't. Players never see the value, and it changes no rule. Changing
it doesn't reset a game's statistics.

The planner looks only one move ahead. A value that rises only when a whole goal is reached
can't tell the moves that build toward it apart, so reward progress along the way where a
game has some.

---

## Card aids

A card aid is a symbol or a sign that a deck may prints on a card. The game indicates aids
that can help the player; a deck that draws an aid then shows it. The table itself draws
`available`, so every deck shows it. Players can turn card aids off, and the switch appears
only when the game asks for an aid that the deck or the table can show.

A readout that is an aid offers the switch too, and the same switch hides it (see
**Readouts**).

| Aid | Value | Each card shows |
|---|---|---|
| `pairSum` | number | the rank whose value adds up with this card's to the number, if unique |
| `available` | `true` | dimmed when it can't be taken now; a face-down card and a pile that never gives a card up are left as they are |

Pyramid removes pairs that total 13, so it asks for `"aids": { "pairSum": 13 }`: a 10 shows a
3, and a King shows nothing.

Crazy Quilt's woven cards free one another as they leave, so it asks for
`"aids": { "available": true }`: the cards you can play stay bright.

Cards are counted by their pips default values (Ace 1 … King 13) or by the game's `values` if used.

Card aids change no rule, and changing them doesn't reset a game's statistics.

---

## Text and translations

User-facing text can be directly written in the game's attributes like `description`, but to make text
translatable (or simply reusable), **`text`** can be used to define texts by a key, in English. Then,
text fields can reference that key as `"$key"`. **`translations`** holds the same keys in other languages:

```
"text": {
  "description": "**Goal:** clear the whole 28-card **pyramid**. …",
  "pair": "Pair cards that total 13"
},
"translations": {
  "fr": {
    "description": "**But :** dégagez toute la **pyramide** de 28 cartes. …",
    "pair": "Associez des cartes totalisant 13"
  }
},
"description": "$description",
"rules": { "pair": { "when": "…", "reason": "$pair" } }
```

- A key may stand for `description`, a rule's or a `redealWhen`'s `reason`, and a depot's or a
  readout's `label`. Anywhere else, a string that starts with `$` means what it always does,
  like `"$name"` for a rule from `rules`.
- The game reads in the player's language, Brazilian Portuguese as `pt`. A key a translation
  leaves out reads in English, and so does every key for a language the game has no
  translation for.
- `"$$"` starts text that begins with one `$`: `"$$home"` reads `$home`.

---

## Conventions the rules leave to the player

Some courtesies have no rule field, such as La Belle Lucie's *merci*, a once-per-game
move. Describe them in `description` and leave the move to the player and the table
modes. A setup ritual can often be a deal step instead, as Baker's Dozen sinks its Kings
(see **Rearranging the deal** above).

---

## Canonical encodings

Common patterns, with JSON quotes left out:

- **Klondike**: each tableau column accepts
  `{ seed: King, build: { direction: Down }, suit: AlternateColor }`, ejects `faceUp`,
  and sets `autoFlipTop: true`.
- **FreeCell**: cells accept `{ emptyOnly: true, single: true }`; `compoundMoves: Staged`;
  the stock is `offTable`; `shuffle: Microsoft`, so its deal numbers are Windows'.
- **Spider**: decks `[{ suits: [Spades], count: 8 }]`. Foundations accept
  `{ emptyOnly: true, seed: King, build: { direction: Down }, minCount: 13 }`. The tableau
  ejects `{ gate: FaceUp, unit: { kind: Run, build: { direction: Down } } }` with
  `autoSend: Foundation`. Four-suit Spider uses `[{ count: 2 }]` and adds `suit: Same` to
  the unit.
- **Golf**: the tableau accepts `none` and ejects `topOnly`; the foundation accepts
  `{ build: { direction: Either } }`; the stock has `draw: { to: foundation }` without
  `recycle`; loss `noLegalMoves`.
- **Pyramid**: each slot ejects `faceUp` and is `uncoveredBy` the two cards covering it; it
  accepts `{ single: true, seed: none, when: "card.value + top.value == 13 && all(c in
  coveredBy(depot), c != source && empty(c))" }`, and a trigger moves both cards to the
  discard once it holds two. The stock's face-up top takes a partner the same way; the
  discard accepts `{ single: true, rankIs: K }` with `landFace: down`; the waste accepts
  `{ single: true, when: "source == stock || (!empty(depot) && card.value + top.value == 13)" }`,
  so a stock card is set aside and a pyramid card pairs with its top, and a trigger moves
  the two to the discard when its top card came from a pyramid slot (`cameFrom`). The redeal gathers the waste back into the spent stock
  and turns up its top, `maxRedeals: 2`; loss `noLegalMoves`; scoring
  `{ value: "28 - count(d in Tableau, !empty(d))", keep: Over }`.
- **Crazy Quilt**: cells accept `none`, eject `faceUp`, and are `uncoveredBy` both
  short-end neighbours with `uncoveredByAny: true`; foundations accept
  `{ seed: Ace, build: { direction: Up }, suit: Same }` or
  `{ seed: King, build: { direction: Down }, suit: Same }`, over two decks; the stock
  draws with `recycle: true, maxRecycles: 1`.
- **Clock**: each hour pile accepts `{ rankIs: <its hour> }` and sets `landUnder: true`;
  win `{ kind: expr, when: "all(h in hour, all(c in h, c.faceUp && c.value == index(h)))
  && all(c in stock, c.faceUp && c.rank == King)" }`, every card on its hour and the Kings
  in the middle, with `planner: true`; loss `noLegalMoves`.
- **Yukon**: the tableau ejects `{ gate: FaceUp, unit: any }`; foundations add
  `single: true`.
- **Flower Garden**: the bouquet accepts `none`, ejects `{ unit: single }`, and sets
  `looseOrder: true`.
- **Canfield**: foundations accept
  `{ seed: "bottom(found).rank", build: { direction: Up, wrap: true }, suit: Same }` and eject
  `locked`; the tableau sets `autoRefill: [reserve]`.
