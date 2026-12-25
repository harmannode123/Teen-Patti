# Teen Patti — Socket Events Guide (Unity Client ke liye)

Ye document game launch hone ke baad ka **poora socket flow sequence me** batata hai:
client kya bhejta hai (**C → S**, server `listen` karta hai), server kya bhejta hai
(**S → C**, server `emit` karta hai), har event ka **exact payload**, aur kab aata hai.

Source of truth: `controller/v1/socket.controller.js`, `controller/v1/gameplay.controller.js`,
`helper/turnTimer.helper.js`, `middleware/authentication.js`.

---

## 0. Quick Reference — saare events ek nazar me

### Client → Server (server inhe LISTEN karta hai)

| Event | Payload | Response event(s) |
|---|---|---|
| `handshake` | `{ ...kuch bhi }` | `handshake` (same socket pe) |
| `fetchLobbyList` | `{}` ya `{ gameType }` | `gameList` / `fetchLobbyList` |
| `joinRoom` | `{ roomId, index }` | `joinRoomSuccess` (sabko), `updateLobbyList` (global) |
| `watchRoom` | `{ roomId }` | `watchRoom` |
| `resyncMatch` | `{}` | `resyncMatchSuccess` (+ `betTurn` agar apni turn) |
| `seenCard` | `{}` | `seenCardSuccess` (+ `betTurn` agar apni turn) |
| `placeBet` | `{ betAmount, isPacked }` | `successPlaceBet`, phir `betTurn` / `roundWinner` |
| `sideShow` | `{}` | `sideShowWinner` + `roundWinner` (show) ya `sideShowWinner` + `successPlaceBet` + `betTurn` (side show) |
| `respondToSideShow` | `{ accept: true/false }` | ⚠️ abhi effectively unused — Section 7.3 dekho |
| `fetchBestHand` | `{}` | `fetchBestHand` (sirf zhandu / flipper) |
| `selfExit` | `{ isLobby }` | `selfExitSuccess` |
| *(socket disconnect)* | — | `selfExitSuccess` (baaki players ko) |

### Server → Client (server inhe EMIT karta hai — Unity inhe LISTEN kare)

| Event | Kab aata hai |
|---|---|
| `handshake` | har `handshake` ka reply |
| `gameList` | `fetchLobbyList` bina `gameType` ke |
| `fetchLobbyList` | `fetchLobbyList` `gameType` ke saath |
| `updateLobbyList` | koi bhi join/exit kare (GLOBAL broadcast, sab clients ko) |
| `joinRoomSuccess` | koi player table pe baithe |
| `watchRoom` | `watchRoom` ka reply |
| `resyncMatchSuccess` | connect hote hi (auto) + `resyncMatch` pe |
| `matchStart` | round start (boot kat gaya) |
| `cardDistributeSuccess` | matchStart ke 3s baad |
| `jokerOpened` | zhandu/flipper — joker khula / board flip |
| `betTurn` | kisi ki turn shuru |
| `seenCardSuccess` | kisi ne card dekha |
| `successPlaceBet` | kisi ne chaal / pack kiya |
| `sideShowWinner` | show / side show ka result |
| `rejectSideShow` | side show reject / timeout |
| `sideShowRequest` | ⚠️ current code me emit nahi hota (Section 7.3) |
| `roundWinner` | round khatam |
| `selfExitSuccess` | koi table se nikla / broke hua |
| `fetchBestHand` | `fetchBestHand` ka reply |
| `errorLog` | kisi bhi request ki galti (sirf usi socket ko) |

---

## 1. Poora flow — timeline

