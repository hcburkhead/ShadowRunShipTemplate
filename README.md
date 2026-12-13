# Helicarrier Power Dashboard

Holographic ship-status console for tabletop RPG / DM use. A Three.js wireframe
of the Helicarrier with live damage, power, and flight readouts. Static site —
no build step; just open the files (or host on GitHub Pages).

## Files
> Module imports carry a `?v=N` cache-buster (`operator.html`, `index.html`). Bump it
> whenever `ship-model.js` or `signal-breaker.js` changes, or browsers holding the old
> module will fail to load the console.

- `operator.html` — the DM control surface, with the holographic display
  embedded. Drives everything below.
- `index.html` — the holographic display: a perspective view + four profile
  views (dorsal / port / fore / aft), driven by shared state.
- `holo.html` — standalone holo view.
- `signal-breaker.js` — the SIGNAL BREAKER code-breaker challenge: the shared
  rules (scoring, sync-state validation) plus the player board. Imported by
  `operator.html`.
- `ship-rooms.js` — the ship interiors (bridge + AI core, command offices, engine room +
  reactor) drawn inside the hologram.
- `crew-figures.js` — the crew hologram figurines (Three.js primitives) shown on the
  ship display.
- `ship-model.js` — the shared power/damage model (pure functions + sync
  constants); both `operator.html` and `index.html` import it, so the math
  lives in one place.
- `gas/ship-commands.gs` — Google Apps Script helper for sending remote GM
  commands to the ship from a Google Sheet (see "Remote commands" below).
- `gas/ship-link-client.html` — paste-in block for the CASPER TACTICAL OS
  player terminal (GAS web app): the `establish helicarrier uplink` hack roll
  and the SSH-style remote ship-terminal session. Runs entirely in the
  browser — no Apps Script permissions. Install notes are in the file header.
- `Helicarrier.fbx` — the ship model. `sts.png` — logo. `vendor/` — Three.js.

State syncs via localStorage + BroadcastChannel, with optional Firebase for
cross-device play.

## Power model — three separate physical systems
The ship runs on three independent power systems that work together to keep it in
a nominal state; each feeds every system (engines / drones / weapons / shields):
- **Core reactor — 100%.** Its own physical system. Core (main) power comes
  straight off the reactor: **ONLINE = 100%**, **DAMAGED = 50%**, **OFFLINE = 0%**.
  At 100% every system is fully fed and **players do nothing**. If the reactor is
  hit (by the DM or players), core power drops and players fall back to the
  reserves — restore the reactor via DM challenges.
- **Auxiliary — up to 50%.** A separate reserve players route into a starved
  system to bring it back to **sub-optimal** levels when core power is down. The
  DM can damage the aux bank; *not* drained by ship integrity. If the DM damages
  it fully, aux **locks out** for players (a global "AUX BANK OFFLINE" banner) —
  the signal to fall back to battery and restore aux via DM challenges.
- **Battery backup — up to 25%.** A separate always-available fallback reserve,
  routed per system. It **can't be damaged** (only routed out / depleted); *not*
  drained by ship integrity.

**Ship integrity** is **derived** from the combined health of these three systems
plus the rest of the ship (areas, lift fans, shield panels). As systems break, the
overall state degrades **NOMINAL → DAMAGED → CRITICAL → OFFLINE** on its own.

