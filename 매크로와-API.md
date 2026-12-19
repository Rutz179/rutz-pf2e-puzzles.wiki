# 매크로와 API

월드가 준비되면 `game.rutzPuzzles`에 있습니다(훅 `rutzPuzzlesReady`).

```js
game.rutzPuzzles.open();                       // 퍼즐 작업실 (GM)
const def = game.rutzPuzzles.create({ type: "lights", diff: "hard" });
await game.rutzPuzzles.present(def);           // 모두에게 보여 주기 (GM)
await game.rutzPuzzles.present(def, [userId]); // … 또는 이 사용자들에게만
game.rutzPuzzles.sessions();                   // 테이블에 올린 퍼즐들
game.rutzPuzzles.play(sessionId);              // 그 퍼즐 창 열기
await game.rutzPuzzles.end(sessionId);         // 끝내기 (GM)
game.rutzPuzzles.types();                      // 모든 종류 (아래)
game.rutzPuzzles.library();                    // 보관함의 퍼즐들
await game.rutzPuzzles.save(def);              // 정의를 보관함에 넣기 (GM)
```

`create({ type, diff, seed, title, note, rules, rep, look })`
- `type`: `baseball`(숫자 야구), `lights`(빛 켜기), `memory`(짝 맞추기), `scales`(저울), `sliding`(미끄럼 퍼즐), `hanoi`(하노이 탑), `dials`(연동 다이얼), `sequence`(수열 룬), `hunt-code`, `hunt-order`, `hunt-grid`(단서 모으기)
- `diff`: `easy`, `normal`, `hard`, `vhard`
- `seed`: 늘 같은 퍼즐을 만드는 숫자(빼면 무작위)
- `rules`: `{ mode: "free" | "roll" | "action", skills: [...], dc, pool: "self" | "party", maxAttempts, perPerson, noRepeat, perTurn }`
- 숫자 야구만: `rep`(같은 것 반복, 기본 `true`), `look: "symbols"`(문양)

문(모듈 API, `game.modules.get("rutz-pf2e-puzzles").api`):
```js
const api = game.modules.get("rutz-pf2e-puzzles").api;
await api.attachToDoor(wallDocument, def);   // 이 퍼즐로 문 잠그기 (GM)
await api.detachFromDoor(wallDocument);      // 떼기 (GM)
```