```
[REST] POST /api/v1/user/launch  ──►  gameUrl = <GAME_BASE_URL>?token=<JWT>
   │
   ▼
Unity URL se `token` padhta hai → socket connect (token handshake me)
   │
   ├─ S→C  resyncMatchSuccess          (sirf agar user pehle se kisi match me hai — reconnect)
   │
C→S  fetchLobbyList {}               → S→C gameList
C→S  fetchLobbyList {gameType}       → S→C fetchLobbyList
C→S  joinRoom {roomId, index}        → S→C joinRoomSuccess (table ke sab players + watchers)
                                       S→C updateLobbyList (sab connected clients)
   │
   │  3 players baith gaye (minPlayer = 3) → match start
   ▼
t=0        S→C matchStart                  (boot sabke coins se kat gaya)
t=+3s      S→C cardDistributeSuccess       (cards deal animation — cards payload me NAHI)
t=+D-2s    S→C jokerOpened                 (sirf zhandu / flipper)
t=+D       S→C betTurn                     (pehle player ki turn, 30s timer)
           D = (players × 4s) + 4s   → 3 players = 16s, 4 = 20s, 5 = 24s ...
   │
   │  ── BETTING LOOP ──
   │  C→S seenCard        → S→C seenCardSuccess (+ betTurn dobara agar apni turn thi)
   │  C→S placeBet        → S→C successPlaceBet
   │                        (zhandu round complete → S→C jokerOpened)
   │                        +2s → S→C betTurn (agla player)
   │  C→S sideShow        → Section 7
   │  30s kuch nahi kiya  → server auto-pack → wahi successPlaceBet {isPacked:true}
   │
   ▼
S→C roundWinner   (nextRoundIn = 24)
   │  (broke / session-closed players ke liye S→C selfExitSuccess)
   │  24s baad → agar ≥3 players → phir se matchStart ...
   ▼
C→S selfExit {isLobby}  → S→C selfExitSuccess
```

---

## 2. Connection & Auth

### 2.1 Token kahan se aata hai
Launch API (`POST /api/v1/user/launch`) `gameUrl` deta hai: `<GAME_BASE_URL>?token=<JWT>`.
Unity ye `token` apne page URL ki query se padhe.

### 2.2 Socket connect
Server token in teeno me se jo pehle mile wo le leta hai (koi bhi ek bhejo, teeno bhejo to bhi chalega):

```
auth:    { token: "<JWT>" }        // ya  auth.authorization
query:   ?token=<JWT>              // ya  ?authorization=<JWT>
headers: { authorization: "<JWT>" }   // raw JWT, "Bearer " prefix NAHI
```
Optional: `language` (auth / query / header).

### 2.3 Auth fail → `connect_error`
```json
{ "message": "Login session has been expired, Please login again.",
  "data": { "message": "...", "reason": "NO_TOKEN | INVALID_JWT | SESSION_NOT_FOUND_OR_CLOSED" } }
```
`SESSION_NOT_FOUND_OR_CLOSED` = session band ho chuka — naya launch chahiye, retry bekaar.

### 2.4 Connect hote hi server khud kya karta hai
1. Socket ko `user:<userId>` room me daalta hai — saare game emits isi room pe jaate hain, isliye reconnect pe bhi kuch miss nahi hota.
2. Operator ko "session active" callback (koi emit nahi).
3. **`resyncMatch` khud chalata hai** → agar user kisi chalte match me hai to `resyncMatchSuccess` aata hai (Section 4). Match nahi hai to kuch nahi aata.

> ⚠️ `joinRoom` tabhi kaam karega jab session `sessionActive: true` ho (operator callback success). Warna `errorLog { message: "User not found" }`.

---

## 3. Heartbeat — `handshake`

**C → S** `handshake` — har 1 second, payload jo chahe:
```json
{ "t": 1731830000000 }
```
**S → C** `handshake` — wahi payload + 2 fields (sirf usi socket pe):
```json
{ "t": 1731830000000, "userId": "6650...", "serverTime": 1731830000123 }
```
Kuch second reply na aaye → "network disconnected" dikhao.

---

## 4. Reconnect / Board Resync

**C → S** `resyncMatch` — payload `{}`. (Connect pe server khud bhi call karta hai.)

**S → C** `resyncMatchSuccess` — sirf requesting socket ko:
```json
{
  "message": "Fetch Room List success",
  "_id": "<matchId>",
  "turn": "<userId jiski turn hai | null>",
  "players": [
    { "_id": "<userId>", "name": "Rahul", "socketId": "...", "coins": 9000,
      "index": 0, "isPacked": false, "isSeen": true }
  ],
  "start": true,                 // cardDistributed — cards deal ho chuke ya nahi
  "matchStart": true,            // match start (boot kat chuka) ya nahi
  "timer": 18,                   // current turn ka bacha time (sec), 0 = koi timer nahi
  "roomId": "1",
  "previousWinnerSeatIndex": 2,  // -1 = koi nahi
  "gameType": "teenpatti",
  "jokerCards": [ { "cardId": "7H", "cardValue": 7, "suit": "Hearts" } ],  // sirf KHULE joker, plain card objects
  "selfCoin": 9000,
  "sessionClosed": false,
  "cards": [ ... ],              // SIRF apne cards, aur SIRF agar seen kar chuka hai; warna []
  "index": 1,                    // jiski turn hai uska seat index
  "pot": 3000,
  "isWatcher": false,
  "flipperAllInShow": false      // flipper: all-in forced show chal raha (turn null rahega)
}
```
Exited players `players` list me nahi aate.

