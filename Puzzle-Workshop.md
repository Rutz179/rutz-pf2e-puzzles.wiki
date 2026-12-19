# Puzzle workshop

The GM's window. Open it with **Puzzle Workshop** in the toolbar, or `game.rutzPuzzles.open()`. Three tabs: **Make**, **Library** and **In play**.

## Make
**Kind** — the cards on the left, in two groups: *Brain puzzles* ([Puzzle kinds](Puzzle-Kinds)) and *Clue hunts* ([Clue hunts](Clue-Hunts)). Picking one shows an **example** of its board, with what the players do and the goal.

The right side is split into tabs: **Puzzle · Who & how · Roll · Rewards · Limits**. **Roll**, **Rewards** and **Limits** open only when the puzzle is solved by checks.

### Puzzle
- The example, and the **Difficulty**: Easy · Normal · Hard · Very hard. The line under it sums up the puzzle (size, limits).
- **Title**, and a **Description** shown to the players (*five dials on a rusted door*).
- **Puzzle code** — the same kind, difficulty and code always make the same puzzle. **Make a new one** draws another.
- *Code breaker* only:
  - **Look** — **Digits** or **Symbols** (sun, moon, star …). The same puzzle, drawn with pictures.
  - **Repeats** — **Allowed** (default) or **None**. Allowing them makes it harder. How many kinds: see [Puzzle kinds](Puzzle-Kinds#code-breaker).
- *Clue hunts* on Very hard: **Mix in N useless (but true) clues** (on by default).

### Who & how
- **Show to**: *Everyone*, or tick single players.
- **Moves**:
  - **Free** — move freely within the puzzle's own limit.
  - **Checks** (default) — press **Attempt** to roll; the result gives moves.
  - **Actions** — each move is an action; in combat only so many per turn. **Actions per turn** (3; 0 = no limit) is here too.

### Roll
| | |
|---|---|
| Skills | pick the chips; type Lores by their English name (*sailing* → Sailing Lore) or other skills. **Make default** keeps them for every new puzzle |
| DC | empty: the level's DC + difficulty (the line shows it now). **Level**: empty uses the party's |

Default skills: PF2e Society, Thievery, Arcana, Occultism, Crafting · D&D 5e Investigation, Arcana, History, Sleight of Hand · CoC7 Library Use, Spot Hidden, Locksmith.

### Rewards
| Each result gives | Critical failure | Failure | Success | Critical success |
|---|---|---|---|---|
| Moves | 0 | 1 | 3 | 4 |
| Hints | 0 | 0 | 0 | 1 |

**Moves go to**: **Whoever rolled** (default) or **The whole party**.

### Limits
| | |
|---|---|
| Attempts | in all; empty: no limit; when they run out the puzzle is failed |
| Per character | each character tries at most this many times; empty: no limit. The puzzle window shows *this character n/m* |
| Same character | **may go again** (default) or **only after someone else** — another character must try in between |
| On a critical failure | a line for the chat card (*a trapdoor opens*) |

A character who may not try sees **Attempt** greyed out, with the reason on it. **Start over** clears these counts too.

### The buttons
- **Try it yourself** — the puzzle in a window only you see. Play it, peek; nothing is saved.
- **Keep in the library** — see [The library](Library). While you edit a library puzzle: **Save to the library again**, and **New puzzle** to start a fresh one.
- **Put on a door** — see [Door puzzles](Door-Puzzles).
- **Show to players** — the puzzle opens on their screens and a card goes to chat.

## Library
The puzzles you keep — see [The library](Library).

## In play
Every puzzle on the table: title, kind, difficulty, status (*In play · Solved · Failed*), who sees it, attempts and moves.
- **Open**, the bullhorn (*Show on the players' screens again*), *Start over (same puzzle)*, × (*End the puzzle*).
- Below: **Door puzzles in this scene** ([Door puzzles](Door-Puzzles)).

Next: [Playing a puzzle](Playing-a-Puzzle)
