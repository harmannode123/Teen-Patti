# Pending Work

Is file me wo cheezein likhi hain jo abhi baaki hain / baad me karni hain.

---

## 1. `placeBet` — raise functionality baad me hatani hai

**File:** `controller/v1/gameplay.controller.js` → `placeBetCore` / `placeBet`

**Point:** Abhi placeBet me agar amount aa raha hai to jitna amount aa raha hai user usse **zyada bhi laga sakta hai** (raise wali functionality ki wajah se). Ye raise functionality baad me **hatani hai** — user ko sirf jitna required amount hai utna hi lagana chahiye, usse zyada nahi.

**Related code:**
- `let { amount, isPacked, isRaisebet } = data;` — raise flag input me aata hai
- `amount = isRaisebet ? Number(currentBet) * 2 : Number(currentBet)` — `isRaisebet` true hone par bet double (zyada) ho jaata hai
- `...(!matchData?.raise && isRaisebet ? { raise: true } : {})` — match par raise flag set hota hai

**Status:** Pending (baad me hatana hai)

---

## 2. Winner rank me detail bhejna ("Pair of K", "Trail of A", etc.)

**File:** `helper/utils.js` → `getHandRankName` / `resolvePlayerHand`, `controller/v1/gameplay.controller.js` → `roundWinner` payload (`rank` per player, `winnerRank`)

**Point:** Abhi `rank` me sirf naam jaata hai ("Pair", "Trail", "Sequence"...). Evaluator ke result me detail pehle se hai (`pairValue`/`kicker`, `high`) par naam me nahi judti. Chahiye:

| Rank | Label |
|---|---|
| Trail | Trail of K |
| Pure Sequence | Pure Sequence A-K-Q |
| Sequence | Sequence 7-8-9 |
| Color | Color K high |
| Pair | Pair of Q |
| High Card | High Card A |

**Dhyaan:**
- `rank` field Unity client parse karta hai, use mat badlo. **Naya field** (jaise `rankLabel`) add karo, purana `rank` waisa hi rahe.
- Value → letter mapping chahiye (14→A, 13→K, 12→Q, 11→J). A-2-3 sequence ka `high` 13.5 hai, use alag se handle karna.
- Zhandu/flipper me joker se bana hand hi label me aayega (jaise 7-8-9 ki jagah 8-9-10), `usedCards` se match karega.

**Status:** ✅ DONE 2026-10-10 — user ke kehne par alag field NAHI banayi: `rank` / `winnerRank` me hi detail string jaati hai (`getHandRankLabel`, `utils.js`). Unity client ko `rank` string ab "Trail of Q" jaisi milegi, parse adjust karna ho to client side dekh lo.

---

## 3. Mongo outage me match stuck ho jaata hai — recovery banani hai

**Files:** `helper/turnTimer.helper.js` (worker + `scheduleFlow`), `controller/v1/gameplay.controller.js` (`_flow*` handlers, `placeBet` catch), `app.js` (mongoose connection events), naya `helper/mongoGuard.helper.js` (redisGuard ki tarah)

**Kya hua (2026-10-09):** laptop ka internet/DNS kuch der gaya → Atlas se `MongoServerSelectionError` / `getaddrinfo ENOTFOUND`. Usi waqt Zhandu Silver (roomId 7, match `6ac69dc2cb5cd5da7e611580`, pot 130000, 3 players, movesRound 2) ka autopack fire hua → `placeBetCore` ka `findOneAndUpdate` fail → catch ne sirf log kiya → BullMQ ko job "success" dikha, delete ho gaya → agla betTurn kabhi schedule nahi hua. Mongo me `start:true, end:false` padha hai, Redis cache TTL se gayab, koi pending job nahi. Khud kabhi theek nahi hoga.

**Gap:**
- Har `_flow*` handler aur `placeBet` ka catch error nigal leta hai → BullMQ retry (`attempts`) kabhi nahi chalta. Flow jobs pe waise bhi `attempts: 1` hai.
- Redis guard jaisa Mongo guard nahi hai → Mongo down me bhi jobs fire hote rehte hain aur mar jaate hain.
- Boot pe / periodically koi "stuck match sweep" nahi hai.
- Chhota leak: `turn:autopack:jobs` hash me ~700 purani entries (autopack naturally fire hone pe `hdel` nahi hota, sirf `cancelAutoPack` me).