Agar abhi **isi user ki turn** hai aur timer chal raha hai → iske turant baad ek `betTurn` bhi aata hai (`timer` = bacha hua time, `timerReset: false`).

---

## 5. Lobby

### 5.1 Game list
**C → S** `fetchLobbyList` — `{}` (gameType nahi)

**S → C** `gameList` — ⚠️ **do baar** aata hai (server code me duplicate emit hai), client dedupe kar le:
```json
{
  "message": "Fetch Room List success",
  "selfCoin": 10000,
  "list": [
    {
      "name": "Teen Patti", "gameType": "teenpatti", "minEntry": 10000, "maxEntry": 1000000,
      "level": [
        { "name": "Bronze", "bootAmount": 1000, "entryAmount": 10000, "betLimit": 50000, "roomId": "1" }
      ]
    }
    // vMode wale game me gameType "variation" aata hai
  ]
}
```

### 5.2 Ek game ke rooms
**C → S** `fetchLobbyList`
```json
{ "gameType": "teenpatti" }   // teenpatti | muflis | joker | fourcard | twocard | zhandu | flipper | variation
```
**S → C** `fetchLobbyList`
```json
{
  "message": "Fetch Room List success",
  "selfCoin": 10000,
  "list": [
    { "_id": "<matchId>", "roomId": "1", "roomName": "Bronze", "gameType": "teenpatti",
      "variation": null, "start": false, "end": false,
      "totalActivePlayers": 2, "watchers": 0, "bootAmount": 1000, "entryAmount": 10000 }
  ]
}
```
Galat gameType → `errorLog { status: 400, message: "Invalid game type." }`

### 5.3 Lobby refresh signal
**S → C** `updateLobbyList` — **GLOBAL broadcast** (sab connected clients), jab bhi koi join / exit kare:
```json
{ "gameType": "teenpatti" }   // vMode room ho to "variation"
```
Lobby me us tab pe ho to `fetchLobbyList {gameType}` dobara bhejo.

---

## 6. Table pe baithna

### 6.1 Join (seat lena)
**C → S** `joinRoom`
```json
{ "roomId": "1", "index": 2 }    // index = seat number (0 .. 7), >= 0 zaroori
```
Rules: round chal raha ho to join nahi hota; coins ≥ `entryAmount` chahiye; seat khaali chahiye.

**S → C** `joinRoomSuccess` — table ke **sab players** ko:
```json
{
  "_id": "<matchId>",
  "players": [ { "_id": "<userId>", "name": "Rahul", "socketId": "...", "coins": 10000, "index": 2 } ],
  "roomId": "1",
  "gameType": "teenpatti",
  "start": false,
  "end": false,
  "previousWinnerSeatIndex": -1,
  "selfId": "<receiver ka userId>",
  "selfCoin": 10000
}
```
**Watchers** ko bhi `joinRoomSuccess` aata hai, shape thoda alag:
`{ _id, players, roomId, start, end, gameType, isWatcher: true, selfId, selfCoin }`.

> `players` array me jis player ki seat nahi mili uski jagah `null` aa sakta hai — null-check rakhna.

Saath me `updateLobbyList` (global).

**Errors** (`errorLog`, sirf caller ko):
| message | matlab |
|---|---|
| `User not found` | session active nahi / socket match nahi |
| `Invalid match.` | roomId galat |
| `Wait for next round.` | round chal raha hai |
| `Insufficient coins to join this table.` | coins < entryAmount |
| `Invalid match id.` | seat already li hui / pehle se baitha hai |

Teesra player baithte hi (aur pichhla round abhi khatam na hua ho) → match start (Section 8).

