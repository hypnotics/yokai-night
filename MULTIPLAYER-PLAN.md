# Yokai Night Parade: multiplayer plan

A plan for turning `yokai-night.html` into a 2–3 player co-op game. No code has been changed yet.

**In short:** a co-op version where each player is a different yokai and you share one pool of allies works well. Pressing G to take the front of a single shared parade is the weak spot. Instead, give each player their own parade, and let the two parades merge when the players regroup. For networking, use a direct browser-to-browser connection (WebRTC) where one player hosts. The site stays static, which fits how it's published today.

---

## 1. How the game is built today

Everything assumes a single player:

- **One file, no server.** `yokai-night.html` is a static page (~118 KB) with three.js r128 loaded from a CDN. By default there's nowhere to run shared game logic.
- **One player object.** All game state lives in global variables, and the one player `P` is referenced about 200 times. Villagers, samurai, hunters, the Gashadokuro and the bone army all look for "the player" (`perceive()`, `unseen()`, `kill()`). Death ends the game, and the camera and HUD follow `P`.
- **The parade follows `P`.** It's a conga line where each ally follows the one in front, with `P` at the head (`updAllies`). Allies more than 16 m behind teleport. The party scare is centred on `P` (`partyScare`), and allies vanish when `P` hides.
- **Lots of randomness.** About 66 random calls (spawns, wandering, hiding spots) each frame, with no seed and a variable time step.

Any multiplayer version starts with the same refactor: turn `P` into a list of players. Then the AI picks a target (the nearest player it can see), each player gets their own detection meters, and each machine has its own camera and HUD.

---

## 2. Networking options

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **1. Direct connection, one player hosts (WebRTC, e.g. PeerJS / Trystero)** | The host's browser runs the whole world (villagers, Gashadokuro, skeletons, allies). The guest controls their own yokai locally and sends position and actions. The host sends world updates 10–20 times a second, and the guest smooths them out. | Stays a static site, so current publishing still works. Almost no running cost. Closest to the current code. Cheating doesn't matter in co-op. | About 10–15% of connections need a relay (TURN) service to get through some networks. If the host leaves, the game ends. The host has zero lag and the guest has a little. |
| **2. Room server (PartyKit / Cloudflare Durable Objects, Colyseus, Supabase Realtime)** | Same host-runs-the-world model, but messages go through a small hosted "room". Later the world logic could move onto the server. | Always connects. Room codes, rejoining and lobbies are easy. Could grow to more players. | A backend to deploy and pay for. Moving the logic onto the server is a big refactor, because game logic and three.js models are interleaved. |
| **3. Lockstep (only inputs are sent; both machines simulate identically)** | Seeded randomness, fixed time step, both browsers stay in sync. | Very little data sent. | Fragile: floating-point and frame-timing differences in physics, AI and pathfinding make the two games drift apart. Not recommended. |
| **4. Couch co-op on one machine** | Split screen with two cameras (`setScissor`), keyboard plus a gamepad. | No networking at all. Fastest to build and a good way to test the design. | Draws the scene twice, which is heavy. Same room only, and no touch devices. |

**Recommendation:** option 1 with a hosted relay (TURN) as backup. If reliable room codes and rejoining matter, use option 2 as a message relay while keeping the host-runs-the-world model. Option 4 is a cheap way to try the co-op design before committing to networking.

### What gets sent (option 1)

- **Guest → host, about 20 times a second:** position, direction, hidden state, plus one-off events (own scare, parade scare, hide, recruit, give ally).
- **Host → guest, 10–20 times a second:**
  - Positions and states of villagers, guards, the Gashadokuro, skeletons and allies.
  - The clock, the score and the party list.
- **Host → guest, one-off events:**
  - Banners, sound effects, particle bursts, deaths, revives, end of game.
- **On the guest:** smooth the movement of everything controlled by the host, and run its own yokai locally so controls feel instant.

---

## 3. Gameplay: the proposed design

The starting proposal: co-op, each player picks a different yokai, one shared parade. G moves you to the front of the parade so you control it, and both players can trigger the parade attack or their own attack.

**What works well:**
- **Different yokai per player.** Their kits complement each other: the Kappa scouts through water, the Tanuki hides anywhere as a statue, and the Neko-mata has a cone fear. With three starter yokai that caps you at 2–3 players, which is a good size.
- **A shared pool of allies.** One parade grows faster, and "a parade of 4 drives off the Gashadokuro" becomes a natural team goal.
- **Everyone keeps their own attack, and anyone can trigger the parade.** Good, as long as:
  - the parade scare comes from the parade's position, not the presser's;
  - the 14 s cooldown is shared and visible to both;
  - optionally, pressing it within a second of each other gives a bonus ("double drum").

**Where pressing G to lead gets awkward:**
1. **Fighting over control.** Both players can press G, so control bounces back and forth. Whoever isn't leading has nothing to do with the parade.
2. **Snapping on handover.** If you're far away when you take over, the parade either walks a long way to reach you or teleports (the current code teleports allies more than 16 m behind).
3. **Hiding conflicts.** The parade vanishes when its leader hides. If one player hides and the other is spotted, it's unclear what the parade should do.
4. **Doesn't fit the stealth game.** Hiding works best spread out, and the parade works best together. "One leads, one tags along" removes the reason to split up.

---

## 4. Recommended design: two parades that merge