**Karna kya hai:**
1. **Stuck-match sweep** (sabse zaroori): boot pe + har ~60s — `start:true, end:false` matches jinka `updatedAt` 30s+grace se purana aur koi pending autopack nahi → us match ke `turn` ke liye `betTurn` enqueue. `waitForNextRount:true` wale purane docs → `startNext` enqueue. Handlers already validate karte hain, to double-fire safe.
2. **Mongo guard**: `mongoose.connection.on("disconnected")` → BullMQ workers pause, `reconnected` → resume (redisGuard pattern reuse).
3. Handlers me Mongo network error (`MongoServerSelectionError`/`MongoNetworkError`) rethrow karo + flow jobs pe `attempts` + exponential backoff.
4. Worker me autopack fire hone pe `hdel turn:autopack:jobs <matchId>`.

**Abhi stuck room chalu karne ka manual tarika (bina code):** server+Redis+Mongo chalu rakh ke `turnQueue.add("betTurn", { matchId, playerTurnId: <match.turn> })` ek baar daal do → turn emit + 30s autopack arm → players na ho to fold chain se round khatam, pot normal credit, agla round seed. Match doc delete karna last option (pot refund manually karna padega).

**Status:** Pending (2026-10-09 ko note kiya, baad me karna hai)

---

## 4. Side show ki shartein server pe check nahi hoti

**File:** `controller/v1/gameplay.controller.js` → `sideShow()` (non-show / 3+ bettors wala raasta)

