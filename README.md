# Mosquito Bat Battle 🦟 — Online Multiplayer Edition

A standalone HTML5 canvas game (vanilla JS, no frameworks) upgraded from local
2-player / 1-keyboard to **online multiplayer over invitation links**, powered by
**Supabase Realtime** (Broadcast + Presence) with a **host-authoritative** simulation.

Everything lives in one file: `index.html`. Deploy it anywhere static — Vercel recommended.

---

## What's included

- **Main menu** → `🏠 LOCAL MULTIPLAYER` / `🌐 ONLINE MULTIPLAYER` selector.
  Local mode is untouched (same keys, same flow).
- **Create a Room** → 8-char room ID, waiting lobby, invite link
  (`https://your-app.vercel.app/?room=AB12CD34`), Copy Link + native Share buttons.
- **Join from link** → `?room=` is auto-detected → Join Game screen (name + control
  choice) → lobby for both players.
- **Independent controls** — each player picks **WASD + SPACE** or **ARROWS + ENTER**
  on their own device. Both players can even pick the same preset.
- **Lobby** — room ID, invite link, player cards (name / connection dot / controls /
  ready), ready toggles, host-only **START GAME** (enabled when both ready).
- **Real-time sync** — positions, movement, swings, mosquito AI/spawns/eliminations,
  collisions, scores, combos, timer, power-ups, events (swarm/darkness/wind/storm/golden),
  boss HP, taunts, pause, game over, rematch.
- **Connection handling** — Connecting/Connected/Reconnecting/Disconnected states,
  auto-reconnect with backoff, room identity preserved on refresh/rejoin, freeze
  overlay when the guest loses the host, "host left" notice, high-latency warning,
  ping display in the HUD.
- **Room rules** — max 2 players, host arbitrates slot claims (a third player gets a
  friendly *Room is full*), 45 s reconnection window, rooms live only while the host
  is connected.

---

## 1. Supabase setup (~3 minutes)

1. Go to <https://supabase.com/dashboard> → **New project**
   (any org / free plan is fine; no database tables are needed).
2. Wait for provisioning, then open **Project Settings → API** (or *Data API* settings).
3. Copy two values:
   - **Project URL** — looks like `https://abcdefgh.supabase.co`
   - **Project API key** → the **publishable** key (`sb_publishable_...`)
     or, on older projects, the legacy **anon / public** key (`eyJ...`).
     Both are client-safe public credentials.
   > ⚠️ Never paste the **secret** key or a **service_role** key into the HTML.
4. **Realtime** is enabled by default on every project — nothing to toggle.
   Broadcast/Presence channels are ephemeral (no RLS tables involved), and slot
   claiming is enforced host-side, so the defaults are enough.
5. Open `index.html` and paste into the clearly marked **CONFIG** section near the
   top of the `<script>`:

   ```js
   /* ================================================================
    * ==================  ONLINE MULTIPLAYER CONFIG  ==================
    * ================================================================ */
   const SUPABASE_URL = 'https://YOUR-PROJECT-ID.supabase.co';
   const SUPABASE_ANON_KEY = 'YOUR-PUBLISHABLE-ANON-KEY';
   ```

   The Supabase JS client loads from CDN
   (`cdn.jsdelivr.net/npm/@supabase/supabase-js@2`) — no build step.

---

## 2. Deploy to Vercel

**Option A — Git (recommended)**

1. Push the repo (contains `index.html` + `vercel.json`) to GitHub/GitLab.
2. <https://vercel.com/new> → **Import** the repo.
3. Framework preset: **Other** (no build command, output dir = root). Deploy.

**Option B — CLI**

```bash
npm i -g vercel
vercel          # follow the prompts (or: vercel --prod)
```

Your invite links will use the deployed origin, e.g.
`https://mosquito-bat-battle.vercel.app/?room=K7QM2XPD`.
Query-string routing works out of the box on Vercel static hosting — no rewrites needed.

> Re-deploying while a match is live is fine: players' channels reconnect
> automatically; refresh the page mid-session and the same room/slot is resumed.

---

## 3. How to play online

1. **Host:** open the site → select `🌐 ONLINE MULTIPLAYER` → **PLAY ONLINE** →
   **CREATE A ROOM**. Pick mode/difficulty as usual, choose your controls in the lobby.
2. **Share** the link (Copy Link / Share button → WhatsApp, Discord, anything).
3. **Guest:** opens the link → enters name → picks controls → **JOIN ROOM**.
4. Both press **READY**; the host's **START GAME** unlocks → match begins on both devices.
5. End of match: identical winner/scores on both screens → **Play Again** (either
   player can request the rematch).
6. Pause (**ESC** / **P** / button) is synced — one pause pauses the match for both.

---

## 4. Architecture notes

| Concern | Approach |
|---|---|
| Transport | Supabase Realtime channel `mbb-<ROOMID>` per room |
| Gameplay data | `broadcast` — inputs (20 Hz), state snapshots (15 Hz), lobby/sync events |
| Occupancy | `presence` — names, controls, ready flags, connection dots |
| Simulation | **Host-authoritative**: Player 1's browser runs the whole game; Player 2 sends `{mx,my,sw}` inputs and renders snapshots |
| Smoothness | Guest interpolates positions/angles exponentially (`1-e^(-14dt)`); rAF render loop, no per-frame DB writes |
| Visual FX | Host queues kill/spark/splat/banner/taunt events; each snapshot ships the queue; guest replays them locally (particles, sounds, splats) |
| Snapshot size | Compact arrays + rounded values (~2–4 KB per snapshot at full swarm) |
| Reconnect | Channel status callback + resubscribe w/ backoff; `hello` re-admits the same session ID; 45 s slot grace; guest freezes + overlay after 5 s of silence; host auto-pauses after 12 s of guest silence |
| Slot security | Host is the arbiter: `join` → `join-ok` / `join-full`; presence alone can't claim a slot |
| Session resume | `sessionStorage` keeps room/sid/name/controls across refreshes |

---

## 5. Testing checklist

- [ ] 1. Host creates a room, shares the link.
- [ ] 2. Guest opens the link **on a different device** (phone/laptop/another browser).
- [ ] 3. Both reach the lobby; names, dots and controls render correctly.
- [ ] 4. Each player independently selects WASD or Arrows; lobby reflects both.
- [ ] 5. Both press READY → host's START enables → game starts on both screens.
- [ ] 6. Both move and swing **simultaneously** (each on their own keyboard).
- [ ] 7. Mosquitoes, kills, scores, combos, timer and power-ups match on both screens.
- [ ] 8. Timer hits 0 → same winner + final scores on both game-over screens.
- [ ] 9. Play Again (from either side) → rematch starts on both.
- [ ] 10. A third device opens the link → **"Room is full"** message.
- [ ] 11. Kill the guest's Wi-Fi briefly → reconnect overlay → game resumes in the same room (also test a page refresh mid-lobby).
- [ ] 12. Host closes the tab → guest sees **"Host left"**; rooms clean up.
- [ ] 13. **Local multiplayer regression:** menu → LOCAL → PLAY → WASD vs Arrows still works exactly as before.
- [ ] 14. Pause (ESC) from either side pauses both; Restart/Rematch syncs.
- [ ] 15. HUD shows 🟢 + ping ms; ping > 250 ms shows the latency warning.

---

## Scope (v1 online)

2 players per room · no accounts · no matchmaking · no room directory · no chat ·
same game modes as local (Classic / Time Attack / Survival × Easy / Medium / Insane).