**Max power & self-destruct.** A ship-wide **MAX POWER** meter reads CORE + AUX +
BATTERY; the safe maximum is **175%** (core 100 + aux 50 + battery 25). Players have
an **OVERDRIVE** control that forces both reserve banks to 100% output — pushing the
total past the 175% redline **overloads the reactor and triggers the self-destruct
sequence** (the display floods red with a CORE OVERLOAD banner). Backing overdrive
off drops it below the redline and clears the overload. Two gates keep it hidden
and honest:
- The OVERDRIVE button **stays hidden** until the players fully commit both
  reserve banks (every system's AUX at 50% and BATTERY at 25%) — the overload
  isn't advertised up front.
- The reactor can only be overloaded at **full core power**. If the core is at
  50% (reactor damaged) or 0% (reactor offline), there isn't enough output to
  push past the redline — an amber **insufficient core power** flag shows on the
  MAX POWER panel and the self-destruct cannot trigger (an active overload also
  clears if the core drops mid-overdrive).

**Shields** are a special case. Available shield power follows core (main) power —
full main = 100%, damaged main = 50%. Each of the four shield panels the DM marks
**DAMAGED/OFFLINE costs 13%**. Players route **aux/battery to the shields system** to
recover **damaged (yellow)** panels back up to the available ceiling (e.g. main
damaged + one panel down = 37%; routing 13% brings it to 50%). **Offline (red)**
panels are a hard loss until the DM repairs them — routed power can't recover them.

**Ship terminal & the destruct code word.** A command-line card on the console
(players get it too). The DM sets a secret **code word** in the masked DESTRUCT
CODE field (keystrokes render as `.`; Enter sets, empty Enter clears; synced
via `shipDestruct`; the status shows a `SET #A7` fingerprint so consoles can be
checked for agreement without revealing the code). **Typing the accepted code
word into the terminal initiates the SELF-DESTRUCT** — regardless of core
power: it starts the OH SH*T! timer with its **configured duration** (the DM
sets the timer length "like normal" beforehand) under a SELF-DESTRUCT banner,
and the echo is obfuscated. Every wrong entry burns one of **3 attempts**; the
third locks the terminal for **5 minutes** (again on each relock). The DM has
a RESET LOCK override, and the terminal history/lockout syncs to every console.
Players have to figure the code word out in play.

**CASPER uplink (SSH-style remote session).** In the CASPER player terminal
(GAS web app — see `gas/ship-link-client.html`, a paste-in block needing no
Apps Script permissions), the hack command **`establish helicarrier uplink`**
rolls a d20 (canvas animation, **DC 10**). On 10+ the prompt switches to
`root@helicarrier:~#` and the session **mimics the ship terminal console**:
same shared log, same 3-attempt/5-minute lockout, and the same code word —
typing it initiates the self-destruct. `EXIT` disconnects. Below 10 the
connection is refused (retry allowed). The GM sets/changes the code word from
CASPER with the hidden `override` command (masked; changing an existing code
requires the current one; reports the matching KEY fingerprint).

**Remote commands (Google Apps Script / Sheets).** External GM tools can drive
the ship by writing to the `shipCommand` key in the Firebase DB —
`gas/ship-commands.gs` is a paste-ready Apps Script with a
`sendShipCommand('...')` helper, a SHIP spreadsheet menu, and an optional
type-a-command-in-a-cell console. Supported commands (no terminal lockout or
code word on this channel — it's the GM's authorized path): `SD -T <secs>`,
`TIMER <secs|m:ss> [LABEL]`, `TIMER STOP|RESET`,
`DAMAGE <AREA> <ONLINE|DAMAGED|OFFLINE>`, `SHIELD <FORE|STBD|AFT|PORT> <state>`,
`POWER <ENG|DRONES|WEAPONS|SHIELDS> <0-100>` (capped by the system's state), `STATE <SYS|ALL> <ONLINE|DAMAGED|OFFLINE>`, `ALT <0-100>`, `CREW <CASPER|GIMLI|GANBOLD|RYU> <AREA|OFF>`,
`BREAKER <6 digits>|RANDOM|LOCK|UNLOCK|OFF`, `BREAKER TARGET <SYS>`,
`RELAY <ENG|DRONES|WEAPONS|SHIELDS|TERM|ALL> <ONLINE|DAMAGED|OFFLINE>` (the
sequence is masked in the log). Every executed
command is echoed in the terminal log with a `▮ REMOTE >` prefix; there is also
a local test hook — run `shipCommand('TIMER 5:00 CORE MELTDOWN')` in the
browser console.

It's a tracker — aux/battery routing is the players' control; the DM applies the
in-game effect by hand.

**Signal Breaker (code-breaker challenge).** The DM arms a secret 6-number
sequence (one digit 0–9 for each node A–F) on the SIGNAL BREAKER card. The field
is masked: digits show as `•`, Enter arms it, and the status shows a `SET #A2`
fingerprint (HOLD TO PEEK reveals the sequence). **RANDOM** arms a fresh
random sequence, for when players get stuck or the pattern gets predictable;
re-arming wipes their progress. The board then appears on the player view.
Players enter a **full sequence** every transmission; each node's
oscilloscope reads back **NOMINAL** (green, exact match), **HIGH** (red, guess
too high) or **LOW** (blue, guess too low). NOMINAL nodes **lock in** (kept and
skipped during entry) and the rest clear. There's no timer and no attempt cap:
the DM uses **LOCK OUT / UNLOCK** to freeze the board, and **END** hides it.
Every transmission is logged on the DM card. State syncs as `shipBreaker`,
so all player screens share one board. Player controls: type 0–9, ←/→ select,
↑/↓ tune, Backspace clear, Enter transmit (or click the ▲▼ buttons).

**System relays (unlocking player controls).** Each player-operated system —
ENGINES, DRONES, WEAPONS, SHIELDS and the TERMINAL — has its own **relay**
with the same **ONLINE / DAMAGED / OFFLINE** states as the rest of the ship.
The relay **is** the system's state: the DM sets it with the **SYSTEMS** state
controls in DAMAGE CONTROL (or `STATE <SYS|ALL> <state>`, alias `RELAY`). The
state caps that system's power slider for everyone — **OFFLINE** disables it
(0%), **DAMAGED** lets it ramp up to **66%**, **ONLINE** up to **100%** — and
the slider still moves freely below the cap. Raising the state ramps the slider
up to the new cap; lowering it clamps the slider down. The state also gates
that system's controls on the player view:
- **OFFLINE** — every control for that system is locked.
- **DAMAGED** — its SYSTEM POWER throttle and BATTERY routing unlock
  (TERMINAL: the ship terminal input unlocks).
- **ONLINE** — everything, including AUX routing (TERMINAL: OVERDRIVE).

A **SYSTEM-RELAY STATUS** panel at the top of the power controls shows every
relay's state, what it currently unlocks and the active puzzle's target — on
both the DM console and the player view, whether or not a challenge is armed.

At the top of the SIGNAL BREAKER card (① PUZZLE IS FOR) the DM picks the **challenge target** (which
system's relay the current challenge is for); the player board shows
`TARGET ▸ <SYSTEM> RELAY` plus every relay's status. Repairs run through
**SERA**, the ship's AI:
- **OFFLINE** — SERA brings the system back **ONLINE on her own** when the
  damaged sectors (damage-control areas, lift fans, shield panels) are repaired
  to nominal. Otherwise a cracked challenge gets it to DAMAGED. (The DM can take
  a system OFFLINE on an undamaged ship; SERA only reacts to sector repairs.)
- **DAMAGED** — takes **two** cracked challenges: the first lets SERA
  **reinitialize** the system (`REINIT 1/2`), the second **re-engages** it →
  ONLINE.

Each step is flashed on the player board and logged to the ship terminal; the
DM then arms the next challenge (RANDOM or a new sequence — the target and
relay states carry over). All relays start ONLINE, so nothing is gated until
the DM knocks one down.

## What the DM controls (operator.html)
- **Core power** — read-only; it reflects the core reactor's state.
- **System power** — a per-system core throttle, capped by the current core
  level and by the system's STATE (OFFLINE 0% · DAMAGED ≤66% · ONLINE ≤100%).
- **System states** — DAMAGE CONTROL → SYSTEMS: one ONLINE / DAMAGED / OFFLINE
  control per system (engines, drones, weapons, shields, terminal). It replaces
  the old power toggles and relay buttons; see "System relays" above.
- **Aux / battery routing** — players route per-system aux (50%) and battery
  (25%); the DM can **damage the aux/battery banks** (independent of ship
  integrity), which lowers their ceiling and unlocks the battery fallback.
- **Ship integrity** — read-only, derived from every system's health.
- **Damage control** — set each area (bridge, **reactor**, AI core, drone bay,
  weapons, boosters, lift fans) to ONLINE / DAMAGED / OFFLINE, plus the four
  directional shield panels. The reactor drives core power; every system (plus
  aux-bank damage) feeds the derived ship-integrity state. Only the **aux** bank is
  DM-damageable — the battery can't be damaged.
- **Altitude** — slider that raises/lowers the ship projection.
- **"Oh sh*t!" timer** — a general-purpose set / start / stop / reset countdown
  (defaults to 10:00) to any catastrophe. The DM names the event (IMPACT, CORE
  MELTDOWN, HULL BREACH, …); the countdown shows top-right on the display —
  players see it too — and at 0:00 the display floods red with the event banner
  until the DM resets it.

## On the display (index.html)
**Camera (perspective view):** drag to orbit; the **mouse wheel / pinch zooms toward
the cursor** (all the way in on a crew member); right-drag / two-finger drag pans;
**double-click resets** the view. Crew name tags shrink as you zoom in. The slow auto-spin pauses while zoomed in and resumes
when you zoom back out.

**One status colour rule for every system:** OFFLINE = **red**, DAMAGED =
**yellow**, ONLINE = normal. Damage-control areas use their ONLINE / DAMAGED /
OFFLINE state; power percentages (system sliders, effective power) are banded
**67–100% ONLINE · 34–66% DAMAGED · 0–33% OFFLINE**, the same as the lift fans.
Where an area belongs to a powered system, it shows the worse of the two: weapon
batteries ← WEAPONS slider, boosters ← ENGINES slider, drone bay / drones ← DRONES
slider, shield arcs ← panel state and shield power. On the **player view** damage
shows as blinking dots at each area; on the **DM console** the affected part of the
ship's own wireframe softly pulses yellow / red instead (no dots).

**Ship interiors at true scale** (`ship-rooms.js`). The hull (~160 units) stands for a
~450 m carrier, so 1 unit ≈ 2.8 m and the crew are ~0.55 units tall — zoom in (mouse wheel
toward the cursor, down to 0.6 units) to see them. Inside the hull, drawn as pale-blue
hologram floors like a tabletop dungeon map, in all five views:
- **20 personnel decks** (DECK 01 at the keel → DECK 20), each clipped to the hull's real
  profile, with a passage spine and DECK numbers every five decks.
- **Hangar deck** above them, with parked jets and a taxi line, and an **aircraft lift**
  (animated platform) up to the **flight deck** on the top surface — twin runways,
  threshold bars and landing spots.
- **Bridge** (DECK 01–02, forward underside gondola) with its console arc, captain's chair
  and the **AI core** at its back; **engine room** (DECK 01–04, keel) with the **main
  reactor** and catwalks; **command offices** (DECK 16, aft). The reactor and AI core glow
  cyan / yellow / red with their damage state.
- A **lift + stairwell trunk** through every deck (the lift car rides the full height),
  corridors from it to the engine room, command offices and hangar, and a keel corridor
  bridge ⇄ engine room; door frames, dashed centre lines, direction chevrons and map labels
  (which shrink as you zoom in).
Crew can be placed in any of these (CREW LOCATIONS adds HANGAR DECK and FLIGHT DECK;
remote `CREW <NAME> HANGAR | FLIGHTDECK`), or dragged anywhere. They can also **ride a
lift**: LIFT (RIDING) puts a player on the crew lift car in the trunk, AIRCRAFT LIFT
(RIDING) on the aircraft lift platform (remote `CREW <NAME> LIFT | ACLIFT`); the figure
stands on the car and moves up and down with it, in every view.

**Crew indicators.** The GM places each player (Casper, Gimli, Ganbold, Ryu) on the
CREW LOCATIONS card (DM only) — bridge, AI core, reactor, drone bay, a weapon
battery, a booster, a lift fan, the command offices or the engine room, or "— NOT SHOWN". Each placed player shows as a
small **hologram figurine** (`crew-figures.js`, wireframe like the ship, one accent
colour each) standing on a soft glow, with a faint name tag, on both the DM and
player views, in all five ship views (the perspective copies slowly turn); players
sharing an area spread out around it. **Drag to place:** in the GM's ship view on the
operator console, grab a figure in the perspective view and drag it anywhere — it
slides at its current height, SHIFT+drag raises / lowers it. The spot is saved and
synced like any location (the dropdown shows "✥ DRAGGED"); picking a location from
the dropdown snaps the player back. **Dragging onto a lift:** move a figure over a lift
shaft at any deck along it and it snaps onto the car; drop it there and it rides that
lift (a figure on a lower deck also boards the aircraft lift when you point at it).
Drag it back off the shaft to leave the lift. The figures:
- **Casper** — tall, slender troll hacker: rounded hoodie hood with horns poking
  through, tusks, eyes glowing in the hood, long cloak, cyberdeck (its screen runs a
  live, scrolling terminal / hack log) + datajack cable.
- **Gimli** — the team's face, a dwarf: shorter but normally proportioned, in an
  open coat and jeans, with a groomed beard (one braid) and swept-back hair, a
  commlink in hand and a double-bladed axe strapped across his back.
- **Ganbold** — tall, augmented hitman: long belted coat with popped collar, fur
  ushanka, shades over a red cybereye, neck ports, a cyber left arm with a
  smartlink cable to his suppressed scoped rifle.
- **Ryu** — stocky, heavily augmented weapons specialist: two cyber arms,
  armoured chest plate and shoulder pads, spinal nodes, shin plates, a visor
  running the same live terminal feed as Casper's deck,
  topknot, katana across the back, heavy thigh holster, and two small
  quad-rotor drones hovering at his shoulders.

All four share one posable humanoid body (contoured torso, jointed arms and legs
with elbows / knees, hands, boots, neck, face) in `crew-figures.js`.

The ship's **drone swarm** (in the drone bay) uses hexagonal quad-rotors with rotor
guards, a dome, an underslung sensor turret and a blinking amber nav light — kin to
Ryu's personal drones, but bigger and in the ship's cyan / teal.

## Views
- `operator.html` — DM console.
- `operator.html?player-view` — player view: the live ship display (blinking
  yellow/red damage dots, the shield view showing which panel is under attack,
  main-power / integrity / subsystem readouts), plus the **three power controls
  players operate** — main-power system load, auxiliary routing, battery routing,
  and the **OVERDRIVE** button (hidden until both reserve banks are routed to
  full). Everything else (damage control, integrity, flight,
  timer) is DM-only. Battery is always available; aux sliders lock out entirely
  (with a global offline banner) once the DM fully damages the aux bank.
