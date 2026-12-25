# ZHANDU — Simulation Test Report

**Date:** 2026-11-04
**Scope:** Sirf testing. Repo ke code me **koi change nahi** kiya gaya. Ye file hi nayi hai.

---

## 1. Kaise test kiya

- Har zhandu room (roomId 6, 7, 8, 9, 10 — Bronze se Diamond) me **8 bots** baithe, total 40 bots.
- Asli `gameplay.controller.js` hi chala: real Mongo (local, alag DB `teenpatti_sim`), real Redis (DB 9), asli lock aur asli match cache.
- Sirf do cheezein fake thi:
  - **BullMQ timers** ek virtual clock pe chale (deal, betTurn, 30s autopack, sideShow, 24s next round). Har job usi dispatch se chala jo `startTurnWorker` me hai, isliye 1000+ rounds minutes me pure ho gaye.
  - **`io`** fake tha, jo har emit record karta tha. Bots `betTurn` emit pe hi react karte the, jaise Unity client karta hai.
- Aapka Atlas DB aur chal raha server (port 9073) **chhue nahi gaye**.
- Harness repo ke bahar hai: `C:\Users\cfz\AppData\Local\Temp\claude\5e20dd46e14d58ab\eb8ba8f8-bd4d-40d7-8660-23d4ca2d512d\scratchpad\zhandu-sim\sim.js`

### Har round ke end pe kya check hua

| Check | Matlab |
|---|---|
| `pot == sum(totalBet)` | jitna kata utna hi pot me gaya |
| `payouts (amount + commission) == pot` | pot ka har coin kisi ko mila |
| Side pots | apna alag (independent) side-pot calculation, code ke `pots[]` se match |
| Har pot ka winner | per-player jokers ke saath (all-in wale ke frozen jokers) |
| Show winner / draw split | 2-player final show |
| Show joker rule (§7) | requester button pe ho to agla band joker khule |
| Har user ke coins | `pehle − totalBet + payout == ab` |
| Commission | `payouts[]`, `match.commission`, `houseLedger` teeno match hon |
| Global | total diye coins == bots ke coins + commission |

### Har chaal ke baad kya check hua

- Turn usi ka ho jo packed ya all-in nahi hai.
- Agla turn sahi bettor ko jaaye.
- J2/J3 sahi waqt pe khulein (`movesRound`).
- Live `pot == sum(totalBet)`.
- Side show me sahi banda pack ho (draw me requester).

### Scenarios (har ek ~100 rounds)

| Profile | Kya hota hai |
|---|---|
| `normal` | mix: seen, chaal, raise, pack, show, side show |
| `showHeavy` | jaldi 2 bache aur final show |
| `noFold` | koi pack nahi, lambe rounds |
| `sideShow` | sab seen, round > 5, bahut side show |
| `allinOne` | 1 player kam coins wala |
| `allinMulti` | 3–5 player alag-alag kam coins (odd amounts, isliye odd side pots) |
| `allinAll` | sab kam coins, sab all-in, showdown |
| `allinSide` | 2 all-in + baaki side show |
| `allinShow` | all-in ke baad 2 bettors ka final show |
| `timeouts` | 35% turns pe koi action nahi, 30s autopack |
| `chaos` | double click, double pack, seen + bet ek saath, bot ki chaal aur autopack ek hi time pe, out-of-turn action, min se kam bet, bina permission side show |

---

## 2. Result ek nazar me

| Run | Rounds | Stuck | Server crash / exception | Coins galat hue |
|---|---|---|---|---|
| Seed 777 (poora) | **1104** | **0** | **0** | 347 rounds |
| Seed 2024 (memory kam hone se ~955 pe ruka) | **955** | **0** | **0** | 303 rounds |
| **Total** | **~2059** | **0** | **0** | **650** |