### 6.2 Watch (spectator)
**C → S** `watchRoom`
```json
{ "roomId": "1" }
```
**S → C** `watchRoom` — `resyncMatchSuccess` jaisa hi payload, bas `cards: []`, `sessionClosed: false`, aur `flipperAllInShow` nahi:
```json
{ "message": "Fetch Room List success", "_id": "...", "turn": "...", "players": [...],
  "start": true, "timer": 12, "roomId": "1", "previousWinnerSeatIndex": -1,
  "gameType": "zhandu", "jokerCards": [ {card} ], "selfCoin": 10000, "cards": [],
  "sessionClosed": false, "index": 0, "pot": 3000, "matchStart": true, "isWatcher": true }
```
Uske baad watcher ko bhi saare gameplay events aate hain (watcher wale shape me — `isWatcher: true`, `players`, `selfId`, `selfCoin` extra).

---

## 7. Gameplay

### 7.1 Match start — `matchStart` (S → C)
3 players hote hi (ya agla round 24s baad). Boot sabke coins se kat chuka hota hai.
```json
{
  "_id": "<matchId>",
  "players": [ { "_id": "...", "name": "...", "socketId": "...", "coins": 9000, "index": 0 } ],
  "roomId": "1",
  "gameType": "teenpatti",
  "start": true,
  "end": false,
  "previousWinnerSeatIndex": -1,
  "selfId": "<receiver userId>",
  "selfCoin": 9000
}
```
> Isme pot / currentBetAmount NAHI hai — pot = boot × players; asli value pehle `betTurn` me aati hai.

### 7.2 Card deal — `cardDistributeSuccess` (S → C)
matchStart ke **3s baad**. Cards payload me **nahi** aate — sirf deal animation ke liye.
```json
{
  "message": "Card Distribuation success.",
  "_id": "<matchId>",
  "jokerCard": { "cardId": "9S", "cardValue": 9, "suit": "Spades" },   // sirf "joker" variant, warna null
  "jokerCards": [ { "card": { "cardId": "7H", "cardValue": 7, "suit": "Hearts" }, "opened": true } ]  // zhandu/flipper
}
```
> ⚠️ Watchers ko ye event `jokerCard/jokerCards/message` ke bina aata hai (sirf base watcher payload).

**Card object format** (har jagah same):
```json
{ "cardId": "AC", "cardValue": 14, "suit": "Clubs" }   // A=14, K=13, Q=12, J=11; suit: Clubs/Diamonds/Hearts/Spades
```

### 7.3 Joker — `jokerOpened` (S → C) — sirf zhandu / flipper
Kab:
- **Zhandu**: J1 pehle `betTurn` se 2s pehle; J2 betting round 1 poora hone pe; J3 round 2 ke baad; final show pe bhi ek band joker khul sakta hai.
- **Flipper**: pehle `betTurn` se 2s pehle (poora board); aur **har fold** pe (variable jokers folded player ke cards se badal jaate hain).

```json
{
  "_id": "<matchId>",
  "jokerCards": [                                     // sirf KHULE jokers, poora board
    { "card": { "cardId": "7H", "cardValue": 7, "suit": "Hearts" }, "opened": true },
    { "card": {...}, "opened": true, "isFixed": false },   // flipper: index 0-2 variable
    { "card": {...}, "opened": true, "isFixed": true }     // flipper: index 3 fixed
  ],
  "joker": { "card": {...}, "opened": true },         // jo abhi khula (zhandu animate kare)
  "movesRound": 1,                                    // zhandu: 0=J1, 1=J2, 2=J3
  "foldedBy": "<userId> | null"                       // flipper: kiske fold se board flip hua
}
```

### 7.4 Turn — `betTurn` (S → C)
Sab players + watchers ko jaata hai; `userId` dekh ke pata karo turn kiski hai.
```json
{
  "_id": "<matchId>",
  "userId": "<jiski turn hai>",
  "index": 1,                    // uska seat index
  "timer": 30,                   // seconds (resync / seen ke baad bacha time ho sakta hai)
  "currentBetAmount": 2000,      // IS player ki minimum chaal (seen ×2, prevWinner round1 ×2, dono ×4 — server lagake bhejta hai)
  "pot": 4000,
  "showEnable": false,           // SIDE SHOW button dikhao?
  "isShow": false,               // SHOW button dikhao? (sirf 2 active bettors bache)
  "betLimit": 50000,             // max chaal (players ko)
  "isAllIn": false,              // ALL-IN button (sirf zhandu/flipper, jab coins ≤ chaal)
  "timerReset": true,            // false = timer restart MAT karo (seenCard / resync ke baad wala re-emit)
  "seenPlayer": false            // turn wala seen hai ya blind
}
```
Watchers ko: `betLimit` nahi, `gameType` extra, `isAllIn: false`, `timerReset: true`.

