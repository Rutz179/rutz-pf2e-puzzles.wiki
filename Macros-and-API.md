# Macros & API

`game.rutzPuzzles`, once the world is ready (hook `rutzPuzzlesReady`).

```js
game.rutzPuzzles.open();                       // the Puzzle Workshop (GM)
const def = game.rutzPuzzles.create({ type: "lights", diff: "hard" });
await game.rutzPuzzles.present(def);           // show it to everyone (GM)
await game.rutzPuzzles.present(def, [userId]); // … or to these users
game.rutzPuzzles.sessions();                   // the puzzles on the table
game.rutzPuzzles.play(sessionId);              // open one's window
await game.rutzPuzzles.end(sessionId);         // end it (GM)
game.rutzPuzzles.types();                      // every kind (below)
game.rutzPuzzles.library();                    // the library's puzzles
await game.rutzPuzzles.save(def);              // keep a definition in the library (GM)
```

`create({ type, diff, seed, title, note, rules, rep, look })`
- `type`: `baseball` (Code breaker), `lights` (Light the runes), `memory` (Memory pairs), `scales` (The scales), `sliding` (Sliding tiles), `hanoi` (Tower of Hanoi), `dials` (Linked dials), `sequence` (Number runes), `hunt-code`, `hunt-order`, `hunt-grid` (Clue hunts)
- `diff`: `easy`, `normal`, `hard`, `vhard`
- `seed`: a number for the same puzzle every time (random when left out)
- `rules`: `{ mode: "free" | "roll" | "action", skills: [...], dc, pool: "self" | "party", maxAttempts, perPerson, noRepeat, perTurn }`
- Code breaker only: `rep` (repeats, default `true`), `look: "symbols"`

Doors (on the module's API, `game.modules.get("rutz-pf2e-puzzles").api`):
```js
const api = game.modules.get("rutz-pf2e-puzzles").api;
await api.attachToDoor(wallDocument, def);   // lock the door with this puzzle (GM)
await api.detachFromDoor(wallDocument);      // take it off (GM)
```