Seed 777 ki coverage: 1103 rounds 8 players ke saath the. End types: show 437, showdown 549, fold-win 118. All-in players 1700 (557 rounds me). Side-pot rounds 549 (max 8 pots ek round me). Side shows 1733. Autopacks 1164. Chaos actions 959.

**Jo sahi nikla:**
- Game **ek baar bhi stuck nahi hua**. Timeout, autopack race, double click aur concurrent actions sab me match aage badha.
- Koi exception ya crash nahi aaya.
- Turn order sahi rahe: 34,643 checks me 0 galat.
- Joker opening sahi rahi: 31,513 checks me 0 galat.
- Bina all-in wale saare rounds ka paisa sahi gaya.
- Fold-win, normal showdown aur side pots (jab show na ho) sab sahi rahe.
- Side show ka winner/loser sahi aaya, draw me requester haara.
- Out-of-turn chaal aur min se kam bet reject hui.
- Double click se double debit nahi hua.

**Jo galat nikla:** Ek hi bug, jo saare 650 kharab rounds ki wajah hai, aur ek validation gap. Details neeche.

---

## 3. BUG #1 (CRITICAL) — All-in ke saath final SHOW pe coins gayab

### Kab hota hai

- Hand me koi **all-in** player baitha hai, **aur**
- Bettors (na pack, na all-in) sirf **2** bache hain, **aur**
- Unme se ek **show** maangta hai (`sideShow` event).

All-in wale zhandu games me ye bahut common hai. Seed 777 me 557 all-in rounds me se 347 (~62%) me ye hua.

### Kya galat hota hai

`gameplay.controller.js` → `sideShow()`:

1. **Line ~1237–1243:** requester se `requesterBet` (= 2 × chaal) kat jaata hai. DB me `pot` aur `playersData.$.totalBet` `$inc` ho jaate hain.
2. **Line ~1263–1267:** all-in contender hai, isliye `resolveShowdown(io, matchData)` call hota hai. Lekin `matchData` wo **purana object** hai jo step 1 se **pehle** padha gaya tha.
3. **Line ~417:** `resolveShowdown` → `buildSidePots(matchData.playersData)` purane `totalBet` se pots banata hai. Requester ka show bet kisi pot me hai hi nahi.

### Natija

- **Requester ka poora show bet gayab** ho jaata hai. Coin kat gaya, par kisi ko credit nahi hua, commission me bhi nahi gaya. DB me `pot` bada hai, lekin `payouts` ka total chhota hai.
- Side pots ke layers galat bante hain. Upar wala "refund" layer galat bande ko chala jaata hai. Test me 273 baar pot ka winner galat aaya (`SIDEPOT_WRONG_WINNER`).
- Kabhi kabhi ek pot hi kam ban jaata hai (`SIDEPOT_COUNT_MISMATCH`).

### Kitna nuksaan (test me)

- Seed 777: 347 rounds, **278,080,000 coins** gayab (global conservation diff).
- Seed 2024: 303 rounds, **261,984,000 coins** gayab. Ek round me sabse zyada 3,200,000.
- Dono runs me **100% kharab rounds** isi pattern ke the. Kisi aur path pe paisa galat nahi gaya.

### Ek asli example (match `6aea73f513e5dd0a60a087f3`, room 8 Gold, boot 10000)

| Player | Seat | Final totalBet | Halat |
|---|---|---|---|
| `…8839` | 0 | 590000 | bettor, **show maanga** |
| `…883c` | 1 | 290000 | bettor |
| `…883f` | 2 | 201306 | all-in (3 jokers) |

- `8839` ka show se pehle `totalBet` 270000 tha. Show bet 320000 (2 × 160000) kata, to 590000 ho gaya.
- DB `pot` = 1,081,306.
- Code ne pots banaye: 603918 + 137388 + 20000 = **761,306**.
- `payouts` total = 761,306. **320,000 coins kisi ko nahi mile.**
- Top layer (20000) `883c` ko "refund" mila. Sahi hisaab se `8839` ka 300000 refund banta tha.