`showEnable` = true tabhi jab: **3+ active bettors**, **sab seen**, aur **round > 3** (zhandu/flipper me round > 5).

Turn ka server timer **29s** hai — uske baad auto-pack.

### 7.5 Card dekhna — `seenCard`
**C → S** `seenCard` — payload `{}`. (Kabhi bhi, apni turn na ho tab bhi.)

**S → C** `seenCardSuccess`
- **Jisne dekha usko:**
```json
{ "_id": "<matchId>", "userId": "<self>", "index": 1,
  "cards": [ {card}, {card}, {card} ],
  "bestHand": [ {card}, {card}, {card} ] }   // zhandu/flipper: joker laga ke best hand; baaki variants me []
```
- **Baaki players ko:** `{ "_id", "userId", "index", "cards": "" }` (sirf "X ne dekh liya" indicator)

Agar dekhne wale ki **abhi turn** hai → ek naya `betTurn` aata hai (chaal ×2 ho gayi, `timerReset: false`, timer restart nahi).

> Watchers ko `seenCardSuccess` nahi jaata.

### 7.6 Chaal / Pack — `placeBet`
**C → S** `placeBet`
```json
{ "betAmount": 2000, "isPacked": false }     // chaal
{ "betAmount": 4000, "isPacked": false }     // raise (betAmount > currentBetAmount)
{ "isPacked": true }                          // pack / fold
```
- `betAmount` = jitne coins abhi daal rahe ho (server ne betTurn me jo `currentBetAmount` bheja usse kam nahi).
- **All-in** (zhandu/flipper): jab coins ≤ chaal ho to koi bhi `betAmount` bhejo, server saare coins le leta hai.
- Optional `isRaisebet: true` (raise flag).

**S → C** `successPlaceBet` — sab players:
```json
{
  "_id": "<matchId>",
  "userId": "<jisne chaal chali>",
  "index": 1,
  "isPacked": false,
  "currentBetAmount": 2000,      // players ko: is player ne jitna DAALA; watchers ko: table ki base chaal
  "pot": 6000,
  "selfCoin": 7000,              // ⚠️ chaal chalne WALE ke coins (sabko yahi jaata hai, receiver ke nahi)
  "selfBet": 3000,               // us player ka is round ka total bet (boot shamil)
  "isFlipper": false,
  "jokerCards": [ ... ],         // match ka poora jokerCards (zhandu/flipper)
  "counterAnnouncement": false   // true = player ki PEHLI seen chaal (announcement dikhao)
}
```
Watchers ko bhi same + base watcher fields.

Uske baad:
- Game chal raha → **2s baad** agle player ka `betTurn`
- Zhandu betting round poora → `jokerOpened`
- Sirf ek bacha / showdown → `roundWinner` (7.9)
- Flipper all-in → forced side show → `sideShowWinner` (7.8)

**Auto-pack**: 29s me kuch nahi bheja → server khud pack karta hai, wahi `successPlaceBet { isPacked: true }` aata hai.

**Errors** (`errorLog`): `Invalid bet amount.` · `Not your turn.` · `Insufficient coins.` · `Please retry.` (dusra action chal raha — retry karo)

### 7.7 Best hand (zhandu / flipper) — `fetchBestHand`
**C → S** `fetchBestHand` — `{}`

**S → C** `fetchBestHand` (sirf apne ko):
```json
{ "_id": "<matchId>", "roomId": "1", "userId": "<self>", "index": 1,
  "bestHand": [ {card}, {card}, {card} ],
  "handName": "Pure Sequence",
  "handRank": 5 }
```
Zhandu/flipper match na ho to **kuch nahi aata**. Errors: `You have exited this match.`, `Cards are not distributed yet.`

### 7.8 Show / Side Show — `sideShow`
**C → S** `sideShow` — `{}` (sirf apni turn pe). Requester ki chaal (show me chaal × 2) **turant coins se kat jaati hai**.