- **Each player leads their own parade.** An ally follows whoever recruited it, so both players always lead something.
- **Small parade scares on their own.** Each player's parade can scare on its own, weaker and with its own cooldown.
- **Merge for the big scare.** When the two parades are close together (about 10 m), they join into one procession. The merged scare is stronger, and only a merged parade of 4+ can drive off the Gashadokuro.
- **G becomes "give ally"** (hand one to your partner) or "call the parade together".

This gives the night a co-op rhythm: **split up to scout and recruit, then regroup for big scares and the Gashadokuro**. Nobody fights over control.

**Fallback, if a single parade is preferred:** handle the leader like a baton.
- Only take over when you're within about 6 m of the front of the parade.
- Add a cooldown on taking over.
- The partner stays free to scout.

---

## 5. Systems that need co-op rules either way

- **Death and revive.** Right now death ends the game, which in co-op leaves one player watching for minutes. Instead:
  - A downed yokai becomes a hitodama (spirit flame).
  - The partner revives them by touching it.
  - The game only ends if both are down.
- **The Gashadokuro.** Detection meters become per player, and it hunts the nearest player it can see.
- **The final round.**
  - The twice-as-fast Gashadokuro hunting one player while the skeletons chase the other is a strong, tense moment.
  - Scale the army to the player count (for example 4 + 2 per player).
- **Difficulty.** Scale the number of armed guards with the player count (today: `3 + time/75`).
- **Balance.** Two players find allies roughly twice as fast. Either raise the threshold for driving off the Gashadokuro (`BANISH = 4`) or count players as parade members.
- **Score.** Use a shared score with a per-player breakdown on the end screen. A combo could chain across both players.
- **Starter yokai.** The chosen starter yokai is removed from the hidden allies. With two players, two of the three starters are taken.
- **Things that change in multiplayer:**
  - Pausing has to become a "partner paused" notice.
  - The clock comes from the host.
  - Music and banners stay local to each player.
  - The menu needs a lobby with a room code.

---

## 6. Build phases

1. **Turn `P` into a list of players.**
   - Keep single player working throughout.
   - The AI picks targets (nearest visible player).
   - Per-player detection meters, camera and HUD.
2. **Co-op rules.**
   - Revive.
   - Two parades that merge, and giving an ally to your partner.
   - Scaling for player count, shared score, end screen.
   - Couch co-op (option 4) can be used here to test the design before networking.
3. **Networking (option 1).**
   - Lobby with a room code.
   - The host sends world updates; the guest sends inputs and smooths movement.
   - One-off events (scares, kills, banners).
   - Handling disconnects.
   - A relay (TURN) as backup.
4. **Testing and tuning.**
   - Two browser tabs connected locally, then real playtests on two machines on different networks.

**Optional step 0:** split the 120 KB file into a few modules first (about 30 minutes). Every later read and edit then gets cheaper.

---

## 7. Effort estimate (Claude Opus 5.5)

| Phase | Tool calls | Input tokens (mostly cached) | Output tokens | Agent time |
|---|---|---|---|---|
| 1. Turn `P` into a list of players, AI targeting | 30–50 | 3–6M | 40–70k | 45–90 min |
| 2. Co-op rules | 40–60 | 4–8M | 50–80k | 1–2 h |
| 3. Networking | 50–80 | 6–12M | 60–100k | 1.5–3 h |
| 4. Testing and tuning | 30–60 | 3–8M | 30–50k | 1–2 h |
| **Total** | **~150–250** | **~15–35M** | **~200–300k** (up to ~500k with thinking) | **~4–8 h** |

**Calendar time:** realistically **1–3 days**, spread over 3–6 sessions. The person playtesting is the bottleneck:
- Netcode only feels right after real playtests on two machines. Expect 2–4 rounds of feedback.
- Someone needs an account with a TURN relay provider.
- Headless Chrome renders this game very slowly in software, so automated testing only covers parts of it.

---

## 8. Cost estimate

Opus 5.5 API prices, per million tokens:

| | Price |
|---|---|
| Input (uncached) | $4.00 |
| Output (including thinking) | $20.00 |
| Cache read | $0.20 |
| Cache write, 1-hour lifetime | $8.00 (2× input) |
| Cache write, 5-minute lifetime | $5.00 (1.25× input) |

| | Low (~15M input) | High (~35M input) |
|---|---|---|
| Cache reads (~90% of input) | 13.5M × $0.20 = $2.70 | 31.5M × $0.20 = $6.30 |
| Cache writes | ~1M × $8 = $8 | ~2.5M × $8 = $20 |
| Output, code plus thinking | 250k × $20 = $5 | 500k × $20 = $10 |
| **Total** | **≈ $15** | **≈ $36** |

**Expect roughly $15–40 at API rates.**
- **Biggest cost:** cache writes. Long breaks between sessions (over an hour) push the cost up.
- **What would raise it:** subagents, or more rounds of playtest feedback than the 2–4 assumed.
- **What would lower it:** splitting the file into modules first.
- **On a Claude Team or Enterprise plan:** you aren't billed per token. The work counts against the plan's usage limits instead; check them with `/usage` in Claude Code.

---

## 9. Open decisions

- **Parade design:** two parades that merge (recommended), or one shared parade with baton handover?
- **Networking:** WebRTC with one player hosting (recommended), or a room server for reliable room codes and rejoining?
- **Player cap:** 2 players, or 3 (one per starter yokai)?
- **Revive:** use the hitodama revive, or does a downed player sit out until dawn?
- **Split the file:** split `yokai-night.html` into modules before starting?