### Reproduce karne ka tareeka (manual)

1. Zhandu room, 3 players: A, B, C.
2. C ke coins kam rakho taaki wo all-in ho jaaye.
3. C all-in kare. A aur B bet karte rahein.
4. A ke turn pe A `sideShow` bheje. Bettors 2 hain, isliye ye final show hai.
5. `matchHistory` me dekho: `sum(payouts.amount + payouts.commission) < pot`. A ke coins usse zyada kate jitna use wapas mila.

---

### Status: ✅ FIXED (2026-11-04)

`sideShow()` me `resolveShowdown` se pehle match Mongo se fresh padha jaata hai (1 line). Purane `sideShowOld` (kisi socket event se juda nahi) ko nahi chheda.

Fix ke baad 304 rounds dobara chalaye (seed 4242). Inme 145 all-in rounds, 143 side-pot rounds aur 134 shows the. Result: **0 failure, 0 coins gayab, global diff 0, 0 stuck**.

---

## 4. BUG #2 (MEDIUM) — Server side show ki shartein check nahi karta

> **Status:** Abhi fix NAHI kiya (user ke kehne par). `PENDING.md` #4 me likha hai.

`sideShow()` (line ~1184) server pe ye check **nahi** karta:

- saare active players seen hon,
- zhandu me round > 5 ho,
- zhandu §6: teeno joker khule hon aur requester ka ≥1 seen move ho.

Ye shartein sirf `sendBetTurnEmit` ke `showEnable` flag (line ~316–320) me hain, jo client ko button dikhane ke liye jaata hai.

**Test:** chaos mode me 136 baar `showEnable: false` hote hue side show bheja. Server ne **112 baar accept kar liya**: requester ka bet kata aur ek player pack ho gaya. Baaki 24 me coins kam hone ki wajah se reject hua.

**Asar:** Modified client (ya client bug) round 1 me, blind ke saath, joker khulne se pehle side show kara sakta hai. Paisa conserve rehta hai, lekin game ka rule toot jaata hai.

---

## 4b. Note — match start ke pal join (bug nahi)

10-round verification run me room 9 me 8 bande ek saath join hue. Match start ke pal ek banda seat pe aa gaya par us round ke cards nahi mile, agle round se khela. User ke hisaab se ye functionality hai (banda agle match me khelta hai). Paisa safe raha. `PENDING.md` #7 me note hai.

---

## 5. Observation (bug nahi, decision chahiye)

**Refund layer pe bhi 5% commission.** Side pots me jab top layer me sirf ek hi eligible player ho (uska apna extra paisa jo kisi ne match nahi kiya), `splitPotEqually` us pe bhi commission kaat leta hai.

Example: upar wale match me `883c` ko 20000 ke refund layer pe 19000 mila aur 1000 house ne rakh liya.

Standard poker/teen patti me uncalled bet bina commission ke wapas hota hai. Ye intentional hai ya nahi, aap decide karein.

---

## 6. Is test me kya cover NAHI hua

- **Socket layer:** asli socket.io connection aur Redis adapter nahi chale, handlers seedhe call hue.
- **Asli BullMQ:** cross-process (PM2 cluster) timing nahi chali. Virtual clock me ek waqt pe ek hi job chalta tha, sirf chaos race me do cheezein saath chalti thi.
- **Disconnect / `selfExit` / reconnect / `resyncMatch` / watchers:** test nahi kiye.
- **Hand evaluator:** wild cards ka best hand (`evaluateBestHandWithJoker`) code ka hi use hua. Ranking compare alag likha gaya, lekin joker resolution independent verify nahi hua. Uske liye `test/winnerRank.test.js` hai.
- **Seed 2024 run** ~955 rounds pe ruk gaya, kyunki system me memory kam thi. Uske 955 rounds ka data DB se verify kiya gaya.