**Kya mila (2026-11-04, `ZHANDU_TEST_REPORT.md` Bug #2):** Side show ki shartein sirf client ke `showEnable` flag (`sendBetTurnEmit`) me hain. Server `sideShow()` khud kuch check nahi karta. Simulation me `showEnable: false` hote hue 136 side show bheje, server ne 112 accept kar liye: requester ka bet kata aur ek player pack ho gaya. Matlab modified client (ya client bug) round 1 me, blind ke saath, joker khulne se pehle side show kara sakta hai. Coins conserve rehte hain, sirf game ka rule toot-ta hai.

**Karna kya hai:** `sideShow()` me `const show = ...` ke baad, coins kaatne se **pehle**, `!show` hone par wahi shartein lagao jo `showEnable` me hain:
- saare active bettors `isSeen`
- `round > 5` (zhandu/flipper), `round > 3` (baaki variants)
- (optional, zhandu §6) teeno joker khule + requester ka `seenMoves >= 1` — `gameplay.controller.md` me ye rule likha hai par code me kahin nahi hai

Fail ho to `errorLog` ("Side show not allowed right now.") aur return, turn wahin rahe.

**Flipper me bhi same (2026-11-04, flipper live test N5):** round 1 me BLIND T1 (koi seen nahi) ne `sideShow` bheja, server ne accept kar liya aur T1 ne T0 ko hara diya. Flipper §3 ki shart (saare bache hue seen + requester `seenMoves >= 1`) sirf purane `sideShowOld` me hai, active `sideShow()` me nahi. Genuine client me button hi nahi dikhta (`showEnable` false), isliye sirf modified client / direct socket event se possible hai.

**Status:** Pending (user ke kehne par baad me karna hai)

---

## 5. Final show (2 players) ke `roundWinner.selfCoin` me credit se pehle wale coins

**File:** `controller/v1/gameplay.controller.js` → `sideShow()` ka `if (show)` raasta (same code `sideShowOld` me bhi)

**Kya mila (2026-11-04, flipper live test N2):** final show jeetne wale ko `roundWinner` me `selfCoin: 98000` gaya, jabki credit ke baad asli 105600 the. Wajah: `roundWinner` emit pehle hota hai, `creditWinnerPot` / `splitPotEqually` baad me. **Sirf UI ka issue** — DB coins, pot, commission sab sahi (economy check pass). Saare variants pe lagta hai.

**Karna kya hai:** credit ko `roundWinner` emit se pehle le jao, phir `userSchema.find({ _id: { $in: players } }).select("coins")` se fresh coins padh ke `selfCoin` bhejo. Ye fix try karke N2/N3 pe verify ho chuka tha (36/36 pass), user ke kehne par revert kiya.

**Status:** Pending (baad me karna hai)

---

## 6. Autopack ek baar fire nahi hua — confirm NAHI hua

**Kya hua (2026-11-04, flipper full live run N6):** T0 ko `betTurn` mila, 29s wala autopack 45s tak nahi chala → match atak gaya. Par N6 akele chalaya (29.07s pe pack) aur N5+N6 saath chalaye — dono baar PASS. Usi waqt ek doosra Zhandu simulation bhi isi machine ke Redis pe chal raha tha (pehle wo db 9 saaf kar raha tha), to environment ka asar ho sakta hai. Reproduce nahi hua.

**Karna kya hai:** live server pe nazar rakhna. Dobara dikhe to `turn:autopack:jobs` hash aur BullMQ `bull:turn-timer:delayed` me us match ka job check karna. #3 wala stuck-match sweep aise case ko bhi bacha lega.

**Status:** Watch (bug confirm nahi)

---

## 7. Match start ke pal join karne wala banda us round me bina cards ke baithta hai

**File:** `controller/v1/gameplay.controller.js` → `joinRoomNew` (seat wali `findOneAndUpdate` me `start: false` ki shart nahi hai)

**Kya dikha (2026-11-04, zhandu simulation, room 9):** 8 bande bilkul ek saath join kiye. Teesre join pe `startMatch` chala, aur usi pal ek aur banda seat pe add ho gaya. Wo `players` me tha par `playersData` me nahi (cards nahi, turn nahi, boot nahi kata). Agle round se normal khela. Paisa safe raha.

**Note:** User ke hisaab se ye **bug nahi, functionality hai** — banda seat le leta hai aur agle match se khelta hai. Sirf note ke liye likha hai. Client pe us round me wo bina cards ke seat pe dikhta hai, agar kabhi UI confuse kare to yahan se dekhna.

**Status:** Note (koi kaam zaroori nahi)

---

## 8. Mongo indexes — `gameSession` aur `users` sweep pe index nahi hai

**Files:** `model/gameSession.model.js`, `model/user.model.js`

**Kya mila (2026-11-04, `explain` se check kiya):** Game ki hot queries theek hain — `{turn,start,end}` aur `{players,end,createdAt}` index use karti hain; `match` collection me sirf 20–40 docs rehte hain (round khatam -> history me move + delete), to wahan ka COLLSCAN koi problem nahi. History/admin list bhi index use karte hain. Par ye dono collections roz badhti hain aur inki queries poori collection scan karti hain:

| Query | Kahan | Abhi | Chahiye |
|---|---|---|---|
| `gameSession.find({ userId, netResult })` + sort `createdAt` | `user.controller` game-history API, admin `userId` filter | SORT <- COLLSCAN (gameSession pe sirf `_id` index hai) | `{ userId: 1, createdAt: -1 }` |
| `gameSession.find({ settlement, sendCallback, ... })` | `worker/callbackWorker.js` har sweep | COLLSCAN | `{ settlement: 1, sendCallback: 1 }` |
| `users.aggregate($match { sessionActive, sessionClosed })` | `worker/settlementWorker.js` har sweep | COLLSCAN (`{userId, sessionClosed}` index yahan kaam nahi aata, query me `userId` nahi) | `{ sessionClosed: 1, sessionActive: 1 }` |

**Asar:** abhi data kam hai to kuch nahi dikhta. Live ke kuch hafte baad workers aur game-history API dheemi padengi (har closed session / har launch ek naya doc).

**Karna kya hai:** teeno model files me ek-ek `schema.index(...)` line (game code nahi chhedna). Atlas pe pehli baar index build hoga — bade data pe off-peak me deploy karna.

**Status:** Pending (user ke kehne par baad me)