#### (a) SHOW — sirf 2 active bettors bache (`isShow: true` tha)
**S → C** `sideShowWinner`:
```json
{
  "_id": "<matchId>",
  "player1": { "cards": [...], "bestCards": [...], "hand": "Pair", "playerId": "...", "index": 0 },
  "player2": { "cards": [...], "bestCards": [...], "hand": "High Card", "playerId": "...", "index": 2 },
  "winnerId": "<userId> | null",    // zhandu draw = null
  "looserId": "<userId> | \"123xyz\"",  // draw me "123xyz"
  "isDraw": false,
  "isFinalShow": true
}
```
Turant uske baad `roundWinner` (7.9). Tie rule: classic me show maangne wala haarta; zhandu me pot split.

> Agar koi all-in player bhi hand me hai to `sideShowWinner` nahi aata — seedha showdown `roundWinner` (`isShowdown: true`).

#### (b) SIDE SHOW — 3+ active bettors (`showEnable: true` tha)
⚠️ **Current code me side show AUTO-ACCEPT hota hai** — responder ko `sideShowRequest` nahi jaata aur accept/reject ka option nahi milta. Server seedha compare kar deta hai (left wale seen player se).

**S → C** `sideShowWinner`:
```json
{
  "_id": "<matchId>",
  "winnerId": "<userId>",
  "looserId": "<userId>",       // ye player PACK ho gaya
  "isDraw": false,              // draw me requester haarta
  "player1": {...},             // ⚠️ SIRF dono involved players ko; player1 = responder
  "player2": {...}              //    player2 = requester
}
```
Phir **S → C** `successPlaceBet` — responder ke naam pe:
`{ _id, userId: <responder>, index, isPacked: <responder haara?>, currentBetAmount, pot, selfCoin, selfBet }`
> Requester haara to uska pack yahan nahi dikhta — `sideShowWinner.looserId` se player ko packed mark karo.

Phir **2s baad** `betTurn` (agla player). Flipper me looser ke cards se board flip → `jokerOpened`.

**Errors** (`errorLog`): `Not your turn.` · `Show not possible right now.` · `Show not possible. You don't have enough balance for side show.`

#### (c) `respondToSideShow` / `sideShowRequest` / `rejectSideShow`
Ye events abhi bhi wired hain par current `sideShow` handler request phase skip kar deta hai:
- **C → S** `respondToSideShow { accept: true | false }` — abhi koi pending request hoti hi nahi, to normally no-op.
- **S → C** `sideShowRequest { _id, from:{_id,name,coins,index}, to:{...}, timer }` — current code me emit nahi hota.
- **S → C** `rejectSideShow { _id, from: <responderId>, to: <requesterId> }` — reject/timeout pe (abhi practically nahi aata).

Unity listeners rakh sakta hai (future me request/accept flow wapas aaye to), par abhi depend mat karo.

#### (d) Flipper ALL-IN forced side show (automatic)
Flipper me all-in karte hi server khud left player se show karata hai. **S → C** `sideShowWinner`:
```json
{ "_id": "...", "winnerId": "...", "looserId": "...", "isDraw": false,
  "isForced": true, "reason": "allInSideShow",
  "flipperAllInShow": true,          // true = chain jaari, agla forced show 3s me aayega (turn null)
  "player1": {...}, "player2": {...} // sirf dono involved ko
}
```
Phir `jokerOpened` (board flip), aur 3s baad agla forced show / `betTurn` / `roundWinner`.

### 7.9 Round khatam — `roundWinner` (S → C)
Teen raste se aata hai, common fields har baar:
```json
{
  "_id": "<matchId>",
  "winnerId": "<userId> | null",
  "winnerCards": [ {card}, ... ],     // zhandu/flipper: joker resolve hua best hand; baaki: dealt cards
  "winnerRank": "Pair of K",
  "rank": "Pair of K",                // winnerRank ka copy
  "winnersCards": [
    { "playerId": "...", "index": 0, "name": "Rahul", "cards": [...], "rank": "Pair of K" }
  ],
  "previousWinnerSeatIndex": -1,
  "nextRoundIn": 24,                  // next round countdown (sec) — isi se timer chalao
  "selfCoin": 15000                   // RECEIVER ke updated coins (pot credit ke baad) — watchers ko nahi
}
```
Path-wise extra fields:

| Path | Extra |
|---|---|
| Sab pack, ek bacha | `player1: {playerId, index, name, cards}`, `player2: {}` |
| Show (2 players) | `player1`, `player2` (compare objects), `isDraw`, `splitAmong: [ids] \| null` |
| Showdown (all-in / side pots) | `isShowdown: true`, `pots: [{potNo, amount, eligible:[ids], winners:[ids], hand}]`, `reveal: { "<userId>": { cards, index } }` (sab non-folded) |

Winner ko pot − 5% commission credit hota hai.

### 7.10 Agla round
- Round end ke **24s** baad naya `matchStart` (agar ≥ 3 players bache).
- Jinke coins `entryAmount` se kam ho gaye ya session band ho gaya → unke liye `selfExitSuccess` (sabko) aata hai — wo seat se hat jaate hain (broke wale watcher ban jaate hain).
- Beech ke 24s me naye players `joinRoom` kar sakte hain.
- Offline players agle round me nahi aate.

---

## 8. Exit

### 8.1 Self exit
**C → S** `selfExit`
```json
{ "isLobby": true }    // true = lobby pe ja raha (watcher ban jaata hai); false/omit = game band
```
**S → C** `selfExitSuccess` — table ke sab players + watchers:
```json
{
  "_id": "<matchId>",
  "roomId": "1",
  "userId": "<jo nikla>",
  "index": 2,                       // uski seat (-1 = nahi mili)
  "previousWinnerSeatIndex": -1,    // nikalne wala hi prev winner tha to -1
  "isLobby": true,
  "selfUser": true                  // receiver khud hi nikla? (watchers ko hamesha false)
}
```
Match me nahi tha → sirf usko: `{ "_id": "_", "roomId": "_", "userId", "index": -1, "selfUser": true, "isLobby" }`

Saath me `updateLobbyList` (global).

> Round chalte hue exit kiya to uski turn aane pe server **2s me auto-pack** kar deta hai.

### 8.2 Disconnect
Socket disconnect = `selfExit` (bina `isLobby`) — baaki players ko `selfExitSuccess`. 2s me wapas connect nahi hua to session close + operator ko result callback. Reconnect hua (same token) to `resyncMatchSuccess` se board wapas.

> Round-end wala `selfExitSuccess` (broke/session closed) me sirf `{ _id, roomId, userId, index }` hota hai.

---

## 9. Errors — `errorLog` (S → C)
Sirf us socket ko jisne request bheji:
```json
{ "status": 400, "message": "Not your turn." }
```
`status` kabhi kabhi missing hota hai (joinRoom / watchRoom ke kuch errors). Sirf `message` pe rely karo.

---

## 10. Unity ke liye important notes / gotchas

1. **Cards sirf `seenCardSuccess` me aate hain.** `matchStart` / `cardDistributeSuccess` me cards nahi — blind player ke cards client ke paas hote hi nahi. Resync me bhi tabhi aate hain jab seen ho.
2. **`selfCoin` ka matlab event ke hisaab se alag hai:** `successPlaceBet` me = chaal chalne wale ke coins; `matchStart` / `joinRoomSuccess` / `roundWinner` me = receiver ke apne coins.
3. **`jokerCards` ke do format hain:** `cardDistributeSuccess` / `jokerOpened` / `successPlaceBet` me `[{ card:{...}, opened, isFixed? }]`; `resyncMatchSuccess` / `watchRoom` me sirf `[{cardId, cardValue, suit}]`.
4. **`gameList` do baar aata hai** — dedupe karo.
5. **`betTurn.timerReset: false`** pe countdown restart mat karo (seen ya resync ka re-emit hai).
6. **`nextRoundIn`** (roundWinner) se next-round countdown chalao, hardcode mat karo.
7. **`players[]` me `null` entries** aa sakti hain (matchStart / joinRoomSuccess) — null-check rakho.
8. Side show abhi auto-accept hai (7.8b) — accept/reject popup ka flow abhi server se nahi aata.
9. Sab gameplay emits `user:<userId>` room pe jaate hain → reconnect ke baad naya socket automatically receive karega; bas reconnect pe `resyncMatchSuccess` se board rebuild karo.
10. `errorLog` "Please retry." = server pe us match ka dusra action lock me hai; thodi der baad same request dobara bhejo.
