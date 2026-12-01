# TinyGod

Players **design their own phytoplankton species** from parts and try to make it dominate a water column.
The author is a **phytoplankton researcher**: the biology carries weight, and their corrections on biology are
authoritative.

## Start here (handoff, 2026-11-01)

**PROJECT PAUSED (author, 2026-12-01: "this project is finished for now… maybe in the future I will comeback to it").**
Last state: every part, lobe and nucleus slot is open to everyone (progress.all forced true in sandbox/main.js; the 🔓
button removed); the Ocean was reset on 2026-11-26 (old one on branch ocean-season-1) and keeps running nightly on GitHub
by itself (ocean-night.yml); README rewritten with Ocean screenshots (docs/screens/ocean-*.jpg, taken from the live site
with headless Edge). Open when coming back: no real player release has gone through yet (test one end to end first);
only Needle Drifter among the house species reacts to being drained (the author raised it on 2026-11-30, then stopped
the question); ideas waiting: a bigger Ocean, predators for blooms, battles, balance.

**IS A LADDER MATCH FAIR AND A FIGHT? MEASURED (2026-11-13; Fable's review of the ladder plan, author: "yes, great
insight").** tools/ladder-noise.mjs [--seeds --width --days --each --pool] (+ ladder-noise-worker.mjs: sets
PARAMS.tank.w before the sim loads): 4 pairings × 10 seeds, 2 days, 2 cells each, a draw within 10%; "contact" = a tube
latch, a swallow, a harpoon hit or a kill (toxin harm is not an event: Plebella's leak doesn't count). ~45 min for 40
matches, 5 at a time (~5 min a match under load: slower than step 1's estimate).
**Today's tank (1,600 µm):** 32 of 40 matches had no contact (80%); 10 of 40 went against their pairing's usual result.
Needle Drifter vs Deepdweller II 5-1-4 although Needle's mean score is 19% higher (2.34× vs 1.96×): a coin flip;
Deepdweller II vs Bobber 4-0-6; Raptilla vs Bobber 0-1-9 (contact in 4 of 10, 4 kills); Noctilla vs Plebella 0-0-10.
**A 500 µm tank:** no contact in 19 of 40 (48%; in the two pairings with a hunter 1 of 20, was 12 of 20); kills 24 (was
8); Needle vs Deepdweller II 6-3-1; **Deepdweller II vs Bobber 7-1-2 (the favourite flips: its tubes now reach prey)**;
Raptilla vs Bobber 3-0-7; Noctilla vs Plebella 0-0-10; still 10 of 40 against the usual result (kills are chancy).
**So:** one seed is too noisy for a rating; the wide tank is a growth race. Not checked: the narrow tank's nitrogen
columns (16 across 500 µm) and squeezed water loops as a place to live in general; the Match tab still plays 1,600 µm.
**Adopted (author: "yeah"):** tools/ladder.mjs now plays a 500 µm arena, each pairing over 3 seeds decided on the mean
score (a draw within 10%), 6 placement opponents (2 house + 4 players); a match file holds its 3 games (seed, scores,
summary, events, life, frames each); --width / --seeds override. The report mock-up predates this (one game shown).
**THE VISION RESTATED (author, 2026-11-13): "get the users' species and place them in a real virtual world, much like
MONAD… minus the music".** So the ladder duel is the lab test; the destination is a persistent shared ocean. Claude's
proposal (not decided): the Ocean replaces the weekly big tank: one world that never resets, advanced every night on
GitHub, every player's species living in it, newcomers and the extinct arriving as a few cells (immigration, as in
MONAD), the board = each species' share of living biomass over time, the report = last night's replay and timeline.
**Open question put to the author:** full physics and small (~60-100 cells: what the simulation carries; ~1-3 ocean
days a night) or a MONAD-style abstract ecology fed by each design's measured traits (thousands of cells, seasons,
but no longer the physics the player built in).
**DECIDED (author, 2026-11-13: "A"): the Ocean runs the real physics, small** (one shared tank, ~60-100 cells, perhaps
10-20 species at a few cells each, ~1-3 ocean days a night; grows later by the fast mode B / C or several connected
tanks). The MONAD-style abstract world is not the route. **NEXT CHAT STARTS HERE: plan the Ocean with the author, one
question at a time, nothing built yet.** **Decided (author, 2026-11-14: "A"): the Ocean is today's tank, 1,600 µm wide, 2 mm deep** (60-100 cells there is ~3× as crowded as a full 500 µm duel; it grows later by a second connected tank, not by stretching). **Decided (author: "A"): a species arrives as 3 cells at random spots** (one cell is a coin flip; giants' bigger arriving biomass to be handled on the board, e.g. growth since arrival beside the share). **Decided (author: "A"): an extinct species returns by itself 3 nights after its last cell died** (3 cells, random spots; the board keeps each extinction, its cause and how long each stay lasted). **Author's note (2026-11-14): the game has two distinct feels: all we built so far is THE LAB (sandbox, missions, matches: build, test, reset); the Ocean is RELEASING your creation** (Claude: so the Ocean should feel different on purpose: slow, shared, no reset, no editing what is out there; "release" as a moment). **Decided (author: "A"): a new release replaces the old version** (its cells taken out at the next night, the new design arrives as 3 cells, the old one's history kept on the board; at most one release per player every 3 nights). **Decided (author: "if a ceiling is needed to ensure balance then be it A"): an overall ceiling (~100, to measure) and a ceiling per species of about a quarter of it** (at its ceiling a species can't divide but still grows in size and stores; nothing is removed by a rule). The author asked whether nitrogen wouldn't end a greedy bloom by itself; Claude: not today (a layer refills in one day, nitrogen stalls growth but kills nothing, fixers make their own); the ceiling is a safety net: once the Ocean runs, see whether it is ever touched, and a slower resupply is the knob for real boom and bust. **What an Ocean costs, measured roughly (2026-11-14; a scratch script: 12 species × n cells at random spots, moving water, shading, 20 sim s): 36 cells 8.8 s per sim second, 60 cells 25.9 s: ×2.9 for ×1.67 the cells, so the cost grows with the SQUARE of the cells** (every pair is tested for contact; a grid was planned in fast mode stage 2, never built). **But the computer ran ~4× slower than on 2026-11-10 that day** (tools/bench.mjs, same fingerprints: 174 / 414 / 597 / 680 ms per sim second against 42 / 99 / 149 / 131; cause not found: no leftover processes), so in normal conditions about: 36 cells ~20 min an ocean day, 60 cells ~1 h, 100 cells ~2-3 h (a GitHub job may run 6 h). Six cells of one species alone, same slow day, s per sim second: Plebella 0.43, Laqueella 0.59, Gula 0.59, Bobber 0.69, Needle Drifter 0.74, Deepdweller II 0.82, Deepline Spindle 0.82, Noctilla 1.06, Raptilla 2 1.17, Saltella 2.15, Lanternrod 2.24, Trochilla 2.94. Claude's proposal from it: open at 60 cells (15 per species), the contact grid first in the build. **Decided (author: "A"): one ocean day every night** (dawn to dawn; may move to two later). **IDEA, AFTER THE OCEAN PLAN (author, 2026-11-14): free body shapes** ("the cell shape only varies between spherical and elongated… let the player… even draw it manually, be it star shaped, boomerang shaped or whatever… more possibilities and unpredictability"). Claude agrees (it answers the shelved "why every design is a rod"); likely route: a drawn outline turned into several rigid lobes (the physics already carries rigid multi-piece cells; organelles already have outlines, sim/shape.js); it touches drag and sinking, nitrogen by surface (a star takes up more: real), the narrowest width at a mouth, room inside, contact, and speed (more pieces a cell). To plan with the author. **Decided (author: "A"): when the simulation changes the Ocean carries on under the new rules** (applied from that night, marked on the timeline: a climate change); **a new season** (every current species arrives fresh as 3 cells, the old board kept as a hall of fame) only when the saved world can't be read under the change (free shapes probably) or the author calls one. **Decided (author: "A"): the board ranks by growth since arrival** (living biomass ÷ what its 3 cells arrived with, 0 while extinct, averaged over the last 7 nights; the same ceiling for every design: 15 cells at 8×= 40×; share of biomass would let giants lead by arriving); the share of living biomass stays as the picture (a band per species over time); each row also: nights alive this stay, cells, share, kills, past extinctions with cause. **Decided (author: "A"): house species found the Ocean and make way** (~8 of different ways of living, proposed: Noctilla, Plebella, Nutricline Bobber, Deepdweller II, Needle Drifter, Laqueella, Bloomeater, Leviathella; the exact eight by a 5-day trial: none may take the Ocean; same rules as players, marked as house on the board; once more than 12 species live there an extinct house species doesn't return). **Decided (author: "A"): the morning page opens on YOUR species' night** (one line telling it; its timeline, each event a tap that jumps the replay; the whole Ocean's replay with your cells lit, beside the day and population graphs; the board and the bands of biomass below; with no species in the Ocean: the Ocean's view and "Release yours"). Carried over from the ladder: release with a GitHub account (an issue), one species per player, opponents described not given; the duel ladder stays as the Lab's test. **ALL TEN QUESTIONS SETTLED (2026-11-14). BUILD PLAN PROPOSED, WAITS FOR A GO:** (1) save and restore a world exactly (run, save, restore, run on = the same fingerprint as an unbroken run: the riskiest piece, so first); (2) the contact grid (same results bit for bit; remeasure the cost on a normal day; then set the ceiling: 60 or 100); (3) tools/ocean.mjs locally into ocean/ (found, a night: releases, returns, arrivals, ceilings, one recorded day, the board) and the founders' 5-day trial; (4) a mock-up of the morning page, then the Ocean tab; (5) GitHub: the Release issue and the nightly Action. Then free body shapes (a plan first). **ORDER CHANGED (author, 2026-11-14: "shouldn't we plan the free body shapes first to finish the lab and then focus 100% on the ocean?"; Claude agrees: shapes would break a saved Ocean, change every cost and balance measurement it rests on, and the first released species should be made with the full Lab): FREE BODY SHAPES FIRST, planned one question at a time, nothing built; the Ocean plan above waits as written.** Shapes need a budget of pieces from the start (speed is the Ocean's tightest limit). **Shapes, decided (author: "A"): the body is built from LOBES** (arms with rounded ends added to the round cell: drag the tip to aim and lengthen, pinch for thickness, lobes on lobes, a mirror button; what is drawn is what is simulated; a lobe is living cell: room for organelles, surface for nitrogen, upkeep and wall; spines stay dead and thin; freehand drawing maybe later as "draw and the game proposes lobes"; a library of presets rejected). **Decided (author: "A"): the body is RIGID** (lobes fused: one stiff shape, solved as one body by the fast path, so shape is nearly free in speed; organelles may sit across a junction; a lobe on a hinge, driven or springy, maybe later as its own part). **Decided (author: "A"): at most 6 lobes on a body; total size bounded as today** (the entry limit ~2.1 million µm³, plus a largest span); **everything else by cost** (a lobe is more cell: upkeep, wall, nitrogen at division, drag); lobes open with a mission that teaches them, all six at once (not earned by stars). **Decided (author: "A"): the wall is paid for by SURFACE** (at each division energy and a little nitrogen in proportion to the cell's area, on top of the cost by volume; a round r 10 cell about what it pays now, a spiky star noticeably more; so arms pay in poor water, a compact body in rich; numbers by measurement: the same volume as ball, rod and star at the surface and at the nutricline until each wins somewhere; slim rods will pay more: recheck missions and house species). **SHAPES BUILD PLAN PROPOSED, WAITS FOR A GO:** (1) lobes in the simulation (the design's body gains lobes; volume, weight, drag, area, room inside, contact, the narrowest width at a mouth, growth, division's placing; a body without lobes must give the same results bit for bit: tools/bench.mjs fingerprints; verify the claim that a rigid lobed body stays on the fast path; known simplification: lobes don't shield each other's drag); (2) the wall by surface, measured and tuned, missions and house species rechecked; (3) a mock-up of the shape editor on a phone, then the editor in the Body tab; (4) a mission that teaches lobes; then the Ocean's build plan above. **GO on shapes step 1 (author, 2026-11-15: "yes").** **Author's note, same message: "the game needs ambient ocean and water soundscape and foley for immersive experience"** (sound, not music: MONAD's music stays out; not planned yet; Claude: plan it after shapes, generated in the page with Web Audio so no files and it works offline: a water bed that changes with depth and day or night, foley from the simulation's own events: a division, a swallow, a harpoon, a latch, a burst, a death; off by default until tapped, as phones require).
**SHAPES STEP 1 BUILT (2026-11-16): lobes in the simulation.** Design part { type: 'lobe', id?, parent: 'body' | a lobe's id, at (in the parent's frame, on its rim), angle, length, radius }; build.js builds every lobe first (pieces 1..k, kind 'lobe', fixed: no joint, so the fast path solves the cell as one body), each with piece.frame { x, y, dir } in the body's frame; **the body piece's volume and area include the lobes** (so upkeep, uptake, the growth meter, biomass, a meal's room, the pool follow without other changes), minus the part buried in its parent (its root's half-sphere and the stretch of axis inside, sampled every 0.1 µm); a lobe's wall is the body's (plates too); pieces[0].lobes = how many. Refused: more than PARAMS.lobes.max (6), thinner than minRadius 1, a lobe wholly inside its parent. **Room inside:** an organelle's corners must sit inside the body or any lobe (inset by the wall), so organelles go in lobes and across junctions. interact.js: `living` pieces (body and lobes) are what a tube latches on (link.pieceB is now the piece hit), a harpoon wounds and a mouth takes hold of; mouthSize counts lobes (both ends of each, its thickness round them) and spines on lobes. grow.js scales lobes with the body's width. entry.js: at most the biggest plain body's volume (~2.09 million µm³) and spanOf ≤ PARAMS.lobes.span 300 µm tip to tip. Page: sandbox/main.js bodyOutline (the body and lobes as one membrane, traced by 360 rays from the centre and cached per design and size; a pocket hidden behind a branch is filled in), plates drawn along it; chainsOf starts runs on lobes too (spines and tails on a lobe). No editor yet: a lobed design comes in by JSON, Paste or a link. **Measured:** plain bodies bit for bit as before (bench fingerprints 44355f83 / 8d4b3d55 / 19ef0745 / 90e36601 at 10 s), 72 checks (new 28ao) and every mission case pass; a three-armed star (r 10, arms 20 × r 4): 7,456 µm³, 1.62× the surface of a ball of its volume, sinks 3.9 µm/s vs that ball's 11.3 (lobes don't shield each other's drag, so a star drags somewhat more than it really would), mouth size 25.7 vs 10; a boomerang tilted 34° turns to 12° in a minute as it sinks; a tube latches on a lobe; cost ~+15-20% time for 2-4 lobes (fast path holds). Alone 3 days in the full world (growth, moving water, shading): Noctilla 1.8× plain vs 1.7× with two back lobes; Nutricline Bobber 3.6× (2 cells) vs 2.4× with four side lobes (2 cells): lobes are empty cell that costs upkeep. The computer was back to normal speed that day (bench 51 ms per sim second, vs 263 on 2026-11-14), which supports dividing the Ocean cost figures by ~4. **Not yet (at step 1):** a division's wall by surface (step 2, below), the editor (step 3), pads on lobes forming chains at division (divide.js takes body pads only), the ladder's replay frames (record.js keeps the body's radius and length only), the brief for AIs (docs/DESIGN-A-SPECIES.md: after step 2).
**SHAPES STEP 2 BUILT (2026-11-16; author: "yes"): the wall paid for by surface.** PARAMS.grow: energy 300 -> **180** pJ
per µm³ + **wallEnergy 400** pJ per µm² of the newborn's surface, each doubling; wallNitrogen 0 (the wall is carbon;
nitrogen still 1 per µm³). metab.js initMetab: Eneed = V0 × energy + A0 × wallEnergy + plates (A0: the newborn's
area); Nbody counts wallNitrogen. An r 10 sphere (A/V 0.3) pays exactly what it did; division energy × (by A/V):
Leviathella ×0.69, Bloomeater ×0.84, r 10 balls ×1.00, Needle Drifter ×1.05, Lanternrod ×1.15, Deepdweller II and
Bobber ×1.16, Laqueella ×1.17, Deepline Spindle ×1.18, Plebella ×1.33. grow.js rebuilds a lost plastid at an r 10
ball's price per µm³ (180 + 0.3 × 400); the page's plates note uses the new price. **Why no nitrogen by surface:** with
it a spiky cell's faster uptake would be cancelled (all N by surface: exactly). **Measured:** (1) a ball, a rod and a
star of one volume (11,314 µm³, A/V 0.215 / 0.347 / 0.341) held at a depth with fresh water (a held cell strips its
square of nitrogen: uptake fell to 0, hiding the shapes): in constant light the rod and star beat the ball 2.5-3× at
1,650-1,800 µm (nitrogen paces them: the star takes it 1.6× as fast), and the wall's energy price changed nothing;
with days and nights the same (energy limits only a starving cell, and then its stores, not the meter). **So in this
tank nitrogen paces growth and the wall price bites where energy is short: fixers (they pay energy for nitrogen) and
the dark deep.** (2) Twelve species alone 3 days (full world, seed 1; the slender eight again on seed 2, also at a
70% share): slender cells lose ~5-15% at 40% (Bobber 1.41 -> 1.29 and 4.44 -> 3.81, Spindle 6.67 -> 5.74, Lanternrod
4.79 -> 4.33 but 4.86 -> 5.50 on seed 2), compact and big ones unchanged (nitrogen paces them); one run's chance is
±30-50% (Plebella 2.2 -> 3.1 on seed 1; Deepdweller II died out at 0 and 40% and made 4 cells at 70% on seed 2). 72
checks and every mission case pass with it. **A modest handicap, not a reversal**: shape's main effect stays its
surface (faster uptake in poor water), sinking and mouths. Brief updated (the doubling's price, a lobes paragraph,
the budget line, the refusals). Not rerun: a mixed contest.
**SHAPES STEP 3, THE EDITOR MOCK-UP (2026-11-16; author: "yes"):** https://claude.ai/artifact/RECA25vF1nMFe4c8Q8mqCa
(private; a working page: ＋ Lobe where there is most room, drag a tip to aim and lengthen it round its root on the
rim, drag the side dot for thickness, ＋ On this lobe (a branch from its tip), ⇅ Mirror, 🗑 Remove (with its branches),
sliders for exact numbers, angles snapping to 15°; live readout: each division's energy per µm³ vs a plain ball (green
/ amber to +20% / red), nitrogen uptake per µm³ vs a ball of its volume, size to a mouth, volume, tip to tip). Author:
"the mockup is great, but **default shape should be round no lobes**" (changed: it opens round, ↺ Round). Still asked
in it: the shape at the top of the Body tab (organelles stay in ✋ Arrange and move with their lobe), and whether
snapping to 15° is welcome. **Next: build the editor into the Body tab** once the author answers those (or says go).
**SOUND BUILT (2026-11-16; author: "also you can work on the sound design"; no music).** sandbox/sound.js, all
synthesised with Web Audio (no files: offline works). **The water** where the camera looks: brown noise through a
low-pass opening with how open and lit the water is ((1 − depth)² × (0.3 + 0.7 × daylight): 160-1,260 Hz), a 0.07 Hz
swell, a rumble (≤ 85 Hz) growing with depth, a high pink wash near the lit surface (× (1 − depth)⁴ × light), louder bed
with night currents, glints (tiny high chimes) and bubble trickles near the surface; a generated 3.2 s dark impulse
reverb; a compressor on the master. **Foley** from the simulation, read only (listen(world) after each batch of steps,
before world.gone is emptied): a division (two rising bloops, a cell with a mother not seen before), a death (a low
falling sigh; not for one eaten or harpooned, whose own sound covers it), a swallow (gulp), a tube latching (a wet
click), a harpoon (snap, whoosh, a thud on a hit), a tether (a twang), a spring jump (boing: a burst motor starting to
fire), a toxin burst (pop and fizz); heard only on screen or up to half a screen beyond, panned by where; each kind at
most every 0.12-0.5 s and 6 sounds a second in all (fast forward). Page: 🔊 Sound first in ⋯ More (on the rail it pushed
⋯ off a phone's screen), off by default, remembered (localStorage tinygod.sound; on last time, it starts at the first
tap anywhere: browsers need one); main.js keeps soundView (the camera) from draw(). sw.js lists sound.js (cache v6).
renderDemo(seconds) renders a demo off-line (surface at noon -> mid-water -> the deep at night, each foley in turn):
checked in headless Edge, 40 s, no errors, peak 0.54, brightness falling ~8× from surface to deep at an even loudness.
**Not heard by Claude**: the author judges it by ear. Not built: sounds for swimming (flagella), a volume slider.
**SOUND, SECOND PASS (2026-11-16; author: "sounds very windy with a lot of turbulence. needs to sound more underwater
and calmer. also yes, every action has its own foley, a tail beating, an eyespot that detects light that triggers an
action, and so on").** Why windy: the bed opened to ~1.2 kHz and a 2.6 kHz pink band near the surface (= wind); the
half-speed noise rumble was lumpy. Now: the bed is brown noise through two low-passes (110-350 Hz), quieter, a 0.045 Hz
shallow swell; the deep a soft drone (41.2 / 61.7 / 82.4 Hz, breathing at 0.11 Hz) growing with depth; near the lit
surface only a muffled lapping (pink through 520 Hz, slowly pulsing); glints lower (0.9-1.9 kHz), rarer, softer;
bubbles rarer; a darker 3.6 s reverb; **all foley through one 2.2 kHz low-pass** (heard through water), the harpoon a
muffled thup, the burst a cloud of tiny bubbles (no hiss). **New foley:** a swish for every stroke of up to three beating
cells nearest the middle of the screen (at most 2.5 a real second, the calm drawing's rhythm; quieter when small on
screen; pitch per cell), a tail switched on / off by its rule (a whirr up / a settle; not when resting, starving or
stunned stops it), a chamber switching to float (rising bubbles) / sink (falling gurgle), rest / wake (a hum falling /
rising), cells joining by pads (a tock), a tube sipping every ~1.2-2 s while it drinks; **what set it off:** a part
switched by a rule leaning on an eyespot rings a small glassy note (1,318 + 1,976 Hz) 70 ms before its own sound; one
on a feeler (touch, near, moving water) a soft tick (sound.js cueOf). update() now gets the world. Demo 60 s: brightness
at the surface 0.024 (was 0.096), the deep 0.010; no errors in the page with a swimmer.
**Author (2026-11-16): "sounds good, I like the end better" (the demo's end = the deep at night: the drone and the
darkest bed); a last check by Fable, a code review (it can't hear either):** (1) remembered-on sound started on
pointerdown, which iPhones don't accept and which a first tap on the Sound button itself then switched off again: now
on the first click anywhere, a tap on the button left to the button; (2) the water went on with the page hidden (another
tab, a locked phone): suspended on visibilitychange; (3) listen() built snapshots with sound off: now nothing, and
turning it on starts from what is there; (4) **the deep was nearly all below 150 Hz, which a phone's speaker can't
play** (the part the author likes would be silent there): the drone gained quiet partials (123.5, 164.8, 247 Hz; its
filter 140 -> 300 Hz); on headphones nearly the same. Open: if the surface should lean further toward the deep's sound.
**SHAPES STEP 3 BUILT (2026-11-16; author: "the body tab is great u can go"): the lobe editor at the top of the Body
tab** (sandbox/main.js "the shape: lobes", index.html #shapeBox): the cell drawn big (organelles and outside parts
too); drag a tip (snaps to 15°; a body lobe's root slides round the rim via surfacePoint, a branch turns round its
parent's tip, its angle stored against its parent's); the orange dot on the selected lobe sets its thickness (1 to
min(10, body radius)); ＋ Lobe (where the body has most room; length 1.6 × radius, thickness 0.45 × radius up to 4),
＋ On this lobe, ⇅ Mirror (the lobe and its branches, top to bottom), 🗑 Remove (with its branches and anything on
them, rules unplugged), Length and Thickness sliders; live readout (each division's energy vs a plain ball: green /
amber to +20% / red; nitrogen uptake per µm³ vs a ball of its volume; size to a mouth; volume and tip to tip). Tried
while dragging (shapeTrial), applied when let go (applyDesign: undoable; refused with the reason if it doesn't build).
**Organelles carried:** one whose middle sits in a lobe (outside the body's own capsule) keeps its place in that lobe's
frame (along it scaled by the new length, turned with it); anything sticking out slides toward the middle (×0.85 steps)
until it fits. Lobes unlock like untaught parts (partAllowed('Lobe'): after chapters 1-2 or 🔓 All parts; a lock note
otherwise) until their own mission exists. **The body's outline is now traced exactly** (traceUnion: marching squares on
the distance to the nearest capsule, the longest loop, ~0.5 µm spacing, normals from the distance's slope; cached by the
capsules' numbers; the ray tracing filled pockets behind branches); the plates band follows the normals. Seen in headless
Edge at 400×860 (add ×3, drag a tip, branch, mirror, undo; the tank cell gets its lobes; no errors). **Next: step 4, a
mission that teaches lobes** (then the Ocean). (The open list as it stood before these decisions: the tank (width, depth; the 500 µm arena or wider), how many cells a
species arrives with and how often the extinct return, the cap per species and overall, what a night costs on GitHub
(a 2-day duel took ~5 min under load), how the world is saved between nights (the full state must restore exactly),
what happens when the sim changes (a new season?), the board (share of living biomass over time) and the nightly
report (step 1's recorder already gives timeline, depth, population, replay).) The duel ladder stays as the lab test.

**MULTIPLAYER, PLANNING (2026-11-13; author: "a way to seamlessly make species of different users fighting each other
with score board"). Not built; deciding one question at a time.** Claude's outline: an asynchronous ladder on GitHub
(no server): enter a saved species from the game as a GitHub issue (as 📤 does today); a scheduled GitHub Action plays
new entries against the field on one kind of machine (fair, repeatable); a Ladder tab with ranks, ratings and each
species' story; every match recorded as a light replay (positions every few seconds) so the page plays back exactly
what was scored (sidesteps the cross-browser drift from Math.* in sim/); opponents described, not given (the repo is
public, so only by convention). Later: entry without a GitHub account (a small free worker), live matches.
**Decided: A + B** (author: "i like A+B"): ranked one-on-one matches (2 days, growth score, a chess-like rating), plus a
weekly "big tank" free-for-all for show. **Decided: enter with a GitHub account first** (author: "ur way"; the issue's
author is the ladder name), the no-account way (a small worker) once the ladder works. **Decided: one species per
player** (author: "ur way"): a new entry replaces the old one and starts its rating fresh; past entries kept as history
with their final rank. **Decided: matches run on entering** (the issue starts the job; ~8 placement matches, results
in ~20-40 min, a comment on the issue when placed), **plus a nightly top-up** replaying some matches between existing
entries (author: "i like ur idea"). **Required (author): every match tells each species' life as a timeline**: how it
killed or was killed, how much it reproduced, how many died and when, its events (births, deaths with cause, time and
depth, who ate or drained whom, latches, harpoon hits, bursts, tethers), its population over time; the replay beside it.
**Decided: placement and rating** (author: "your rec"): 8 placement matches, 2 against house species (Noctilla,
Deepdweller II: a fixed yardstick) and up to 6 against players near its rating (everyone while few); a chess-like
rating (beating a stronger species gains more); a win = the higher growth score, within 10% a draw. **Author: reuse the
graphs we have** (the day graph: depth, energy, stores, i.e. migration; the population graph) in the match report.
**Build plan proposed (waits for a go):** (1) a fully recorded match (tools: events, population, per-species journal
samples, replay frames) and tools/ladder.mjs running placement locally into ladder/*.json; (2) a mock-up of the match
report, then the report in the page (timeline, the two graphs, replay); (3) GitHub plumbing (🏆 Enter the ladder issue,
an Action on new entries + nightly, committing ladder/ and commenting on the issue); (4) the Ladder tab; (5) the
weekly big tank.
**STEP 1 BUILT (2026-11-13; author: "yes").** sim/record.js (read-only; a recorded match scores exactly as an unrecorded
one, checked): newRecord / recordStep / lifeSummary; events: born (mother, depth, cells now), died (why, by whom, depth,
cells left), latched / letgo (why: torn / drained / rule, pJ taken), swallowed, harpoon / tether (hit, kin); life every
10 s per species (cells, mean / shallowest / deepest depth, mean energy, mean size); frames every 5 s (uid, species,
x, y, angle, radius, length, dead). sim/match.js newMatch({ record }) calls it each step. tools/ladder.mjs (enter <player>
<design.json | TG1 code> [--issue=N] · nightly [n] · board; --dir= a scratch ladder, --days= short matches) with
tools/ladder-worker.mjs (worker threads, up to 4 at once): one species per player (the old one to history), placement
vs the 2 house species + up to 6 nearest in rating, Elo K 32 from 1000, a draw within 10%; ladder/state.json (designs
included), ladder/board.json (for the page: no designs, each species as its size and part counts), ladder/last.txt
(the placement line for the issue comment), ladder/matches/<id>.json (~20 KB for half a day; a 2-day match ~80 KB).
**Tested** (scratch ladder, half-day and 1-day matches, deleted after): three players placed; Raptilla's file shows
"Deepdweller II latched onto Raptilla at 868 µm, torn, latched again, drained to death day 0.85" and Raptilla draining a
Nutricline Bobber to death; a Leviathella swallow. 1-day matches took 40-80 s each, 4 at a time. sw.js lists record.js
(cache v5). **Next: step 2, a mock-up of the match report.**

**THE MISSION SCREEN, LESS TEXT (2026-11-13; author: "the amount of text in the mobile version… the overall feel doesn't
feel like a game"; mock-up https://claude.ai/artifact/AD9UfetN66P8Z86fLf2qsN, author: "go").** sandbox/missions.js BRIEF:
per mission a short task (m.short) and a 2-3 word chip per star (star.chip). main.js missionBar: three slim rows (its
number + the short task + i + ✕ · the star chips, tap one for its full text, a lost one with its hint · ▶ ⏩ ↺ beside a
time bar with each star placed where it is decided, filling as the attempt runs); a chip pops gold when won.
missionCard('intro' | 'done' | null) (#missionCard, fixed over the whole screen): the intro card at every mission start
and on i (chapter, title, the story, the task, every star in full, Start = close and play); the result card (big stars
popping in turn, Not yet / One star / Two stars / All three stars!, the death and the first missed star's hint, what
opened, ↺ Again, Next ▶ or Close). drawGoals: "above here" lines (gold dashed, solid when won), the glare band, the
floor line, an ↑ marker under the bar when a line is above the view, and a growth goal as "1.2× of 1.5×" / "1 of 2
cells" under the cell. The bar went from ~400 px to ~120 px on a phone. Seen in headless Edge at 400×860 (missions 5, 6,
7). On a computer headless Edge draws the tank blank and the folded Missions section empty, with or without this change
(not checked further). **Not built from the mock-up:** the budget line as a gauge, a button to the taught rule, a replay
of the deciding moment.

**MISSION 14 BUILT (2026-11-11; author: "go"): Strike back** (the harpoon: a Spine of Kind Harpoon; teaches no new
part, so main.js startMission now takes m.builder.tpl and m.builder.material: the Add panel opens on the Spine, Kind
Harpoon, at 270°). Mission 11's start, but the Raptilla is starved (missions.js HUNGRY: no plastids, oil r 1.5, ~330k
pJ). ★ alive at dawn · ★★ the hunter dead by dusk · ★★★ dead within half an hour. **Measured:** no defence, a harpoon
with no rule, one aimed at 300°, or a 40 µm one (the page's default Size: the dart flies from the tip, so it starts
beyond the hunter 20 µm away): drained, dead ~03:00 (0); a 10-30 µm harpoon at 270° firing on Drained: the wound
(400k + 10%) kills it at once (★★★); mission 11's spring: the hunter starves 14:40 (★★). A fed Raptilla (~2.1 million
pJ) survives the wound and latches again 23-100 min later, when the drained swimmer can't pay for a second shot. The
first hint covers the 40 µm miss. 8 check cases. Played in the page: 40 µm missed (0 stars); Size 20 → ★★★.
**POISON THE WATER: NOT BUILT; needs the author.** In mission 11's setup a leak sac does nothing (a drained,
starving cell doesn't leak, nor one with no nitrogen in its growth meter; the swimmer has room only for a 20%-thick sac
at 45° or 315°), and a burst kills the swimmer without visibly hurting the hunter. Toxins pay in crowds and calm water
over time (contests): a mission needs its own scenario. Options put to the author: (A) kamikaze for kin, (B) a leaker
holding its patch against a swarm, (C) leave toxins for chapter 5's tanks; author: "i like ur plan" (measure A, else C).
**A measured: it fails, so C.** Two sister swimmers 25 µm apart, Raptilla's tube in one, a 20%-thick burst sac firing on
Drained (all the room there is): it bursts at 11:12; the fed hunter shows no loss (2.11M pJ before and after: the sac's
~165k is small and its pool refills in light), latches on the sister five minutes later, she bursts too: both die. A
starved hunter (790k) also shows no loss; the sister lives only because it never meets her. A burst strong enough needs a
cell built round a big sac (~160 µm³ or more to kill a 790k hunter). **Chapter 4 ends at mission 14.**

**MISSION 13 BUILT (2026-11-11): Drain it** (teaches the Peduncle; opens with its first star). A swimmer with NO
plastids and a small oil store (starves at ~11:46) on the floor at 06:30; a Pebble (missions.js PEBBLE: r 12, a plastid
and a big starch store, no nucleus, still) lies 40 µm to its right; the Add panel opens on the Peduncle at 270°. New
judge conditions { latches: max, at } (sim/interact.js counts A.latches: no effect on results) and { gone: hour } (no
other species alive by then). ★ alive at dusk · ★★ fed with one latch, never torn off · ★★★ and the Pebble drained by
15:00. **Measured:** a 40 µm tube at 270° without "the tail stops while Feeding" is torn off by its own tail two or
three times (★); with the rule: one latch, the Pebble dead ~14:43 (★★★). **But it is mostly a one-step mission (be
honest with the author):** a 20 µm tube latched at 07:48 (the swimmer tumbled over to the Pebble) and held; a 60 µm
tube without the rule held too; aimed off (240°) or 30 µm with the rule: ★★★. Only 40-50 µm tubes without the rule
tear. The hoped-for lesson (a swimming hunter tears its own latch, Raptilla's) shows only at those lengths: the heavy
prey pins the pair, on the floor and mid-water. 8 check cases. Played in the page: ★★★ with the default tube.

**MISSION 12 BUILT (2026-11-11; author: "keep going"): Stick together** (teaches the Pad; it opens with this mission's
first star). Mission 7's drifter (floating below 25%) at 1.9× lies on the swallower's upper mouth at 06:30 (depth
1942.5, angle 0), about to divide; the Add panel opens on the Pad at 180°. A chain is swallowed only whole and only if
it fits across the swallower (44 µm): two 54 µm rods never do. New judge condition { chain: n, at, day } (at least n
cells of its kind joined to kin then; samples carry joined); { parts, max, type } now counts any part type. ★ none
eaten at 08:00 · ★★ two cells still joined at dawn · ★★★ that with one pad. **Measured:** no pad: a newborn swallowed
at 06:31; a pad holding only while the eyespot sees more than 25%: doesn't hold on the dark floor, eaten (0); holding
only below 5%: lets go by day (★); pads front and back or both sides: ★★; one pad at the back: ★★★ (the newborn is
placed pad to pad). Round cells would not have worked: two r 10 cells joined are ~40 µm, under the 44 µm limit. 7 new
check cases. Played in the page at 400×860: Add (opens on the Pad, kin, 180°) → ＋ Add → ★★★ (3 cells by dawn).
**Next in chapter 4:** drain it (the peduncle), poison the water, the harpoon.

**MISSION 11 BUILT (2026-11-11; author: "go"): Jump away** (teaches the Spring; it now opens with this mission's first
star, no longer after chapter 2). Claude's Raptilla (inlined in missions.js as RAPTILLA) starts with its 20 µm tube
touching mission 9's swimmer at 10:00, 900 µm (rival dx 40, y 1103.4, angle 160: the tube's tip on the swimmer's front);
the Add panel opens on the Spring at Where 180°. New judge condition { free: true, from, to } (no tube in it between
the hours; samples carry drained). ★ alive at dawn · ★★ free within 5 minutes and not caught again before dusk · ★★★
that with one spring. **Measured:** no spring, a spring with no rule, a 10 µm one, or one at the front: drained all day
(its plastids keep it alive in light), dragged to the floor, dead ~01:00-02:00: 0 stars; at the side (90°): caught
again, free ~10:38: ★; 40 µm at the back: re-caught four times, free ~10:10: ★; two at 150°/210°: ★★; one 20 µm at
the back firing on Drained: torn free in about a minute wherever the tube latched (front, sides, back): ★★★. 8 new
check cases. Played in the page at 400×860: Add (opens on the Spring at 180°) → ＋ Add → its card "+ and…" → Drained →
★★★. **Next in chapter 4:** stick together (kin pads), drain it (the peduncle), poison the water, the harpoon.

**MISSION 10 BUILT (2026-11-11; author: "yes"): Too big to swallow** (teaches the Division rule and the Size reading;
no new part). Mission 9's swimmer starts on the swallower's upper mouth grown to 1.9× (24 µm across: safe) with one
growth step banked (new m.start.size, applied in addRivals: regrow + 1.02 × stepE / stepN), so it reaches 2× and
divides at once and a 20 µm newborn is swallowed. ★ none of it eaten at 08:00 · ★★ two cells by 08:00 on day 3, none
eaten · ★★★ its first two newborns over 22 µm across (divide at ≥ ~2.7×). New judge conditions { uneaten: hour, day }
(sim/interact.js counts world.eatenOf[species]: no effect on results) and { split: µm, by, day } (every cell of its
kind at its first division at least that wide, 2 × mouthSize). **Measured:** no rule or Size above 1.5×: 0 stars;
2.1× (divides 11:24), 2.4× (02:36), 2.6×, the eyespot above 25% (07:48, up in the water): ★★; 2.7× and 3×: ★★★ (2.7×
divides at the next dawn on the floor; it grows fastest deep at night); 4×: ★ (still waiting). A first deadline of noon
on day 2 was too tight (one run grew slower: 2.6× at 10:30); the swallower starves at ~09:18 on day 3, after the
mission ends. **Not a real second meeting:** ★★★ is judged by width, not by the swallower (the daughters sink back to
the floor each dawn ~200 µm from it; a floor-living cell on the swallower starved in 2% light). 10 new check cases (48
in all); tools/check.mjs passes. Played in the page at 400×860: eaten at 06:32 as handed over; the Division card's "+
and…" → Size (default "more than 4.0×") dragged to 2.8× → ★★★, Skip 33 s. **Next in chapter 4:** jump away (the spring
on Drained), stick together (kin pads), drain it (the peduncle), poison the water, the harpoon.

**MISSION 9 BUILT, chapter 4 "Other species" begins (2026-11-10; author chose A: the swimmer starts touching a mouth).**
missions.js: GULPER (Claude's Gula widened to r 22: gape 11, takes a cell 20 µm across; it sinks and lies on the floor);
m.start.rivals [{ name, design, dx from the player's cell, y above the floor, angle }] and addRivals(world, m, cell),
called by startWorld and by main.js reset() in a mission; a new star condition { parts: label, max } (how many of a part
the design has). **Too spiky to swallow** (teaches the Spine): mission 5's solved swimmer starts at 06:30 on the
swallower's upper mouth; eaten at once unless its narrowest width, spines included, is over 22 µm. ★ not eaten (alive
08:00) · ★★ with 4 spines or fewer · ★★★ with only 3. **Measured:** eaten with none, two (front-back or sides), four at
60/120/240/300; three at 90/210/330 (6-100 µm) safe; four on the diagonals ★★; six ★. **What did not work as a star:**
spine length (drag and upkeep don't decide anything here: 6-100 µm all climb by ~08:00-10:30 and live two nights; 40 µm
was the slowest, 60-80 fast, set by how the cell comes free of the swallower). 9 new check cases (38 in all). Played in
the page at 400×860: eaten at 06:32, ★★★ with three spines. The camera follows the small cell, so the swallower shows
only as an edge until you zoom out. **Next in chapter 4:** grow too big to swallow (the Division rule / Size reading:
wait to divide until big), jump away (the spring on Drained), stick together (kin pads), drain it (the peduncle),
poison the water, the harpoon.

**CHAPTER 3 STOPS AT TWO MISSIONS; CHAPTER 4 EXPLORED, NOT BUILT (2026-11-10, author: "keep going").** (1) **No
"divide at dawn" mission: the lesson isn't in the simulation.** Mission 5's swimmer grown to 1.95× and ready at 16:30:
a daughter gets half the stores and half the upkeep, so dividing at dusk costs nothing (oil, resting: 4 cells next
morning; awake: 2); with a starch store too small for the night it starves whether it divides or not (a newborn alone
starves at 05:24; divided, both at 06:36); the DIVIDE rule "eyespot above 25%" changed nothing. The Division rule and
the Size reading belong with predators (grow too big to swallow). (2) **Too spiky to swallow, explored** (scratch:
Gula scaled to r 22, gape 11, placed above mission 5's solved swimmer starting on the floor at 06:30; still water): the
scaled Gula sinks to the floor beside the swimmer; no spines: eaten 07:24; spines at 0° and 180° (narrowest width
still 20 µm): eaten 06:54; three spines spread (90, 210, 330) of 4-25 µm: lives, climbs to ~800-1,000 µm by 10:00;
40 µm spines: lives but too much drag, still ~1,900 µm at 15:00. **But contact is chance:** spines at 90° and 270°
(mouth size 10, swallowable) and four spines at 60/120/240/300 (also 10) both lived: no mouth touched them. **Decision
for the author:** (A) start the swimmer touching a mouth, so size decides at once (deterministic: eaten unless its
narrowest width is over the gape), then stars for climbing away (long spines drag: too long fails); or (B) a real
meeting (more natural, but some swallowable designs survive by luck). Claude's lean: A. Missions also need rivals in
the tank: startWorld (missions.js) and reset()'s mission branch (main.js) add the mission's cells; m.start.rivals.

**MISSION 8 BUILT (2026-11-10): Make your own nitrogen** (teaches the nitroplast). Its cell (missions.js
surfaceDrifter): a 20 × 70 µm rod (r 10, L 50), the plastid, store and nucleus as mission 4's drifter shifted back, a
rod-shaped chamber at the front (size 1, length 4: 24% of the cell) floating below 60%, so it rides ~35-40 µm deep with
its energy bar full and nitrogen empty; a gap between chamber and plastid where the Add panel's nudge puts a
nitroplast. **Measured (from 100 µm at 07:00, still water, 5 days; the 34 µm rod has no room and a shorter chamber
sinks it to the floor):** none 1.3×, never two cells; 0.5% (the default) 1.3× by day 3; 1.2% 1.9×; 2.3% two cells at day
3.30, 3.1% at 3.02, 3.9% at 3.33, 5.0% at 4.37; 6.3% and up the N bar fills and the energy bar empties, never two cells.
Stars: ★ 1.3× by 07:00 day 4 · ★★ two cells by 19:00 day 5 · ★★★ two cells by 19:00 day 4. runMission runs up to 5
days. 7 new check cases (29 in all). Played in the page at 400×860: default ★, size 55 (moved to fit) ★★★.
**Changed for players: the nitroplast now opens with mission 8's first star** (it used to open with every untaught
part after chapter 2; each part taught in a mission opens with that mission). The budget line reads "earns 0.9× its
upkeep at 100 µm" for this cell although it lives (it sits shallower): the estimate, not the cell.

**CHAPTER 3 STARTED: MISSION 7 BUILT (2026-11-10; author: "yes" to chapter 3 first). Missions 8-10 are NOT built: what
was planned for them did not hold up when measured.** missions.js: CHAPTERS + 'Growing'; new goals { grown: ×, by, day }
and { cells: n, by, day } (the judge's samples now carry the living cells of its kind and the most grown one);
runMission runs up to 4 days; `about` (what a mission with no new part teaches); coreDone (parts not taught open after
chapters 1-2, as before: later chapters don't close them). **Mission 7, Feed in the deep** (no new part: the growth
meter): mission 4's drifter with its chamber floating below 60%: it sits at ~30 µm, energy bar full, nitrogen bar
empty, 1.3× after 2 days and never two cells. ★ 1.5× by 07:00 on day 3 · ★★ two cells by 07:00 on day 4 · ★★★ two
cells by 15:00 on day 3. Measured: below 45% 0 stars; 35% ★★ (two cells at day 2.42); 25% ★★★ (day 2.27); 15% or less
it starves on the second night (too deep). tools/missions-check.mjs: 22 cases pass. Played in the page at 400×860
(0 stars as handed over, ★★★ at 25%, Skip ~5 s). **What did not hold:** (8) "divide at dawn": this drifter grown to
1.95× and made to divide at 16:30 loses nothing (both daughters live the night): the lesson is true for swimmers awake
at night (Needle Drifter's dusk division), so it needs a swimmer as its cell; (7's first idea) a nutrient-sensor rule
sank the cell to the floor and killed it (the floor of this tank's patch reads 0.3-0.5: the patchy nitrogen fools the
gauge, as known); (9) the nitroplast has no room in this rod, and the same cell on a 20 × 70 µm body sinks to the floor
and starves (its chamber and plastid don't scale): it needs its own body, tuned. **Next for chapter 3:** a nitroplast
cell that lives at the surface (tune a body first); a dusk-dividing swimmer for the Division rule; then chapter 4.

**FAST MODE, option A BUILT (2026-11-10; author: "yes").** physics.js: (1) **assembleBody** (exact): a cell moving as
one body (no joints, or every joint held still) has its balance written out term by term for its three unknowns;
(2) **the water once per cell** (results shift): flow.js flowGradAt gives the water and its change at the body's
centre, each piece takes u + the change over its offset (first order: keeps the stretch that turns a rod along the
stream); (3) **fixed pieces' directions composed** from the parent's with the mount's sine and cosine worked out once
(results shift in the last bits). 71 checks and the 17 mission cases pass. **Bench, 30 sim s, ms per sim second, at
the start -> now:** 6 Deepdweller II 61 -> 42; 6 Noctilla 109 -> ~99; the mixed ten 148 -> ~149; 4 Lanternrod 180 ->
~131-163 (the timings wander ±15% between runs on this computer: run the bench twice). **So: ~1.45× for drifters,
little for cells with beating tails** (their cost is the joints' own balance, m² per piece, and the 20 sub-steps a
beat). New fingerprints: ecafee6a, 0ab12721, 4efb85ef, 1acc15aa. **Every contest recorded before today was run on the
old numbers.** Not rerun: the 3-day lives of the house species, a 5-seed contest. **Still open:** (B) sensing, rules and
metabolism every 10 ms (~30% of the time is there); (C) a measured gait for matches. Matches stay at 2 days, 12 cells.
**MORE MISSIONS (author, 2026-11-10: "we need more missions, the ones we have barely scratch all possibilities").**
Proposed, waiting for a go on chapter 3 first: **3 Growing** (7 feed in the deep: the nutrient sensor; 8 divide at
dawn: the DIVIDE rule, a cell that splits at dusk and starves; 9 make your own nitrogen: the nitroplast; 10 grow or
split: the Size reading), **4 Other species** (11 too spiky to swallow: spines against a mouth; 12 jump away: the
spring on Drained; 13 stick together: kin pads, a chain too long to swallow; 14 drain it: the peduncle; 15 poison the
water: the leaking sac against a swarm; 16 the harpoon), **5 The tank** (17-18: plates against tubes, the oar and
statolith; then the Matches ladder). Needs in missions.js: goals on cell count and size, a rival placed in the
mission's tank, goals over 2-3 days, and each part opening with its own mission (not 13 at once after mission 6).

**SLOTS EARNED BY STARS, BUILT (2026-11-10; author: "agree with ur take on the slots").** sandbox/main.js only (the
simulation, rivals and AI entries keep the nucleus's own 16): 6 slots open at first, one more for every 3 stars in
missions and matches together (SLOTS_START, SLOTS_PER, starsTotal, openSlots; 30 stars open all 16; 🔓 All parts opens
them at once). slotsShort() refuses a new sensor (＋ Add, a mirror copy) or rule group that would need a shut slot and
says how many stars open the next; a design that already uses more (saved, pasted, From Claude) loads and runs. The
meter is hidden until a design uses over half its open slots; shut slots are drawn dashed. The stars' declaration moved
up beside `let mission` (the meter reads it at the first load). Seen in the page: 6 stars, 8 slots, the 9th eyespot
refused.
**FAST MODE, stages 0 and 1 BUILT (author: "go"); stage 2 NOT started, and its gain is smaller than promised.**
**0:** tools/bench.mjs [sim seconds]: four fixed tanks, ms per sim second and a fingerprint of the end state (same
fingerprint = results bit for bit the same). **1 (exact):** physics.js: while every joint of a cell is held still
(motors off, hinges latched) only the body's three unknowns are assembled and solved (LIM, solveBody). Fingerprints
unchanged; 71 checks and the 17 mission cases pass. **Measured, 30 sim s, before -> after:** 6 Deepdweller II 61 -> 64
ms per sim second (no gain: it has no joints), 6 Noctilla 109 -> 95, the mixed ten 148 -> 139, 4 Lanternrod 180 -> 131.
**What the profile says now (bench tanks):** assemble 33%, flowAt 11%, velocities 7.5%, updatePose 7%; and ~30% is not
physics at all: ruleState 7%, interact 6%, metabolize 6%, sense 4%, garbage 3.5%: **rules, sensors and metabolism run
every millisecond.** So stage 2 as planned (rigid cells as one cached body, the water sampled once per cell) would
give about 2× on drifters and ~1.3× on swimmers, not 3-6×. **The real lever is how often things run:** a cell with
nothing moving doesn't need 1 ms steps, and rules and metabolism don't need 1,000 looks a second. Options for the
author: (A) stage 2 as planned (~2×, results shift once); (B) also run sensing, rules and metabolism every 10 ms
(another ~1.3×; every timer in sense / metab / interact must use the longer step: careful work); (C) the measured
gait for matches and Skip (large, a different simulation for matches). Claude's lean: A then B, and measure before C.

**2026-11-10, after the author tried the matches (pushed).** (1) On a computer the **Missions and Matches sections fold**
to their heading (tap it; `data-fold`, main.js foldSection, localStorage tinygod.folded; on a phone they are tabs, never
folded). (2) **The mission bar has an ✕** beside ▾ (the author "couldn't remove" it; ✕ Leave was there but not seen).
(3) **Leaving a mission brings your own species back** (kept in tinygod.current when the mission starts; it used to
leave the mission's cell in its place). (4) **A match started inside a mission leaves the mission and plays your own
species** (it used to refuse in a note under the list, which read as "nothing is happening"); the running match's box
now sits above the ladder. Seen in headless Edge at 1400×900 and 400×860.
**OPEN QUESTION, the nucleus's slots (author: "don't have much use… the goal was to grow the slots as the cell got more
intelligent, not well implemented enough").** Claude agrees: 16 slots, designs use 3-11, so the limit never binds and
the meter is noise from mission 1. Claude's lean: **slots earned by stars** (start at ~6, +1 per few mission and match
stars up to 16+; the meter hidden until a design uses over half), which gives stars a use and is the author's "smarter
with progress"; the other choice is to drop the limit and hide the meter. Not built: the author to choose.
**FAST MODE, PLAN (author: "yes, plan fast mode"; not started, waits for a go).** Where the time goes (a match
profiled): physics.js assemble 42%, velocities + solve 15%, flowAt 10%, updatePose 7%. Stages, each measured against
the one before: **0. a yardstick first** (tools/bench.mjs: fixed tanks, seconds per sim second; and a hash of the
tank's state after N steps, so every later change shows at once whether results moved). **1. Exact savings** (same
numbers, bit for bit: no refilling of untouched matrix cells, no per-step allocations; expect ~1.2-1.5×). **2. Rigid
cells as one body** (results shift slightly, once: every recorded contest and the mission and match outcomes must be
rerun and checked): a cell with nothing moving this step (no running motor, no spring off its rest: every drifter,
every resting swimmer, spines and tubes) has 3 unknowns, not 3 + its joints, and its drag matrix is fixed in its own
frame (rebuilt when it grows): Deepdweller II is 9 pieces solved as 1; the water sampled once per small cell (speed and
curl at its centre) instead of per piece; contacts found on a grid instead of every pair. Expect 3-6× on drifter
tanks, little for cells swimming all day. **3. Only if still too slow: a measured gait** for matches and Skip (a
beating tail replaced by its thrust and turning measured once per design; the watched tank keeps full physics):
the old "measure each design's movement once" idea; a big change, to decide after stage 2's numbers. **Passes if:**
tools/check.mjs and missions-check.mjs pass, the house species still live alone 3 days, and a 5-seed contest keeps
its order of species. Then matches can go back to 3 days and more cells.

**⚔ MATCHES BUILT (2026-11-09, the review's item 1; author: "do what u think it's best").** A Match tab (second, after
Missions): the design being built against a house rival, a ladder of six: Noctilla, Plebella, Nutricline Bobber
(tournament/bobber-blind-opus.json), Deepdweller II, Needle Drifter (tournament/fixer-blind-opus2.json), then Plebella +
Deepdweller II + Needle Drifter at once; a rung opens with a star on the one before. **Format: 2 cells each (1 each in
the tank of four), 2 days, moving water, at most 12 cells, each rung its own fixed seed** (the same design always gets
the same match). Score as the tournament's (living biomass ÷ starting, averaged over the start and every half day);
★ alive at the end · ★★ outscores every rival · ★★★ twice the best rival's score. **Why so small: speed.** First built
as 4 cells each, 3 days, cap 40: 10 minutes got to day 1.5. A profile of a match: physics.js assemble 42%, velocities
15%, flowAt 10%; 12 cells cost ~0.5 s a sim second. Rung 1 in the page with Deepline Spindle (a fast grower, the worst
case): 289 s, ★★★ (3.6× against Noctilla's 1.2×), the page at 37 fps meanwhile. Lanternrod was left out of the ladder
(four of them took 5 min for half a day: 12 tail pieces and springs). **The ChatGPT and Gemini entries are not rungs**:
their round-2 designs are copies of Deepdweller. **Code:** sim/match.js (pure: newMatch, stepMatch, matchResult,
matchStars, deathsText), sandbox/matches.js (RUNGS, the format), sandbox/match-worker.js (a module worker; where one
can't start the match runs in the page in slices), sandbox/match.js (the tab: ladder, progress bar, population graph,
the verdict with each side's deaths and causes; progress in localStorage tinygod.matches), tools/match.mjs
`<design.json> [rung | all] [--days= --each= --cap=]`. Rivals' designs are fetched from designs/ and tournament/ (the
home server shares no designs/: there the page falls back to GET /designs). sw.js lists the new files (cache v4).
**Not built:** a replay or watching the match tank, several seeds, other players. **Not checked:** a phone's speed; the
order of the rungs by difficulty (only rung 1 was played to the end); tools/check.mjs was not rerun (no existing sim
file changed). **Next: the fast mode** (it decides how long and how full a match can be), then the mission design
points below.

**OUTSIDE REVIEW (2026-11-09, a fresh Claude asked to play it and be critical; author: "great insights, take first what
u think it's best").** Main findings: the page has no game after the six missions (~20 min; contests are Node tools
only); one winning design (a slim rod mid-water with a nitroplast: blind entries' length ÷ width 16, 10, 7 win, 2.2-2.5
lose; a round r 9 cell can't fit its organelles); alone 3 days Lanternrod with / without its nitroplast 6.3× / 4.4×;
speed blocks everything (6 cells at 20× = 5.7× real time); sim/ breaks its own maths rule (Math.hypot, cbrt, sin, cos,
atan2 in ~20 places: fix before replays on other browsers). **Top 5 proposed:** (1) a match in the page (your saved
species vs 2-3 house species, 3 days, Skip, a verdict that says why); (2) a fast mode; (3) the stuck points, then
chapters 3-5; (4) rebalance (a division also pays for its wall by surface; fixers leak part of what they fix; one bad
spell a match; 10+ seeds); (5) an async ladder through GitHub issues with the AI entries as house rivals.
**Stuck points fixed the same day (sandbox/main.js only):** the first tap on ＋ Add to body adds (it used to only show
the ghost when the asked spot was taken); an edited organelle that no longer fits moves to the nearest spot that does
(mission 3's "Size all the way" gave "inclusion sticks out of the body"; findFit now tries depths both ways); in a
mission a changed rule restarts the attempt (restartAttempt; the old verdict stayed up); a new light condition starts as
"less than 25% (dim)" (was "more than 50%"); the design being built is kept between visits (localStorage
tinygod.current, not a mission's cell). Seen in headless Edge at 400×860. **Still open, the author's call:** mission 1's
third star rewards a plastid the budget line marks red (0.6× upkeep), and its two-star win ends starving on the floor;
missions 4 and 6 give three stars for one tap; mission 3's third star can't be won with what was taught; the tank is a
~150 px strip under the mission bar on a phone; 13 parts open at once after mission 6; developer words in the Tank tab
("From Claude", "Send to Claude").

**2026-11-09 (pushed):** README updated (missions, AI entries, new screenshots); the rule editor's range shows each end's
value; its "its day" graph redone (a title in words, the range's ends dashed with values, zones up the side, dawn / noon /
dusk, a legend); **the tank revamped** (author: "feels cheap, not immersive… like looking at a marine slice"; sandbox/scene.js
drawWater / drawBed, main.js draw()): the view is locked to the tank (no zooming out past it filling the screen, no panning
past the sides, surface or seabed; the seabed shows above the clock line and the day graph, the mission bar never covers
the surface), a seabed (uneven lit top, layered textured sediment, grains, old diatom shells, fluff, a haze above it), a
surface seen from below, murk clouds, soft light beams fixed to the water, a far parallax layer of specks, the nitrogen
haze one smooth image (its column seams drew lines). Not yet measured: frame rate on a real phone. **Next:** the author
plays missions 1-6; then chapter 3 (growing) as a plan.

**OCEAN STEP 1 BUILT (2026-11-18; author: "go"): save and restore a world exactly.** sim/save.js saveState(root) ->
JSON text, loadState(text) -> the root: not a list of fields but the whole object graph walked (a world, a match, any
of it), so fields added later are saved with no change here; kept: shared objects and cycles, Map / Set order, typed
arrays as their bytes, -0, NaN, ±Infinity, undefined, holes, Rng's state (the only class); a function or unknown class
refuses with its path. Module-level state in sim/ checked: only scratch buffers and a pure shape cache. **Measured:**
tools/save-check.mjs [A B every] [--seed] (9 species × 2: lobes, partner pads, tubes, mouths, harpoons, tethers, a
leaker, fixers, moving water, shading) unbroken vs saved-loaded-resumed: the whole saved text identical (bit for bit)
after 10+10 s (saved twice) and after two days (300 + 900 s, saved 6 times; 3 births, 8 deaths, 4 links, two
toxin clouds on the way; ~7.5 min each run); check 29b (72 checks pass). A world saves to ~0.2-0.6 MB of text (cells' pieces
most of it, then shade and nitrogen grids): gzip it in the Ocean's files. Not yet in the page (sw.js doesn't list it).
**Open question for the author:** does a partner pair count as one entry or two? (Claude: two.)
**OCEAN STEP 2 BUILT (2026-11-18; author: "go"): contact made cheaper, NOT a grid (results bit for bit the same).**
Profiled first (tools/ocean-cost.mjs [cells per species] [sim s]: the 12 species of the cost estimate at random spots,
full world, ms per sim second and an FNV hash of the whole saved state): far pairs were already skipped by a cheap
distance check; at 96 cells only ~243 cell pairs a step are close and ~22 piece pairs touch. **The cost was reading
fields off the cell objects** (dozens of fields each, slow in JavaScript) in every all-pairs loop, and piece × piece
loops on close pairs. Changed: interact.js nearLists (each cell's neighbours in index order, from positions copied to
plain arrays once a step, widened by the most any test adds: pad pull 15 µm) feeds contact, tubes, mouths, pad pull and
pad sticking; contact keeps only B's pieces within reach of all of A and skips piece pairs whose middles are too far
apart (1e-6 µm spare); surfaceNear the same skip; mouthSize cached once a cell a step; sense.js nearest (feelers) and
flowFelt read the copied arrays. Harpoons and tethers unchanged (cheap). **Same results:** bench fingerprints
unchanged, ocean-cost hashes unchanged at 12-96 cells, the 60-cell tank over half a day ends in the same state as the
code before (7bfdd0de); 72 checks and every mission case pass. **Measured, ms per sim second (normal speed, bench 50
ms):** 12 cells 340 -> ~330, 36 1,770 -> ~1,000, 60 6,600 -> ~2,300, 96 8,100 -> ~5,400 (per cell 28 -> 56: still
grows with crowding: at 96 cells the cells' own physics ~2.3 s, contact ~1.5, sensing ~1.3, metabolism ~0.5). **So an
ocean day (600 sim s) on this computer: 60 cells ~25 min, 100 cells ~55 min** (a GitHub job may run 6 h; its machine's
speed not measured). **Decided (author: "yes" to Claude's picks): the ceiling 100 cells, 25 a species; a partner pair
is two entries** (each one player's species, its own row; one can die out without the other).
**OCEAN STEP 3 BUILT (2026-11-18): tools/ocean.mjs** (found · release <player> <design | TG1> [--name=] · night [n] ·
board; --dir= a scratch Ocean, --seconds= a shorter night, --seed=). Files in ocean/: state.json (species with their
designs, stays, a row per night: cells, biomass, growth since arrival, share, born, died, kills; the queue), world.json.gz
(the tank, sim/save.js; ~240 KB at 30 cells), board.json (ranked by the mean growth over the last 7 nights, 0 while
extinct; cells, share, kills, nights alive, extinctions with cause, the return night; bands: share per night; past:
replaced versions), nights/<n>.json.gz (record.js events with arrivals and replacements, life, frames, summary, deaths).
A night: releases (the player's old version taken out: death.js takeOut / removeCells), returns (extinct 3 nights;
house species only while 12 or fewer live), arrivals as 3 cells at startSpots(hash of seed, night, name), then one
ocean day dawn to dawn, recorded. Sim: divide.js world.cap / world.capSpecies (the Ocean's world carries them: saved
with it); bench fingerprints unchanged. Release rules: refused if entryProblem, or within 3 nights of the player's last;
a release still queued is swapped; a name taken by another player gets "(player)". **Tested** (scratch, 60-120 s
nights): founding, 3 players, a refusal, a swap in the queue, a replacement, a starving species dying out (cause from
its corpses if none was removed yet) and returning on the third night. **Seen on the way:** 3 Leviathellas ate 9 cells
in four 2-min nights and hold ~96% of the biomass (the share picture will be Leviathella's; the board's growth score
is not). **Founders' trial (5 nights, the 8 house species alone, seeds 1, 2; tools/_trial1, _trial2, untracked): LEVIATHELLA
FAILS IT.** It made 53 of the 74 deaths (30 and 23; Bloomeater 6, Deepdweller II's tubes 4, starving 11), ate 5 of the
other 7 species out at least once on each seed (every one of them came back 3 nights later as it should), yet never grew
or divided itself (3 cells all 5 nights, growth 1.0-1.17: eating gains a giant almost nothing) and holds 89-96% of the
biomass. Board after night 5: seed 1 Needle Drifter 1.51 (8 cells), Bobber 1.46, Leviathella 1.09, the rest ≤ 0.91;
seed 2 **Needle Drifter 4.01 with 25 cells: at its ceiling** (the ceiling working as meant), Leviathella 1.07, the
rest ≤ 0.68. A night took 3-9 min (13-36 cells). **To decide with the author: what replaces Leviathella** (Claude: Raptilla
2, a hunter that farms its prey through a tube rather than eating it whole; or Cunabella + Azotella, symbiosis on show,
for two of the eight), then a second trial. **Author: "sure go" (Raptilla 2). Second trial, same seeds:** night 5:
seed 1 61 cells, seed 2 43; **Needle Drifter reached its 25-cell ceiling by night 4 on both** (score 7.96 / 8.89,
69% / 84% of the biomass): **the ceiling bites, it is not only a safety net**; Deepdweller II the predator now (17 / 21
kills, all by draining; seed 2 it rose to 21 cells and crashed to 8, starving), Bobber 3.72 / 2.24, Bloomeater 5 / 2
kills; **Raptilla 2 never killed** (2 cells, then 0 on seed 2); extinct at night 5: Laqueella (seed 1), Laqueella,
Plebella, Raptilla 2 (seed 2; all drained by Deepdweller II, each due back). Deaths 46 / 51, half starving. A night
took 20-28 min at ~60 cells with both seeds running at once. Why Leviathella was so strong (told the author): its gape
takes anything under 50 µm across (every house species), 8 mouths with no rule (always hungry: only the 60 s digestion
pauses it), 3 cells 300 µm long in a 1,600 µm tank of moving water, and a kill is under 0.3% of its body (it never
grows from eating, so the kills cost it nothing and earn it nothing). Offered for later, not decided: appetite (no
swallowing while stores and meter are full; Claude's lean), digestion by meal size, or a price per swallow.
**MOUTHS GET APPETITE AND A PRICE (2026-11-18; author: "implement appetite for mouths, doesn't make sense to be always
swallowing, and it needs to cost something. it's too OP").** PARAMS.engulf.hungry 0.6: a cell swallows only while its
energy (pool and stores, metab.js fullness) is below 60% of what it can hold (A.sated); PARAMS.engulf.price 40 pJ per µm³
swallowed (the food vacuole and its enzymes), paid at once from the pool, refused if it can't pay (A.cantSwallow;
lastSwallow.price). A Noctilla-sized meal costs ~170k against ~100-400k kept. Page: the mouth pill FULL / TOO DEAR, the
card says both, the log "full: its mouths won't swallow…" / "hungry again"; brief updated; sw.js cache v8; check 28ar
(73 checks); 28ae now expects the gain less the price. Missions: a rival can start part-empty (rivals[].energy, applied
in addRivals); the three Gulpers start at 0.3 (a swallower at dawn has spent the night): every mission case passes.
**Measured** (the first trial's eight with Leviathella, 3 cells each, 2 days, seeds 1, 2): **Leviathella is never hungry**
(74-100% full all day: its plastid and oil keep it fed) **and swallowed nothing**; deaths 11 / 10 (were ~40 per 2
days), all kills Deepdweller II's tubes; Bloomeater hungry about a third of the time, ate nothing in 2 days. So a
swallower must now be built hungry (fewer plastids, more mouth); a self-feeding giant doesn't hunt. Not seen in the
page (text changes only, syntax-checked).
**THE OCEAN FOUNDED (2026-11-18; author: "yes")**, ocean/, under the appetite rule from its first night, with the eight
of the second trial (Raptilla 2 for Leviathella). **Night 1 run locally** (4.5 min): 24 -> 32 cells, one kill (Deepdweller II), board Plebella 2.63 (6 cells), Needle Drifter 2.00, Deepdweller II 1.97, Bobber 1.77, Laqueella 1.70, Noctilla 1.23, Bloomeater 1.13, Raptilla 2 0.83. ocean/ is committed (~310 KB: world.json.gz 250 KB). Nights are run by hand (node tools/ocean.mjs night) until step 5 (the nightly GitHub Action). **OCEAN STEP 4, THE MORNING PAGE MOCK-UP (2026-11-18; author: "ok"):** https://claude.ai/artifact/UGj5ueHbbCp7pqJKLdFnQt (private; built from the real night 1, pretending Deepdweller II is yours, a picker for any species or "no species yet"): the night and one line ("Your Deepdweller II grew from 3 cells to 4, drained a Raptilla 2 at 955 µm, and ranks 3rd of 8"); the whole Ocean's replay from the record's frames (every 5 s, interpolated; water lit by the hour; your cells gold, others in species tints) with play, a scrubber carrying your moments as ticks, the clock; your timeline (arrivals, divisions, latches, tethers, swallows, deaths, kills; a tap jumps the replay and rings the cell); where it lived (mean depth line, shallowest-deepest band, energy dashed, nights shaded) and cells per species; the board (rank, species with size, growth, cells, share bar, kills, nights here) and the share bands; Release yours (a note only). Waits for the author's verdict; then the Ocean tab in the page. **Version 2 (author: "needs to look more like a game, the ocean view needs to be more immersive and entertaining"), same link:** the Ocean view is the screen (~78% of the height) with a HUD: night number and clock, a minimap of the whole tank with the view box, your species's badge (its portrait, cells, born, kills, growth, rank; tap: follow your next cell), play / a track with your moments and day-night under it, Follow yours / Whole Ocean (drag to look around); the camera follows one of your cells close up (~260 µm across), moving to the cell whose moment comes next; the night plays as a highlight reel (~45 s, slowing near your moments), each moment popping up as a toast with a ring or burst on the cell; the water lit by the hour (light shafts, glints at the surface, marine snow, out-of-focus far cells, blue sparks at night, a seabed, a vignette); cells drawn see-through in their species' tint with organelles and their species' parts (tail, tube, spines, tether: drawn from part counts, not the real layout: the game would draw them exactly). Below: highlight cards (tap: replay from just before), a leaderboard with portraits, medals for the top three and growth bars, the numbers folded away. It opens just before your first moment and plays by itself. Author: "much better".
**OCEAN STEP 4 BUILT (2026-11-18): the 🌊 Ocean tab** (sandbox/ocean.js initOcean; index.html tab + section #oceanBox, after Match; main.js imports it; sw.js lists it, cache v9; tools/serve.mjs now shares ocean/). The tab (loaded when first shown): night, cells, species, a Follow picker (localStorage tinygod.ocean; until releases exist, step 5, you follow a species and its name stands where "yours" will), the night in one line, ▶ Watch night N, the leaderboard (portraits, medals, growth bars; tap a row to follow it). ▶ Watch opens #oceanView over the whole page (✕ Lab or Escape closes; ‹ › other nights): the mock-up's view (the camera on one of its cells close up, ~260 µm across, the highlight reel, toasts and effects, minimap, badge, track with its moments and day-night, Follow / Whole Ocean, drag to look). Night files are fetched as ocean/nights/<n>.json.gz and unpacked in the page (DecompressionStream; read as JSON if a server unpacked it); days counted from the night's dawn (record frames carry day, not d). Cells drawn from board.json's new parts counts per species (tools/ocean.mjs partsOf: plastid, store, nucleus, chamber, nitroplast, tail, tube, spine, harpoon, tether, mouth, pads; described, never given) and size, not the exact layout. **Seen in headless Edge at 400×860:** the tab, Watch, Plebella followed, "Plebella divided!" at 15:33, night falling, Whole Ocean, close; no page errors (a first run showed a NaN colour from the old file cached). **Author: "hide the depths in um, no need for that to show":** the Ocean shows no depths (no ruler in the view, none in its pop-ups or the one line; sw.js v10). **Next: step 5, GitHub (the Release issue and the nightly Action).**
**NEXT CHAT STARTS HERE (handoff, 2026-11-19): THE OCEAN, REDONE AS THE GAME'S SECOND HALF.** The author's
verdict on the Ocean tab, in their words: "the ocean doesn't look important, it's just a tab in the middle of the lab
… the game divides into 2 parts, the lab and the ocean. the ocean is where the species goes to live, so it's important
to develop the ocean in a compelling and fun way … it's a bit buggy, zoom in and zoom out sometimes don't seem to work,
the view is not immersive enough, don't forget the sounds in the ocean. Also it only appears watch night 1, instead it
should be a live feed, with the option to watch the replay of the last days or at least some infographics. the ocean
needs to improve a lot. **this is our tamagotchi stage, the one that hooks users, gives their creation meaning and
attachment.**" Also: "in the tank the hooks don't look convincing" (the Lab tank's drawing of a latched feeding tube:
the red line and dot; to redraw). **What stands and works** (keep): sim/save.js (exact save / restore), the cheaper
contact (step 2), tools/ocean.mjs (found / release / night / board, ceilings 100 and 25 a species, returns, the
board by growth), appetite and price for mouths, the founded ocean/ (8 house species, night 1 run), the night record
format. **What is to be redone:** the Ocean in the page (sandbox/ocean.js and its tab are a first draft). **Claude's
proposal for the new chat, to settle one question at a time, nothing built before a go:** (1) **Two halves, not a
tab:** the game opens on a choice (or a home screen) between THE LAB and THE OCEAN, each full screen, a clear switch
between them; the Ocean has its own look, its own sound, its own pace. (2) **A live feed:** the Ocean opens on NOW:
the page loads the last saved world (ocean/world.json.gz, sim/save.js loadState) and runs it forward live, so you see
your cells living at this moment; the nightly run stays the official record (a browser's Math.* may drift from the
GitHub run over hours: the live view is a window, the night is the truth, re-synced at each new night). (3) **Replays
and infographics:** the last nights' replays (the record's frames), and pictures of your species' life over the
nights: cells, the bands of biomass, where it lives by day and night, its births, deaths and kills, its rank over time.
(4) **Immersion:** the Lab's own cell drawing (exact parts; a decision: other players' designs are hidden, but their
look would then show; Claude's lean: show the look, never the design or rules), the Lab's sound (sandbox/sound.js:
water bed by depth and hour, foley from events), a camera that pans and zooms smoothly (pinch, wheel, double-tap; the
draft's zoom was unreliable). (5) **Attachment (the tamagotchi):** your species has a name, a home depth, a story the
game tells ("night 4: your line split into two groups…", milestones: first division, first kill, 10 cells, survived a
predator), moments worth coming back for each morning, maybe notifications; what you can do there without editing
the design (cheer? name lineages? nothing at all?) is a question for the author. (6) **Release as a moment** and the
nightly GitHub job (the old step 5). **First question for the author:** how the game opens and switches between the
two halves (a home screen with two big doors, or open straight into the Ocean once you have a species there).
**Decided (author, 2026-11-19, after first picking two doors: "wait... the ocean first"): OCEAN FIRST.** Once you
have a species in the Ocean the game opens straight onto it, full screen, the camera on one of your cells, its line
for the day; a big button to the Lab (and back). With no species there yet it opens in the Lab (missions).
**Decided (author, 2026-11-19): LIVE, WITH A FALLBACK.** The page loads the last saved world (ocean/world.json.gz,
loadState) and runs it on live, with the Lab's exact drawing and sound: you see tonight's events before the nightly
run makes them official (same start, same code: they should match; Math.* drift between browsers may part them; the
night is the record, re-synced each morning). If the device can't keep about half speed (at 60 cells this computer
needs ~2.3 s per sim second; a phone more), it plays last night's recording instead (made rich enough to draw cells
exactly). Not decided yet: what the record must carry for that, replays of past nights, infographics, attachment.
**Decided (author, 2026-11-19): looking back = YOUR SPECIES' LIFE STORY first** (a line a night with its milestones:
arrived, first division, first kill, 10 cells, escaped a predator, extinct and back; a tap opens that night's replay).
Left for later: replays of any night as their own list, graphs over the nights, the Ocean's own timeline.
**Decided (author, 2026-11-19): every cell drawn exactly, others' species too** (their look shows; their design and
rules are never shown in the page; but a live run needs the whole world in the browser, rules included, so as with the
ladder they are hidden by convention only: the repo is public).
**Decided (author, 2026-11-19): in the Ocean you WATCH AND NAME** (no effect on the world: name your lines, a lineage
keeping its name in the story; follow a favourite cell; pin moments to keep). Nudges (feeding, stirring) rejected for
fairness.
**Decided (author, 2026-11-19): RELEASE IS A SMALL CEREMONY** (in the Lab: full screen, the cell drawn big, you name
it, "it can't be edited once out there", it drifts down out of the Lab into deep water; "waiting at the surface" until
the night; next morning the Ocean opens on its arrival, 3 cells and the first line of its story).
**THE OCEAN REDONE: BUILD PLAN PROPOSED (2026-11-19), WAITS FOR A GO:** (1) the live engine: the saved world loaded in a
worker and run on, positions sent to the page each frame; its speed measured (cells and device) to choose live or the
recording; (2) a richer night record (every cell's pieces, so the fallback draws exactly; measure the file size);
(3) the Ocean screen: full screen, opens first when you have a species (until releases: the followed one), the Lab's
own drawCell, a camera that pans and zooms reliably (pinch, wheel, double-tap, follow a cell), sound.js, a HUD with your
badge and today's line, a big button to the Lab; (4) the life story (tools/ocean.mjs writes each species' milestones
per night; the page lists them, a tap opens that night's replay); (5) naming lines, a favourite cell, pinned moments
(kept in the browser at first); (6) the release ceremony and GitHub (the Release issue, the nightly Action). Also
asked: the Lab's latched tube redrawn (the red line and dot "don't look convincing").
**Added to step 3 (author, 2026-11-19: "make the ocean appealing with decorative or immersive elements too"; all four
picked; drawing and sound only, never in the simulation):** (a) a living background in out-of-focus parallax layers:
marine snow, sinking diatom shells and coccoliths, bacteria specks, now and then a passing copepod (~1 mm: a shadow
bigger than the view, antennae sweeping; scenery, never eats); (b) a richer seabed: foraminifera and radiolarian
shells, empty diatom cases, a microbial mat, sand, the dead settling and fading (each species' own trace); (c) sky and
weather from the night's seed (the same for everyone): sunny (caustics, the sun's disc through the surface), overcast,
rain (drops ringing the surface from below), moon and stars at night; (d) night glow and life cues: blue sparks where
cells bump, faint wakes behind swimmers, a ripple at a division, a dark cloud at a death. Sound to match (rain on the
surface, the copepod's passing).
**STEP 1 BUILT (2026-11-19; author: "go"): the live engine.** sandbox/ocean-worker.js (a module worker: fetches
ocean/world.json.gz, unpacks it, loadState, runs stepWorld at the asked speed in 30 ms slices, never more than 2 sim s
behind; posts { type: 'frame', world (structured clone, what the Lab's drawing reads), ratio, cost } 8 times a second,
then empties world.gone; 'steps' n / every / text for tests); sandbox/ocean-live.js startLive({ onFrame, onState })
(states loading / live / slow / error: 'slow' when the ratio stays under half the asked speed for 6 s after a 6 s
warm-up; speed, pause, resume, stop); sandbox/ocean-speed.html (open it on a phone: runs the Ocean a minute undrawn and
shows how fast it keeps up). sw.js lists them and sim/save.js (cache v11). tools/ocean-live-check.mjs [steps]
[--every= --text=] (Node's fingerprint of the same run). **Found: the browser drifted from Node within 5 sim seconds**
(step 604,601, a cell growing: its length off in the last bit): **Edge 157 and Node 24 compute Math.cbrt, sin, cos,
atan2, exp and log differently** (sqrt, pow, hypot the same; 200,000 inputs each). **Fixed: sim/ now uses only + − × ÷
and √** (the project's old rule, broken in ~30 places): dmath.js dcbrt (a bit-trick guess, 6 Newton steps, ≤ 1 ulp),
datan / datan2 (fdlibm's atan ported, ≤ 2 eps), dhypot (√(x² + y²)); brain, build, divide, entry, grow, interact,
metab, presets, sense use them and dsin / dcos. **Now Edge and Node match bit for bit over 2 sim minutes of the Ocean
(4734bd52; 32 -> 36 cells).** Bench fingerprints unchanged (44355f83 / 8d4b3d55 / 19ef0745 / 90e36601: those tanks
never reach these calls in 10 s); 72 checks and every mission case pass; the Ocean's saved world carries on under it
(differences in the last digits; not marked as a climate change). Not checked: Safari / Firefox (JavaScriptCore and
SpiderMonkey: the same + − × ÷ √ rule should hold; the last x ** 3 in grow.js and entry.js became products). **Measured (this
computer, normal speed, 32 cells):** live at 1.0× with ~530-590 ms of work per sim second (Node ~620-880); the most it
keeps is ~1.6×; asked 5× it said 'slow' at 12 s; copying a frame ~8 ms on the page (8 a second: ~6% of the page's time;
at 100 cells maybe ~25 ms: then fewer frames). A phone's speed not measured (CPU throttling doesn't reach workers):
the author can open sandbox/ocean-speed.html on theirs. **Note:** tonight's run first adds arrivals and returns, then
runs the day: the live view matches it only on nights where nothing arrives. **Next: step 2, the richer night record.**
**The author's phone (Android, 8 cores, 2026-11-19): 1.06× live at 33 cells, 813 ms of work per sim second** (this
computer ~550). It showed "too slow" beside that number: a verdict was final once given (likely 2× / 4× tapped, then
1×). Fixed: a new speed or a resume judges afresh (ocean-live.js rejudge), the 'slow' state carries its reason, the
test page logs each verdict. **What it means:** cost grows faster than the cells (at 60 cells this computer ~2,300 ms
per sim second, ~4× the 32-cell cost), so at 60 cells that phone would manage ~0.3×: **with the Ocean at 60-100
cells, phones will mostly see the recording** (step 2 matters most); live holds on phones while it stays ~30-40 cells.
Author: "go" (the plan kept: ceiling 100, phones mostly on the recording).
**STEP 2 BUILT (2026-11-19): the rich night record, sim/rich.js.** richRecord / richStep (every 1 s, RICH) / richDone,
and replay(R).at(steps) -> a world-like object the Lab's drawing can read (cells, links, nitro, shade, toxins, seed).
Per cell a frame keeps: uid, species, size, place and turn, EVERY joint's angle (a motor drives its joint toward its
clock's angle, it doesn't set it: a stopped spring sat 0.7 rad from its clock's), each motor's clock and on / off,
flags (dead, resting, stunned, starving, fixing), each store's fill, chamber's density and plastid's damage, and only
when present: harpoons growing back, springs firing, a meal, stolen and lost plastids. Links: pad, partner, tube,
tether (whose pad / tube, which piece, where, length, drilling). Every 30 s the nitrogen, shade and toxin fields packed
to bytes. The night's designs once. The page rebuilds each cell with grow.js makeCell(design, size, stolen, lost)
(cached per cell until its size changes) and poses it (updatePose); between frames place, turn and joints are eased, a
beating motor moves on by its clock (the recorded angle plus the stroke since: exact at a frame). tools/ocean.mjs writes
it as nights/<n>.rich.json.gz beside the old record. **Checked (tools/rich-check.mjs [s]): 150 sim s of the Ocean (32
-> 38 cells), 5,127 cells rebuilt at the recorded moments against the real ones: none missing, the worst piece off by
0.013 µm (rounding), stores within 0.0005, every link right; recording changes nothing (fingerprint 55bea4e6 either
way).** (The real cell's pieces lag its joint angles by a step: the sim poses at the start of the next step; the check
poses first.) **Size: ~0.4 MB gzipped a night at 32-38 cells** (so ~1 MB at 80-100). **Open for step 6 (GitHub):** a
night a day in git is ~150-350 MB a year of history: keep the rich files out of git (a release asset, a branch that is
rewritten, or only the last 7 nights) to decide then. sw.js lists sim/rich.js (cache v12). Not yet used by the page
(step 3). **Next: step 3, the Ocean screen.**
**STEP 3 MOCK-UP (2026-11-19; author: "mockup first, after that is settled, we start a fresh chat"):**
https://claude.ai/artifact/RqJ2vHEC8PFXq7JEoq15LC (private; source in the chat's scratchpad, gone with it: the page
itself is the reference, read it with the Artifact tool). A phone-sized Ocean you can drag, pinch, scroll and double-tap,
with switches beside it (hour, weather, live / recording, a division, a death, the copepod, the life story, the release
ceremony) and seven questions. What it shows: top left the night and clock (no depths), the weather, 🔇 sound; top right
a LIVE pill (blue, pulsing) or "Last night" (amber, a faint amber cast on the view) and a minimap (tap to look there);
toasts under it for your moments; bottom your badge (portrait, cells, growth, kills, nights, rank, the day in one line;
tap: follow your next cell) and three buttons: 🧪 The Lab (biggest), 📖 Its story, 🔭 Whole / 🎯 Follow. Scenery: water by
depth, hour and weather; the surface from below (a wavering film, the sun's disc on a clear day, rain rings; stars and a
moon at night); light shafts and ripple light; marine snow; far parallax specks and out-of-focus sinking diatom shells
and coccoliths; a copepod silhouette (antennae sweeping, legs kicking) crossing behind every ~2 min; the seabed with a
swaying microbial mat, forams, radiolarians, frustules, sand grains and the dead fading in their tints; a vignette. Your
cells: a gold rim and halo. Night: blue sparks, faint wakes behind swimmers. A division: gold ripples; a death: a dark
cloud. The story sheet: pinned moments on top, then a line a night with milestone chips (gold ★, red ✕), lineage names
editable in place, a tap replays that night. The release: the cell big, its name, the warning, it sinks away with
bubbles, "Waiting at the surface". Cells are sketched; the game draws them exactly. **Author's verdict (2026-11-19):
"looks good"; NO faint white geometric shapes in the background (the far diatom shells and coccoliths: removed; far
specks stay), NO copepod (removed: the immersion list's "passing copepod" is dropped), and zooming out goes a little past
the whole tank (minS = 0.85 × the scale that fits the tank and 160 µm more; past its sides the water goes on darker).
Updated at the same link.** **NEXT CHAT STARTS HERE: build step 3 into the game, from the mock-up as amended.** (The
other six questions got no objection: the HUD, the LIVE / "Last night" pill, weather and night, your cells' gold, the
life story, the release: as shown.)
**STEP 3 BUILT (2026-11-20; author: "lets go"): THE OCEAN SCREEN.** sandbox/ocean.js rewritten: not a tab any more
(the Ocean tab and section are gone; a gold 🌊 Ocean button tops the Lab's rail / header), its own full-screen layer
(#oceanView) that **opens first when you follow a species** (localStorage tinygod.ocean.follow, set by tapping a row of
the board; until releases), else the Lab; 🧪 The Lab closes it and the Lab, frozen while it was open (main.js
oceanOpen), carries on. **Live:** ocean-live.js / ocean-worker.js run last night's saved world; the worker now also sends
each cell's place and turn averaged since the last frame (smooth: a swimmer's stroke bounce would jitter at 8 frames a
second); the page eases between frames, beating parts drawn calm (2.5 strokes a second, as the Lab). **Drawn by the Lab
itself:** main.js oceanArt (cells, portrait) swaps the Lab's ctx and world for the Ocean's (ctx is now let) and calls
drawCell / drawLinks; a gold rim (bodyOutline) on yours; one design object per species and each cell's mouth and meal
state kept across frames (the Lab caches by object). Scenery: scene.js water, shade, toxins, drift; the sky above the
surface (stars and a moon at night, clouds when overcast); past the tank's sides darker water, below the floor sediment;
weather from the night number (weatherOf: clear 50%, overcast 30%, rain 20%; the sun's disc, a grey veil, rain rings);
the seabed's mat, forams, radiolarians and the dead fading where they lay; at night a blue spark when two unjoined cells
first touch and faint wakes behind swimmers; a gold ripple at your divisions, a dark cloud at a death; a gold halo under
yours. **Camera:** drag, pinch, wheel (at the pointer), double-tap in / out, minimap tap; zoom is applied at once (the
draft eased it: "zoom sometimes doesn't work"); follow sits the cell above the HUD; Whole fits the tank above the HUD;
zoom out to 0.85 × the tank's fit. **HUD:** night (live = last official + 1) and clock, weather, 🔇/🔊 (the Lab's
sound.js, now keyed by cell uid and moments by their step, since the live world is a fresh copy every frame), the pill
(LIVE blue; "Last night" amber with a faint amber cast; tap to switch), minimap, toasts for your moments (live: from
frame diffs; recording: the night's record events), the badge (portrait by the Lab's drawing, cells, growth, kills,
nights, rank, last night in one line; tap: your next cell), 🧪 The Lab · 📖 Its story (a line a night with milestone
chips, tap to replay it; the board, tap to follow) · 🔭 Whole / 🎯 Follow. **Recording:** a 'slow' verdict (or an error)
plays nights/<n>.rich.json.gz via sim/rich.js replay if it exists, else stays live ("Live · slow"); a new speed clears
the verdict. **No rich file exists yet for night 1** (it ran before rich.js): the fallback and the pill's "Last night"
work from night 2 on (tested on scratch nights copied in for the test and removed). window.__ocean { speed, recAt, play,
state } for headless tests. sw.js v13. **Seen in headless Edge** at 400×860 (live close-up, Whole, story, board, the Lab
and back, the recording by day and by night, wheel zoom) and 1400×900. **Also fixed (the Lab):** on a computer the page
crashed at start whenever the design used under half its slots (slotMeter returns nothing then, drawPatch appended it:
since "slots earned by stars"); this was the old "headless Edge draws the tank blank on a computer". **Not built:** a
rain sound; naming lines, pinned moments, milestones written by tools/ocean.mjs (step 4-5); the release ceremony and
GitHub (step 6). **Next: step 4, the life story** (tools/ocean.mjs writes each species' milestones a night).
**AFTER THE AUTHOR TRIED STEP 3 (2026-11-20; author: "looks great"):** (1) **Tap a cell in the Ocean** (ocean.js cellAt / pickCell / pickCard / drawPick): the camera follows it, a dashed ring round it, a card above the badge (its portrait by the Lab drawing, species and owner, rank, cells, growth; this cell: what it is doing (starving, resting, feeding through its tube, being drained, digesting, joined, fixing, swimming or drifting), size × newborn, energy % (live only), generation); a tap on open water closes it, double-tap still zooms. Shown for ANY species (public: board and water; never design or rules). **Decided (author, 2026-11-20: "i prefer ur vision"): others' story and stats are public (the board already is; rivalry and learning from what beats you, as the ladder's "described, not given"), your own gets the deep view (naming, pins, notifications). (2) **Clouds** per night (cloudsOf: heaps of soft lit puffs on a flat base, two drifting layers; clear 2-5 small, overcast 8-13, rain 12-17 dark with streaks; pink at dawn and dusk, dim at night). (3) **The seabed varies along the tank** (scene.js bedZone: sand, grey mud, ochre gravel, green diatom ooze, pale shell sand, blended over 150 µm knots; drawn in strips; grains sized by coarseness; shared with the Lab); Ocean bed life adds pebbles, centric valves, shell fragments, worm burrows, sponge spicules, coloured bacterial films, the mat only where the zone has one; the camera may look 140 px further down (sediment shows above the HUD). (4) **The Body tab looked dead on a round cell** (nothing to grab, ＋ Lobe below the fold on a phone): the lobe buttons now sit above the canvas (canvas ≤ 300 px), a round cell shows + grips round its edge, **a tap on the edge grows a lobe there** (addLobe(ang)), a hint line under it. Lobes still lock until chapters 1-2 (🔓 All parts opens them). (5) **The Lab opens on a start card** (#labStart) while the design is bare (only a nucleus): ＋ New cell (fresh round cell, Body tab), 📂 My designs, 🎯 Missions; ＋ New cell also in the Tank section (the old design goes to Undo). window.__ocean gains wx (force weather), pick, cells, look (tests). sw.js v14.
**OCEAN STEP 4 BUILT (2026-11-20; author: "yes"): THE LIFE STORY.** tools/ocean-story.mjs (storyNight, rankAt, nightLine) writes ocean/story.json (public, like the board): per species a row a night it was there { night, from, to (cells), rank, line, ms: [{ k, text, tone gold / red, t (0-1 in the night), uid }] } plus mem (firsts kept across nights). Milestones: arrived / released version n / back from extinction; first division; 5, 10, 15, 20 cells; at the ceiling; first kill (drained / swallowed / harpooned / poisoned a X); escaped a X's tube (torn free or let go, and lived); first cell lost to each predator; down to its last cell; died out (cause); rose to 1st; into the top 3; a week (n weeks) in the Ocean. tools/ocean.mjs night adds the night (or rebuilds if the file is behind); node tools/ocean.mjs story rebuilds it from nights/*.json.gz (done for night 1). Page (ocean.js): the story sheet lists every night it was there, newest first, with its rank and gold / red chips; **a chip replays its moment** (replayMoment: that night's recording from just before t, the camera on the cell; earlier moments not toasted again); a night replays from its start; the badge's line comes from the story; **each morning** last night's milestones of the followed species pop up as toasts (once a night: tinygod.ocean seen). ?ocean=<folder> reads a scratch Ocean under ocean/ (tests: tools/ocean.mjs --dir=ocean/<folder>; delete it after). Tested in headless Edge on a 2-night scratch Ocean (240 s nights): Deepdweller II's "First kill" chip replayed night 2 at the drain with its toast. sw.js v15. **Next: step 5, naming lines, a favourite cell, pinned moments; step 6, the release ceremony and GitHub.**
**STEP 5 DROPPED FOR NOW (author, 2026-11-20: "step 5 doesnt seem important"; Claude agreed: tap-to-follow covers a favourite cell, naming lines means nothing before releases, milestone chips cover pinned moments). STEP 6 PLANNING (release + nightly GitHub run), one question at a time, nothing built.** Outline agreed: in the Lab 🌊 Release -> the ceremony -> a pre-filled GitHub issue "Release: <name>" carrying the TG1 code -> an Action on the issue checks it (entryProblem), queues it (tools/ocean.mjs release <issue author>), comments "arrives on night N" or the reason, closes it; "waiting at the surface" in the game; a scheduled Action runs a night and publishes; the release and night jobs share one concurrency group. Claude's technical picks (no objection): nightly data on a separate data branch keeping only the current files (rich recordings would grow history 150-350 MB a year), the page reads it from there; a night at 100 cells ~1 h here, GitHub maybe 2× slower, inside its 6 h limit. **Decided (author: "yes"): the game asks your GitHub name once, in the release ceremony,** and remembers it: the Ocean then opens on your species and marks it gold. **Decided (author): one night for everyone, ready by ~07:00 the author's time** (this computer: GMT Standard Time, UTC+0 / +1 in summer): the scheduled job starts at 04:00 UTC (GitHub may start it up to an hour late; a 100-cell night ~1-2 h there); to move later toward where most players are. The morning greeting is per player (the first visit after a new night). **Decided (author: "A"): releases open into TODAY'S Ocean** (founded 2026-11-18, it never resets; night 1 has no recording, accepted). **Decided (author: "A warning, but if it is kept at the ocean, after a certain amount of extinctions it gets extincted definitely"): the ceremony runs a test day and warns if it would starve (release anyway allowed); and a species that dies out too many times is gone for good** **Settled (author: "3 is good. but in game only call it extinction in the last dead"): 3 times all its cells dead and it is gone for good**; every time counts, whatever the cause; a new version starts from 0; house species exempt (they stop returning past 12 species anyway); a player whose species is gone for good may release a new version at once (no 3-night wait); on the board kept as history with each time's night and cause. **Words: only the last is "extinct"**: the first two read "wiped out: all its cells died" (back on night N); the third (author: "just say <name of species> extinct, make it a bit dramatic, nice red signal"): "<Name> extinct" as a dramatic red moment (a red banner over the Ocean, a red chip in its story, the board row marked red).
**OCEAN STEP 6 BUILT, parts 1-3 (2026-11-20; author: "go").** (1) **Rules:** OCEAN.wipeouts 3: a player's species whose cells all die a 3rd time gets status 'gone' (never returns; house species exempt); a player whose species is gone may release at once; a gone version stays gone in the history when replaced; board.json gains rows[].wipeouts, lost [{ name, player, night, times, kills }] and queue [{ name, player, night }]; story: "Wiped out: all its cells died (why); back on night N" (red), the 3rd "<Name> extinct" (red), "Back in the Ocean", night lines "all its cells died"; a corpse-only night is skipped. Tested on a scratch Ocean with a starving release (Starvella): wiped out nights 1 and 4, extinct night 7. (2) **The ceremony** (sandbox/release.js, #releaseView; NOT #release: the Lab's spring button has that id): 🌊 Release into the Ocean (Tank section, gold) -> the cell drawn big (the Lab's drawing), its name, your GitHub name (once: localStorage tinygod.player), a test day in the Ocean's conditions from mid-water at dawn (warns "it starves at 11:37: release anyway"), entryProblem refuses early, "it can't be edited"; it sinks away with bubbles, then "It has gone" and Open GitHub ▸ (the issue "Release: <name>" with the TG1 code; over 7,500 characters the code goes to the clipboard); tinygod.release marks it waiting. **The Ocean side:** yours = the board row whose player is your GitHub name (else your last lost one); the Ocean opens first when you have a GitHub name, a follow or a release waiting; the badge says "Waiting at the surface: arrives at night N" until it is on the board; an extinct species' badge reads Extinct and "release a new version: it can go out at once"; the board sheet lists the Extinct in red; the extinct moment: the view dims red, "<Name> extinct" pulses (the morning after, or when a replay reaches it). (3) **GitHub:** tools/ocean-inbox.mjs (gh: every open "Release:" issue -> tools/ocean.mjs release <issue author> <code> --name=<title>; comments the result or the reason; closes it); .github/workflows/ocean-release.yml (on a new issue) and ocean-night.yml (cron 04:00 UTC + by hand: the inbox first, then a night with --keepRich=7), one concurrency group 'ocean'; both publish to the branch **ocean-data** (ocean/ only, one orphan commit force-pushed each time; created 2026-11-20 from night 1, files checked byte for byte); the website reads it from raw.githubusercontent.com (CORS *, ~5 min cache); the home server keeps reading the local ocean/ (now a snapshot: main's ocean/ no longer advances). **The schedule is live: GitHub runs night 2 at 04:00 UTC on 2026-11-21.** Not yet tested on GitHub (part 4: a run by hand, then the author's real release).
**OCEAN WEATHER, PLANNING (author, 2026-11-20, before part 4: "the ocean should have currents occasionally: stagnant, horizontal currents, upwelling, downwelling; cells pushed to the side limits spawn on the other side… better mixing between species and extra challenges").** Claude's plan: the sides wrap (cells, water, nitrogen, toxins; sensing, contact and hunting across the seam); spells of water weather a few hours to a day, picked from the night number (same for everyone, replayable): still (no flow, no stirred bottom), a horizontal current east or west SHEARED with depth (a uniform one moves everything together: no mixing), upwelling (a broad rising zone carrying deep nitrogen into the light), downwelling (a sinking zone), today's rolls; shown on the HUD ("→ Current east", "⬆ Upwelling"), in the motes and the sound, and in each night's story; the Ocean's first climate change (from the next night, marked). Checks: Lab and missions bit for bit, exact save / restore, browser = Node. **Decided (author: "ocean only"): the Lab's tank stays as it is** (missions and matches were tuned in it; maybe later a Lab button to try Ocean weather). **Decided (author: "A. dramatic should be once in a while otherwise it gets too confusing and chaotic"): mostly gentle, dramatic once in a while** (2-4 spells an ocean day, mostly still, mild currents or the rolls; about one night in four a strong event: a fast current, a sharp upwelling or downwelling).
**OCEAN WEATHER BUILT (2026-11-20; author: "go").** **Joined sides** (sim/wrap.js: WRAP set by stepWorld from world.wrap; shiftTo / across / inTank / lend / giveBack): physics skips the side walls; a cell past a side comes in at the other (stepWorld, after stepCell); contact, tubes, mouths, pads (pull and stick), harpoons, tethers, links (min image), the alarm, the toxin burst, feelers (nearest, moving water) and the wake work across the seam (a pair across it: the far cell lent to this side for the test, its pushes aimed back; given back exactly); nitrogen, toxin and shade grids wrap; a daughter may be placed past a side; a mouth's chain straddling the seam is not swallowed (edge case). **Weather** (sim/flow.js spellsOfDay / weatherNow / oceanState / oceanAt; PARAMS.flow.weather): 2-4 spells a sandbox day from the seed and day (cached), cross-fading over ~70 min: still (no stirred bottom), a current (**a surface layer over still deep water**, author: "cells should tilt with the water drag" -> chose A, real shear in a thin layer over a drawing-only lean: u = U / (1 + e^(−(y − y0) / dl)), the shear layer 300-700 µm below the surface and dl 40-80 µm (the speed drops over ~4 dl); gentle 3-7 µm/s, strong 14-22. Measured, strong current, against the same cell in still water over 20 s: above the layer carried, 0-3° of turn; in it turned 10-20° against its own righting; below, nothing. A uniform current carries a cell without tilting it: that is the physics, only shear turns cells), rolls (two or four loops, periodic, faster at night as before), upwelling / downwelling (psi = A sin(πy/H) G(x), G from 4 cosines round x0: a broad column rising at 2-4 µm/s, strong 9-14, slow sinking elsewhere); a day in four has one strong spell (200 days of this seed: 47 strong; time shares still 0.30, current 0.31, rolls 0.20, down 0.10, up 0.09). Nitrogen is carried by the Ocean's water (nutrient.js advect: semi-Lagrangian each mixing, across the seam). **Measured on a copy of the real Ocean:** a strong current wraps cells (4 in 40 s); a strong downwelling took the mean height 716 -> 552 µm in 60 s; a strong upwelling lifted the richest surface nitrogen 0.067 -> 0.095 in 100 s; ~650-1,100 ms per sim second at 32 cells (as before); saved halfway and resumed = unbroken (cb669fef); Edge = Node bit for bit with weather and wrap (41247e86 after 20 s); bench fingerprints unchanged (the Lab untouched); 72 checks pass. **Page:** the Ocean view wraps (each side shows the tank again: water, seabed, shade, toxins per image, clipped; cells drawn whole in each image; the camera pans and follows round with no edge); easing and the worker's averaging go the short way round the seam (rich.js replay too: rich records carry weather / wrap); the top bar adds the water ("≈ Still water", "→ Current east", "↻ Turning water", "⬆ Upwelling", "⬇ Downwelling", "Strong …"); a strong spell starting pops an alert; the water's sound follows its strength; motes drift with it in recordings too. **Story:** each night's weather in a line (story.weather[n]: "Turning water, then a current east, then still water…", gold when strong) and the climate change (purple). **tools/ocean.mjs:** the first night run under this code turns world.weather and world.wrap on, records st.climate and a 'climate' event (the Ocean's first climate change); night records carry the day's spells. **Trial (5 full nights, the 8 house species, scratch):** 24 -> 76 cells; night 2 (gentle currents) Deepdweller II (6) and Raptilla 2 starved: wiped out; night 3 Laqueella poisoned by Plebella; night 4 nothing died; night 5 (a strong current east) all 7 Plebellas starved, Needle Drifter lost 7; Needle Drifter and Bobber at the 25 ceiling; the slowest night 20 min at 76 cells. To watch: Deepdweller II (the predator of the trials without weather) starving on a gentle night. Not done: the Lab tank (decided: Ocean only), the brief for AIs.
**PART 4, FIRST REAL NIGHT ON GITHUB (2026-11-21 00:53 UTC, run by hand, author: "fine"):** Ocean night run 44846716261: no releases waiting; **night 2 ran under the new weather (the climate change recorded)**, 32 -> 37 cells in 10.6 min on GitHub (~2.3× this computer's time: at 100 cells expect ~2-3 h, inside the 6 h limit); published to ocean-data (board, story, nights/2 and its recording, world). Seen on the website (headless Edge, phone size): night 3 live with "Turning water", the story with the climate change, night 2's weather line and milestones (Needle Drifter rose to 1st, 10 cells, its first cell eaten whole by a Bloomeater: the first swallow under the appetite rule), Last night plays night 2's recording ("→ Current east"). The schedule runs every night at 04:00 UTC from now on. **Next: the author releases a species from the phone** (Lab -> Tank -> 🌊 Release into the Ocean -> Create on GitHub).
**NEXT CHAT STARTS HERE (handoff, 2026-11-21).** Done in the last chat (entries above): the Ocean screen tweaks (tap a cell, clouds, a varied seabed), the Lab's start card and the Body tab fix, step 4 (the life story), step 6 (wiped out / extinct, the release ceremony, GitHub: release issues and the nightly run at 04:00 UTC publishing to the branch ocean-data), the Ocean's weather and joined sides (its first climate change, from night 2), the first night run on GitHub. Step 5 (naming lines, pins) dropped for now. **First thing: the author's first real release** (from the phone: Lab -> Tank -> 🌊 Release into the Ocean -> Create on GitHub): check the issue got its comment (gh issue list --state all --search "Release: in:title"; gh run list --workflow="Ocean release"), that it arrived at the next 04:00 UTC night (board.json on ocean-data: raw.githubusercontent.com/vitorhugo1992/tinygod/ocean-data/ocean/board.json) and that the Ocean opens on it; fix whatever broke. **Night 3 (2026-11-21): GitHub started the 04:00 UTC schedule at 12:06 (8 h late; ran fine, 7 min, 37 -> 40 cells; Deepdweller II wiped out, starved, again; Needle Drifter 22 of 40 cells). Fixed: ocean-night.yml tries at 02:17, 03:17, 04:17 and 04:47 UTC and each scheduled try skips if state.last.at is already today (UTC): one night a UTC day; by hand it always runs.** No release issue yet from the author. **BATTLES ON HOLD (author, 2026-11-21: "lets hold in stand by the battles for now").** Claude's view given: the Ocean is now the competition; a full ranked ladder needs dozens of players; when battles come back, the cheap version first: the Match tab challenging any species living in the Ocean (in the browser; the page already has every Ocean design for the live view). To watch: Deepdweller II starving under the weather (wiped out on a gentle night in the trial); the Ocean's night length on GitHub as it fills (10.6 min at 32-37 cells). Untracked scratch: tools/_*.mjs, tools/_*.json.
**2026-11-21, the author's feedback on building (phone):** (1) **white blobs** = full starch stores (cream #ece3c4 reads as white; offered a grainy texture, not built). (2) **Fixed: Add found no room though the lobes were empty** (findFit searched only the round body; now, once the body is full, it tries points along each lobe, tip first, a rod lying along it; spot { at, angle, lobe } carried through makePart, Add and Edit; "it goes into lobe N"). (3) **Built: ◯ Round** in the Arrange tools (the selected organelle back to a ball of the same volume where its middle was). (4) **Mock-up of one Build screen** (https://claude.ai/artifact/MGEX8boAPXAuXxUWjdjonm, private; source in the chat's scratchpad: read the page itself with the Artifact tool): pick a part, tap the cell where it goes (a ghost, green / red with why), drag to move, pinch or a white dot to resize, an orange dot to stretch and turn (volume kept), ◯ Round, ⇅ Mirror, ⚙ Its rule as a sheet over the panel, tips of outside parts dragged to aim and lengthen, lobes on the same cell, Exact numbers folded, "On this cell" list; no Arrange mode; starch drawn with grains. Author: "the added stuff is nice, allows for more control. but both would be nice" (the handles AND dragging / moulding / pinching by finger: in the mock-up's first version a move that didn't fit was refused and nothing moulded; version 2 moulds into the wall, volume kept; checked with emulated touch). **Decided:** the tank pauses while building (author: avoid lag); **one part per pick** (Claude's call; ⇅ Mirror for pairs); **starch keeps the game's own drawing** (the grains were the mock-up's only). **Version 3** (author: "i wish I could zoom in the body… there's no automatic fit button, the organelle doesn't mold exactly to the wall"): zoom (pinch or wheel on water with nothing selected, ＋ − ⤢, drag the water to look round when zoomed), 🫧 Fit (pushes apart, pulls in, then moulds against neighbours and the wall, areas kept; lit red while something overlaps), organelles as outlines that mould exactly to the wall (as sandbox/mould.js: points past the wall onto it, the rest swell from the middle until the area is back; kept when pulled away). Checked with emulated touch. **Was: Body, Add and Parts merged** (author: "as soon as I select a part I should be able to manually place it and shape it. needs to be more streamlined").
**THE BUILD SCREEN BUILT (2026-11-21; author: "looks good… u can build"; the nucleus has one size on purpose).** index.html: one **Build** tab (Body, Add and Parts as div.bsub[data-sub] inside .sec[data-sec=build]: the selected card #selCard, Add, Parts, Body); showSection('body' | 'add' | 'parts') shows Build scrolled there. **On a phone the Build tab IS arranging** (main.js buildMode: startArrange on entering, stopArrange on leaving, what was still red is dropped; the tank paused; #arrangeBtn hidden); on a computer ✋ Arrange still starts it and #exactBox is open. **Placing:** a part button while arranging -> startPlacing (a bar over the tank, #placeBar) -> a tap: placeAt (an organelle where the finger is, else nearer the middle of its body or lobe, else findFit; in a lobe too narrow: a rod along it, volume kept, smaller only if needed; an outside part on the rim of the body or the nearest lobe, Where from the tap); the new part selected. **Selecting:** a tap selects an organelle, an outside part (arrange.selRim, dashed ring) or a lobe (arrange.lobe = shapeSel; a tap in it, or just outside its membrane when it is full); a tap on open water lets go (was: only ✕ Deselect). The selected part's parts-list row (rule card, Edit, mirrors, Remove) moves into #selCard (updateSelCard, after every listParts); a lobe's card has ＋ On this lobe, ⇅ Mirror, 🗑 Remove. **Dots:** orange on an outside part's tip (Length, or a spine's Size; Tilt), on a round or rod organelle's end (stretch and turn, volume kept; moulded ones: ◯ Round first); a lobe's gold tip (aim, length; root round the rim; a branch round its parent's tip) and white side dot (thickness), organelles carried (carryOrganelles); selecting a long part or lobe zooms out / pans so its dot shows (tipInView; the Zoom slider now goes to 0.15). The sliders and ＋ Add to body are folded in "Where and exactly how" (#exactBox; Edit opens it; missions' builder presets open it). The Body editor's own canvas hides while arranging (lobes on the cell). window.__tg gains cam, arrange, hit(x, y) (tests). sw.js v23. Seen in headless Edge at 400×860 (touch) and 1400×900: place, select, let go, spine tip, stretch, lobe add / select / aim with its plastid carried. **Known:** in a mission the Build tab hides the mission bar (arranging); leave Build to play.
**FOUR NEW HOUSE SPECIES (2026-11-24; author: "place the new pogella and vagastella in the ocean, maybe also the symbiotic species"):** tools/ocean.mjs house <name> <design> [--with=<host>] queues a house species for the next night (house rules: returns while ≤ 12 species live); a species with `with` arrives beside its host's unpartnered cells, pad to pad (BESIDE: mission 16's placing, turned with the host), else at random spots. Pogella, Vagastella, Cunabella and Azotella (with Cunabella) queued on ocean-data at 01:30 UTC for **night 6**; HOUSE lists them. Tested on a copy (30 s night): all four arrive, 3 partner links at once, Deepdweller II returns too (11 species living). To run it on the data branch: copy ocean/ from a worktree of ocean-data into ocean/_live (--dir must be relative to the project), run, copy state.json back, orphan commit, force-push (as the workflow does), only while no Ocean job runs. **Seen at night 5:** Needle Drifter at its 25 ceiling (42% of the cells), both hunters wiped out by starving (Deepdweller II under the weather, Raptilla 2), Bloomeater ate 1 Needle Drifter in 5 nights (the appetite rule keeps it full). The author: "it needs predators" (to plan).
**BUILD FIX (2026-11-24; author: "can't place the eyespot"):** the "Tap the cell's edge" banner sat at the top of the tank and a view panned to a long part's or lobe's tip left the body under it: taps hit the banner (and tapping the part again cancelled placing). Now placing frames the whole cell (lobes included) between the top buttons and the banner, which moved to the bottom. sw.js v25.
**THE OCEAN AFTER THE AUTHOR'S PHONE TEST (2026-11-24):** (1) **smoother**: art.cells (main.js oceanArt) skips cells off screen and draws a cell tiny or thin on screen (span < 28 px or body radius < 4 px) as tinted capsules; a nucleus's core cached by its outline (coreOf); seabed grains (s < 0.8) and the mat (s < 0.6) skipped far out; the sediment one smooth gradient (its 140 strips showed as lines). Measured at 400×860, CPU 4× slower: 146 -> 42 ms a frame following a cell, 264 -> 42 for the whole Ocean. (2) **quieter**: sound.js setQuiet (the Ocean): events only (division, death, swallow, latch, harpoon, tether, spring, burst, sip), no rule switches or eyespot / feeler cues, 3 a second. (3) **one tank with its edges again** (the repeated tank at the sides showed seams); cells still cross, a following camera jumps with them. (4) **looks.json** (tools/ocean.mjs saveAll: every species' design) so the board draws a wiped-out species. (5) the sheet button keeps the tab left open (🏆 Board). (6) **REPLAYS REMOVED (author: "remove replays")**: live only; a slow device runs the live Ocean slower ("Live · slow"); story rows and chips are not taps; the nightly run writes no rich recordings (--rich to) and deletes the old ones. (7) Build: an outside part goes on the nearest spot of the outer membrane (never under a lobe). **Open, asked:** a wider (3,200 µm, Claude's lean) or deeper Ocean (a new season either way); currents are real but invisible (a thin surface layer, ≤ 20 µm/s, most cells below it): drawn streaks or stronger, deeper currents; predators for Needle Drifter (Claude's lean: retune Bloomeater hungry). Why 25 a species: the safety net decided 2026-11-14 (a quarter of 100; the night's cost grows with the square of the cells).
**NEXT CHAT STARTS HERE (2026-11-24, late; author: "we do that tomorrow").** (1) **Size and division (author: "bigger cells should divide slower, smaller much faster, like real phytoplankton; why not here?")**: Claude's answer: energy is scale-free (plastid income, upkeep and a division's cost all by volume), the wall by surface even brakes small cells, the fixed nucleus (333 µm³) and room hurt small cells, nitrogen by surface is the only thing favouring small or thin cells, and a nitroplast sidesteps it (Needle Drifter: thin and a fixer). Real μmax ∝ V^-0.15..-0.25 comes mostly from the **package effect** (thick plastids shade themselves) and **diffusion-limited uptake** (∝ radius, not area). **Agreed next: measure first** (one simple design scaled small to large, time to first division under today's rules), then add both effects and measure again; both reward thin shapes too (Needle Drifter's nitroplast then the lever: real fixers grow slowly). (2) **A parasite for Needle Drifter (author: "make one that sticks to the body, use the high aspect ratio of the needle")**: Ricinella draft 2, tools/_ricin2.json (generator in the chat's scratchpad, gone: edit the JSON), harness tools/_tick2.mjs <tick.json> [s] (a level tick's end on a standing needle's side): a 12 × 66 µm rod, mirror-symmetric so it lies level (nucleus in the middle, a plastid, an oil drop and a chamber each side; chambers float while the eyespot reads 3-25% or the nutrient sensor > 0.3, sink above 42%), 12 mucus pads along it and round its ends, a 10 µm tube at each end (first contact is the tip) and an 8 µm side tube each side angled 20° in (feeding while it rides); tubes feed while its energy < 85%. **Measured:** the end tube latches at once, the needle's escape burst tears tubes (Deepdweller II: torn 4 of 4 in the Ocean) but not 3-6 mucus pads, the tick rides along it and a tube stays in 100% of 400 s; the needle's pool sits at 0% all night (no growth), both alive at dawn; the tick's chamber drags the pair near the surface. Alone 3 days: divides day 2.5, both at 0% energy at dawn day 3 (small oil). **Not finished:** a full ocean day with 3 ticks on a copy (ocean/_r, run interrupted: rerun node tools/ocean.mjs house Ricinella tools/_ricin2.json --dir=ocean/_r after copying ocean-data's ocean/ there, then night); draft 1 (tools/_ricin.json, no pads) found no needle in half a day. (3) **Resize the Ocean: postponed** (author agreed: before players release; decided: stretched, i.e. light and nitrogen bands scaled with depth; Claude's numbers 3,200 × 3,000 µm, caps ~150 / 35; needs the tank size carried by the world, a new season). (4) Chains exist (Plebella, Laqueella: kin pads; few cells now). ocean-data got looks.json by hand at 02:20 UTC (night 6 not yet run then).
**SIZE AND DIVISION, MEASURED; NITROGEN FIXING NOW COSTS 3,000 pJ A UNIT (2026-11-24; author: "go ahead with the price").** tools/_size.mjs (a round cell: nucleus, plastid 12%, starch 6%, scaled; held at a depth in fresh water): days to first division r 14 / 20 / 28 / 40: at 600 µm 5.0 / 6.9 / ~10 / >8; at 1,000 µm 2.6 / 4.0 / 5.5 / 7.9; at 1,300 µm 1.4 / 1.75 / 3.3 / 3.7: **the size rule already works** (nitrogen by surface; time ∝ ~radius, a bit stronger than nature). The Ocean hid it: for nitrogen thickness counts, not volume (a 12 µm needle behaves as a small cell), and the nitroplast sidestepped nitrogen: tools/_held.mjs (any design held so): Needle Drifter at 600 µm divided on day 0.23 (4.27 without its nitroplast), at 1,000 µm 1.03 (2.41). Slowing the rate made nitroplasts useless (0.001 and 0.003 broke mission 8 entirely); **raising the price works: PARAMS.fix.cost 600 -> 3,000** (rate 0.03 kept): Needle Drifter 2.28 at 600 µm, 2.98 at 1,000 µm (now slower than without one in richer water: the real fixer niche). **Retuned:** mission 8's cell has a bigger plastid (11 × 24 µm, was 9 × 25), its ★★★ is two cells by 12:00 on day 5 (best ~1.7%; 2.3% and up starve it; tools/_m8.mjs); mission 16 measured one partner 6.58 days, both 6.17, none no division in 8 (stars at days 7-8; runMission runs up to 8 days; tools/_m16.mjs); check 28am compares against the same cell fixing nothing. Brief and tip updated. tools/ocean.mjs CLIMATE: the first night run under it records the climate change 'fix-price-3000'. The Cunabella-Azotella pair in the Ocean is weaker for it (accepted). All checks and every mission case pass. Not rerun: bench fingerprints, the house species alone. **Parasite (Ricinella draft 2) in a full ocean day (old price):** 36 latches on Needle Drifters, all torn by its escape burst; Ricinella grew 1.73× and drained a Bloomeater; Needle Drifter still 25 cells. Next for it: why the pads don't keep it on in moving water, or more grip.
**SPRING FIRINGS COST 500 pJ PER µm (2026-11-24; author: "the escape burst should spend more energy, otherwise it will always escape, or make a way to latch strongly, but not by overpowering").** physics.js fire(): PARAMS.burst.cost × the firing organ's length, paid at once from the pool, no firing without it (no metabolism: free; cell.cantFire for the page: TOO DEAR on the card, "can't pay" in the numbers; brief). Before, burst organs were left out of the beating cost: an escape was nearly free. At 2,000 per µm Saltella and Pogella starved alone; at 500 both live, every mission case and check passes. A tube empties its victim's pool, so a drained cell gets one quick escape at most. **The tick, draft 3** (tools/_ricin2.json: its chambers float only while not Feeding, no sink rule, so it rides the host's depth): holds 100% of 400 s in the two-cell test in moving water; **first Ocean night under the fixing price (a copy):** Needle Drifter 49% of the biomass (was 62-72%), 9 starved, 4 born; the tick met no Needle that day (draft 2 met 10, all torn before the burst price), drained 2 Bloomeaters (one 9 million pJ), Pogella tore it off 5 times (its jump rule isn't tied to being drained). **Released (author: "release it, if there are a lot of needle drifters it will naturally find them more"):** designs/ricinella.json, in HOUSE, queued on ocean-data at ~18:00 UTC for **night 7** (with the fixing-price climate change). On copies of night 7: 10-36 latches on Needle Drifters (all torn), 1-2 Bloomeaters drained, Ricinella 3-4 cells, score ~1.6-1.9. To watch: whether it ever holds a needle, and Needle Drifter's share (44-62% on the copies).
**THE OCEAN RESET (2026-11-26; author: "make a tank reset, all species starting again"; chose a fresh Ocean with a backup):** the old Ocean (nights 1-7, house species only) is kept on the branch **ocean-season-1** (not shown in the game); ocean-data now holds a new Ocean founded 2026-11-26 with all 13 HOUSE species arriving as 3 cells each on night 1 (39 cells), Azotella beside Cunabella; night 1 run by hand on GitHub. tools/ocean.mjs: a new Ocean starts with weather and joined sides on and the CLIMATE changes marked at night 0, so night 1 shows no climate change. To reset again: back up ocean-data to a branch, `found` into an empty folder, orphan-commit just ocean/state.json, force-push to ocean-data, then run the "Ocean night" workflow by hand.
**Testing lesson from 2026-11-18:** a headless run can show an old cached ocean.js (disable the cache and rerun before
chasing a bug). Untracked scratch: tools/_trial1, _trial2 (founders' trials), tools/_*.mjs.
**Previous handoff (2026-11-18; author: "tomorrow i open a new chat for the ocean"): THE OCEAN.** Done
since the last handoff (entries below): symbiosis (Partner pad, Trade reading, measured mutualism), Cunabella and
Azotella, swallowing drawn, mission 16 (Find a partner). Start by settling with the author what in the Ocean plan (first
entry of this file) changes now that shapes, the wall price and symbiosis exist (Claude's first question ready: does a
partner pair count as one entry or two?), then a go on its build plan. The full tools/missions-check.mjs passed after mission 16 ("all missions as intended"). Untracked scratch tools/_*.mjs and _*.json are measurement scripts, not
part of the game. Open small items: Azotella can't grow while joined (sharing evens a small fixer's nitrogen away);
the "Lego" look (author) could be softened in the drawing.
**Previous handoff (2026-11-17; author: "lets plan the symbioses and ocean in a fresh chat").** (1) **Plan symbiosis**, one question at a time, nothing built (the entry "SYMBIOSIS QUEUED" below: a sharing pad between species, carrying; no partner living inside). (2) **The Ocean**: its ten decisions and its build plan stand as written in the first entry of this file (save and restore exactly, the contact grid, tools/ocean.mjs, the morning page, GitHub); to settle with the author: what in it must change now that shapes, the wall price and symbiosis exist, then a go. Still open from shapes: step 4, a mission that teaches lobes; the Add panel can't put parts on a lobe (below). Everything is pushed; 72 checks and every mission case pass. The local server may need starting (`node tools/serve.mjs --lan`).
**THE TWO OPEN SHAPE ITEMS DONE (2026-11-17; author: "lets take them quickly before this chat compacts").** (1) **Parts
on a lobe from the Add panel:** an **On** menu (#partOn: the body, lobe 1, lobe 2…, "(a branch)"; shown only for
outside parts while the design has lobes) builds the part round the chosen lobe as if it were the body (its own frame:
x along it from its middle; Where 0° its tip, 180° where it joins) and hangs it there (parent = the lobe's id); b.on in
its build record (Edit restores it); the ghost builds with the lobes. Organelles still go into the body (drag them into
a lobe in ✋ Arrange). Seen in the page: a spine on a lobe's tip. (2) **Mission 15, Slow your fall** (a new chapter 5
"Shape"; teaches: [], about lobes, builder { section: 'body' } so it opens on the Body tab; main.js startMission takes
m.builder.section): mission 2's solved cell (nucleus, plastid 0.5, oil store 0.45), no chamber, no tail, from 100 µm at
07:00, still water. ★ above 1,900 µm at 18:00 · ★★ above 1,200 at 18:00 · ★★★ never below 1,950 from 08:00 to 06:00 and
alive at noon next day. Measured (depth at 18:00): plain 1,989 (on the floor; starves next morning); 1 default lobe
(16 × r 4) 1,528; 2 default 1,249; 3 default 1,133; 6 default 969 but starve at 05:00 (a lot of cell to feed); thin
arms 20 × r 2: 3 on the floor by dawn, 4 at 1,914 at dawn, 5 at 1,711, 6 (r 1.5) at 1,539 and alive at noon. **Many thin
arms slow the fall most for the least extra cell.** 8 check cases (tools/missions-check.mjs, arm()). Lobes still unlock
as before (after chapters 1-2), so mission 15 teaches rather than unlocks. Seen in the page: opens on Body, 5 lobes.
**2026-11-17, small things the author asked for.** (a) **Tap a cell to delete it** ("sometimes i just wanna click on it and delete it"): tapping a cell in the tank shows a round 🗑 beside it for 5 s (#cellDel, placed in draw(); cellDelUntil set in the canvas's pointerdown); on a computer the Delete or Backspace key removes the selected cell; not in a mission, not while arranging, never the last cell. Seen in the page at 400×860 (2 cells -> 1). (b) **The nucleus need not be round** (author: "the nucleus needs to be obligatory round? didnt know that"): it never had to in the game (it moulds, its slots go by volume); only entries (sim/entry.js) demanded a round r 4.3 one. Now an entry's nucleus must keep the VOLUME of a round r 4.3 one (333 µm³, within 2%), any shape; brief updated.
**ORGANELLES INTO LOBES BY HAND (2026-11-17; author: "tried to place the nucleus inside a lobe and couldn't, i wanna be able to place organelles inside the lobes").** The simulation allowed it; ✋ Arrange stopped every organelle at the body's own wall. sandbox/mould.js: the room is now the body's capsule and every lobe's (roomFor(design) notes the design's lobes for its body object and returns it: pass it wherever a function takes `body`; wallAt picks the capsule a point is deepest inside); outOfWall, clampToWall, moveTo, fitWall and relax use it, so an organelle drags from the body into a lobe, flattens on a lobe's wall, and Fit packs inside lobes. In a lobe thinner than itself it moulds to fit, volume kept (a nucleus, r 4.3, in a default lobe, r ≤ 4, becomes a short rod; **entries for AIs still demand a round nucleus**, sim/entry.js: a moulded one would be refused there). The Arrange view now fits the whole cell, lobes included (zoom0 and the X / Y sliders' reach from spanOf). **The parts list no longer shows a lobe as "kin pad"** (parts.js partGroups skips lobes; a part on a lobe is its own entry). Measured: nucleus and plastid dragged into a r 6 lobe stay round and build; into a r 4 lobe the nucleus moulds (volume 0.998×) and builds; in the page at 400×860 the nucleus dragged 26 µm up into a lobe, design updated, no errors; 72 checks pass. **Not yet:** the Add panel still places new organelles and outside parts on the round body only (drag organelles into a lobe afterwards; spines, tails and sensors can't be put on a lobe from the page yet).
**SYMBIOSIS QUEUED (author, 2026-11-16: "yes, but partner living inside seems too much. we will do that tomorrow"): NEXT CHAT STARTS HERE: plan symbiosis one question at a time, nothing built.** Today nothing lets two species help each other on purpose (only one-sided: mucus riding, stolen plastids, nitrogen leftovers; sharing is kin only). Routes kept: (1) a sharing pad between species (a pad that holds a stranger and trades with it, e.g. a fixer's nitrogen for a partner's energy: *Richelia* in *Hemiaulus*; the smallest step: pads, links and shareChains exist, only "kin only" changes), (3) carrying (a swimmer tows a drifter to the light and gets something back). **Dropped by the author: a partner living inside the host.** **Planning began 2026-11-17. Decided (author: "A"): a
handshake**: a new pad kind, **Partner**, sticks only to a Partner pad on a cell of ANOTHER species, and only joined
Partner pads share (a cell can't be used unless its designer chose it; fits the Ocean, where designs are hidden; a
freeloader partner is a real cheat, its defence a "Holds while…" rule later). Basis: shareChains (metab.js) already
evens out energy-pool and nitrogen-meter fullness separately, so a fixer and a light-living partner trade N for energy
with no new rule; today only `A.species !== B.species` stops it. **Decided (author: "A"): partners share as kin do**
(energy pool and growth-meter nitrogen evened out, PARAMS.pads.share 5% of the difference a second; measure on a fixer
and a partner before tuning). **Decided (author: "A"): a new built-in reading, Trade** (which way things flow through
the cell's partner pads, smoothed ~30 s: 0 only giving, 0.5 even, 1 only receiving; energy and nitrogen put on one
scale by Claude's choice, N at the nitroplast's price, 600 pJ a unit), so a Partner pad's "Holds while…" rule can drop a
freeloader; unwired, a cell feeds its partner freely. **Decided (author: "A"): the Partner pad is as strong as a kin pad** (holds 40
pN, snapped by a spring jump; free Partner pads pull each other within 15 µm), so **carrying needs no part of its own**:
a swimmer pad to pad with a drifter tows it; partner pairs don't count toward the kin chain cap. **PLANNING DONE.
SYMBIOSIS BUILD PLAN PROPOSED, WAITS FOR A GO:** (1) the simulation: pad kind 'partner' (build.js; interact.js sticks
and attracts across species only, not in kinGroup or the chain cap; a partner link is broken by its pad's rule, a
death, or a pull over 40 pN), shareChains across species for partner links, the Trade reading (built-in -12, cell
trade flow smoothed 30 s); plain designs bit for bit (bench fingerprints), check cases; (2) measured: a fixer and a
light-living non-fixer alone, then joined (does each grow more?), a freeloader with and without a Trade rule, a swimmer
towing a drifter; **STEP 1 BUILT (2026-11-17; author: "yes").** Pad kind 'partner' (build.js; cell.partners);
interact.js: a partner pad sticks only to a free partner pad on a living cell of another species (link.partner, holds
kinBreak), free partner pads attract across species (only between cells that both carry one), partner links are left
out of kin groups (the chain cap), of a mouth's chain and of Neighbours and drag shielding; divide.js's kin chain skips
them; metab.js shareChains shares across species on partner links and keeps cell.trade { in, out } (smoothed
PARAMS.pads.tradeTime 30 s, N at tradeN 600 pJ); sense.js tradeLevel, built-in 'trade' (-12, BUILT_INS: takes a slot
once wired); a partner pad reads 1 when joined. Bench fingerprints unchanged (44355f83 / 8d4b3d55 / 19ef0745 /
90e36601); check 28aq (71 checks pass; the notes said 72 before, the run counted 70) and every mission case. **Measured (tools/_partners.mjs, tools/_rider.json:
scratch, untracked; 3 days, full world, seeds 1 / 2):** Needle Drifter alone 12.0× / 11.2×; with Nutricline Bobber
joined: **apart within ~half an hour** (each chamber steers its own depth: the pad snaps), so 12.2 / 12.5 and Bobber
as alone (noise); a passenger (r 9, nucleus, 6% plastid, small starch, no chamber) alone starves on the floor by day
0.5; joined and awake all night it grew to 1.5× and **starved the first night** (the host keeps its pool at ~30%: 5% a
second of that difference covers ~0.9 of the passenger's upkeep); **resting at night (an eyespot, below 1%) it lived 3
days joined, 1.8×, never divided**, Trade 0.86-1.00 (host 0.00-0.14); **but the host fell to 8.8× / 9.0×** (it feeds
the passenger and is dragged deeper: ~1,200-1,400 µm at day 3 vs ~500-800 for its free daughters). So today a passenger
on a fixer is a parasite: it gives nothing the host lacks. **STEP 2, A REAL MUTUALISM (2026-11-18; author: "A", test
the real pairing):** host "Hemi" = Needle Drifter without its nitroplast (N-short), passenger "Richa" (tools/_richa.json:
a 12 × 42 µm rod, nucleus, plastid ~10%, nitroplast ~11%, small starch, eyespot rest below 1%, no chamber; Richelia in
Hemiaulus), 3 days, seeds 1 / 2: **Hemi alone 1.3× / 1.3×, joined 2.5× / 2.7× (2 cells); Richa alone starves on the
floor by day 1, joined alive 1.2× / 1.4×** (never divided): both gain. **A freeloader is dropped:** Needle Drifter whose
pad holds unless Trade < 20% let the resting passenger go within a quarter day (it starved) and grew 13.6× / 12.2×
(alone 12.0 / 11.2). **Trade retuned (Claude's call):** smoothed over 30 s it swung 0.17-0.64 within a day (by day the
host receives nitrogen, at night it sends energy) and the ruled host dropped its good partner at day ~2.9; now
PARAMS.pads.tradeTime 600 s (a day: the host reads a steady 0.72-0.80, the fixer 0.20-0.29, the pair kept all 3 days)
and the reading is 0.5 + 0.5 (in − out) / (in + out + tradeFloor 100 pJ/s), so a cell whose partner left drifts back
toward even (0.22 half a day after, 0.45 at day 3: a host burned by a cheat is wary for a while; its pad sticks again
once above its threshold). 71 checks pass. (3) the page: Sticks to: its own kind / anything / **a partner of another species**, the pad drawn
and its link, the Trade reading in the rule editor, numbers and log lines, the brief for AIs; (4) maybe a mission.
**STEP 3 BUILT (2026-11-18; author: "yes"):** index.html Sticks to: Its own kind / Anything / **A partner** (parts.js
'Partner pad'); main.js: COLOR.partner sea green (pads and links), the Trade reading (BUILT_NAME, KINDS zones giving /
trading evenly / receiving, RANGE 20-100%, 🤝, offered when the design has a partner pad; Neighbours now offered only
with kin pads), the hold card "joins a partner pad of another species it touches: the two share energy and nitrogen",
a pad reads "stuck to another species", numbers "partner joined to a X … trade N%" (a partner is no longer counted as
a chain), journal.js "joined a X by a partner pad" / "parted from its partner"; the brief (a Partner pad paragraph and
the `trade` reading); sw.js cache v7. **Also fixed:** meaning('poisoned') called pc(v) on a string (threw whenever a
cell was poisoned). Seen in headless Edge at 400×860: a host with a Trade-ruled partner pad and the small fixer join,
the card, numbers and log read right, the Add panel adds a Partner pad, no page errors. **Next (open):** a mission that
teaches the Partner pad (maybe); then the Ocean's build plan (to settle with the author: what changes now that shapes,
the wall price and symbiosis exist). Shapes step 4 is done (mission 15).
**TWO SYMBIOTIC SPECIES (2026-11-18; author: "make two new species that have relationships, be creative with the
lobes, one at a time"):** designs/cunabella.json and designs/azotella.json (From Claude; generators tools/_cuna.mjs,
tools/_azo.mjs, pair harness tools/_pair.mjs, rise / sink probe tools/_probe.mjs: scratch, untracked).
**Cunabella** (host): body r 15 = a buoyancy chamber (15%) + nucleus; five arms (lobes 34 × r 3.4), each a slim
plastid near its root and oil toward its tip (plastid 8%, oil 14%); eyespots at three arm tips; floats while every eye
sees < 30%, sinks > 50%, rests in the dark; no nitroplast; Partner pads on the sides of two arms, holding while Trade >
20% AND oil > 25% (it sheds a partner that drags it down, as a coral bleaches). **Azotella** (partner): a crescent
(body r 7 with the nucleus, two horns 10 × r 4 at ±80° with tips 5 × r 3.3 turned 30° in: nitroplast and plastid
~12% each, oil in both tips), a Partner pad on the inside of the curve, no chamber, rests in the dark. **Measured (4
days, seeds 1-3):** Cunabella alone lives near the surface, nitrogen-starved by day (its energy bar full by noon, N
2-9%), first division ~day 3.9; joined to an Azotella it divides before day 2 on every seed, then the pair sinks
(the mother after division is too light for the extra weight, burns its arm oil) and it sheds the partner ~day 2;
Azotella alone starved on all 3 seeds (day 3-4), joined and later shed it was alive on all 3 at day 4 (1.4-1.7×).
**What designing them taught:** (1) arms are costly cytoplasm: a body chamber can't lift five arms; oil in the arms
(920 kg/m³) can, and doubles as the night store; (2) "float while dim" made a slow chamber cell rise at night and sink
by day; "float while every eye < 30%, sink while any > 50%" holds it up; (3) **sharing is capped by the smaller cell:**
5% a second of the smaller pool and of the smaller nitrogen meter, so a small fixer can't be powered by a big host,
and a fixer joined to a hungry host never fills its own meter (its N is evened away as fast as it fixes): Azotella
never grows while joined. A balance point for the author if partners should both grow while joined.
**Author on the pair's screenshot: "not quite but almost like lego pieces"** (straight capsule arms, rods and balls in a
row; Claude offered tapering, slightly bent arms and softer organelle outlines, drawing only: not taken up yet).
**SWALLOWING DRAWN (2026-11-18; mock-up https://claude.ai/artifact/9nGza3a61b4Gabppk3L9hz, author: "great, build"):**
drawing only. sim/interact.js adds meal.look { uid, mx, my (the mouth), px, py, pc, ps (the prey's place and turn) } in
the predator's body frame at the swallow (no effect on results; bench fingerprints unchanged). sandbox/main.js:
preySeen (uid → cell, kept while a meal is digested: the prey is gone from the tank); mouthGape (per mouth, eased: it
opens when another species' cell it could take is within ~12 µm of it, as wide as that cell needs, at most the gape;
while swallowing only the mouth it came through stays open, ~0.75 s real time); mealPose / drawMeal (pulled in over
PULL_MS 600 ms of real time, through the mouth to a point 30% of the way from the middle, pinched across the motion
at the lips; then its own outline, bodyOutline, browning, shrinking to ~40% of its area, going ragged, its organelles
fading first, specks over the last 15% of digestion); a prey never seen (swallowed before a frame drew it) falls back
to the old brown disc. Mouths now lie along the wall (the wall's direction from the body's axis: on a rod's sides they
were tilted). Seen in headless Edge (mission 9's Gulper and swimmer): the near mouth gapes before contact, one mouth
open while swallowing, the squeeze, the meal at rest, the ragged brown outline late in digestion; no page errors.
**MISSION 16 BUILT (2026-11-18; author: "we need a teaching partner pad"; decided: you play the host (A); ★★★ first
planned as shedding a partner under stress, measured useless here (still water, the mother never sinks), changed with
the author to more partners): Find a partner** (chapter index 3, Other species; teaches: [], about the Partner pad).
Cunabella without its pads (missions.js STAR, AZOTELLA inlined from designs/) at 600 µm, 07:00, still water; two
Azotellas rest 3 µm off the sides of arms 5 and 2 (lobes arm4 and arm1), their pads facing where a pad at Where 19° on
that arm sits (~10 µm out from its middle). builder { tpl: 'Pad', sticks: 'partner', on: 'arm4', where: 19 } (main.js
startMission now takes builder.sticks and builder.on). New judge condition { partner: hour, day } (samples carry
partnered: a partner link on a cell of its kind). ★ joined to a partner by noon · ★★ two cells by 07:00 on day 5 ·
★★★ two cells by 17:00 on day 4. **Measured:** no pad, a pad on an arm with no Azotella, a kin pad: never joined, no
division in 4 days (0); a Partner pad by either Azotella: two cells at day 3.75 (★★); pads by both: day 3.17 (★★★). 6
check cases. **Found on the way:** an Azotella can't join a pad at an arm's middle (its horns bump into Cunabella's
body before the pads meet; pads 4.8 µm apart for good): designs/cunabella.json's pads moved 10 µm out along their arms;
in still water Cunabella alone hardly gathers nitrogen (no division in 4 days; with moving water it divided ~day
3.9). Played in the page at 400×860: intro card, the Add panel preset (Pad, A partner, lobe 5, Where 20°), ＋ Add →
joined at once, ★ lit; no page errors. Scratch: tools/_m16.mjs (untracked).
**IDEA FOR LATER (author, 2026-11-08): symbiosis**, species in relationships with each other (not planned yet). Pieces already there: pads that hold strangers (mucus), sharing between joined kin (shareChains: energy and growth N), stolen plastids, the nitroplast (itself an endosymbiont). Possible routes to discuss: a pad that shares with a stranger it holds (a fixer feeding N to a partner that gives energy, like diatom-diazotroph associations, e.g. Richelia in Hemiaulus); hosting a partner inside (an endosymbiont that divides with the host); cleaning or riding (a swimmer carrying a drifter). Needs two players' designs to agree, so it fits matches between species.

**MISSIONS BUILT, chapters 1-2 (2026-11-08; author: "yes" to the plan).** sandbox/missions.js (pure; the page and
tools/missions-check.mjs share it): MISSIONS (id, chapter, title, teaches: Build-panel template names, story, task, design: the
broken cell, start { hour, depth, angle }, three stars: { text, all: [conditions], hint }), startWorld (still water, its hour),
judge(m, world, cell) (sampled once a sim second: alive at an hour · above a depth by / at an hour · never shallower / deeper
between hours · a part under a share of the cell; each star won / lost / pending, J.eta, J.clock), runMission, partOpen (a part
a mission teaches opens with that mission's first star; parts no mission teaches yet open once every mission has a star;
progress.all opens all), missionOpen (the one before has a star). **The six:** (1) Catch the light, plastid (r 10 round, 07:00,
100 µm: ★ alive 13:00, ★★ dusk, ★★★ dusk with a plastid under 7%); (2) Survive the night, store (11:00, 50 µm: midnight / 04:00 /
08:00, the last needs oil or a bigger store); (3) Stay off the floor, chamber (a rod r 10 L 34 with room in front, 07:00 at 800 µm:
above 1,900 µm at noon / above 1,200 at 16:00 / alive at dawn; a default-size chamber doesn't lift, Size all the way does); (4)
Sleep through the night, the REST rule (unlocks the eyespot; 14:00: dawn / 10:00 / noon never on the floor); (5) Swim, wave tail
(round swimmer on the floor at 06:30: above 1,000 µm by noon / by 09:00 / again by 08:00 next day; a tail at the back pushes it
into the floor, at the front with Pull it climbs and levels off where the light is 25%); (6) Fix the rule (its tail runs only
above 25%: turn it round; ★★ never above 400 µm 10:00-16:00, which a 50% rule misses). **Check:** node tools/missions-check.mjs
(17 cases: every broken cell 0 stars, each fix its stars; ~1 min). **Page:** a 🎯 Missions tab (first on a phone and the default
section on a first visit; on a computer the section spans both columns): chapters, stars, ▶ / 🔒, ↺ Start over; playing one:
its design loaded as species "<title>", the tank reset to its start (reset() in mission mode: no carry, still water, its hour),
**every edit restarts the attempt**, undo history cleared; #missionBar over the tank (story, task, the three stars live with
"in 3 h 20 min", ▶ Play, ⏩ Skip to the result (advance() flat out in 40 ms slices), ↺ Again, ✕ Leave; the verdict: stars,
"🔓 X is open", the death and the first missed star's hint, Next mission ▶); the camera keeps the cell below the bar; death
toasts are off in a mission; the Add panel shows only open parts (the taught one pulsing gold) and "🔒 N more parts open as you
finish missions"; 🔓 All parts in ⋯ More. Progress in localStorage tinygod.missions { best, all }. Seen in headless Edge at
400×860 and 1400×900 (mission 1 played: ★★☆, plastid opened, mission 2 opened). **Bug fixed on the way:** a motor with no rule
switched off while starving stayed off for good (metab.js now marks it offBy 'starve', as rest and stun did). **Measured on the
way:** a 25% chamber in a 20 × 54 µm rod rises only ~4 µm/s (90 s to pump light), so a floor start needs a strong plastid; a
chamber's float threshold hardly changes a drifter's day (too slow to follow the light); glare doesn't kill a swimmer, nor does
swimming all night with an oil store. **Next:** the author plays them; then chapters 3-5 (growing, other species, the tank). **Fixes after the author played (2026-11-08):** the bar hides while arranging (body.arranging); mission 5 says "at the FRONT (Where 0°) with ⇠ Pull" in its task and opens the Add panel set that way (mission.builder { where, pull }; the default Where 180° pushes and tips the cell over, which read as "no parts to control its trajectory"); **the Nucleus board was a copy of the parts list** (same rule cards; only its slot meter was new): the slot meter (slotMeter()) now tops the Parts tab, 🧬 Open the nucleus shows only on a computer (where it unfolds the Nucleus window), and tapping the nucleus on a phone opens Parts at its card.

**MISSIONS, PLANNING (2026-11-07; author: "I don't make my own designs because all the functions articulations are a bit daunting, we need a system that rewards slow but steady progress"):** short missions, each teaching one tool from a prepared failing cell, judged by the sim (hints from the trouble log), 1-3 stars (goal / under a limit / harder), a chapter map. Draft chapters: staying alive (plastid, store, chamber), first rules (eyespot + chamber, rest, swimmer), growing (divide, 4 cells), other species (defend, hunt, chains, toxins, harpoons, tethers), the tank (beat a rival). **Decided: parts unlock by missions** (the free sandbox's Build panel starts small and gains each part as its mission is done; a setting can open everything); **a mission starts from a broken cell** (it almost works; you add the one missing thing; later missions hand you less); **an attempt plays live** in the tank at any speed with the goal's progress on screen, and ⏩ Skip to the result works it out in seconds and replays the deciding moment. Still to decide one at a time before building. Shelved the same day (author: "lets leave for now"): why every design is a rod (one body shape; uptake by surface; length no defence against mouths; a diffusion-limited uptake law would penalise size, not shape: a needle keeps 1.6× of its 2× edge).

**NON-FIXERS vs FIXERS (2026-11-07; author: "why fixers always win is what I'm worried about"):** a test before any rule change: three blind non-fixer designs (claude -p, brief only: Opus Abyssal Reed, Sonnet Nutricline Drifter, Opus Deepline Spindle; all aimed deep, 1,400-1,650 µm) and Claude's Bloomeater (designs/_gulper.json: a r 12 L 90 rod, four mouths, eats Needle Drifters; surface at night, ~1,500 µm by day) against Needle Drifter, Lanternrod, Leviathella, Pachyderma; random starts, 5 days, seeds 1-3 (contest.mjs leviathella,pachyderma,_needle,_lantern,_reed,_nutri,_deep,_gulper 5). **Seed 1: Deepline Spindle 13.9× (23 cells) beat Needle Drifter 13.0× (30)**; seed 2: Needle 16.4×, Bloomeater 2.7× (6 cells, 8 kills, all but 2 Needle Drifters), Spindle eaten out by Leviathella; seed 3: Needle 9.0×, Spindle 8.4× (16), Abyssal Reed 2.3×, Bloomeater 2.1×. **Lanternrod died out in all three (eaten by Leviathella, 4-5 a run). Nutricline Drifter starved on the floor every run.** So a non-fixer can match a fixer (a slim, small deep swimmer: Spindle's growth per biomass is high) and a hunter can farm a fixer bloom; Needle Drifter still tops 2 of 3. The _reed, _nutri, _deep, _gulper designs are untracked like the other _ entries.

**NITROPLAST PRICE 300 -> 600 pJ a unit (2026-11-07; author: "go" on Claude's lean)** (a division's N now costs twice the
division's energy; rate unchanged; brief, tip, check 28am follow). **Same 11-species tank rerun, 5 days, seeds 1-3:**
seed 1: Needle Drifter 13.0× (33 cells; was 23.9×), Deepdweller II 4.9×, Bobber 3.5×; seed 2: Needle Drifter 10.1× (22),
Lanternrod 8.1× (12), all else gone; seed 3: Lanternrod 2.4× (2 cells; was 11.3×), Noctilla 1.7×, a sparse tank
(Leviathella 9 kills). Fixers' scores roughly halved but they still top every run. **Why the old species vanish: not
outgrown, they die early (days 0-2) on their own:** eaten by Leviathella, which sits on the floor where everyone starts
(16 of its 17 kills over the three runs; 5 in the first day), or starved on the floor (Saltella, Plebella, Deepdweller
II, Isolume). Needle Drifter no longer crashes at dawn (33 -> 33 over the last half day; was 67 -> 36). **Next, for the
author:** keep 600 (Claude's lean) and look at the start (everyone from the floor beside a floor-living Leviathella).
**RANDOM STARTS BUILT (2026-11-07; author: "species should not always start on the floor but randomly on the tank"):**
sim/start.js startSpots(seed, n): spread across the width (shuffled), each at a random height 100 µm off the floor to
100 µm under the surface; contest.mjs and tournament.mjs use it (contest --floor: the old start); brief and entry page
updated. **IS SHADING WORTH IT? (author asked) Measured:** compute ~0.15 ms a sim second vs ~2,800 ms for the rest at 60
cells: nil. Same tank (random starts, 5 days) with and without (contest.mjs --noshade; makeWorld({ shade })), seeds
1-3, final cells shaded / unshaded: 50 / 72, 42 / 61, 37 / 90; **Needle Drifter's bloom ~0.55×** (38 / 68, 17 / 41,
35 / 58; score 15.7 / 24.8, 8.2 / 16.3, 14.5 / 21.5); small species still alive 4 / 2, 3 / 4, 1 / 4: **it brakes
blooms by about half but doesn't keep more species alive.** Fixers top all six; Plebella, Deepdweller II, Saltella
die out in all six even from random starts; Leviathella 8-17 kills a run.

**SELF-SHADING BUILT (2026-11-07; author chose "plastids only", then "ur recommendation" for strength and giants):**
sim/shade.js, PARAMS.shading { k 0.001733, cell 40 µm, every 1000 steps }: once a sim second every plastid is laid on
a 40 µm grid (its volume spread over the columns its outline covers, in the square of its centre); light at (x, y) =
clear light × e^(−optical depth above it in its column, half its own square), columns blended between their middles;
a cell's own plastids are taken back out (cell.shadeLay), so a cell alone gets exactly today's light. **20 mid-size
cells (~40,000 µm³ of plastid) in a 100 µm column halve the light**; a giant (Leviathella / Pachyderma: one 460,000
µm³ blob ~150 µm wide) leaves ~0.02% under it (the full shadow, no package effect: the lever if giants become
light-hogs). On with grow (world.shade); lightAt(world, y, x, cell) shades only when given x (metab plastid income,
eyespots, the journal; the budget line and rule maps stay clear water). Page: drawShade (scene.js, darker water under
plastids by day), the numbers' "light here … N% shaded by cells above it". Brief: a paragraph under the light. Check
28an (70 checks). Seen in the page (a dark column under a giant, a fainter one under 24 Deepdweller IIs).
**Then started: the 11-species tank, 5 days, 3 seeds** (contest.mjs leviathella,pachyderma,plebella,deepdweller2,
laqueella,_bobber,noctilla,saltella,_lantern,_needle,_isolume 5 --seed=N; the _ designs are the untracked blind fixer
entries copied from tournament/*-blind-*.json; ~2 h per seed). **Results (seed 2 stopped at day 4, author: "good
enough"):** seed 1: Needle Drifter 23.9× (67 cells at day 4.5, 36 at day 5), Lanternrod died out, Deepdweller II 4.0×,
the rest ≤ 1.9×; seed 3: Lanternrod 11.3× (18 cells), Laqueella 2.3×, Needle Drifter died out; seed 2 at day 4:
Lanternrod 22, Bobber 3, Needle 3. **Fixers too strong**: one fixer takes each tank, old species mostly gone (Plebella,
Saltella, Deepdweller II out of most); Leviathella eats them (10-12 kills) but can't keep up. **Shading is a weak brake
when a bloom spreads across the tank** (67 Needle Drifters over 1,600 µm: ~30% loss at the bottom); it bites only in a
crowded column. Needle Drifter's crashes are its dusk division. **NEXT, the author to choose:** raise the nitroplast's
price (PARAMS.fix.cost 300 -> ~600 pJ a unit, Claude's lean) or slow its rate (0.03 N/s per µm³); then rerun this tank.

**NEXT CHAT STARTS HERE (handoff, 2026-11-05).** (1) **Tether snaps traced:** not the reel (a reel-stall was built,
then undone: the reel at 0 µm held only ~3 pN); a Leviathella rising off the floor pulled the line past 40 pN while Laqueella
stayed down (its own drag is only ~2 pN: something else, maybe its second tether, held it; not checked). (2) **Real threats to
giants** talked over; author: no viruses or parasite infection ("invisible stuff, toxins are enough"). (3) **The siege** (scratch
tools/_siege.mjs, uncommitted: 20 Plebellas with two 20 µm tubes, "Tubella", round one Pachyderma; run as
node tools/_siege.mjs [bare] days): plated, at the old price (440k at once): not one latch; bare: ~24 tubes drained ~276M of its
1,420M a day, it died (drained) before day 2.75; the swarm was stuck at 5% nitrogen while the giant floated high, then bloomed
20 -> 132 by day 4 once it sank to the floor. Run time ~110 min for 4 days. (4) **DRILLING BUILT** (author: "yes good idea"; the
idea parked on 2026-11-02): a tube latched on a plated prey pays its own price at once (40k for 20 µm) and DRILLS what the plates
add (f.cost × 2 × thickness) as a flow, PARAMS.feed.drill 2,000 pJ/s, only from its pool above burnBelow; it drains nothing until
through; letting go loses it (lastMeal.drillLost). Code: link.drill / drillAll / drilled; metab.js feed() returns -pay while
drilling (m.drilling). Page: pill DRILLING n%, a gold ring round the latch filling with progress, numbers DRILLING / DRILLED,
log lines. Unplated prey: unchanged. Check 28am (67 checks). **SIEGE RERUN WITH DRILLING (2026-11-05, plated Pachyderma,
stopped at day 3; author: "we have enough info"):** all 20 tubes latched at once and drilled; 13 let go while the giant sank to
~1,840 µm early on, the rest were through by day 0.5; the giant regrew its stores to ~1,445M by day 1.25, then lost ~115M every
eighth of a day: 1,420M -> 267M at day 3 (dying ~day 3.3; bare it died before 2.75); the swarm 20 -> 163. **Plates now delay a
siege by ~half a day instead of stopping it.** tools/_siege.mjs deleted. **Mucus sticks to giants now** (author: yes): the chain volume cap counts kin chains only (kin pad to kin pad links; interact.js groups() kinGroup, divide.js chainOf kinOnly); mucus links still count toward maxChain 32. Measured: 12 Plebellas beside a Pachyderma, 4 stuck in 60 s (was 0). **Spines count at a mouth** (author: yes; Leviathella ate everything): interact.js mouthSize(c) = half the prey's narrowest width (every 2°) over its body and the tips of its rigid outside parts (spines, harpoons, tethers, tubes; not flagella; a rod goes in end-first), tested against gape × the predator's radius. Sizes now: Pachyderma 80, Jaculella 24.7, Deepdweller 18, Deepdweller II 17, Laqueella 14 (Gula, gape 7.5, can't eat these three now); Saltella, Raptilla, Plebella, Noctilla unchanged. Leviathella's gape 25 still takes every species except Pachyderma: spines are now the tool against it. Check 28ae extended; brief and tips say so. **Darker floor** (author: yes; every species ended on the floor): PARAMS.light murkBand 300 µm, murk 0.003/µm (light.js depthLight, used by the sandbox too): noon light at the floor 2% (was 5%), a shade plastid earns ~4.4 there (was ~7.3); brief updated. Measured (Leviathella, Pachyderma, Plebella, Deepdweller II, Laqueella; 3 runs × 3 days): the floor species still end on the floor, just fewer (small cells 7/5/3, was 16/20/22). Three blind designers (claude -p, brief only) all aimed mid-water; Opus's Nutricline Bobber (1,300-1,700 µm) won 2 of 3 runs in that tank (8, 5 cells; eaten on day 0.55 in the third); Sonnet's Deep Drifter never left the floor and starved there (lived under the old floor). **The upper water is still empty: nitrogen.** A research agent (marine ecologist): real surfaces live on nitrogen recycled in place (f-ratio ~0.1, Eppley & Peterson 1979), then small cells, N fixation, migration, mixotrophy; the game recycles N only where corpses are removed (the floor) and hunters' lost shares vanish. **Author chose A, recycling where life happens; the nitrogen-fixing part (B) maybe later.** **A BUILT (2026-11-05, (a) (b) (d) of the plan; (c), a steady leak from living cells, left out): (a) sloppy feeding**: a tube's unkept 80% of the nitrogen it sucks goes into the water at the prey, a mouth's unkept half at the predator as it digests (and what a full meter can't take; metab.js feed / digest(world, cell)); **(b) the dead rot where they die**: body N + meter N + the rest of a meal released at once (death.js, c.rotted; Nbody and N zeroed; was: at removal, mostly the floor); **(d) surpluses linger**: a square richer than the profile eases back over PARAMS.nutrient.fade 1800 s (3 days), poorer ones still over resupply 600 s. Check 28t now: released where it died. Brief updated. **A TESTED (2026-11-06): the upper water is still empty.** Bobber tank + Noctilla + Saltella, 3 seeds × 3 days (~10 min): final cells 8 / 13 / 7; every survivor below ~1,650 µm except one Noctilla (1,278) and one Deepdweller II (1,286); Plebella 4 / 6 / 4 on the floor (score 3.3-5.6×, the top every run); Bobber 0 / 2 / 0. **Leviathella made 9 of the 11 deaths** (Bobber ×3, Saltella ×3, Noctilla, Laqueella, Deepdweller II), anywhere from 42 µm to the floor: it eats the very migrators that would use the upper water. Recycling changed little (small cells similar to before). **Author: is Leviathella the problem, or just well built against undefended prey?** Claude: not overpowered (9 kills gained it ~30k µm³ on 2.1 million, never grew or divided, score 1.0×; spines counter it; no species here was built against it). **Same tank WITHOUT Leviathella** (3 seeds × 3 days): final cells 11 / 14 / 16, deaths 2 / 2 / 4 (Deepdweller II draining, starving on the floor); Plebella 4 / 1 / 10, Bobber 0 / 8 / 0 (1,340-1,690 µm), Laqueella 2 / 1 / 2; **still nothing lives above ~1,340 µm** (one Saltella at 406 µm, mid-hop). So Leviathella is not why the upper water is empty: nitrogen is. **B BUILT (2026-11-06; author: "do what you think best"): THE NITROPLAST** (real: Braarudosphaera bigelowii, Coale et al. 2024): material nitroplast (1100), an inclusion, no rule; while the N bar is not full and the pool is above fillAbove (after the stores), it turns energy into nitrogen, PARAMS.fix rate 0.03 N/s per µm³, cost 300 pJ a unit (a division's N costs as much energy again as the division); upkeep insideUpkeep; m.fixing. Build panel (Inside the cell, teal icon, tip), drawn teal with rings, brighter while fixing; numbers line; brief (materials table, growth paragraph); check 28am (69 checks). Measured pinned at a depth 2 days: 300 µm plain 1.1× vs fixer 1.5×; deep below the nutricline no gain (too dark). **Three blind designers (claude -p, brief only) ALL used it unprompted** (tournament/fixer-blind-*.json): Opus Lanternrod alone 17 cells in 3 days (330-800 µm by day, ~1,400 at night), Opus Needle Drifter 20 then crashed to 1 (divides at dusk: half its oil for the night), Sonnet Isolume Rod 2 (20-260 µm). **Mixed tank, 11 species (8 old + 3 fixers), 3 seeds × 3 days: fixers top every run** (Needle Drifter 8.6× / 4.3× / 10.2×, Lanternrod 0.6 / 4.9 / 3.6×; Deepdweller II next ~2×); **the upper water is lived in at last** (Lanternrod 5 and 2 above 700 µm, Isolume 2). **Leviathella feeds on them** (13 kills in run 2, 296k µm³, grows to 1.2×; 7 in run 3): kill-the-winner appears. Needle Drifter still dies en masse on the floor each dawn (its own dusk division). **5-DAY RUN (2026-11-06, same 11 species, 3 seeds; author: "it's enough" after run 1 stalled):** boom and bust, no steady winner. Run 1 stopped at day 3.5: Needle Drifter bloomed to 126 of 139 cells (the run crawled: 72 min a half day). Run 2: Needle Drifter peaked at 7 then died out (dusk division), every fixer gone by day 4; Laqueella 5 and Bobber 5 won (2.7×, 2.4×). Run 3: Lanternrod 19 cells (9.7×; 250-750 µm by day), Isolume Rod 4 (near the surface), Leviathella 14 kills. Fixers are strong but not unbeatable; nothing limits a bloom in the upper water except light (light depends on depth only: no self-shading). **NEXT (author, 2026-11-07: "yes", in a fresh chat): PLAN SELF-SHADING** (cells dim the light in the water below them, so a bloom brakes itself; MONAD has it; plan with the author first: how shading is computed per column, its cost per step, what the sandbox shows). Not raising the nitroplast price. Then the giants scoring 1.0×.

**NEXT CHAT STARTS HERE (handoff, 2026-11-04).** Built today (all pushed, 66 checks pass):
(1) **Gula, Jaculella, Miasmella retuned** (author: then "don't change anything in the species"): one new body, a 30 × 96 µm
rod, chamber 22% steered by LIGHT (float when every eyespot < 12% but one sees some; at night neutral, sinking to the rich
floor, a feeler lifting it off; patchy nitrogen fools a nitrogen gauge: the floor of a poor patch reads 0.06-0.33), shade
plastid 22%, oil 7%, rest below 40% energy. Alive alone 3/3; in mixed tanks the Deepdwellers drain them. (2) **Plebella**
(the author's strategy: tiny, explosive, toxic, sticky): 8 × 32 µm, NO nucleus (no rules: leaks always, divides at once),
shade plastid 30%, oil 12%, mucus pads, kin pads. Beat Deepdweller 1 of 3, weakened Deepdweller II. **Mucus pads can't
stick to giants**: a mucus link joins the group and the chain volume cap (8 r 10 cells) refuses it (to raise with the
author). (3) **Giants**: every size up to the entry limit (r 50, L 200: 2.1 million µm³) survives alone; they barely grow
(nitrogen by surface). **Pachyderma** (passive elephant: 5 µm plates, 20 spines) and **Leviathella** (8 mouths, gape 25
µm: eats everything; 13 kills in one tank). (4) **Plates soften harpoons** (wound ÷ 1 + 2 × thickness; plates up to a
tenth of the radius on big cells; check 28ak). (5) **Score by growth** (author: "counting only cells is unfair"): living
biomass ÷ starting biomass, averaged over every half day and the runs: contest.mjs, tournament.mjs, the brief, the entry
page; contest.mjs also prints cells, biomass share, kills, harpoon shots. (6) **Tubes left as they are** (measured:
without tubes Deepdweller II dies out every run and Plebella takes the tank 21-25×: tubes are the counter to swarms).
Size price skipped (the growth score already prices size). (7) **THE TETHER** (decided one question at a time: a harpoon
on a line; holds only, no wound or stun; chamber-like reel rule; author: "an option for releasing it"): Spine Kind
Tether, joint { type: 'tether', controls: FIRES }; two RULE PARTS naming it by `of`: { type: 'rule', joint: { type:
'reel' } } (GO reels in, STOP lets out, in wins, neither holds) and { type: 'release' } (lets go); the sandbox adds them
(withoutTimers) and shows the three cards in the tether's row. PARAMS.tether (range 40, cost 1,000 pJ/µm, reload 20 s,
hold 40 pN averaged 0.1 s, stiffness 5, reel 10 µm/s, max 100 µm); a rope link { tether: true } skipped by chains;
built-in reading Tied (-11). Drawn as a nematocyst-like capsule with a coiled thread, a glassy thread that sags slack and
trembles taut, a barbed anchor; the ghost shows the capsule (author: "make sure the previews work", "looks real"). Check
28al. A brainless cell can't fire one (no rule: never), so (author chose A) **Laqueella**: a tethered swarm WITH a
nucleus (10 × 54 µm), 18-26 cells alone in 4 days; in a six-species tank it won 1 run of 3 and wiped itself out in two
(its burst sac). **Next:** remove Laqueella's burst sac (suggested, not yet agreed); count tether ties in contest.mjs;
rerun the six-species tank with 5 runs; then the balance talk (excess: giants untouchable, Leviathella strong; lacking:
the upper water unused, every kill below 1,700 µm). The author's idea for later: reeling to keep a set distance.

**NEXT CHAT STARTS HERE (handoff, 2026-11-03 night).** Built today (entries below: "STEP 1 DONE", "ROUNDS 1-2",
"BALANCE FROM THE TOURNAMENT"): the brief, the entry page (https://vitorhugo1992.github.io/tinygod/enter/), the
tournament (two rounds), and a rebalance (slow chamber, deeper nutricline, nitrogen patches). **Next, agreed (author:
"maybe tomorrow we bring some of these unique species back tuned"):** retune the deleted species with unique mechanics
to the new balance, in git history before commit 0204c98: **Gula** (the only swallower), **Jaculella** (the only
harpooner), **Miasmella** (the only toxin leaker); maybe Scalella (chains) and the author's Pendulina. They died alone
from the floor: built on Bathyscapha's body, whose chamber no longer lifts it (light 800, slow) and whose depth (~1 mm)
is now nitrogen-poor. Then: a 5-day tournament round with fresh blind entries on the new brief (do the swimmer,
drifter and floor-dweller hold up together?).

**Earlier handoff (2026-11-03 evening): the AI TOURNAMENT, step 1, THE BRIEF.** The author's idea: "make
different AI compete with each other" (ChatGPT, Gemini, Claude…): each designs a species from the same brief, and the
designs fight in one tank. Agreed outline (Claude's proposal; author: "maybe we do that brief in a fresh chat"):
(1) **the brief**, docs/DESIGN-A-SPECIES.md: written for an AI that knows nothing about TinyGod, self-contained (pasted
into any chat, or read from https://raw.githubusercontent.com/vitorhugo1992/tinygod/main/docs/DESIGN-A-SPECIES.md):
what the game is and what a cell needs to live (light by day, stores for the night, off the floor, nitrogen below);
every part with the numbers that matter (sizes, costs, what it does; from sandbox/parts.js PART_TEMPLATES and CONTROLS
and sim/params.js); the design JSON format (body; parts: inclusion / segment / sensor / pad / mouth / rule; `at`
positions in the body frame; joints and their rules as `controls` with sensor ids, min, max, not, or, stop, vs;
built-in readings by name: energy, starch, oil, health, feeding, size, drained, neighbours, alarm, poisoned); the
limits (nucleus slots, room inside, no overlapping organelles; buildCell's errors); 2-3 working species as examples
with why they live (Bathyscapha, Noctilla, Jaculella); the traps found (shuttlecock tipping, the rest trap, plastids
too small, a store too slow, a jumper landing front-down); the goal (most cells after 10 days in a shared tank) and
the answer format (a JSON { name, design } that 📋 Paste takes). **Test it**: give it to a fresh subagent with no other
context and check its design builds and lives. (2) **tools/tournament.mjs**: entries (e.g. designs/entries/<ai>.json),
validate, run 5-10 seeds free-for-all (contest.mjs runs one), score by mean cells at day 10, log deaths and causes,
write results. (3) **a leaderboard page** on the website with ▶ Watch (all entries into the tank). Rounds: 1 blind,
2 informed (each AI gets its own results and revises once). Claude enters too, as "Claude (with the simulator)", a
benchmark.
**STEP 1 DONE (2026-11-03, next chat): the brief, docs/DESIGN-A-SPECIES.md, and the entry page.** **No example
species in it** (author: "wouldn't that make the AI have a tendency to copy these?"; chose no species over round-2-only
or keeping them): part snippets (each checked to build), one skeleton that builds and starves by noon, the traps as
physics, a budget table (daily-average plastid income per µm³ by depth, damage included: Chl a 16.5 at 500 µm, 12 at
1 mm, 4.6 at the floor; shade peaks ~12 at 1-1.25 mm), the nitrogen reading by depth, a sinking-speed estimate.
**Tested:** two subagents (Opus, Sonnet) and one truly blind `claude -p` run (Sonnet, from an empty folder outside the
project, brief piped in, no tools; **subagents load this CLAUDE.md, so they are not blind**): all three entries built
first time and lived alone 3 days from the floor (5, 6, 8 cells, never starving). All three were nutricline drifters
with a front chamber (the brief's "light up, nitrogen down" may steer them; watch for sameness in real entries).
Their unclear points were fixed in the brief. **sim/entry.js** (prepEntry, entryProblem: nucleus exactly r 4.3 and
round, no rules without a nucleus, body r 1-50 / L 0-200, unique ids, then buildCell; readAnswer: the first {...} in a
reply). **tools/trial.mjs** <file> [days] [--seed]: checks and runs an entry alone from the floor. **The entry page**
https://vitorhugo1992.github.io/tinygod/enter/ (enter/index.html; author: "a link or something with all the rules"):
ChatGPT / Claude buttons open a new chat with the task and the brief's raw GitHub link (chatgpt.com/?q=,
claude.ai/new?q=), Gemini copies it; 📋 Copy the whole rules for AIs that can't open links; paste the answer back: it
is checked in the page (the sim's own errors), ▶ Watch opens it in the sandbox (**sandbox/?design=TG1.…** now opens and
saves any packed design), 📤 Enter opens a GitHub issue "Entry: <AI>: <species>"; **tools/inbox.mjs saves those as
designs/entries/<AI>.json**. Fair play on the page: a new chat per AI, no hints, a refused design may be sent its error
back once (Claude's proposal; the author may change it). tools/serve.mjs also serves enter/ and docs/. Seen in headless
Edge at phone size. **Next: step 2, tools/tournament.mjs** (entries from designs/entries/, 5 seeds, mean cells at day 10).

**ROUNDS 1-2 (2026-11-03, same chat).** Entries: ChatGPT, Gemini (restarted once: its first try was spoiled by the
vague overlap error), Claude (claude.ai). **tools/tournament.mjs** [--round --seeds 3 --days 5 --cap 40] (author: "30 mins
max"; 200 cells simulate ~17 s per sim second, so 10 days at cap 200 would take 10+ hours): seeds in parallel processes,
progress every half day, state saved (run-N.json, --report for results so far), tournament/round-N/results.json + .md,
tournament/latest.json. **Round 1** (3 days, 3 runs, cap 40, ~13 min): Claude's Deepdweller 25.3 (a 12 × 78 µm rod, a
nitrogen-gauge chamber at ~1,300 µm, a 32% plastid, spines, two feeding tubes: drained 2 ChatGPT cells), ChatGPT 2.7,
Gemini 0 (starved on the floor). **Round 2 messages** on the entry page (section 3, from latest.json): the results, each
species' story. Round 2 showed every design's JSON: **ChatGPT and Gemini copied Deepdweller part for part**; Claude kept
its plan (slimmer, + a toxin sac). **So from round 3 opponents are described, not given** (author agreed, and "might
also apply to human competition": players see what beat them, not the blueprint): their note, body size and a list of
the parts they carry; only your own design in full.

**BALANCE FROM THE TOURNAMENT (2026-11-03, author: "balance is key"; Claude's analysis, the author: "implement them"):**
every AI (and all my own contests) built a rod with a buoyancy chamber and no tail: the chamber was strong, fast and
free at neutral; the nutrient sensor a perfect orientation-free depth gauge; one depth (~1,000-1,300 µm) good for both
light and nitrogen; nothing to find sideways. Swimming's cost judged fair (holding depth by swimming ~310 pJ/s vs a
chamber ~450): the problem was no payoff. **Changed:** (1) chamber light 500 -> **800** kg/m³, rate 25 -> **2.5** kg/m³/s
(neutral to light ~90 s, ~3.5 h of the day), holdLight 0.5 -> 0.25 (same cost per pN of lift); MATERIALS.chamber.min
800; check 14 runs 120 s. (2) nutricline 0.5 -> **0.7** (~1,400 µm, noon light ~12% there; 13% richness at 1 mm).
(3) **patchy nitrogen**: sim/nutrient.js is a grid of 40 layers × 16 columns (100 µm), PARAMS.nutrient.columns, spreadX,
patches { count 2, width 150 (σ), base 0.3, wander 1800 s, reach 0.7 }: the profile × a richness across the tank
(0.3× to 2-3× where patches overlap, mean 1) that wanders over days (patchAt, seeded); nitrogenAt / takeNitrogen take
x; the chem sensor tops out at 1; the sandbox draws the haze per column. **Measured alone 3 days from the floor:**
Deepdweller 26 -> 3, Deepdweller II 5, Noctilla 2 (migrates daily ~200-500 / ~1,800 µm), Trochilla 1, Saltella 1;
**Bathyscapha, Pendulina, Scalella, Caecella now die** (tuned to the old numbers; retune if wanted). Everything grows
slower: run tournaments 5+ days. Mixed contest (3 days): Deepdweller II 6, Noctilla 2, Saltella 1, Trochilla 0.
**Blind designers on the new brief made three strategies**: Opus a swimmer (Lanternfall, 2), Opus a **floor-dweller**
(Benthic Mat Rod: heavy, shade plastid, the richest water; 6 cells: the best), Sonnet a drifter (1). **Floor-dwellers
kept as a niche** (author: "interesting, i like it"; microphytobenthos); watch whether they dominate a full tournament
(levers: a darker floor, a weaker shade plastid).
**Deleted (author: "delete old non surviving species")**, all dying alone from the floor under the new balance:
Bathyscapha, Pendulina, Scalella, Caecella, Gula, Jaculella, Miasmella (the last three on Bathyscapha's body; with them
went the only example swallower, harpooner and leaker; in git history). Left in From Claude: Deepdweller, Deepdweller II
(claude.ai), Noctilla, Trochilla, Saltella, Raptilla, Raptilla 2 (each alive alone 3 days). contest.mjs's default list
follows.

**State at handoff:** all pushed, 64 checks pass. Built on 2026-11-03 (entries below): the stirred bottom, the harpoon
(Spine Kind), the moving-water Feeler, toxins leaked into water (toxin sac Kind Leak), the living-microscope look
(sandbox/scene.js, drawCell), tank controls (Remove cell, saved designs list, rotate on the rail), twilight, README with
screenshots. Species added: Pendulina (the author's, fixed), Jaculella (a harpooner), Miasmella (toxic). A
10-species contest with Jaculella was running when the chat ended and its results were not recorded: rerun with
`node tools/contest.mjs bathyscapha,noctilla,saltella,trochilla,caecella,raptilla2,scalella,gula,pendulina,jaculella,miasmella 10 --seed=N`
for N = 1-5 (~45 min each; run them in parallel). Bash lesson: never put backticks in `node -e` strings (the shell
runs them); write text through files.

**WHEN THE AUTHOR SAYS THEY SENT A DESIGN: run `node tools/inbox.mjs`** (2026-11-03). On the website 📤 Send to Claude
packs the design ("TG1." + base64url of the deflated JSON, numbers to 2 decimals: ~2.8k characters for a 27-part design,
was 10k of JSON) and opens a pre-filled GitHub issue "Design: <name>" on vitorhugo1992/tinygod (public, like the repo);
the author taps Create. tools/inbox.mjs (gh) unpacks every open "Design:" issue into designs/<name>.json, comments and
closes it; `node tools/inbox.mjs TG1.…` unpacks a code pasted in the chat. Over ~7,500 characters the issue opens empty
and the code is copied to paste. At home the old POST to the server still works; 📋 Paste takes a TG1 code too.
**Deaths are told** (author: "when it sinks to the bottom it disappears??"): a red message over the tank (#toast, 12 s,
tap to close) when the followed cell or one of this design's cells dies: why, when, how deep, how many of its kind are
left; a corpse now lies on the floor PARAMS.grow.gone (30) s after landing instead of vanishing on contact (death.js
landedAt). **The author's first species** (2026-11-03, "Round cell", a 31 × 92 µm rod: a buoyancy chamber floating
while the nutrient sensor tastes rich water holds it at the nutricline, ~1,000 µm, light ~20%; two tails on eight
stranger-only feelers; no rest rule): lives the day at 75-80% energy, starves at ~01:00 (its body is 15× a r 10 cell:
61,600 of its 70,800 pJ/s upkeep; plastid 4.6%, starch 6.3%), dies on the floor at 03:24. Its feelers feel strangers
only, so alone its tails never run. Told the author; fixes are theirs.

**2026-11-03 (new chat).** (1) **Contest rerun with chains counting as one** (tools/contest.mjs now kept in the repo:
`node tools/contest.mjs [names] [days]`, one cell each from the floor, cap 200, ~36 min for 8 species): **day 10:
Scalella 20, Bathyscapha 8, Noctilla 5, Gula 4, Raptilla 2 3, Trochilla 1, Caecella 1 (alive for once), Saltella 0**
(starved day 0.43 on the floor: it tipped front-down at the start, its known weakness, not the contest's story). **Gula
swallowed ONE Scalella in 10 days** (day 7.2): chains protect, and drifters still only meet in shared columns (moving
water). Drifters lead again. (2) **Rule maps redrawn** (author: "confusing… looks abstract"; mock-up
design/maps-mockup.html, approved with hours added and no µm on the depth axis): the water drawn as it is (dark
nights, a bright noon fading with depth), where the part acts in its colour laid over it in stripes with a bright edge
(chamber: pale floats, deep blue sinks), a question as the title ("When does it rest?"), hours 00h-24h every 3 h with
dawn / noon / dusk under, surface / floor on the side, a legend (runs / still, floats / sinks / neutral, rests / awake,
your cell now), caption "Runs 82% of the day and depths"; a rule with no condition gets a line, not a map ("◷ No map: it
holds at every hour and depth…"). main.js drawRunMap / runMapEl (MAP_W 192 × MAP_H 64), CSS .rmap / .rmapnone.
(3) **Mouths cost** PARAMS.engulf.upkeep 100 pJ/s each (author: "cost per mouth"). (4) **MOVING WATER BUILT** (author:
"very important, how to do it in a contained tank is crucial"; chose Claude's recommendation, convection rolls, over a
wraparound current or random eddies; defaults agreed): sim/flow.js, PARAMS.flow. Stream function psi = sin(pi y/H)(a2
sin(2 pi x/W) + a3 sin(3 pi x/W)): zero on every wall (no water through it; it slides along the floor); two loops and
three blended, the blend turning over `shift` 1800 s (3 days) so loop edges wander; fastest stream night 10 µm/s, day 2
(by daylight). physics.js: each piece's drag is against the water (force R·u at its centre, torque xr·curl/2), so a
weightless cell rides it exactly and turns with its curl; stepCell(cell, t, gravity, flow), world.flowNow; makeWorld({
flow }) (checks: off; sandbox, Test a day and tools/contest.mjs: on, `--still` for still water). Nitrogen layers mix up
to 1 + mix 4 times faster as it moves (nutrient.js). Page: faint streaks drifting with it (drawMotes, ~70 in view at any
zoom), ≋ Water in ⋯ More. Check 28af (60 checks). Measured: all eight of Claude's species alone, 3 days from the floor in
moving water: alive (Bathyscapha 2, Gula 2, Scalella 2, the rest 1). A loop takes about a day; ~1.3 ms per sim s for the
water's cost on a 1-piece cell. **First contest in moving water** (8 species, 10 days): **day 10: Bathyscapha 12,
Saltella 10, Gula 7, Noctilla 2, Raptilla 2 2, Trochilla 1, Scalella 0, Caecella 0.** Gula met and swallowed the lone
Scalella on day 2.05, before it ever divided (still water: one swallow in 10 days, on day 7.2): moving water makes
meetings happen. Saltella did far better (10, was 0-11). Caecella starved day 3.9 (909 µm), one Bathyscapha day 7.9,
one Saltella on the floor day 9.3. One run is one seed: contests are chaotic, score over several seeds before tuning.
**Five starts in moving water** (tools/contest.mjs --seed=N shuffles who starts where; seeds 1-5), day 10, mean (range):
Bathyscapha 10.8 (8-14), Scalella 12 (0-22), Gula 5 (4-7), Saltella 4.8 (0-10), Noctilla 3.4 (2-4), Raptilla 2 1.6 (0-3),
Trochilla 1.4 (0-2), **Caecella 0 in all five** (starves day 3.9-6.9: its oil-clock rest rule, a design weakness). Gula
swallowed 19 Scalellas over the five (1, 6, 6, 2, 4), mostly days 5-10 as both multiply; Scalella still ends near the
top (kill-the-winner, mild). **Raptilla 2 drained nothing to death in any run.** Most other deaths are starving on the
floor (Saltella 7 times, Raptilla 2 twice, Trochilla once). Drifters still lead (~23 of ~40 cells).

**2026-11-03 (same chat, later).** **Pendulina** (designs/pendulina.json, From Claude): the author's Round cell made to last at their request ("feeling lazy"): body 20 × 54 µm (was 31 × 92: the cytoplasm was 87% of its upkeep), nucleus r 4.3, Bathyscapha's interior turned round (chamber 15% at the back under the eyespot, plastid 9%, starch 4%), REST when the eyespot sees < 3%; their chamber rule, feelers and tails kept. Alone from the floor in moving water: never starving, 4 cells by day 5.5. Name suggested (alt. Gustella). **THE STIRRED BOTTOM BUILT** (author: the floor deaths are mostly design flaws, "still option A is realistic… sometimes the bottom doesn't stir, sometimes it does"; a cyst rule was offered and REJECTED: "I don't like B"): PARAMS.flow.stir { lift 20 µm/s at the floor, layer 300 µm (linear to 0), every 200 s a stretch, chance 0.4 (from world.seed via hash01: same seed, same spells), patch 0.5 (patchy along the floor, so it turns cells) }; sim/flow.js stirNow (sin² envelope, strength 0.5-1), added to flowAt (v and curl) while moving water is on; a cell lifts if it sinks slower than the stirred water there. Journal: "the stirred bottom lifted it off the floor". Check 28af's wall test now looks at the loops only; check 28ag (61 checks). Measured alone 3 days from the floor: Saltella front-down and upside down now lives (died both ways without it); Noctilla, Trochilla unchanged; Caecella dies 1 in 4 starts either way (its rest trap). Not yet: a contest with it.

**THE HARPOON BUILT (2026-11-03; author: "harpoon is great, implement", trying "to maintain parts at a managing level but with lots of options")**: not a new part but the Spine's **Kind: Fixed / Harpoon** (the old Material row; partMaterial protein / harpoon; template Spine gives joint { type: 'fire' }, label Harpoon). Blind (author: it must not "know magically where the enemy is"): FIRES when… (no rule: never) throws the spine straight out along itself; the first piece of any cell within PARAMS.harpoon.range 40 µm of its tip takes it: **a body, kin too** (author: "mechanical damage"), is stunned stun 8 s (sense.js: its flagella, springs, tubes, mouths and harpoons stop; a latched hunter lets go) and loses venom 60k pJ (metab.js drainEnergy, shared with the toxin burst); a spine or flagellum catches it harmlessly; a miss wastes it. **The spine is the dart** (author): thrown, its piece is cut to length 0 and grows back over reload (20 s, then 150 s: author "needs considerable time") (build.js setSegmentLength: drag, volume, weight follow); **cost 3,000 pJ per µm of spine each shot** (author: "make it costly, as it can severely damage bigger predators"; 20 µm = 60k). Code: build.js cell.harpoons [{ piece, x, full, cost, controls, go, t, shot }], rewire; interact.js fires (walks the dart's line in 0.5 µm steps); stun via cell.stunT. Also fixed: motors stopped by a rest or a stun come back on afterwards (j.offBy; a rule-less tail used to stay stopped after resting). Page: Kind row and tip, rule card "Fires when…", pill LOADED / REGROWING n s / OFF, map "When would it fire?", the dart drawn as a fading yellow line (a dot where it struck), a stunned cell's outline yellow, numbers (STUNNED, harpoon thrown / growing back), log "threw its harpoon: hit a X / caught by a spine or flagellum / missed", "hit by a X's harpoon: stunned 8 s, lost 60k pJ". Check 28ah (62 checks). Seen in the page (Archer: harpoon fired when a feeler feels a stranger within 57 µm). **The wound, retuned (author: "potent"; then "a smaller cell will hurt more or die, but a larger cell will also suffer damage"):** PARAMS.harpoon.venom 400k pJ + wound 0.1 of all it holds (metab.js energyOf: pool + stores); more than it holds kills it at once (diedWhy "killed by a X's harpoon"). Our species hold ~0.5 million (an r 10 swimmer late at night) to 14 million (a fed Gula): Saltella at night nearly dies, Bathyscapha loses ~a third, Gula ~10%. Author: "I can already imagine a swarm surrounding a massive predator and launch their harpoons". **THE MOVING-WATER FEELER BUILT (2026-11-03; author: "similar to feelers", so a third Feels choice, not a part):** Feels: Other species / Anything / **Moving water** (template: kind 'flow', range max(20, 200 × Sensitivity) µm). sense.js flowFelt: the water's turning there (|curl| / PARAMS.sensor.flowCurl 0.25 rad/s: midnight loops ~0.24, a stirring spell ~0.3) plus each other cell's wake within range, any species (its speed THROUGH the water, averaged over flowSmooth 0.5 s, / flowWake 6 µm/s × a/(a+d) × (1 − d/range)); a still cell or one carried by the current makes none (swimming gives you away). Measured: a wave-tail swimmer passing reads up to 0.78, a still cell 0, out of range 0. Page: zones still / gently moving / moving / rough, "feels the water more than 40% (moving)", 🌊, its range drawn. Check 28ai (63 checks). Seen in the page: an Archer firing its harpoon when its feeler feels the water above 40% killed a swimmer coming at it. Log fix: "60 s without energy" only for starving or draining. **Talked about, not built:** ~~flow sensing as a third Feeler setting~~ (built above) "moving water" (rough water + wakes of moving cells; author: "similar to feelers"); bioluminescence tied to the Alarm (a flash startles an attacker and kin read it); the feeding veil parked (author: "sounds op").

**THE LIVING MICROSCOPE (2026-11-03; author: "the tank and species need a visual revamp. it feels robotic and monotonous… make it feel more alive… physics stays exactly the same"; chose direction A over pixel art; mock-up design/microscope-mockup.html, also on the website /design/microscope-mockup.html: "i love it").** Drawing only. **Step 1, the water** (sandbox/scene.js: drawWater, drawDrift, drawVignette, speciesTint): colour by depth and hour from the game's light (teal top, ink-blue deep, warm at dawn/dusk, near-black at night), swaying light shafts, ripple light (caustics) near the surface, marine snow and specks carried by the moving water (replaced the streaks; snow sinks), out-of-focus cells far away in the species' tints, a lit surface line, a sediment floor, a vignette; the grid lines went (depth labels stay, faint). **Step 2, the cells** (main.js drawCell / drawOrganelle / taper / capsulePts / chainsOf): a see-through body in its species' tint (scene.js speciesTint: a palette in order of first appearance), a wobbling membrane, streaming granules, a halo, light from above; plastids banded and glossy (still bleach, stolen ones dashed and fading), stores glossy containers filled to their level, chambers clear bubbles (deep blue when heavy), nucleus shaded violet, statolith grain, toxin sac magenta; flagella and oars as smooth tapering whips in their rule colour (pale without one, faded when stopped), spines glassy, harpoons with a barb (gone while regrowing), peduncles pink tubes, springs coils; eyespots red-orange pigment spots glowing when lit, feelers fine hairs, mouths with lips, pads glowing knobs; rim red starving, blue resting, yellow stunned, grey dead. Joint dots dropped; sensor rule rings only on the selected cell; eyespot view cones only while its card is lit. Seen in the page (9 species, close, far, Arrange). Speed: 61 fps with the water alone, ~20 fps while 5 contests ran beside it (not yet measured on a phone).

**Tank controls (author, 2026-11-03: "where is the delete button… the upload cells design is confusing, no button to send to tank, no button to delete… rotation shouldn't be hidden… hide the arrow thing and the info"; "hide [the trajectory] and give an option to see it"):** Tank section: 🗑 Remove cell (the selected one, links renumbered; the last cell stays; none of its kind left, the editor takes the next cell's design); saved designs are a list (#savedList), each row ＋ Tank (addToTank: a cell of it beside the selected one, its own species) · ✎ Edit (applyDesign: it replaces the selected cell's design) · 🗑 (delete, confirmed); the old dropdown and ✕ went. Rail: ⟲ ⟳ visible (where ↗ and ⓘ were); ↗ Forces, ⓘ Info and a new ⋰ Trail (the selected cell's path, now hidden by default) in ⋯ More. Seen in the page.

**Contest with Pendulina and the stirred bottom (2026-11-03; 9 species, 5 seeds, moving water, 10 days; harpoon not used by any of them):** mean (range) at day 10: Bathyscapha 11 (8-16), Scalella 5 (0-14), Gula 5 (4-8), Noctilla 3.8 (3-4), Pendulina 3.2 (2-4), Raptilla 2 1.4 (0-3), Saltella 1.2 (0-3), Trochilla 1.2 (0-2), Caecella 0.6 (0-1; was 0 in all five). Deaths: Gula swallowed 12 Scalellas; **Raptilla 2 drained a Scalella to death twice (its first kills)**; 15 starved, **10 of them on the floor (~1,990 µm), 6 of those Saltellas**: the stirred bottom rescued Saltella alone from the floor but not in a crowded tank over 10 days. Drifters still lead (Bathyscapha + Scalella + Pendulina ~19 of ~32 cells).

**JACULELLA** (designs/jaculella.json, Claude, a harpooner; author: "design an harpoon cell"): Bathyscapha + four 20 µm harpoons on the diagonal corners, each fired when the feeler beside it (near, strangers, 40 µm) reads above 0.5 (within 20 µm) AND more than the opposite corner's feeler (a compare condition). Beside Gula, Raptilla 2 and Scalella 2 days: 21 shots, 8 hits (7 Gula), never starving; side-mounted harpoons did worse (3 of 19); each wall of feelers fired all four before the compare rule (37 shots, 8 hits). A contest with it (10 species, 5 seeds) was started in the background.
**TOXINS LEAKED INTO THE WATER BUILT (2026-11-03; author: "yes, we need that", plan with numbers approved: "go"):** the toxin sac has **Kind: Burst / Leak** (template content 'leak' -> joint { type: 'leak' }; build inc.leak; sense: no rule = always leaks, burst stays no rule = never; metab burst() skips leak sacs). sim/toxin.js: one cloud per toxic species (world.toxins Map species -> Float64Array) on a 40 µm grid (40 × 50), every 0.1 s carried by the flow (semi-Lagrangian), spread (20 µm²/s) and faded (half 60 s); leak(): rate 1 unit/s per µm³ of sac, 3.7 pJ and 0.0087 N a unit (a r 4 sac ~1,000 pJ/s, a third of an r 10 division's N a day), not while starving or without the N; poison(): other species lose harm 0.001 pJ/s per unit per µm² of surface and plastid damage 5e-6 per unit-s; kin immune; cell.poison { level, loss, by }; a starving death while losing > a quarter of its upkeep to toxin is "poisoned by a X's toxin". Built-in reading **Poisoned** (-10, 1 at 5,000 units). Measured, a lone r 4 leaker in still water: a stranger 30 µm away loses ~2,000 pJ/s (plastids ~16% damaged); in night currents only ~100 (the cloud is carried off): toxins pay in crowds and calm water. Page: Kind row (#toxRow), card "Leaks when…" (LEAKING / IDLE), map "When does it leak?", the haze in the species' tint (scene.js drawToxins: the grid stretched smooth), numbers and log (began / stopped leaking, "in a X's toxin: losing …"). Check 28aj (64 checks). **MIASMELLA** (designs/miasmella.json, Claude, toxic): Bathyscapha lengthened to L 44 with a r 4 Leak sac between starch and nucleus; alone 4 days never starving, divides ~day 4 (Bathyscapha ~2.5); three of them killed a Scalella sharing their water within a day (without leaking it divided); swimmers escaped. Seen in the page (POISONED neighbours, the haze, the Kind row).

**NEWEST HANDOFF (2026-11-02, end of a very long chat; the author starts a new chat).** Built today, all pushed, 59
checks pass (details in the entries below, search for the names): the population graph (tap the graph strip); the
armoured wall (cellulose plates; glass removed); the Feeding reading; hunters keep 20%; **growing cells** (the design is
the newborn; 10% steps to 8×; organelles keep pace to 2×, half beyond; the Size reading); **stealing plastids** (from a
kill and every 30 s latched on a living prey; they squeeze into gaps, fade by half a day, never repaired, shared at
division; a robbed prey rebuilds); **chains** (at division pad to pad, middle cells slot in, cap 8 r 10 cells by
volume, pad rule "Holds while…", sharing, Drained reading, drag shielding); **pads that sense and attract** and the
**Neighbours** reading; oil retuned (one night); the **nutrient sensor back** (a depth sense against the floor trap);
**swarm defence** (the Alarm reading; the **toxin sac**, kamikaze); **engulfing** (the Mouth: gape, free room, digested
over a minute drawn shrinking inside; **chains count as one**: a chain must fit across the predator). Dropped: the
nitrogen store. Species (designs/, From Claude): Raptilla, Raptilla 2 (a thief), Scalella (a ladder chain), Gula (a
swallower); Saltella now flees when drained, Caecella rests at oil above 40%.
**Open, in order:** (1) the contest with Gula ran with the OLD rule (chains swallowable): rerun it with the scratch
contest (8 species, 10 days, cap 200; ~40 min); (2) **the mouth doesn't look like a mouth** (author: "alright for now");
(3) mouths cost nothing (no upkeep, no room): a balance point to raise with the author; (4) **in a still tank drifters
only move up and down: encounters need shared columns** (Gula met nothing 60 µm away): moving water rises in priority;
(5) drifters (Bathyscapha, Scalella) win every contest; swimmers lose; the floor kills; (6) the author will design a
species (contests so far are all Claude's designs). Queue: toxins as clouds (the toxin sac is the seed), drilling,
peduncle stretching, coloured light and pigments, chalk and mucus, moving water, self-shading, seasons (where oil and a
nitrogen store would pay), a fast mode, challenges with stars, share as a link, tips while building.
**Testing tools (scratchpad is gone with the chat):** headless page tests: write a CDP script (headless Edge,
--remote-debugging-port, Network.setCacheDisabled, phone size 400×860), kill the Edge processes after (PowerShell:
Get-CimInstance Win32_Process msedge.exe whose CommandLine has the profile dir); **window.__tg** gives the live world
and selected cell, and `import('/sim/grow.js')` etc. share the page's modules; to run one check alone, cut
tools/check.mjs to its imports and helpers plus that check (watch apostrophes in check names); contests: makeWorld with
grow, one cell of each design from the floor, PARAMS.grow.cap 200. Don't `git add -A designs` (species_test.json is
the author's, kept out of git).

**Newest handoff (2026-11-02, end of the day; the author went to sleep): step 1a is nearly done, predation has begun.**
Built and pushed today (details in the numbered entries below): the nitrogen field and the two-bar growth meter;
division (two identical cells, cap 12); death (60 s starving; nitrogen returned); collisions between species tested;
the first contest (Claude's five species, 10 days: Bathyscapha, Noctilla, Saltella 8, Trochilla 4, Caecella extinct);
**no grazers** and **the glass wall goes** (author); the **peduncle** (drains energy and nitrogen, keeps half; length
10-80 µm, 2,000 pJ per µm to pierce); the **DIVIDE rule** (Division card). 50 checks pass. **Next, agreed order:**
(1) ~~the population graph~~ **BUILT (2026-11-02, next chat):** sandbox/journal.js census(world) counts living cells per
species every 5 s (world.census { s, colors }, ten days kept, carried through rebuilds like births); drawCensus draws
it in the graph strip (a stepped line per species in its own colour, a little apart so equal counts show, nights
shaded, days along the bottom, counts now in the legend, births · deaths); **tap the strip to switch** "the last
day ⇄" / "population ⇄" (main.js graphPop, graphBox); seen in the page at phone size; (2) ~~the armoured wall~~
**BUILT (2026-11-02), decided with the author one question at a time:** **cellulose thecal plates** (not chalk);
**pricier to pierce, not slower** (author convinced: a delay protects only prey with an escape; a price works for any
prey and makes armour scale with how rich the prey is; "drilling", the price paid as a flow, parked for later); **costs:
growth + weight** (no upkeep); **glass removed entirely** (walls and spines; old designs load as protein; the Glass rod
preset is now Plated rod). Code: MATERIALS.plates (1,150 kg/m³), legacyMaterial; body { wall: 'plates', plates: µm }
(PARAMS.plates: 0.25-2, start 0.5); the plate layer replaces that much cytoplasm (weight) but **does not take room from
organelles** (Claude's call so Plates never breaks a packed design; at 2 µm the nucleus is drawn over the band; tell
the author, revisit if it bothers); the energy bar needs + 300 pJ per µm³ of plate, nitrogen unchanged; a peduncle pays
f.cost × (1 + 2 × thickness) (link.price), can't latch without it (A.cantPierce; card pill TOO DEAR; trouble log "can't
afford to pierce a plated X"). Body section: Wall Plain / Plates, Thickness, a note ("pierced at ×3 · +30% energy per
division · sinks 1.6× as fast", from the design built with and without). Drawn as a tan band inside the outline with
seams. Check 28v (51 checks). Measured r 10: 1 µm sinks 7.8 → 12.5 µm/s, division 1.26 → 1.63 million pJ.
**The hunter (2026-11-02, Claude designs it, author's choice): Raptilla** (designs/raptilla.json): Noctilla + a 20 µm
peduncle at 40°, angled 20° forward; its tail stops while feeding. **What designing it taught:** (1) a PUSHER hunter
(tail behind, tube in front) sank front-down every night (the tail's drag; only a ~60 µm front tube would balance it,
120k a latch): kept the proven puller; (2) **a swimming hunter tore its own latch off** in 0.2-0.3 s (27 latches on
Saltella in 2 min, 40k each, ~2k kept; Saltella never jumped): **the Feeding reading built** (author chose it over a
stronger tube): a built-in reading, 1 while a peduncle is latched (sim/sense.js feedingLevel, BUILT_IN -5, BUILT_INS,
offered when the design has a peduncle; sentence "unless it is feeding"); with "tail stops while feeding" one latch
held 218 s, drained 1.8 million pJ, killed the Saltella; (3) a feeler stopping the tail stopped it before it touched;
(4) a hunter re-pierced an empty corpse: prey.emptied, never pierced again; (5) **meetings are rare**: in 2 days it met
only Saltella (cells move up and down in a 1.6 mm wide tank). Check 28w (52 checks).
**Next, the author's order (2026-11-02):** (1) ~~a contest with a hunter~~ **RUN (2026-11-02):** the five + Raptilla, one each from the floor, 10 days
(~36 min): **day 10: Trochilla 4, Raptilla 8, the rest extinct** (first contest: Bathyscapha 8, Noctilla 8, Saltella 8,
Trochilla 4, Caecella 0). 21 latches, 10 kills: Saltella (its only cell, day 1.6, before it ever divided), every
Noctilla, every Bathyscapha (a still rod, rich: one latch took 7.6 million pJ); Caecella died on its own as before
(day 3.8); two Raptillas starved on the floor. Latches cluster as prey multiply (days 6-9: kill rate rises with
density). **Trochilla was never latched: its four 40 µm oars keep the tube off its body** (an unplanned defence, the
spines idea working). Balance worries for the author: (a) **a kill pays far more than a division** (half of a rich
prey's stores: 3.8 million kept from one Bathyscapha, ~3 divisions; real food chains pass on ~10-30%); (b) **plates
wouldn't have helped**: the price (×3 = 120k) is nothing against a 7.6 million meal or a fed hunter's pool; (c) 8 latches
on Noctilla took 0 (torn at once or nothing to give), 40k each. **Hunter keeps 20% (author, 2026-11-02; was 50%).** Rerun (same start, code before growing): **day 10: Bathyscapha 4,
Trochilla 4, Raptilla 1**; Saltella eaten day 1.6 again (its only cell), Noctilla eaten out by day 6.5 (it shares the
hunter's depth), Caecella died on its own; then the hunters starved on the floor: a predator-prey crash, three species
left (was two).
**GROWING CELLS BUILT (2026-11-02; author: "as the cell prospers it grows; the player decides to keep growing or
divide"; decided one question at a time):** the design is the newborn; sim/grow.js: surplus energy + nitrogen (the
bars bank up to a doubling's worth, as before) grow it PARAMS.grow.step (10%) of its newborn volume at a time, up to
PARAMS.grow.max 8× (twice its width; there it stops, surplus to stores); **the body and rim parts grow by its width
(author: outside parts too); organelles gain half its volume gain** (PARAMS.grow.organelles 0.5; author: "so it has
incentive to steal plastids and energy from prey"; first plan was organelles fixed, the author: "the cell will
die"); the nucleus keeps its slots; stores keep their energy (emptier when grown). regrow() rebuilds the cell in place
(same object: journal, lineage, pad and feed links remapped). **Division** at ≥ 2× when the DIVIDE rule holds (none:
at 2×), each daughter half the volume (2×: two newborns), half the pool, of each store's energy and of the bars.
**Size reading** (built-in, -6: "1.5× its newborn volume", zones newborn / grown / big). Death returns grow.Nbody.
Page: real size drawn (the 8% swell gone), 🌱 1.6× on the clock line, size in the numbers, a violet size line in
the day graph, "grown to 2× its newborn volume: it can divide" in the log, pill "1.4× GROWING", card "Divides once
it has doubled", Test a day starts at the cell's size. Checks 28s (rewritten), 28x (53 checks). **Measured, 3 days
from the floor (no starving except Caecella):** Bathyscapha divided at ~2.4 d (was ~1.3-2.2), Noctilla 1.7×,
Saltella 1.6×, Raptilla 1.3×, Trochilla 1.3× (deep nights, ~1.8 mm), none divided; **Caecella died on day 1** (its
rest rule needs oil above 85%; a grown oil store is emptier: the division lesson again). Grown cells are
energy-limited (Noctilla 1.4×: upkeep +25%, income +15%; bigger stores to refill): doubling ~2× slower than before.
**Contest with growing, 1st (organelles half at every size):** Bathyscapha 16; Noctilla stuck at 1.8× from day 5,
Raptilla 1.8×, Trochilla 1.3×: **swimmers stalled below 2× and never divided** (each step adds upkeep, drag and longer
flagella; income lagged). **Fixed (author): organelles keep pace up to 2×, half beyond** (grow.js organelleGrowth).
**2nd:** day 10: **Bathyscapha 16, Noctilla 8, Trochilla 1 (1.6×, energy-poor: its oars grow and cost more)**;
Saltella eaten out by day 5.2; both Raptillas starved ON THE FLOOR (day 5.6-5.7) after draining Saltellas deep (the
tail stops while feeding: a heavy prey drags both down; the drained prey dies on the floor and the hunter is stuck
there); Caecella died day 1.8 (its oil clock). 3 days from the floor: Noctilla divides by day 3, Saltella 1.9×.
(2) ~~stealing plastids~~ **BUILT (2026-11-02; decided with the author):** a working copy that fades; taken when
the prey dies of draining, biggest first, as many as fit (round, its own size, the nearest free spot from the
middle; the rest digested); shared out at division (alternating; a daughter keeps what fits her smaller body, else
digested). Defaults Claude set: output halves every sandbox day (PARAMS.steal.half 600 s; gone below 5%), bright
light damages them and they are never repaired. They live on the cell (cell.stolen [{ at (newborn frame), r,
pigment, damage, fade }], never in the design): grow.js withStolen adds them as inclusions (inc.stolen) at every
build; metab.js fades them and skips their repair; prey.robbed (one thief). Page: drawn paler as they fade with a
dashed outline; numbers "stolen 1 plastid at 45% of their output" and their upkeep; log "stole 2 plastids from the
Saltella it killed (1 didn't fit: digested)", "a stolen plastid faded away"; rebuilds and Test a day carry them.
**window.__tg** (sandbox/main.js: the live world and selected cell) for headless page tests. Check 28y (54 checks).
Measured: a newborn Wave-tail hunter (r 8) kept 1 of a prey's 2 plastids, grown to 4× it kept both. Found on the
way: **a drained prey in light never starves** (its own plastids refill its pool every step: the hunter only taps its
income) and an oil prey only trickles: kills happen in the dark or on store-less prey.
**Stealing from a LIVING prey (author, 2026-11-02: "stealing plastids doesn't mean the prey dies"):** every
PARAMS.steal.every (30) s a peduncle stays latched, the prey's biggest plastid that fits in the thief moves through
(metab.js l.stealT -> cell.toTake; grow.js take()); the prey lives on without it: its own are marked cell.lost (the
design part stands in as an empty rule part, so indices stay) and **rebuilt from its growth meter at growth prices for
their volume before it grows further** (author's choice); daughters inherit the gap and rebuild too; one it had stolen
is simply gone. A kill still gives up what is left that fits. Page: "robbed" line in the numbers; log "took a
plastid from a living X", "a X took one of its plastids through its tube", "rebuilt a plastid a thief had taken".
Raptilla 2 (scratch: grows to 3× before dividing, feeds only in light) under the kill-only rule: grew to 2.8×, kept
no plastid (none fitted at its two kills), divided on day ~7.5, both starved deep on day 9.
Same with mid-meal stealing: still none fitted. **Why: free room comes in thin gaps** (Raptilla 2's organelles fill
15-20% of it, but its biggest round gap is r 1.9 µm newborn, 3.0 at 2.8×; a Saltella plastid is 3.5). **Stolen
plastids squeeze (author):** into the roomiest gap down to PARAMS.steal.squeeze 0.6 of their radius, keeping their
volume and output (stolen.v; income × v / drawn v). **Contest with squeezing (Raptilla 2): day 10: Bathyscapha 17,
Noctilla 4, Raptilla 2 SIX (thieves carrying stolen plastids: one at 2.7× with 4), Trochilla 1; Saltella extinct (day
9.4), Caecella dead (day 1.8).** 26 latches but only 3 kills: **hunters farm their prey** (latch in light, take a
plastid every 30 s; the prey lives and rebuilds), mostly on Bathyscapha. First contest where a hunter makes a living.
**Seven-species contest (2026-11-02; old oil numbers): day 10: Scalella 22 (chains of 6, 6, 5, 2), Bathyscapha 13,
Saltella 10, Noctilla 4, Trochilla 1; Caecella starved day 4.8 (was 1.8); Raptilla 2 extinct** (15 of its 19 latches
on Saltellas, which now jump free when drained: none died of it; each latch cost 40k: the thief starved out; it ate one
Bathyscapha, divided, both starved on the floor). Scalella beat its parent Bathyscapha: chains (sharing, shielding) and
small cells take nitrogen faster per volume. The floor killed a Noctilla, a Saltella and both Raptillas.
**Same contest with the new oil:** day 10: Scalella 20 (chains 6, 6, 3, 2, 2), Bathyscapha 17, Saltella 11, Raptilla 2
2 (38 of its 43 latches on Saltellas, which jump free), Trochilla 1, Noctilla 0 (one starved on the floor day 6.4, one
at 620 µm day 7.6), Caecella 0 (day 4.9). Faster oil didn't rescue the oil users; drifters still lead.
**The floor trap (author: "needs to be solved cleverly, not with an SOS button"; chose a sense of depth):** the
Nutrient sensor is back in the Build panel (Sensors; tip: poor upper half, rich below the nutricline ~1 mm, less
where cells used it up). Measured: Noctilla now sinks to the floor at night (1,988 µm); with "rests … unless the
nutrient sensor tastes rich water" it never goes below 1,001 µm (wakes at the nutricline, hovers) and divided by day 3.
The sensor saturates below ~1.3 mm: a two-zone gauge (upper / lower half), enough to stay off the floor.
**Oil retuned (author, 2026-11-02: "is oil still a good tool?"):** it lost to starch every night: a night is 300 s and
oil released a full store in 600 s, so an awake night needed an oil store 1/15 of the upkeep rate vs starch 1/20, and
it filled only halfway in a day. Now PARAMS.metab.oil fill 1/400, burn 1/300 (one night): oil carries a night in less
room (1.5× denser) but fills slower and floats; starch fills and bursts faster and is ballast. Budget tip now says
"starch (2× quicker)". Measured 3 days from the floor (4 starts): Noctilla, Caecella, Raptilla 2 never starve;
Noctilla 1.9× by day 3 (divided before: more of the surplus goes into the store and is burned at night).
(3) **chains** (author: chains form when cells interact, at division or not: kin pads meeting
already make them; "at division" is only one way, a daughter starting stuck; **what chains should offer (author,
2026-11-02): protection from predators, more buoyancy, cells in a chain trading nutrients between themselves, more
resting, etc.**; **the chain's form comes from where the pads sit and the cell's geometry** (author; already true in
the physics: front-back pads a line, angled pads an arc or ring, three a star; rods end to end a thread, side pads a
ladder). **CHAINS BUILT (2026-11-02), as planned below, plus (author, mid-build): middle cells' daughters SLOT IN (between the
mother and a neighbour; her twin pad takes the neighbour's link; the chain's links can't snap for PARAMS.pads.grace 1 s
while contact pushes it apart: without that the shove snapped them), and a CAP by volume (PARAMS.pads.chainVolume = 8
r 10 cells: smaller cells longer chains up to maxChain 32, bigger ones shorter, at least 2; a full chain's daughters
separate; the same when kin meet). Code: divide.js chainSpot (least turn first; padNormal, posedClear, chainOf);
build.js pad.go/controls (joint { type: 'hold' }); sense.js pad.go, drainedLevel (BUILT_IN -7); interact.js letGo
for pads (rule fails, either dies), groups() ignores feed links and sums volume, cell.shield; physics.js body drag ×
shield; metab.js shareChains (PARAMS.pads.share 0.05/s). Page: pad card "Holds always / while …" (pill JOINED / FREE
/ LETS GO), Drained in the readings ("unless it is being drained"), old pads get the rule slot on load, numbers
"chain 3 cells joined…", log "born by division, joined to its mother in a chain". Measured: r 10 front-back pads: a
straight line, longest 8; arcs (±60°) curve 60° a cell; three pads branch; a chain of 3 sinks 11% faster; an emptied
pool refilled to 25% by its neighbours in 10 s. Seen in the page (8 cells in a line). Check 28z (55 checks).
**The plan as decided:** (a) **forming at division by the pads:**
a cell with kin pads places its daughter pad to pad (turned so the pads face), joined; meeting kin still sticks;
no pads, they separate; (b) **breaking:** links snap under force, a dead cell lets go, and each kin pad may carry an
optional rule **"Holds while…"** (none: always holds); (c) **sharing:** joined kin slowly even out their energy pools
and their growth meters' nitrogen (automatic); (d) **defence:** a built-in **"Drained" reading** (on while a peduncle
drains this cell; with sharing a predator drains the whole chain through one cell), wired by the player, e.g. a pad
"Holds while not drained" cuts the victim loose; (e) **resting** comes from sharing (no new rule); (f) **floating:**
chains don't float better (author agreed: a chain sinks like its cells in this physics); chains help **swimmers swim
faster** and mostly **defend**: **drag shielding (author: yes, simple):** a cell joined to kin feels less drag (~15%
less with one neighbour, ~25% with two; to tune), so chains of swimmers outpace singles and passive chains sink a bit
faster. **Later, with moving water:** chains in currents take layouts that maximise photosynthesis (author); needs
moving water and self-shading (light today depends on depth only)); (4) ~~engulfing~~ **ENGULFING BUILT (2026-11-02; decided with the author: a mouth, gape-limited;
digested over time with NO physical food vacuole (lowest bug risk; author: "wont engulf cause lots of bugs?"), but
drawn shrinking inside (author: "make it disappear slowly from the inside"); and the predator needs ROOM (author:
"won't the predator need a lot of space to swallow"): the prey's volume must fit its free cytoplasm):** a 'mouth' part
on the rim (Hunting: "Mouth"; joint { type: 'engulf' }, rule "Engulfs when…"); interact.js swallows another species'
cell touching it (PARAMS.engulf.reach 2 µm) if prey radius ≤ gape 0.5 × its own and prey volume ≤ its free cytoplasm,
not while digesting; the prey is marked eatenBy and dead, death.js removes it at once (its nitrogen goes to the
predator, not the water; links cleaned as for any removal); metab.js digest(): over PARAMS.engulf.time 60 s the
predator keeps keep 20% of its energy (pool + stores) and keepN 50% of its nitrogen. Drawn: the mouth a dark gap with
a pale lip, the meal a brown body shrinking and fading inside; pill DIGESTING / READY / OFF; log "swallowed a X
whole", "digested a X: kept Nk pJ". Found: a mouth adds no reach (the near test needed + reach). **Chains protect (author, 2026-11-02: "wouldn't chains protect the cells?";
"unless the predator breaks the chain with some strategy and then can swallow the loose cells"):** a chained cell
counts as its whole chain: swallowed only if the chain fits across the predator (its extent ≤ the predator's width),
in its free room, and every cell within the gape; then the whole chain at once. Breaking chains already works through
physics (a drained cell dies and lets go; links snap under a pull; a kamikaze burst kills its cell). **Gula** (Claude,
a swallower; designs/gula.json): Bathyscapha at 1.5× with four mouths, eats Scalella-sized cells; directly below a
Scalella it swallowed it within a fifth of a day, but 60 µm apart side by side they never met in 3 days: **in a still
tank drifters only move up and down, so encounters need shared columns** (moving water would fix it for every hunter).
Mouths cost nothing yet (no upkeep, no room): a balance point. Check 28ae (59
checks). Seen in the page. Was: **engulfing, if possible** (only a
considerably bigger cell swallows a smaller one whole); (5) **toxins** last, open to debate (feels abstract). **PRIORITY (author, 2026-11-02: "important"): pads that sense and attract, the Neighbours
reading, and a nitrogen store ("seems good").** **Nitrogen store DROPPED for now (author, 2026-11-02, after weighing depth vs
confusion):** the growth meter's N bar already banks a doubling's worth (migration works through it); a store only
matters beyond that, and would add a second place nitrogen lives and a third Content under "Energy store". Revisit with
seasons or long dark spells. **Pads and Neighbours BUILT (2026-11-02; author chose both, and kin pads only, short and
weak):** a rule can read any pad by its id (0 free, 0.5 joined to kin, 1 stuck to a stranger; build.js PAD_READ -100 -
its index, sense.js padLevel; a module only once wired) and the built-in **Neighbours** (-8: kin joined, 0..4+;
interact.js cell.neighbours; offered when the design has kin pads); free kin pads pull free kin pads of their species
within PARAMS.pads.attract 15 µm at PARAMS.pads.pull 3 pN (mucus and strangers: no), not while the pad's rule fails;
rewire() knows pads. Check 28aa (56 checks). Seen in the page: the rule editor lists the pads and Neighbours. **ALARM BUILT (2026-11-02, the swarm's first piece; author chose "a cue in the water"):** a
built-in reading (-9): kin within PARAMS.alarm.range 60 µm (surface to surface) of a cell being drained read 1
touching to 0 at the range, fading over PARAMS.alarm.fade 3 s once the attack stops (interact.js cell.alarm); not
the victim itself (it has Drained), not strangers; how near, not which way. Log "alarm: a kin nearby is being drained".
Check 28ac (57 checks). **KAMIKAZE BUILT (2026-11-02; author: no size rule, "let the economics decide": a burst costs the whole cell, cheap
when small; small sacs add up around one predator):** material 'toxin' (sim/materials.js), PARAMS.toxin (range 30,
energy 5000 pJ and damage 10 per µm³ of sac at contact, nitrogen 2 per µm³ at each doubling); build.js inc.toxin and
its controls (joint { type: 'lyse' }); sense.js inc.go; metab.js burst() at the start of metabolize: the cell dies
("burst itself (its toxin sac)"), other-species cells within range lose pool then store energy and plastid health,
o.poisoned. Page: Build panel "Toxin sac" (Inside the cell; tip), card "Bursts when… (dies, poisoning other species
within 30 µm: kin are immune)", pill SAFE / ARMED / BURST, drawn magenta, log "burst itself: its toxin poisoned N
cells" / "poisoned by a X bursting close by". Measured: a prey with a r 4 sac, "bursts when it is being drained":
the hunter lost 1.08 million pJ and fell to 63% plastid health; kin 35 µm away and a stranger 80 µm away spared; the
sac raised a doubling's nitrogen 4,189 -> 4,725. Check 28ad (58 checks). As decided: a TOXIN SAC part (room, upkeep, double nitrogen for its
volume at each doubling), rule "Bursts when…" (none: never); bursting kills the cell and POISONS other-species cells
within 30 µm (energy lost and plastid damage, by sac volume and nearness); kin immune. **(6) Swarm / kamikaze defence (author, 2026-11-02):** one cell attacked, kin nearby
respond: surround the predator, release a toxin, damage it, or make it sink. Pieces: Drained exists (the victim knows);
needed: an ALARM reading (a kin nearby / in its chain is being drained; real: wounded diatoms release oxylipin alarm
cues); making it sink can come from physics already built (kin piling onto it with mucus pads, their weight); kamikaze
(die on purpose, "self-destruct when…", releasing harm) needs toxins or contact damage (harpoons). Design one question
at a time. Scratchpad tools are gone with the
chat: for headless page tests write a CDP script (headless Edge, --remote-debugging-port, Network.setCacheDisabled or
the profile caches main.js) and kill the Edge processes after; contests run in Node with PARAMS.grow.cap raised.

**Previous handoff (2026-11-01, end of a long chat): STEP 1 STARTS, the living tank.** The sandbox is done for now
(author: "if u think it's good enough lets go to the next step, with reproduction, division, nutrients"). Rules are
sentences with ranges, maps and links (all built, see the log's 2026-11-01 entries); the budget line and its warnings show
whether a design survives; Claude designed three species that survive day and night from the floor (Bathyscapha,
Noctilla, Caecella; designs/, in From Claude) and reported on balance (the log: "Balance, from building four species" is
in the chat; its points are in the entries for each species). **The plan for step 1a, agreed in outline (author said yes to
the first decision; the rest still to settle ONE QUESTION AT A TIME, with a recommendation, before building):**
1. **Nitrogen, a second currency (DECIDED, author 2026-11-01: growth needs BOTH energy and nitrogen).** Rich deep, poor at
   the surface (replace sim/nutrient.js's fixed layer with a field cells use up locally, mixed back from below slowly);
   taken up through the cell's surface; the sap vacuole's planned job as a nitrogen store. Purpose: light is up, nitrogen
   is down, so depth and migration matter (today a still cell does as well anywhere between 100 and 1,500 µm).
2. **Growth:** surplus energy + nitrogen fill a growth meter (the day's wasted surplus finds a use); the cell visibly swells a
   little. **Cost DECIDED (author 2026-11-01, Claude's recommendation):** a division costs energy and nitrogen in proportion
   to the cell's volume (~300 pJ per µm³: ~1.2 million pJ for an r 10 cell, about the surplus a good design wastes today);
   no fixed rate: once a day, twice, once in two days comes out of how the cell is built ("if it has all it needs to divide
   it's cool"). The author expects **smaller cells to divide faster**: energy alone is scale-free (plastid share of volume),
   so that has to come from nitrogen taken up through the surface (surface/volume falls with size). Priced per part by
   material: later. **Swelling DECIDED (author 2026-11-01, Claude's recommendation): drawn only**, up to ~8% wider as the
   meter fills; the physics keeps the designed size; real growth (the design as the newborn, growing to 1.26× its volume)
   kept for later.
   **Trigger DECIDED (author 2026-11-01: "automatic and rule"):** divides by itself when the meter is full, unless the
   nucleus carries an optional DIVIDE when… rule (like REST), in which case a full cell waits until the rule holds; while
   it waits, its surplus goes to the stores as today.
   **Nitrogen DECIDED (author 2026-11-01, Claude's recommendation): the meter has two bars, energy and nitrogen; it divides
   when both are full.** Uptake through the surface (in proportion to surface area and to the water's nitrogen there,
   levelling off when rich); a division needs nitrogen in proportion to volume, so half as wide fills in half the time.
   Round numbers to tune from: an r 10 cell fills its N bar in ~half a day in the rich deep, ~5 days at the surface
   (surface ~1/10 of the deep). The N bar is the store (a migrator fills it deep at night, energy near the light by day);
   no separate N pool; a nitrogen store part (the sap vacuole's old job) later.
   **Cap DECIDED (author 2026-11-01): 24 cells in the sandbox**, **lowered to 12 (author 2026-11-02: "make it a lower cap,
   fewer cells")** after measuring: 16 cells in a clump cost ~0.5 s of computing per simulated second (~200 ms spread
   out), so 24 would run a sandbox day in ~5 minutes at best; at the cap a full cell
   waits ("tank full"), surplus to its stores; nothing is removed to make room. The fast mode (1b) lifts it.
   **Death DECIDED (author 2026-11-01, Claude's recommendation):** dies after its energy pool has been empty 60 s in a row
   (a tenth of a day; resting doesn't pause it); turns grey, parts still, sinks; removed at the floor or after 30 s; the
   trouble log says why and where; **its nitrogen (body share + its bar) goes back into the water where it is removed.**
   **All step 1a questions settled (2026-11-01). Build order:** (a) the nitrogen field (replaces sim/nutrient.js's fixed
   layer; used up locally, mixed back from below) and uptake into the N bar; (b) the energy bar and drawn swelling;
   (c) division (automatic, the DIVIDE rule, the cap); (d) death and nitrogen returned; (e) the lineage shown (count,
   graph, generations, births and deaths). Check each in Node (Claude's species must still live) and in the page.
   **(a) and (b) BUILT (2026-11-02), shown to the author before division.** makeWorld(…, { grow: true }) (the sandbox
   and Test a day use it; checks don't): sim/nutrient.js is now a field of 40 layers (world.nitro; nitrogenAt(world, y),
   takeNitrogen, mixNitrogen: each layer eases back to the usual profile over a day, PARAMS.nutrient.resupply, and evens
   with its neighbours); the profile now has a surface floor (PARAMS.nutrient.surface 0.06). cell.grow { E, N, Eneed,
   Nneed, uptake } (sim/metab.js, PARAMS.grow): N by body.area (build.js now stores it) × n/(n + 1), ×0.4 resting, none
   starving; E = the pool above fillAbove after the stores. Shown: 🌱 ⚡E% N% on the clock line, "growth" and "nitrogen"
   in the numbers, two lines in the day graph, trouble log "has the energy / nitrogen for a division", the body drawn up
   to 8% wider (min of the bars), the tan haze from the live field. Rebuilds and Test a day keep the bars and the water.
   **Measured (3 days from the floor, none starving):** energy bar ~1.3 d for every r 10 species from an empty start;
   nitrogen: Saltella (nights at ~1.6 mm) 1.25 d, Trochilla (deep nights) 1.06 d, Noctilla 1.6 d, Bathyscapha (surface
   nights, big rod) 2.2 d, Caecella (lives ~300 µm) ~3.4 d. Trochilla is energy-limited (four oars rowing: 85% after 3
   days). So nitrogen paces most designs and depth decides it; costly swimming paces others: different limits per
   strategy, as hoped. Resting slows uptake to 40% (a trade-off for deep resters; told the author).
   **Collisions between species tested (author asked, 2026-11-02):** contact (sim/interact.js) is species-blind, only pads
   care. Overlapped pairs of any species part within 0.5 s (a brief fast push, moving each only by the overlap); a swimmer
   driven into another species slides round it (worst overlap 0.7 µm); a clump of 16 cells of four species sorts itself
   out on the floor and in mid-water, nothing lost. Check 16b keeps it tested (46 checks). Division must place the
   daughter touching, not overlapping, to avoid the push.
   **(c) Division BUILT, automatic part (2026-11-02; author: "divide should form two identical cells, same size").**
   sim/divide.js (divideCells, every PARAMS.grow.every steps, in stepWorld with world.grow): both bars full, not
   starving, fewer than PARAMS.grow.cap (12) cells → a daughter of exactly the design, turned the same way, every joint
   as the parent's, placed touching (0.5 µm) beside it across its axis, else ahead / behind, the nearest spot where all
   its pieces clear every cell and the tank's edges (else it waits: cell.waiting 'tank full' / 'no room beside it');
   pool and each store's fill halved between the two; plastid damage and chamber state copied; both meters to zero;
   cell.uid (addCell), gen (both +1), mother, born; world.births. Shown: 👥 n on the clock line, "lineage" and "(ready;
   waits: …)" in the numbers, "divided: two cells now (generation n)" / "born by division" / "ready to divide, but
   waits" in the trouble log; rebuilds keep uid, gen, births. Check 28s (47 checks). **Measured:** a Saltella from the
   floor: 2 cells at 1.5 d, 4 at 4.5 d; the second division took 3 days because it **divided at dusk**: half its starch
   ran out in the night and the next day's surplus went to refilling the stores first. A reason for the DIVIDE rule
   ("divide only after dawn"). Speed: 1 Saltella ~15 ms per sim s, 2 touching ~43, 4 ~90-120. **Not yet:** the DIVIDE
   when… rule (the nucleus carries one rule, REST, as its joint; a second rule on one part needs plumbing in build.js
   and the rule cards); chains at division. The phone's clock line overflows (it did before; to tidy).
   **The first contest (author asked, 2026-11-02): Claude's five species, one each from the floor, 10 days, headless
   (cap raised to 200 for the run; no predators then).** Day 10: **Bathyscapha 8, Noctilla 8, Saltella 8 (1 death),
   Trochilla 4, Caecella 0** (both its cells died on day 3.8). Why Caecella died: it divided at 16:24; each daughter got
   half its oil (50%), and its rest rule needs oil above 85%, so neither rested; both swam all night, oil released too
   slowly, both starved at 01:24 with a third of their oil left. **Lesson: rules tuned to full stores break after a
   division** (a reason for the DIVIDE rule, e.g. divide only in the morning so the stores refill by night). The
   nitrogen at 1 mm fell from 0.52 to ~0.39 as the population grew (depleting begins at ~30 cells). Run time ~50 min.
   No density limit yet except nitrogen: the contest measures growth rate.
   **The DIVIDE rule BUILT (2026-11-02; Claude's pick of what next, author: "do what you feel is best").** A design part
   { type: 'rule', id: 'divide', label: 'Division', joint: { type: 'divide', controls } } that nothing in the tank
   draws; the sandbox adds one to every design (withoutTimers), its card under "Life cycle" (no Remove, no mirrors):
   "Divides when its growth meter is full [and …] [, unless …]."; pill n% GROWN / WAITING / DIVIDING; map "WHEN IT WOULD
   DIVIDE". build.js cell.divideRule { part, controls }, sense.js cell.divideOk, divide.js: a full cell whose rule
   doesn't hold waits ('its DIVIDE rule says not yet'). Its conditions take nucleus slots like any rule. Check in 28s
   (50 checks). Test-browser lesson: the headless Edge profile cached main.js; tools in the scratchpad now disable the
   cache (Network.setCacheDisabled).
   **Predation and defence (author, 2026-11-02: "strategies for cells to kill other enemy cells, opportunistic
   behaviours, taking rides, stealing energy or plastids, or killing through other forms; and strategies for resistance,
   chain forming etc."). A menu offered to the author, order to settle one question at a time:**
   attack: (1) **peduncle** (myzocytosis, *Dinophysis*): latches on touch and drains energy and nitrogen; (2)
   **kleptoplasty** (*Mesodinium*, *Dinophysis*): the drained prey's plastids move in, keep working, fade; (3)
   **engulfing** (phagotrophy, *Noctiluca*, many dinoflagellates): swallow a smaller cell whole, gape limited by size;
   (4) **toxins** (*Karenia*, *Prymnesium*, *Alexandrium*): a cloud in a field like nitrogen that harms other species,
   kin immune, costs nitrogen; (5) **harpoons** (nematocysts, *Polykrikos*): fire on touch, wound; (6) opportunism that
   already half exists: mucus pads (riding a swimmer), out-taking nitrogen. Defence: size (too big to swallow), spines
   (bigger to a mouth, keep a peduncle off), glass / chalk walls (resist piercing), **chains** by kin pads (too long to
   swallow; chains at division), the spring escape on touch (built), feelers to flee, toxins as deterrent, mucus,
   depth (hiding). Plus a **non-player grazer** (step 1b plan: a ciliate or copepod-like hunter that grazes whatever is
   common: kill-the-winner keeps monopolies hard, and gives every defence a reason even in a one-species tank).
   **(d) Death BUILT (2026-11-02).** sim/metab.js: with world.grow, cell.starveT counts seconds of empty pool in a row;
   at PARAMS.grow.die (60) cell.dead (diedAt, diedWhy 'starved'); dead, metabolize earns and spends nothing, motors off,
   chambers drift neutral. sim/death.js removeDead: on the floor or PARAMS.grow.gone (30) s after dying, removed, its
   nitrogen (Nneed + its meter's N) back into the layer where it is, pad links renumbered; world.deaths, world.gone.
   Sandbox: drawn faded with a grey outline; numbers "STARVING dies in N s" / "DEAD starved: sinking…"; trouble log
   "died: starved (1686 µm deep, 60 s without energy)"; the followed cell gone, the view follows its kin; rebuilds don't
   resurrect dead copies. Check 28t (48 checks).
   **DECIDED (author, 2026-11-02): NO GRAZERS** ("I want this a battle between existing species for survival and
   dominance"): every attack and defence is between players' species. **The glass wall goes** (silica is a layer of
   complexity too many): to be replaced by **some way to form an armoured wall** (to design with the author; protein
   stays the plain wall). **The first attack part: the PEDUNCLE (author, 2026-11-02, Claude's recommendation).** A
   feeding tube on the rim; latches on touching another species' body (not kin, not spines) and drains it. **Decided so
   far:** a fixed length to start (stretching later; author: "10 µm seems short, it should be able to stretch… start
   basic"); **it takes energy in whatever form the prey releases** (no menu: it sucks the prey's pool, which the prey
   refills from its own stores at their burn speed: starch prey are rich and quick, oil prey give a trickle and starve
   with their oil unspent; a choice of what to steal belongs to stealing plastids later) **and nitrogen from the prey's
   growth meter**; **a steady drain while latched: up to 20,000 pJ/s and 50 N/s, the predator keeps half** (author:
   "middle term, but we need to ensure balance"; a ramp was offered and dropped: steady is clearer; a piercing delay is
   the knob if predators kill too fast). Balance by contests. **Latching (agreed):** by itself when its tip touches the
   body of another species (no rule = always feeds); an optional rule "Feeds when…" (no latching while it doesn't hold,
   and it lets go); lets go when the rule stops, when the prey has nothing left (it stays on a dead prey until then), or
   when pulled harder than 40 pN (a kin pad's strength: steady swimming ~4-10 pN holds, a spring jump ~50 pN snaps,
   a tug of war may). **Costs (agreed):** upkeep by length like any outside part; **40,000 pJ to pierce, each latch**
   (~4 s of full gain: latching on poor or escaping prey loses); half the take lost; the tether and the prey's
   defences come from the physics. No hidden stat penalty. Length: ~20 µm fixed to start.
   **Peduncle BUILT (2026-11-02).** A segment with joint { type: 'feed', controls } (rigid; the "joint" only holds its
   rule, as the chamber's and REST's do); build.js cell.feeders [{ piece, x: its tip, r: mouth, part, controls, go,
   link }]; sense.js sets f.go from its rule (none: always); interact.js latches a free feeder whose rule holds and whose
   pool has the piercing price, its tip within PARAMS.feed.mouth (1.5 µm) of another species' BODY (piece 0 only), as a
   pad-like link { feed: true, pieceB: 0, took, tookN }; it lets go when its rule stops, its cell dies, or metab sets
   link.done (a dead prey with nothing left); A.lastMeal { prey, why: drained / died / rule / torn, took }. **A feed
   link breaks on its pull averaged over PARAMS.feed.loadTime 0.1 s** (found: a swimmer's own strokes jerk its body ~10
   µm 20 times a second and tore every latch off within 8 ms; a spring jump's long pull still snaps it). metab.js
   feed(): sucks min(rate·dt, prey pool) (a dead prey: its stores directly) and min(N rate·dt, prey meter N), keeps
   half (pool; N into its meter), m.feeding (pJ/s kept), prey.drainedBy; a cell starving to death within 60 s of being
   fed on dies 'drained by a <species>'. Sandbox: Build panel "Peduncle" (On the outside; category Hunting), its rule card
   "Feeds when… (latches on another species' body it touches…)", pill FEEDING / READY / OFF, the map "IT WOULD FEED";
   the latch drawn as a red line and a red dot on the prey; numbers "feeding on a X: +N pJ/s kept" / "DRAINED by a X";
   trouble log "latched onto a X (40k pJ to pierce)", "let go of a X (nothing left / torn off…): took Nk pJ", "a X
   latched on: it is being drained". **Measured (a still predator, no plastid, dark):** a prey with no store dies in 68 s
   (83k kept); a starch prey (r 5 store) in 215 s (1.3 million kept, full N); an oil prey releases ~7,800 pJ/s, so the
   predator keeps less than its upkeep (it starved first). A swimmer latching on pushes its prey along while feeding.
   Check 28u (49 checks). **Length slider (author, 2026-11-02: "the longer the more energy needed to use it"):** 10-80 µm
   (default 20); piercing costs PARAMS.feed.pierce 2,000 pJ per µm of tube (f.cost: 20 µm 40k, 80 µm 160k); upkeep by
   length as every outside part. Not yet: stretching, stealing plastids; the contest with a hunter.
   **First, the author asked for a contest:** all Claude's species in one tank, 10 days, which
   has the most cells.
3. **Division:** the meter full, the cell splits: the daughter an exact copy (kin), beside it, stores shared. Later: a rule
   for when to divide; chains at division with kin pads.
4. **Death:** starving too long, it dies, sinks, is removed; the trouble log says why ("starved at 03:20, 1.9 mm deep").
5. **The lineage shown:** population count and graph, generations, births and deaths.
Step 1b after: grazers (the surface costly at night: the author worried Bathyscapha "stays on the surface exposed to
predators"), then a fast mode for big populations and matches (full physics carries ~10-30 cells at playable speed).
**Open questions to ask first (one at a time):** what the growth meter costs (energy and N per division, in round numbers);
the division trigger (automatic when full, recommended for now); whether size grows before division; how nitrogen is
taken up (by surface area, saturating) and whether the cell needs a nitrogen store to migrate; the population cap; what
death leaves (nothing, or nutrients back to the water). Keep the sandbox playable at phone speed. Check every change in
the real page (headless Edge, phone size) and run tools/check.mjs after any sim/ change; Claude's species must still live
(scratchpad scripts are gone with the chat: re-measure in Node with sim/world.js, a cell from the floor, 3 days).
**Practical lessons from the last chat:** editing main.js through inline `node -e` with template literals in Bash breaks
(the shell expands backticks): write scripts to files or use the Edit tool; a `git checkout` turns files to CRLF, after
which multi-line string matches fail (strip \r first). Kill headless Edge processes after testing (they slow the server).

**Where we are:** step 0, the physics sandbox, is built and being played with by the author; step 1 (the ecology) is
next once they are happy with it. Two long chats so far (2026-10-21 to 23: design and sandbox; 2026-10-23 to 24:
building tools, sensors, rules, journal). Every decision is in this file; the sections below the handoff are a
chronological log, newest additions last in each block.

**Run it:** `node tools/serve.mjs --lan` (from this folder), then http://localhost:5180/sandbox/ on the computer;
the phone uses http://192.168.1.69:5180/sandbox/ (home Wi-Fi; the page shows it under its title). Restart the server
after changing tools/serve.mjs. `node tools/check.mjs`: 45 physics checks, all passing (~2 min). Check every change
in the real page with headless Edge over the DevTools protocol at phone size (400×860) and look at screenshots.
**The website (author, 2026-10-28):** https://vitorhugo1992.github.io/tinygod/sandbox/ (GitHub Pages from the public
repo github.com/vitorhugo1992/tinygod, branch main, root). **Push after every finished step** (`git push`) so the
author gets it anywhere. Offline: sandbox/sw.js (registered only on https) keeps a copy, network first, so a phone that
opened it once runs it with no connection; add a new sandbox/ or sim/ file to its FILES list. Home-screen manifest and
icon in sandbox/. Away from home there is no server: 📤 Send to Claude copies the design instead (the author pastes it
in the chat); 📥 From Claude reads designs/index.json, so after writing a design for the author run
`node tools/designs-index.mjs`, commit and push. 📋 Copy / 📋 Paste carry designs between devices (each address keeps
its own saved designs).

**The sandbox today, in short:** a still 2 mm tank with light from above and a 10-minute day. Build a cell from parts:
flagella (wave tail, with Pull; flexible oar; stiff flap; Length; Flip; mirror copies), spines, an escape (the spring), inside (plastid Sun / Shade; one Vacuole part with Content Starch / Oil / Sap / Gas; any of them round or
a rod), pads, sensors (eyespot, statolith, touch, proximity, nutrients; built-in energy, starch and oil levels), and the
**nucleus**, the brain box (below).
Each moving part has a **rule card**: GO when / OR GO when / STOP if (the override), conditions "above / below /
between / outside" or "more / less than" another sensor, and a BEAT SPEED that can follow a reading either way; the
🎛 Wiring view shows the same rules as a modular synth (GO boxes, a red STOP box). Metabolism v0 (energy, upkeep,
stores that fill and burn and change buoyancy, gas vesicles that wear and crush). Seeing why: 📈 day graph, "what
happened" trouble log (ⓘ), ↗ force arrows, nights left; ⏩ Test a day forecasts. Ghost preview with nudge-to-fit,
Undo/Redo, edits keep the time of day and the tank. 💾 Save (in the browser), 📤 Send to Claude (the server writes
designs/<name>.json: when the author says they sent one, read designs/), 📥 From Claude (write designs/<name>.json as
{ name, from: "Claude", note, design } and tell them to tap it). The sandbox opens with an empty cell; Claude's
species Vesperella (a daily migrator) is a preset and starts in the saved designs.

**Too much light hurts (built 2026-10-24).** Diagnosis after designing two species (Vesperella; the author's legged
cell, designs/my_species_survives_night.json): **one answer won: get to the surface and stay there** (bright light
never hurt, nutrients don't limit growth, no grazers), so the shade plastid, depth-holding and eyespot "not too
bright" rules had no purpose. Fix: **photoinhibition** (PARAMS.metab.photo, sim/metab.js): light above a safe level
(sun 0.4, shade 0.15 and twice as fast) damages a plastid (0-1), its output falls in proportion, repair runs all the
time and costs energy; a starving cell can't repair. Plastid output raised 10% (sun 55, shade 33) so the best depth
pays about what the surface used to. Measured (a plastid held at a depth): sun best ~500 µm down; the surface earns
39% less at noon, 21% less over a day; shade best ~1.3 mm, badly hurt near the top. Shown: plastids bleach toward
pale yellow, a "plastids" line in the day graph, "bright light damaged its plastids" / "mended" in the trouble log,
"repairing plastids" in the budget; **plastid health** is a built-in reading ('health' in wiring, 🌿), offered when
the design has a plastid (author: partly redundant with the eyespot, but kept as a way to build without one).
Rebuilds and Test a day keep the damage. **Consequence:** Vesperella and the legged cell,
which sat at the surface and only just broke even, now starve some nights (they need to stay out of the noon light;
Vesperella's strong gas vesicles keep floating it back up). Step 1 then adds the other two costs of the surface:
nutrients needed to grow (surface poor, deep rich) and grazers.
**Swimming costs more (author, 2026-10-24, option A of two; a deliberate break from "running is nearly free"):** a
beating motor costs PARAMS.metab.beat (10 pJ/s) per µm of its piece and the passive pieces hanging from it, times its
beat speed, nothing at rest (burst organs excluded; on top of the real work). A 48 µm tail: ~530 pJ/s, ~6% of a
surface cell's income. The budget line reads "flagella beating". Resting now pays: buoyancy beats swimming to hold a
depth. The author chose this over higher flagellum upkeep (B), which gives no reason to rest.
**Sap vacuole and oil: kept** (author, 2026-10-24), to retune in step 1.
**An eyespot facing away still sees some light** (author, 2026-10-28: upside down in bright surface water it read
dark, "doesn't make sense"): reading = light × (PARAMS.sensor.scatter 0.2 + 0.8 × how squarely it faces up, within its
cone); scattered light and light through the shield. Direction still shows (up 1, away 0.2 of the light there).
**The ejectisome was removed and the burst organ renamed Spring** (author, 2026-10-28: "i dont like the ejectisome";
"Burst organ is much better, but I don't like the name"). The ejectisome left the Build panel and presets; its physics
(an extending ribbon) stays for check 13, and old designs with one still edit. The spring keeps its template name
("Burst organ (escape)") and code names (joint.burst) so saved designs load; their "Burst organ" labels read Spring.
**Parts audit (Claude, agreed by the author):** useless until step 1 gives them a world: escapes (burst organ,
ejectisome), touch and proximity (nothing to flee or meet), spines and glass wall (protection with no grazers), pads
and chains (a chain gains nothing), stiff flap (a lesson, not a part), nutrient sensor (nutrients feed nothing: only a
depth gauge). Weak: sap vacuole and oil (kept, see above; in step 1 oil becomes the dense slow store for several
hungry days and seasons, sap the nitrate store and the only two-way buoyancy). Doing the work: eyespot, statolith, wave tail,
oar, starch, gas, plastid, energy level. Also: size buys nothing yet (bigger only costs); no reproduction, so no
score; energy is the only currency. **The timer was removed** (author, 2026-10-24); designs saved with one load with
it stripped and its cables unplugged.

**The nucleus, the brain box (built 2026-10-28; author: "the brain box will shape much of the users' builds").**
sim/brain.js, PARAMS.brain. An inclusion (Inside the cell → Nucleus, always round, drawn like a real nucleus: violet,
envelope, chromatin specks, nucleolus; density 1100, upkeep 1 pJ/s per µm³). Its cross-section gives it **slots**
(7 µm² each). **One size for now** (author, 2026-10-28: "the size is something for later"): PARAMS.brain.radius 4.3 µm,
8 slots (was 4: two wired oars and their two sensors need 6); no Size slider, a tip says what it is; bigger nuclei later, unlocked by progress. **One per cell:** its Build
button hides while the cell has one. **Moving it:** Where and Inside, like any organelle; moving Where while it sits
at the very centre brings it halfway out (author: "I can't move it"). **What takes a slot (author chose A):** every sensor on the
cell, every built-in reading once wired (energy, starch, oil, health), every rule box (each GO box, a part's STOP box);
cables are free. buildCell refuses a design that needs more slots ("nucleus full: 5 modules, 4 slots. Free one:
remove a sensor or a rule box"), or two nuclei, so the ghost turns red and wiring is refused with the same words. **No nucleus = no brain:**
the sandbox drops the wiring (every part runs; Undo brings it back) and the rule cards say why; the physics itself
still reads wiring on any cell (the checks rely on it). **Opening it:** tap the nucleus in the tank, or 🧬 Open the
nucleus under On this body: the wiring view drawn as the nucleus opened up, a **rectangular box** (author: rectangle for
space efficiency) labelled "NUCLEUS · 2 of 4 slots" holding the sensor modules and rule boxes, free slots dashed, the
parts it drives outside at the rim, unwired built-in readings in an "available" tray above. Modules arrange themselves
for now (phones); **later: drag modules into the box by hand, fully customisable** (author: "dragging is part of its
puzzle-like charm"). Every new cell (Round cell) starts with an 8-slot nucleus. **Old designs deleted** (author: "forget
the old designs"): the Vesperella preset and its first-visit seeding, designs/my_species_*.json; designs/index.json is
empty. Not yet: a size cap unlocked by progress; cables costing upkeep (open).
**Clearer rules in the parts list (built 2026-10-28; author: "the wiring box is more confusing than the menu… first
improve the menu"; the box stays as it is until the list is clear).** Every part a rule drives and every sensor has
**its own colour** (8-colour palette, the least used first; stored as the root part's `tag`; copies and mirrors get a
new one): a stripe and dot on its card, the part drawn in it in the tank (faded while stopped, every piece its motor
moves), a ring round sensors, the same in the nucleus box. **Names you can recognise:** what and where ("Oar
(back-bottom)", "Eyespot (top)"; a statolith by the way it faces, "Statolith 45°", author's idea), ✎ to rename
("left leg"; stored as `name`; a copy's name is dropped). **Cards fold** to a one-line sentence ("Runs when ● Eyespot
(top) between 15% and 85% of full sun, but stops if ● Statolith 45° tilted below −6°."); tap the name or the sentence to
open the card. **Readings in words** (author: "many people won't know what a statolith below 0.45 means"): every value
bar says "= …" and every live reading "0.23 (−33°)": light as % of full sun, energy/stores % full, health % healthy, the
statolith as a signed angle (+90° up, 0° level, −90° down), touch touching / not, proximity "something within 30 µm",
nutrients poor / rich. **Tap a part in the tank** (a flagellum, spring or sensor; hit-tested on the drawn, calm pose):
its card opens, outlined in its colour, the part lit a moment; tapping a card's name lights its part too. **⧉ Copy rule
/ 📋 Paste rule from …** (author: "a chain of functions for a tail… something similar for another tail with slight
adjustments"): the rule with its STOP conditions and beat speed, refused with "nucleus full" if the boxes don't fit.
**Simpler parts, the same routes (built 2026-10-28; author: "simplified implementations that don't simplify the game").**
Conditions offer above / below / more / less only (between = above AND below, outside = below OR above; old conditions
still show theirs). One **Spine** with a Material row (protein / glass), one **Pad** with "Sticks to" (its own kind =
kin / anything = mucus), one **Feeler** (Range at its least: touch only; wider: feels within N µm, the old proximity
sensor). Hidden from the Build panel (old designs still edit): the stiff flap (a lesson; a tip later) and the nutrient
sensor (no use until step 1). Build panel: 11 buttons. Later the same day (author): pigments named **Chl a / Phycobilins** (was Sun / Shade; internal
values sun / shade); the Feeler's slider is **Sensitivity**; the **day graph starts tucked away**; the sandbox **starts paused**;
**Flip stays on the spring** (measured: its 208 µm jump curves ~46 µm and 26° to one side, flipped to the other).
**Agreed next (author, 2026-10-28):** (1) the **buoyancy chamber** (BUILT, see below; the plan as agreed): replaces the sap vacuole
and removes gas vesicles entirely; three states, light (~1000 kg/m³) / neutral (1025, seawater: no effect, no cost) /
heavy (~1070, to sink on purpose); holding light or heavy costs energy in proportion to size and distance from
neutral (~5% of income for a mid-size one held light all day); ~20 s to change; rule card FLOAT when… / SINK when…,
neither = neutral, SINK wins if both (Claude's default, author did not object); a bigger chamber pushes harder but
takes room and costs more. Energy stores become their own part, Energy store (Starch / Oil), the material deciding the
trade-off. (2) **Resting** (author: "cool, like slowing the metabolism"): a built-in action a rule triggers (REST
when…), lower upkeep, no swimming or repair while resting. Later: one stated cost rule (everything costs by size and
material); dragging organelles by finger. **The author's "species test"** (designs/species_test.json, not committed):
Claude was asked to make it survive the night, then told to stop (author: "don't finish any species, don't get into
complicated rabbit holes without telling me"). Found: income ~1,400 vs upkeep ~5,400 pJ/s; a STOP "starch below 30%"
blocked the dawn climb; oars below outdragged spines above, so it flipped sinking; and a sandbox bug (fixed: a range
from 0.03 held on in total darkness). **Lesson for Claude: tell the author before long searches; never brute-force.**
**The buoyancy chamber (built 2026-10-28).** Material 'chamber' (sim/materials.js; PARAMS.chamber), a part under Inside
the cell, round or a rod. Three states, pumped at 10 kg/m³ per s: **light 900** (made playable: the cytoplasm is 1060,
so at 1000 a chamber had to be two-thirds of the cell to lift it; at 900 a quarter does), **neutral 1025** (seawater:
no lift, no cost), **heavy 1100**. Holding it away from neutral costs PARAMS.chamber.hold 0.004 pJ/s per µm³ per kg/m³
(a chamber r 6.5 in a r 10 cell: 575 pJ/s light, 345 heavy). Its rule is stored like a part's: joint: { type:
'chamber', controls } on the inclusion; the card reads FLOAT when… (GO groups) / SINK if… (STOP: sinking wins); neither:
neutral. Starving, it drifts neutral. Measured (r 6.5 in r 10, no other parts): neutral sinks 5.9 µm/s, light rises
1.1 µm/s, heavy sinks 10 µm/s. Drawn pale when light, deep blue when heavy; the nucleus box shows FLOAT / SINK /
neutral; the budget "holding the buoyancy chamber"; the day graph's "float" line is the chamber's state. **Energy
store** is its own part (Starch / Oil). **Removed:** gas vesicles entirely (material, crush, wear and rebuild, drawing,
log entry, PARAMS.gas, two checks) and the sap vacuole and its slider (check 14 now tests the chamber). **The starting
nucleus now sits at the bottom** (at the centre it blocked anything bigger than a quarter of the room). Checks: 41.
**Resting (built 2026-10-28; author: "like slowing the metabolism").** The nucleus carries the REST rule (joint: { type:
'rest', controls } on the nucleus; its card: REST when… / DON'T REST if…; slots like any rule). While it holds, upkeep
and plastid income run at PARAMS.metab.rest (0.4), flagella stop, plastids aren't repaired; stores and buoyancy chambers
keep working. Resting in the dark saves energy, in light throws income away. Shown: the body outline turns calm blue,
"began resting / woke" in the trouble log, a budget line, RESTING / awake in the nucleus box. Check 28q. Checks: 42.
**For later (author, 2026-10-28): dragging organelles by finger, and shaping them.** The cell held fixed on screen while
editing; drag an organelle to move it; pinch it to make it slimmer, longer, curved or rounder. Everything that can be moulded is mouldable, the nucleus
included (author, 2026-10-28); only parts whose shape is their function stay fixed (the statolith). Curved shapes are new to the physics
(room, overlap, weight): plan with the author first.
**Arranging and moulding (built 2026-10-28; author: "they should snuggle together"; curved shapes left for later).**
✋ Arrange inside the cell (under On this body): the tank pauses, the camera holds the cell still and large. One finger
drags an organelle anywhere inside, or a part round the rim (rebuilt where the finger points, keeping its rule, colour
and name). Two fingers (or the mouse wheel; Shift+wheel turns) stretch an organelle into a longer, slimmer rod or back
to round, **its volume kept** (so energy, weight and cost don't change). **Snuggling** (author chose: the still one
gives way): an organelle pushed into another makes it flatten across the push (volume kept, down to 45% of its round
radius), then slide aside, kept inside the wall; the statolith is rigid, so the moved one flattens or backs off
instead. Every move is tried by building the cell (refused: the organelle outlined red stays where it last fitted); on
letting go the design updates (one Undo step). The nucleus is mouldable: its slots now count its volume
(brain.js nucleusSlots), not its radius. Each moved organelle's Edit sliders (build: where, depth, size, length, turn)
follow it. Code: the arrange block in sandbox/main.js (capsule geometry, squash, stretch, snuggle, syncBuild).
**Squishy arranging (built 2026-10-29; author: "it should feel more moldable… like a softy squishy thing").** Replaces
the first arrange. Tap an organelle to select it (outlined); drag it; **drag its edge** to reshape it (past an end: that
end follows; at its side: thicker or thinner; its area changes); **pinch anywhere** (two fingers, even outside the
cell) to resize the selected one (author: "pinch is size only"); **drag the cell's wall** to resize the cell (organelles
keep their size and get squeezed). Pushed into the wall, an organelle **moulds along it**: a band bent round a round
wall (or flat along a rod body's side), thinner the harder it is pushed (half the push), its volume kept, at most 0.9π
of the way round. **Bent organelles** are new physics (sim/build.js arcPoints, polyGap; part.bend = 1/radius of
curvature): a chain of 8 short straight pieces along an arc; room, overlap, inside-the-wall all on the chain; weight
and light at its centroid; volume as a rod of the same length. **Soft packing** (relax): overlapping organelles are
nudged apart a little each pass, ones that stay squeezed slowly flatten (volume kept), ones out of the wall ease back
in or mould to it; the one in hand and the statolith don't move. **Overlaps are allowed while arranging** (buildCell
opts.loose, drawn red); a change that fits becomes the design when the finger lifts (one Undo step); ✓ Done with
something red shows a warning and 🫧 **Squish to fit** (soft packing until nothing overlaps). Tested in the page: a
plastid pushed into the top wall becomes a band; after an oversized pinch, Squish packs it into a bean along the wall.
Then (author, 2026-10-29): a **Zoom** slider (1-4× the arrange view) and a **Turn** slider for the selected organelle (a
statolith: the way it reads); **deselect only by tapping the selected organelle again**; **calmer neighbours**
(resizing or reshaping one leaves the others where they are, red if they overlap; moving one only nudges them, no
squashing; squashing and moulding happen in Squish to fit and when the cell is made smaller).
Then (author, 2026-10-29): **neighbours locked** (while arranging nothing else moves; only Squish to fit packs; a
smaller cell moulds what no longer fits to the wall); **selecting centres the view** on the organelle; **sliders over
the tank**: Y vertical on the left, Zoom vertical on the right (1-4×), X horizontal along the bottom (the Zoom slider
left the panel; Turn stays there); the clock box, the tank strip and the day graph hide while arranging; **selection is
a thin cyan contour**, overlaps a thin dashed red one (no overlays); **bent organelles keep their looks** (bandPath: a
band's outline along its points; stores fill from the bottom, the nucleus keeps chromatin and nucleolus).
Then (author, 2026-10-29): with nothing selected two fingers (or the wheel) zoom the view; **deselect only with the
Deselect button** (taps deselected by accident).
**NEXT, agreed (author said go, 2026-10-29): soft blobs (option A).** Why: dragging part of a selected organelle's wall
should make a local bump or dent there; today's shapes (round, rod, band) can't. Plan: every mouldable organelle's
outline becomes ~12 radii round its centre (a smooth closed curve when drawn); volume from the outline's area as a
sphere of the same cross-section (4/3·π·(A/π)^1.5); room, overlap and inside-the-wall checks on the polygon; weight and
light at its centroid; moulding to the wall clamps only the radii that touch it; dragging a spot moves the nearest
radius and its neighbours smoothly; pinch scales all radii; round / rod / band designs convert to outlines on load
(the statolith stays round). **Two stages, check with the author between:** (1) blobs in sim/build.js and the
drawing, old designs converted and looking as now, checks passing; (2) the arranging tools (drag a spot, pinch,
local moulding to the wall and to neighbours in Squish to fit). Started in a fresh chat (this one was long).
**Soft blobs, stage 1 (built 2026-10-29; stage 2 waits for the author).** sim/shape.js: every organelle's shape is a
closed outline (polygon, counter-clockwise, body frame); room, overlap (edges crossing or one inside the other) and
inside-the-wall are tested on it; weight and light at its centroid (round ones and straight rods: at `at`, as before).
A design inclusion either has its own `outline` ([[x, y], ...] round `at`, in its own frame, x along `angle`; nothing
writes it yet: stage 2) or is round / rod / band as before, built as the offset of its middle line (a band's arc now 24
pieces, was 8) with PARAMS.shape.points 48 corners round a round one, on the curve. **Two changes from the plan, to
tell the author:** (1) points round the outline, not ~12 radii from a centre (12 radii can't draw a long thin rod or a
band); (2) **volume is not "a sphere of the same area"** (that doubles a rod: 3 × 20 µm oil, 678 → 1358 µm³, so old
designs would change): round, rod and band keep their exact capsule volume; any other outline is "the rod with its area
and its thickness" (thickness = the widest circle inside it; V = π·t²·ℓ + 4/3·π·t³, ℓ = (A − π·t²)/(2t); blobVolume,
cached), exact for traced rods and bands (check), a bump adds volume, a dent takes some (a first try, the capsule with
the same area and perimeter, made outward bumps *shrink* it). The nucleus's slots come from that volume. Drawing:
every organelle from its outline (a smooth curve through its edges' middles), stores fill along it, the nucleus's
chromatin along its middle line, the arrange contours just outside it; tapping the nucleus tests its outline. Seen in
the page next to the old version: the same pictures. Check 28l2.
**Soft blobs, stage 2 (built 2026-10-29, author: "yes, go").** The arranging tools work on outlines (sandbox/mould.js,
pure geometry; check 28l3). An organelle becomes its own `outline` (points evened out along its edge, 48-120) the first
time a tool reshapes it; untouched ones stay round / rod / band. **Drag a spot of the selected one's edge**: that point
follows the finger, its neighbours less (a Gaussian along the edge, half its size wide), so it bulges or dents; refused
if the edge would cross itself or get thinner than 0.4 µm; past the wall it flattens on it; its volume changes. **Pinch**:
the same shape, bigger or smaller (the statolith: its radius). **Move it into the wall**: the points that touch flatten
along it, the rest bulge from its centroid until its volume is back (within 0.3%); its middle can't go past ~half its
thickness from the wall. **Moved off the wall it keeps its moulded shape** (was: round again; clay rather than
rubber, author agreed 2026-10-29: "clay like is fine"). **A smaller cell** flattens what sticks out against the wall, volume kept.
**Squish to fit**: overlapping ones are pushed apart; then the points of one inside another go onto the other's edge
(and where a corner pokes in between its points, that edge is pushed out), each swelling elsewhere to keep its volume;
out of the wall: eased back in, then flattened against it; at most 1 s. Packing has a real limit: a flattened
organelle needs *more* cross-section for the same volume, so a cell much over ~35% full can stay red. Mirror copies
reflect an outline (and now a band's bend, which they didn't before). The nucleus's chromatin spreads from its widest
inside spot to its outline. Not done: the Edit sliders (Size, Length, Turn in the Build panel) rebuild a moulded one
round from its template; the ghost and nudge for new parts still place round / rod shapes.
**Easier arranging (author, 2026-10-29: "denting and pushing a wall is a bit finicky, undo buttons needed… a button to
deselect, selecting other organelle while one is selected should not work… an autofit option").** Buttons over the
tank, under the top bar: ↶ Undo, ↷ Redo, 🫧 Fit, ✕ Deselect (Deselect left the panel). **While one is selected the
finger works on it alone**: its edge band (16 px out, up to 45% of its thickness in) drags a spot, inside it moves it,
anywhere else nothing (no other selection, no wall, no rim part; Deselect first); a second finger still pinches it.
Drags follow **how far the finger moves**, not where it is (the spot and the wall no longer jump to the fingertip);
hit zones are fingertip size (16 px). Undo while arranging first drops a change not yet kept (red), then steps the
design's history and refreshes the view (the panel's Undo does the same). **Fit** (= Squish to fit, any time,
lit while something is red): organelles right on top of each other now come apart too (pushed by how far they overlap
along the push when their corners can't tell). Known: a cell over ~40% full can stay red with one squeezed below its
volume; Undo brings it back.
**Edge reshaping dropped; one finger pans (author, 2026-10-29: "the edge reshape is not allowing me [to grab]… maybe
scrap it"; the plastid "easily can get a weird shape").** While arranging: nothing selected, one finger slides the view
(the X / Y sliders follow) and a tap (no slide) on an organelle selects it; the wall and rim parts still drag. One
selected: on it (or a fingertip from it) the finger moves it, elsewhere it pans; a second finger pinches its size.
Shapes now change only by pressing into the wall, pinching and Fit. dragSpot stays in mould.js (check 28l3), unused.
Then (author, 2026-10-29): 🗑 **Remove** over the tank while arranging (the selected organelle, cables unplugged, undoable);
conditions offer **between / outside** again (author: "I miss the range option"); the buoyancy chamber's template had
no rule slot (no card): fixed, old designs get one on load. **The chamber was too weak, so light is now 500 kg/m³** (author
agreed, 2026-10-29; was 900): at 900 a r 10 cell with a nucleus, a plastid and a half-full starch store still sank with a
chamber of 9% of its volume (r 4.5, a fifth of the picture); at 500 that one floats. The holding cost per µm³ is
unchanged (PARAMS.chamber.holdLight 0.5 / holdHeavy 0.3 pJ/s per µm³ held fully, in proportion on the way; replaces
hold per kg/m³); rate 25 kg/m³ per s (neutral to light ~21 s). Check 14: the r 6.5 chamber in r 10 rises 23 µm/s (was 1.1).
**Several sensors in one condition (built 2026-10-29; author: "multiple choices instead of doing one at the time", chose
an ANY / ALL toggle).** A condition line has ＋ sensor: more sensors join it (one of the same kind first) and an **ANY of
them / ALL of them** button. Same-kind sensors share the line's value; another kind (an eyespot with a statolith) gets
its own slider in the line, with the same above / below / between / outside. In the design: `also: [{ sensor, min, max
}]` and `all: true` on the condition (sim/build.js resolveControl, sim/sense.js ruleState sets ctl.ok, which the cards'
live green reads); a compare (more / less than) keeps one sensor. Sentences read "any of ● A, ● B below 10% …" (mixed
kinds: "(● A … or ● B …)"); cables run from every sensor; removing a sensor takes it out of the condition (the next one
takes the first place). No extra slots (sensors already take theirs). Check 28r.
**Desktop layout and the new wiring board: mock-up agreed (author, 2026-10-29: "looks great… we are done with the
mockup").** design/desk-mockup.html (also at https://claude.ai/artifact/T9fscqviXLoQw6j3VJBAJ6, private to the author;
a standalone page with pretend readings, not the game). Research behind it: FF XII gambits / Gladiabots (ordered "if → do"
cards), Factorio deciders (Anything / Everything = our ANY / ALL), Pigments / HALion (colour-coded drag to assign, drop
spots light green), a user test where blocks beat node graphs (keep the cards as the core, cables only picture them),
SBGN (arrow = activates, bar = inhibits: our GO / STOP). What it has: three windows (Tank · Cell · Nucleus) with drag
handles between them (smallest widths 220 / 300 / 540 px; dragged well past it a window folds to a strip; double-click:
usual sizes; remembered per browser), a – button to fold each; each window rearranges by its own width (container
queries: part buttons 3-6 a row, a compact nucleus without sensor graphs); the Cell window's sections each with a hue and
a spine (Body teal, Add a part amber with small pictures, On this body coral, Arrange blue); a help line along the
bottom (what the thing under the pointer does); the nucleus board: sensor cards with a day trace, built-ins not wired in
a dimmed tray, one rule card per acting part with a state pill (ON / FLOAT / RESTING), conditions showing their sensors'
traces with the threshold and the band where they hold, lit green while they hold, a "today" strip per card, cards fold
to a sentence (Fold all / Open all), the rules column ~390 px; cables: Pathway (each sensor its own lane, branches at
right angles, arrow or bar) or Cables (synth plugs); Traces on / off; drag a sensor onto a rule or tap then a green spot;
"nucleus full" refused; a day slider; dark and light themes (☀ / ☾). Phone: windows stack, no handles. **Next: build it
into the sandbox** (desktop layout first: done, stage 1 below; **next, stage 2: the wiring board**).
**Phone layout, vertical (built 2026-11-01; author: "the mobile layout should have the tabs organized vertically to
take advantage of the screen aspect ratio of phones"; Claude's recommendation, both):** (1) the tank's tools are a
46 px column down its left edge, beside the canvas (nothing drawn under it): ▶, speed (one button stepping 0.1× → 20×),
↺, ⚡, 📈, ↗, ⓘ, −, +, and **⋯ More** (a pop-out: Step, camera, Gravity, Light, Calm, Day, turn); it hides while
arranging. (2) the panel is four **sections with vertical tabs** down its left edge, one shown at a time: **Body**
(teal), **Add** (amber), **Parts** (coral: Delete all, Arrange, the nucleus, the parts list), **Tank** (blue: cells, Test
a day, saved designs, Claude, Copy / Paste, JSON); Undo / Redo and the message line (#buildErr) are pinned above; the
open tab is remembered; tapping a part in the tank opens Parts, picking or ✎ editing a part opens Add. On a computer the
same sections stack in one column as before (headings in their hues). Code: sandbox/index.html (.sec, #tabs, #barMore),
main.js showSection. The canvas follows its own size (ResizeObserver).
**Desktop layout, stage 1 (built 2026-11-01; the agreed mock-up's windows; the wiring board is stage 2).** Over 1100 px:
a header (TinyGod · the toolbar, moved there by JS · a clock: time, energy, depth), **three windows Tank · Cell ·
Nucleus** with drag handles between them (smallest 220 / 300 / 540 px; dragged ~90 px past it a window folds to a 40 px
strip with its name standing up, tap it to open; – folds too; double-click a handle: usual sizes 420 / 380 / rest;
sizes and folds remembered, localStorage tinygod.windows), and a **help line** along the bottom (the tooltip of what is
under the pointer). The Cell window holds the panel's sections, each with its hue's spine; at 640 px or wider (container
query) they sit in two columns (Body + Add | Parts + Tank). The Nucleus window holds today's wiring view, docked and
always open while the window is (🧬 Open the nucleus or tapping the nucleus unfolds it). 761-1100 px: the layout as
before (panel on the right, the wiring view over the lower tank). The frames are wrappers (#top, #cols, .win, .split,
#help) that are display: contents below 1100 px. Not yet (stage 2): the new wiring board, part buttons with pictures,
the light theme.
**Wiring still unclear (author, 2026-11-01: "doesn't feel intuitive… make it immediate and visually intuitive"; also
"the mockup was much prettier").** Claude's diagnosis: a rule lives in three places (card, nucleus box, cables);
numbers without seeing their effect; programmer's words (GO / STOP / ANY / ALL / slots); sensor and part never meet on
the cell; no picture of the result. **Rules mock-up** to try (design/wiring-mockup.html, also
https://claude.ai/artifact/BQdUxXRNU3cniipnTf32Ex, private, pretend readings): one sentence per moving part ("The tail
beats when ● Eyespot sees more than 5% sun (dim), unless ● Energy is less than 25% (low), at full speed"), every
coloured word tappable, "and / or" a tappable word, "unless" for STOP; an editor with the sensor's named zones (light
scale stretched at the dim end), the reading now, and today's trace at this depth lit where it counts; a **map of when
it runs** per card (time across, depth down, shaded where it runs, the cell's now as a dot); 🔗 Wire: tap a sensor on the
cell, then a part; the focused card's links drawn on the cell; the nucleus as a row of slots. Waiting for the author's
verdict (if it is clear, or if the problem is something else) before building anything in the sandbox.
**One range, inside or outside (author, 2026-11-01: "feels like an improvement, i see the vision… isn't it redundant to have below, above and between"):** a condition is one range with two ends on the sensor's scale and an inside / outside switch; an end dragged to the scale's end makes it one-sided, and the sentence still reads "more than 5% sun" / "less than 25%" / "between 5 and 25% sun (dim)" / "not between…"; tapping a zone name (dark, dim…) takes that zone as the range. Comparing two sensors stays a separate choice; "unless" stays (stop if). Built in the rules mock-up; the game already stores min / max / not, so no simulation change.
**Rules as sentences, stage A (built 2026-11-01; author: "lets do it!").** The rule cards (in the parts list and the Nucleus board) are now the mock-up's sentences: "Runs when ● Eyespot (top) sees more than 15% sun (dim) and …, unless ● Starch is less than 30% (low), at full speed." (chamber: Floats when… / Sinks when…; nucleus: Rests when…). Every coloured word opens an editor under the sentence: the sensor (or several: any / all of them), inside the range / outside it / than another sensor (more / less), the range on the sensor's own scale with named zones (drag its ends, tap a zone's name), the reading now (orange needle), and its day lit where it counts (light: at the cell's depth as it faces now; energy, stores, plastid health, nutrients: the journal's last day). "and" between two conditions is tappable: "or" starts a new group (a slot; refused when the nucleus is full). "+ and…", "+ unless…", the speed words open the beat-speed editor; copy / paste rule kept. Words lit green while they hold, red while an unless stops it; a state pill per card (RUNNING, STOPPED, FLOAT, SINK, RESTING…). **The cable view is gone:** the Nucleus window (phone: the overlay) is now the board: its slots, then every part's card. Code: sandbox/main.js, "rules as sentences" (KINDS: zones, verbs, words) and "the rule card" / "the editor" / "the Nucleus board". **Next, stage B:** the "when it runs" map per card (time × depth) and 🔗 Wire (tap a sensor on the cell, then a part); then the part buttons with small pictures (author: "don't forget").
**Surviving the night: measured, and the budget shown (author, 2026-11-01: "feels like it lacks options. still have trouble surviving the night").** Measured (a still 24 µm cell, 2 days): the options are there, the sizes are the trouble. Plastid 2.7% of the cell: starves; 5-10%: earns its day; the night needs starch ~6% of the cell full, or **resting** (with rest a 5% plastid and a 3.7% store live). Depth hardly matters for a still cell between 100 and 1,500 µm (the stores fill by mid-morning; the rest is wasted); the bottom ~400 µm (≤ ~6% light) kills even a resting cell, so a cell there must climb or float. Size buys nothing (30 and 40 µm cells with the same proportions live exactly as 24 µm ones): step 1 should give size and the surface their reasons. A plastid a third of the cell's width is only ~4% of its volume (cubes), which the game never said. **Built:** a budget line pinned above the panel (#budgetLine): "⚖ At 400 µm a day earns 1.4× its upkeep (2.0× resting at night) · stores carry 78% of a night (196% resting)" (green / yellow / red; judged at the selected cell's depth; an estimate from the design: plastids over a day with bright-light damage at balance, upkeep, full stores and half the pool; swimming not counted; matched the simulation); the Size readout of inside parts adds "· 11% of the cell" and for a store "· ~92% of a night"; new plastids start at 50% thick (~11%), energy stores at 40% (~5%).
**or / and / but not when (author, 2026-11-01: "this or that, this and that, this and not for that").** Every joining word in a rule's sentence is one tap that cycles: between conditions **and → or → but not when → and** ("or" starts a new group, a slot; "but not when B" is B turned inside out, stored as an "and" with not: true, so it works for chambers too); inside a condition of several sensors **or → and → but not when** (the last sensor becomes its own condition, inside out); in an unless list only or / and.
**Claude's second species, Bathyscapha (author's challenge, 2026-11-01: "survives day and full night, but it starts at the bottom"; designs/bathyscapha.json, in From Claude).** No flagella: a rod cell (radius 10, length 34; 20 × 54 µm) with, front to back, a buoyancy chamber 15% of the cell, a plastid 9%, a starch granule 4%, the nucleus; an eyespot at the front (180°). FLOAT when it sees less than 25% sun, SINK when more than 50%, REST when less than 3%. From the floor (any way up: it rights itself, the float in front) it rises in the morning, hovers ~1 mm by day (light ~25%: safe for its plastid), floats up at dusk and rests at the top; 3 days, never starving, pool never below 30%, starch ~54% at dawn. **What designing it taught:** (1) round organelles waste most of a round cell: a chamber and a plastid of ~10% each don't fit beside each other in a round cell of any size (volume fractions are scale-free); a rod cell with them in a row does; (2) the chamber has to carry the full starch store: at 10% the cell sank back to the floor each evening once its starch was full, at 15% it doesn't; (3) resting at night halves the store needed. Its parts have no build record (placed by hand), so Edit can't resize them; Arrange can. The author: "very nice, but at night it stays on the surface exposed to predators" (a cost step 1's grazers should bring).
**Claude's third species, Noctilla (author's challenge, 2026-11-01: "now do a swimmer, no buoyancy chamber allowed"; designs/noctilla.json, in From Claude; built from Build-panel templates, so it edits).** Round, r 10; a 48 µm wave tail at the FRONT set to Pull (a puller); three eyespots (front, left, right, 180° each); two plastids (sides, 3.6% each), an oil store at the front (5%), the nucleus at the back. Tail runs when ALL eyespots see less than 25% sun; rests when ALL see less than 1%. From the floor (any way up): 3 days, never starving, pool ≥ 30%; by day ~950 µm, at dusk it follows the dimming light up to ~300 µm, then rests and sinks to ~1.3 mm by dawn (off the surface at night). **What designing it taught:** (1) a pusher sinks front-down (the tail drags the back up: the shuttlecock again) and on the floor lies front-down, pushing itself into the floor; a puller sinks front-up and climbs off the floor; (2) on the floor the cell lies on its side and one eyespot looks sideways (only the scattered 20%): three eyespots on one condition (ANY / ALL) always have one looking up; (3) **every condition's hysteresis is 0.03 in reading units, so a threshold near 0 ("more than 2%") can't switch on in dim water** (it needs 5%): ranges starting at 0 work, small thresholds don't; worth fixing (a hysteresis relative to the threshold) or showing; (4) the author suggested a statolith (two tails steered by it, like their legged cell) as the other route; the puller made it unnecessary. **Vesperella deleted** (author): the game drops saved designs named Vesperella… on load (the preset went on 2026-10-28).
**Hysteresis fixed (author: "yeah u can fix").** sim/sense.js holds(): the margin at each end of a range is PARAMS.sensor.hysteresis (0.03) but at most hysteresisShare (0.3) of the room beyond that end and of the range's width, so "more than 2% sun" switches at ~2.6%, not 5%. Checks pass; Noctilla and Bathyscapha still never starve.
**Claude's fourth species, Caecella (author's challenge, 2026-11-01: "make a species but u cant use the eyespot"; designs/caecella.json).** Noctilla's puller body without eyespots, oil store 8%. Tail runs while Plastid health is more than 90% (climbs until the light starts to hurt, rides just below it all day); rests while Energy is below 35% AND Oil is more than 85% (the oil emptying through the night is a built clock: rests and sinks for most of the night, wakes ~4:30 and swims up before dawn). From the floor: 0 s starving three ways up, 35 s once facing down. Fragile (clock at 80%: starves). **What it taught:** (1) without light sensing a cell can't tell night from deep water: resting in the dark from ~1.2 mm it never woke (resting earns only 40%, and it kept sinking): **the rest trap**; (2) oil burns at 1/600 of the store a second, slower than a swimming cell spends: a swimmer starved with 3/4 of its oil left (a bigger store burns faster); the budget line doesn't show this limit; (3) energy (≈80% earning, 100% full, 30% losing) and plastid health (too bright) are usable senses.
**Budget warnings (author, 2026-11-01: "add point 4").** Under the budget line, in orange: (1) the stores' supply: what they can give a second (starch 1/150 of a full store a second, oil 1/600) against what a night costs, resting if the design has a rest rule ("at night its stores can give only X pJ/s, less than it spends even resting"), or, with flagella, swimming ("swimming at night it spends Y, more than its stores can give"); (2) with a rest rule, the rest trap: "below ~1650 µm its plastids earn less than its upkeep even at noon: resting there, its energy can't rise to wake it" (plastids work while resting, at 40%, as does upkeep: it wakes by earning only where noon income beats upkeep). Oil's slow burn is kept as a trade-off (dense, light, slow), now shown. Warnings are one short line each, the explanation in their tooltip.
**Claude's fifth species, Saltella (author, 2026-11-01: "make another species, surprise me"; designs/saltella.json).** A
jumper: no tail, no chamber; the spring (an escape with no job yet) used to travel. Round, r 10; two springs at the
back, mirror copies (one alone curves each jump ~26° and turned the cell over in a few hops; the pair cancels); a 60 µm
spine in front; three eyespots; two plastids 4.3% each, starch 5% at the back. Springs fire when ALL eyespots see less
than 15% AND ANY sees more than 1.5%; rests when all see less than 1%. It sinks slowly and hops 200-400 µm up whenever
the light gets too dim, ~10 jumps a day; at dusk it chases the light to the top, then rests and sinks to ~1.6 mm. From
the floor: 3 days never starving (starts from level to front-up); front pointing below level on the floor: stuck,
starves (jumps only slide it). **What it taught:** (1) springs at the back drag like a shuttlecock's feathers and
tipped it front-down even with all the weight behind (starch at −6 µm); the front spine fixed it (Vesperella's lesson
again); (2) on the floor jumps don't turn the cell at all (a one-sided "righting kick" did nothing), so a jumper must
land front-up; (3) the burst organ fires while resting (only flagella stop); (4) a rule with a mirrored pair, three
eyes and rest fills the 8 slots exactly (a righting kick needed 9-10).
**16 brain slots (author, 2026-11-01: "increase the starter brain slots, so creativity is not constrained").** The
nucleus keeps its size (r 4.3 µm, no more room taken); a slot is smaller: PARAMS.brain.slotArea 3.6 µm² (was 7: 8
slots). Check 28p's too-small nucleus is now r 2 (3 slots). Bigger or smaller nuclei by progress stay for later.
**Claude's sixth species, Trochilla (the author's idea, 2026-11-01: "a species surrounded by oars or tails, with a
statolith that it uses to maneuver"; designs/trochilla.json).** Round, r 10; four 40 µm flexible oars in a plus; two
small statoliths at right angles (facing front and left: one alone can't tell left from right); four eyespots on the
diagonals; 11 of 16 slots. **Each oar rows only while it points within ~80° of down** (one statolith condition per oar:
the back oar while "Statolith 0°" reads above 0.6, the front below 0.4, the sides on "Statolith 90°"), so the oars
underneath always push it up: it has no right way up and climbs from the floor lying any way (Saltella can't). Plus
the light: row while no eyespot sees more than 25% and one sees more than 1.5%; rest below 1%. **Surprise: it
cartwheels** (~20°/s): each stroke twists the body, and the job passes oar to oar. Measured: climbs ~9.5 µm/s from any
start angle; zones of ±45° (one oar at a time) climbed half as fast, and longer oars slower (60 µm: 2 µm/s, 80: 1);
stopping at 15% sun it rode too deep (starch never past 65%), at 35% it spent nights near the surface. Its day: rolls up
at dawn, rides 700-900 µm, follows dusk to ~400 µm, rests and sinks to ~1.7 mm. 3 days from the floor at 0/45/90/180/
270°: never starving. Seen in the page: the rule sentence is long (four eyespots named twice): the case for naming a
group of sensors ("any eyespot").
**Sensor groups in words; numbers hidden (author, 2026-11-01).** A condition naming EVERY sensor of one kind on the
cell reads as the group: "every ●●●● eyespot sees less than 25% sun" (all) / "any ●●●● eyespot sees…" (any), the
sensors' colour dots before the word; tapping "every / any" switches it (data-groupq), the group word opens the editor,
where each sensor is still listed. Nouns: eyespot, statolith, feeler, nutrient sensor (GROUP_NOUN; built-in readings are
single). A subset still lists its sensors. Trochilla's oar cards: 6 lines to 3 on a phone. **The numbers box starts
hidden on every screen** (was shown on computers; author: "remove that text box from the tank view"); ⓘ still opens it,
as it holds the trouble log.
**The mock-up's last pieces (built 2026-11-01; author: "better do this now").** (1) **Part buttons with small pictures** (sandbox/main.js PART_ICONS, partIcon), in the colour each part is drawn in the tank, in a grid; four rows: Flagella, On the outside (spine, spring, pad), Inside the cell, Sensors. (2) **The map of when it runs** under every rule card: time across (night darker), depth down, coloured where the rule makes the part act (its colour; a chamber pale FLOAT / deep blue SINK; resting pale blue), the selected cell as a dot; a guess from the rule: light at that hour and depth as each eyespot has faced the light lately (journal.js keeps a ~1 min running mean, j.face; none yet: facing up), energy and stores as at that hour over the last day, the rest as now; redrawn every 4 s and live while a range is dragged (sandbox/main.js mapReader, ruleAt, drawRunMap). (3) **Links on the cell**: the card last tapped or opened has its sensors joined to its part by dashed lines in the sensors' colours (red for unless) on the selected cell (drawRuleLinks); **tapping a sensor on the cell while a condition is open puts it in the condition**. A separate 🔗 Wire mode was not built (Claude: filler now that the sentences do it; the author asked).
**Queue:** the author's priority is that building a cell and wiring it are intuitive (2026-10-28). Then, from the
research notes: challenges with stars (Claude's top pick), share a design as a link, dragging modules into the nucleus. Not wanted now: memory switch, light-change sensor
(both removed or declined). For step 1 and later: division (trigger to discuss), glass wall needing silica, coccolith
plates (Emiliania huxleyi), grazing, peduncle (latch and drain another cell; was offered for now, not picked yet), pads
that sense and attract, progress as upgrades for the next design (no mutations), moving water, seasons, tips while
building. Open: sap and oil (above); cables costing upkeep.

**Working with the author (most important):** plan first and wait for an explicit go; one question at a time;
recommend; plain words; phone-first UI; give tools, not finished builds (except when asked, as with Vesperella);
gameplay balance first, biology gives the shape; commit after each finished step (noreply address).

**Built (the log starts here):** sinking (Stokes, size, density, shape), joints, motors (wave tails, flexible oar, stiff flap), latched
springs, extending parts (ejectisome), a **burst organ** for escapes (~200 µm), pumped sap vacuoles, cells touching,
kin and mucus pads, chains (hidden cap 32), **light from above** fading with depth with a **10-minute day/night**,
sensors (eyespot with cone width; touch and proximity feeling other species or anything incl. walls) and the
**built-in energy level**, **wiring** (each part: conditions, each a reading inside or outside a range, ANDed in groups joined by OR),
**metabolism v0** (energy only: plastids earn by light; upkeep; starch and oil fill and burn automatically and change
buoyancy; starving stops motors). Viewer: one-tap toolbar, Build panel (body shape, parts by category, where / tilt /
inside / size / feels, edit in place, live rewiring), budget panel, phone layout with pinch zoom.
**Building tools** (author asked, 2026-10-23): a **ghost** (the part drawn dashed on the cell while picking and
dragging sliders, red with "won't fit" when it would not build; nothing simulated; tapping the lit part hides it);
**⇅ Flip** while placing (the part mirrored about its own line: it beats or kicks the other way); **⇆ / ⇅ on each
part's row** add a mirror copy across the left-right or top-bottom line (an independent part, still editable; exact
reflection: positions, angles, and every motor's swing and spring's rest negated, sandbox/parts.js `mirrorGroup`;
a mirrored pair of oars swims straight, the check proves a copy swims as the exact mirror image); **↶ Undo / ↷ Redo**
(the last 50 design changes; undoing only wiring rewires the tank without a reset) and **🗑 Delete all** (keeps the
body; undoable, so no confirm). **Length** slider (author asked, 2026-10-24) for the wave tail (16-96 µm, more 8 µm
pieces), flexible oar (10-100 µm, both pieces in proportion), stiff flap (10-100) and burst organ (10-40 µm, more
pieces); the ghost beats like the real part (from the start of its stroke, the calm rhythm), so Flip shows in it.
**The latched spring part was removed** from the Build panel and presets (author, 2026-10-24: "it looks like it has no
utility"; it swung 150° through the body, spun the cell, hopped ~10 µm and stayed bent). The physics (a latched
springy hinge) stays: the no-coasting and one-flick checks use it, and the Release button still frees one in an old
design. The burst organ and ejectisome are the escape parts (Build heading "Escapes").
**More puzzle pieces (author asked, 2026-10-24: "more sensors, more physical apparatuses, more combinations"):**
- **Statolith** (sensor, placed inside like a droplet: takes room, a heavy grain): reads 1 while its direction ("Faces",
  0° = the front) points up, 0 down, 0.5 level or with gravity off; the grain is drawn on the chamber's lower wall.
- **Timer** (replaces the proposed clock; author: a dial "doesn't seem very biological... a bit weak and automatic"):
  counts from the moment its **trigger** (a rule, wired like a part's) comes true: 0 then, 1 after its span (1 s to one
  day), 1 before it ever started; drawn as a granule that glows on starting and fades. Reset by an eyespot at dawn it
  is a circadian clock (real clocks are entrained by dawn; a cell kept too deep loses track of time); by touch, a
  "for a while after" switch. Seasons would need day length to change (step 1, from MONAD).
- **Gas vesicles** (inclusion): very light; **Strength** sets the crush depth, from 900 µm down (just below where new
  cells start) to the floor; stronger lift less (density 150-600 kg/m³, round numbers). Crushed for good (grey dashes).
- **Nutrient layer and sensor**: a fixed nutricline (poor above, rich below the tank's middle; sim/nutrient.js), drawn
  as a faint tan haze, read by a surface sensor. Stands in for step 1's nutrients so night descent has a purpose.
- Osmotic pressure: real (stretch-sensitive channels) but flat in open water; for an estuary water type in step 1.
- **The patch view** ("🎛 Wiring view" under On this body; author chose the modular-synth idea): sensors with live
  readings on the left, each part's rule as boxes (a box = conditions that all hold, AND; several boxes = OR) and
  the parts on the right; cables carry a range label; **tap a sensor, then a box or a part** to patch, tap a label to
  edit (range, is / is not, unplug). Cables, boxes and parts light up live; a part shows ON/OFF (timers: waiting,
  counting, time up). Opens over the panel on a phone and over the lower tank on a computer (the camera keeps the cell
  above it). The compact list under each part stays (sentences, icons, "is / is not", range ends named).

**v0 pass tests (below):** 1, physics honest: **passed** (checks). 2, fun and depth: **for the author to judge**
(candidate ways to hold a depth: eyespot-wired tail, buoyancy, starch sinking at dusk, burst organ, chains;
candidate surprises: a climbing swimmer needs an oil droplet to stay pointed up, and a narrow tank's wall had been
faking it; the flexible oar's stiffness sweet spot; longer ribbons throw disproportionately farther). 3, cheap:
**failed** (~170-520 ms per simulated minute per cell vs < 1 ms); plan for step 1: measure each design's movement
once in full physics and let the ecology reuse it (to decide).

**Claude's species, Vesperella** (author's challenge, 2026-10-24; preset "Vesperella
(Claude's species)", built only from Build-panel parts so it edits): a daily migrator, r 9 µm, wave tail 48 µm at
the back, a wide eyespot (180°) at the front, two plastids (top and bottom), a starch granule behind and strong gas
vesicles in front (on the axis, keeping it upright), a 60 µm protein spine in front. Rule: tail runs when the eyespot
reads 0.05-1 (any light) AND energy 0.2-1. Day: rests just under the surface, starch fills; dusk: tail stops, the
starch carries it down (~600 µm by dawn), burned overnight; first light: climbs back. Steady over 3 days in Node and
seen in the page. **What designing it taught (good candidate surprises for test 2):** (1) **the shuttlecock**: a
cell heavier than water with a long tail behind tips over as it sinks (the tail's drag lifts it), front down, so its
eyespot never sees dawn; a float in front was not enough; a **spine in front balancing the tail's drag** fixed it.
(2) A pusher is stable in whatever direction it swims; only gravity turns it up (gyrotaxis). (3) The energy budget
is tight: plastids ~8% of the body barely pay for a night of starch; a bigger body costs as much more as it earns.
(4) A statolith-driven side tail as a righting reflex overshot and spun the cell (needs damping or a narrower
range). (5) A rule like "eyespot below 0.6" is also true in the dark: the tail ran all night until the rule asked
for some light.

**Built 2026-10-24 (author: "implement all those with the exception of memory, the nucleus brain and step 1"):**
- **Gas vesicles wear out** (half their lift in about a sandbox day) and are **rebuilt automatically from the energy
  pool** while it is above burnBelow (400 pJ per µm³; the budget shows it): a fed cell keeps floating, a starving one
  slowly sinks; worn vesicles are drawn as fewer bubbles. (Not leaking: vesicle walls pass gas freely; real lift is
  lost by collapse and by dilution and turnover.) With metabolism off they neither wear nor cost.
- **One "Vacuole" part with a Content choice** (Starch · Oil · Sap · Gas) and a one-line tip; Strength appears for
  gas. Plastid and statolith stay separate parts. Old designs' separate templates still edit.
- **Stores drawn as containers** filling from the bottom (starch cream, oil yellow); a sap vacuole pale while lighter
  than seawater, deep blue while heavier.
- **Compare is a kind of condition**, not a part (author: "it shouldn't be a sensor but something inherent... closer
  to logic functions"; first built as a placed Compare module, then turned into a condition the same day): a
  condition is either "A **is** in a range" or "A **is more than** B" (by PARAMS.sensor.compareMargin, 0.05, so near
  ties don't flicker; "is not" flips it). In the design: { sensor: A, vs: B }. In the list: an "in range / more than…"
  button and a second sensor menu; in the patch view the second sensor's cable is dashed, the label reads "> 👁 B°".
  Two eyespots on opposite sides and "side tail runs when the right eyespot is more than the left" = turning toward the
  light, built not given.
- **Light changing removed** (built, merged into the eyespot, then removed the same day; author: "it does nothing or
  is kinda redundant"; Claude agreed: dusk and climbing are covered by brightness ranges and the dawn-reset timer, and
  a reading about change was the hardest to understand). Easy to bring back if a build needs it (photoreceptor
  adaptation: the light against a ~10 s running average, relative, Weber-like).
**Build queue:** **the nucleus** (see Notes to carry: the box is the nucleus; every module inside it, cables only
inside; tapping it opens the patch view), after the author tries the sandbox. Not wanted for now: the memory switch
(author: "still not convinced").

**Built 2026-10-24 from Claude's debrief after designing Vesperella** (author: "add day graph, cause of death and all
other suggestions"):
- **Day graph** (📈 Graph, on by default): a strip along the bottom of the tank with the selected cell's last day:
  depth (white, surface at the top), energy (yellow), starch, oil, float (blue), night shaded, serious moments as red
  ticks and the latest one written out. sandbox/journal.js samples every cell once a sim second (two days kept).
- **Trouble log** ("what happened", in the ⓘ panel; nothing dies yet, so it records the moments that explain a fate):
  ran out of energy (motors stopped) and recovered, reached the floor / the surface, tipped over while sinking (front
  down), at dawn its eyespot faced away from the light, gas vesicles crushed (depth), starch / oil used up, dawn, dusk.
- **⏩ Test a day**: runs a copy of the selected cell (its design, place, time of day, energy share) a day ahead in
  slices, and shows the forecast in the graph ("✕ Close forecast" returns to the last day). Caught a real case: a
  Vesperella with a longer tail runs out of energy at 03:23.
- **↗ Forces**: weight minus buoyancy (red down: sinks; blue up: floats, in pN), the way it moves (green, µm/s), and
  which way gravity turns it about its centre (orange arc; the dashed arc is the turn it actually makes).
- **Nights left** on the clock line: pool plus stores against the upkeep of a night (e.g. "80% · 0.6 nights").
- **Rebuilds keep the time and the tank**: an edit no longer resets to dawn; other cells stay as they are, this
  design's copies are rebuilt where they were, and each keeps its energy share, its stores' and floats' fill and its
  journal. (Reset still starts again at dawn.)
- **Organelles nudge into room**: when a vacuole or plastid doesn't fit where asked, the ghost shows the nearest spot
  that does (round the body, then nearer the centre) and Add puts it there; if none, "no free spot big enough".
- **Gradual wiring**: a motor's beat speed can follow a reading (stopped at the low end, full at the high end, in
  proportion between: joint.speed { sensor, min, max }), set under the part; the patch view shows it.
- **Pull** (wave tail): the wave runs from the tip toward the body, so the tail pulls the cell after it (like the
  hairy flagella of some flagellates); measured the exact mirror of pushing (49.2 µm/s).
- **Gas vesicles are rebuilt whenever the pool holds 10%** (was: above the 30% where stores burn, so on a starch night
  they quietly wore out): a fed night keeps the float; a starving cell still loses it. Vesperella still migrates.
- **Saving designs** (💾 Save, in this browser's storage, survives a reload): a list to load a saved design in place of
  the selected cell (the tank goes on), ✕ to delete; saved designs are also in the Add-cell menu, as their own species,
  to test side by side.
- **📤 Send to Claude** (author asked, 2026-10-24): POSTs the design to the sandbox server, which writes
  designs/<name>.json in the project (JSON only, at most 256 KB, a file name from letters and digits only) so Claude can
  read the author's species. Works while the server runs (home Wi-Fi). **When the author says they sent one, look in
  designs/.**
- **📥 From Claude**: GET /designs lists the designs Claude wrote in designs/ (marked "from": "Claude", with a note);
  the button puts them in the author's saved designs (same name replaced). To hand the author a design, write
  designs/<name>.json as { name, from: "Claude", note, design } and tell them to tap the button.
- **The author's legged cell** (designs/my_species_incomplete.json; corrected in my_species_corrected.json, 2026-10-24):
  two flexible oars underneath as legs and a statolith as a righting reflex. Its speed settings could not do it (speed
  only rises with a reading). Working on/off wiring: back leg runs when eyespot 0.1-1 AND statolith 0-0.55, front leg
  when eyespot 0.1-1 AND statolith 0.45-1: rights itself from 30° either way in ~4 s and climbs. Surprises: the BACK
  leg must push when the front tips down (an oar pushes along its length and its beat twists the body); an upward
  eyespot with a 0.5 threshold switched both legs off as soon as the cell tipped.

**Rod-shaped inclusions** (author asked, 2026-10-24: elongated cells waste room with round vacuoles; real chloroplasts
are often bands or plates): a plastid or vacuole (any content) can be a rod with rounded ends, Length its straight part
(0: round), Turn its angle from the body's axis (0: along it). Volume, weight, energy stored, room, overlap (segment to
segment) and fitting inside the wall are the real capsule's; its weight and the light it gets are taken at its centre.
Drawn as rods; stores fill along them; gas clusters spread along; the ghost and the nudge handle them. A statolith stays
round. Measured: in a cell 8 × 56 µm a rod holds 4.8× the biggest round inclusion.

**Store levels and clearer boxes** (author, 2026-10-24: an oar wired to light should stop when starch runs low,
overriding the light; tapping a "when" box seemed to do nothing): the cell's **starch and oil levels** are built-in
readings like the energy level (0 used up, 1 full; offered when the design has such a store; 'starch' / 'oil' in
wiring); putting "starch 0.2-1" in the same box as the light condition is the override (AND). A box tapped on its
own now explains itself (all its cables must hold; a sensor then the box adds one; a sensor then "+ or" adds an OR)
and reads "all of (AND)". The followed camera keeps the cell above the day graph.

**Fixes (author, 2026-10-24):** removing a part unplugs every cable from it (a wired timer or eyespot could not be
removed: the rules left pointing at it broke the rebuild). The sandbox opens with an empty round cell; Vesperella is in
the Add-cell menu and, on a browser's first visit, in its saved designs (to load and edit in place). Bigger flagella
already cost more: upkeep by length (5 pJ/s per µm), the beat itself very little.

**Rule cards, GO / STOP** (author, 2026-10-24: the logic was confusing in both the list and the wiring view): one
card per part, the same under the part in the list and under the wiring view (tap a part, a box or a cable label):
"GO when" groups (all of a group: AND; "OR GO when": another group), "STOP if" (the override: any STOP condition
stops the part whatever the GO groups say; stored as stop: true), each condition a sensor and "above / below /
between / outside" a value (one slider for above / below) or "more / less than" another sensor; lines glow green while
they hold, red while a STOP is stopping. Timers read START when / DON'T START if; burst organs FIRE when / DON'T FIRE
if. BEAT SPEED: always full, or follows a reading, faster as it reads more or less (speed.down). The wiring view draws
the same rule: GO boxes and a red STOP box; tap a sensor then a box. The old "is / is not" and two-handle ranges are
gone from the UI (still read in old designs: not = outside).
**Sun / Shade plastids** (author: simplify colours to "more efficient at depth"): Pigment on the plastid: Sun
(chlorophyll, as before) or Shade (phycobilins: half its top output at 1/5 of the light, a lower top, 2.5× upkeep;
drawn pink-red). Shade earns more below ~1 mm (measured 1800 µm down: 5042 vs 3371 pJ/s), less near the top (7724 vs
11114). No coloured light (a rabbit hole).

**Left in the sandbox (none blocks v0):**
- Wiring stores to the energy level (decided optional).
- Planned, not done: tips while building; more materials (chalk, mucus); a memory switch (author not convinced).
- Ideas from the debrief not built: a "fit it" drag of organelles by finger inside the cell (the nudge stands in).
- **Moving water is for v1** (author, 2026-10-23): the tank is still. The physics decision says "the big water moves
  everything"; a Water switch (shear, gentle eddies) would break chains and pads, make spines sea anchors and gather
  bottom-heavy swimmers into thin layers (gyrotaxis). The one basic left out of v0 on purpose.
- Done since: beating parts are drawn calmly (about 2.5 strokes a second; the physics unchanged; a Calm toggle). The
  body is drawn at its position averaged over the last beat (2026-10-24): it really bounces ~10 µm per stroke 20 times a
  second and frames caught it anywhere (jitter); now it glides at its net speed, as at 0.1x (author: "I like the
  fluidity at 0.1x"); the camera and ghost follow the drawn body. Calm off or slow motion shows the true bounce.
- Flexible oars push mostly along their own length (like a tail): a mirrored pair pointing left and right cancels and
  sinks; pointing down and out (240°/300°) it climbs ~28 µm/s (measured 2026-10-24).

**Next after v0: step 1, the ecology** (roadmap below): growth, death, division, a real water column with light
and nutrients, grazing, the optimiser. Open there: how designs move into MONAD's not-to-scale water; the speed plan;
the types of water; what a match is; how the optimiser searches.

---

## The idea (the author's)

- **The lab:** a species is built like Lego: swimming, buoyancy, storage, armour, chains, pigments, stealing
  chloroplasts (*Dinophysis*), mixotrophy.
- **What matters most:** players design their own **parts**, not presets, and find uses nobody planned, like the
  builds in *Zelda: Tears of the Kingdom*. New **materials** unlock over time.
- **The feel:** Tamagotchi longevity, Spore creativity, evolution. **Later:** multiplayer, species from around the
  world in one shared ocean.
- **The core problem (from living with MONAD):** watching gets stale without ownership. The player owns their
  species and parts, their choices visibly decide its fate, and **the game shows why** ("your plates made it sink
  below the light at night", never just "Population: 0").

## Principles

- **Systemic, not scripted.** A few physical building blocks whose function comes out of the simulation. No
  predefined abilities, no behaviour rules where physics can do the job (e.g. **no chain rule**: chains come from
  pads, meetings and the water pulling them apart).
- **Gameplay balance first; biology gives the shape** (author, 2026-10-23: "more important to be balanced for
  gameplay... not go into scientific rabbit holes"). Biology decides what costs what and what trades against what;
  the numbers are round and tuned for play (by playing, later by the optimiser), not researched to precision. Flag
  proposals that drift into rabbit holes.
- **No free lunch.** Every part costs something. Forms balance only when each wins in one kind of water and pays
  in another (MONAD's lesson: every strictly-better form took over until it got a cost).
- **Costs are honest in kind, and shown** (decided, author 2026-10-23; numbers tuned for play, see above). In real cells running parts is nearly free: a cell
  ~20 µm across catches ~200 pW by photosynthesis (~500-700 pg C growing ~1/day), the wave tail spends 0.26 pW
  (~0.1%; flagellar motion is well under 1% of a flagellate's budget, e.g. Raven & Richardson 1984) and a burst
  less than a tenth of a second of income. So parts cost what real ones cost: **materials to build** (nitrogen for
  protein, later silica for glass), **upkeep**, **room**, **weight and drag**, and later **grazing risk**; not their
  running. The sandbox shows each part's share of the budget ("tail: 0.1% of income; its upkeep: 4%") so players
  learn where the cost really is.
- **Time (decided, author 2026-10-23):** in the sandbox a day lasts ~10 minutes at 1x. Every energy flow
  (photosynthesis, upkeep, motors, pumps, store filling and burning) is sped up by the same factor (~144x), so each
  part's share of the budget stays honest; only motion stays in real seconds (made playable).
- **Scale:** the sandbox is almost at real scale (µm, seconds, pW). MONAD's water is not; how designs move into it
  is for later (author, 2026-10-23).
- **What matters is how parts interact** (author, 2026-10-23): with each other (an eyespot wired to a tail, a
  droplet that turns the cell its eyespot looks through, spines that slow a swimmer) and with the environment (light,
  depth, other species, the water's drag). The depth of the game is in these interactions, not in any single part.
- **Start simple, then scale.** Few blocks, few materials, cheap code. Add only what a test or the author asks for.
- **Mechanics first, visuals later.** The sandbox uses plain shapes; a visual identity (probably from MONAD's
  pixel style) comes after the prototype passes.

---

## Physics at plankton scale (decided, 2026-10-21)

Real low-Reynolds-number physics, made playable: keep the laws, scale time and speeds freely so things are
watchable, and show what is invisible.

- **No coasting.** Velocity follows force (overdamped); a cell stops the instant it stops pushing. A spring-burst
  moves it only a short way.
- **Back-and-forth goes nowhere** (Purcell's scallop theorem). A stiff part that opens and closes along the same
  path returns to its start, **however fast or slow each half is** (only the shape sequence counts, not the
  speed). Moving needs a stroke whose shape differs on the way back: a springy part that lags behind the beat
  (Purcell's flexible oar: the lag turns a flap into a small travelling wave, even with an even beat), or several
  joints beating out of step (a wave).
- **Size and shape decide sinking.** Sinking speed grows with size² and density excess (Stokes); spines, chains
  and flat or long shapes slow it. Buoyancy control costs energy.
- **Everything costs energy.**
- **Honest limit of 2D:** the world is a side view, so a rotating helical flagellum (corkscrew) cannot exist.
  Whip-like waves and flexing strokes can.

### How the physics is computed (approach C, author-approved)

A cell is a small 2D body of rigid pieces joined by hinges, placed and angled by the player. Movement uses
**resistive force theory** (the standard shortcut for flagella and cilia): each piece feels drag proportional to
its own velocity, about **twice as strong broadside as end-on** for a thin piece, less different for a thick one.
Each tick, for each connected group (a cell, or a chain of cells linked by pads):

- forces: gravity minus buoyancy at each piece's centre (so mass placement makes torques), motor and spring
  torques at joints, pad springs, soft contact between pieces and with walls;
- solve the balance "all forces and torques add up to zero" for the velocities (unknowns: the group's slide and
  turn, plus one angle per joint); a small linear system, solved with `+ − × ÷` only;
- step positions; substeps if springs are stiff.

The scallop theorem, the flexible oar, sinking by shape and self-righting all **fall out of this**; none is
written as a rule. Known simplification: pieces don't shield each other's drag, so a chain of swimmers is no
faster than one. A cheap shielding correction can be added if chains feel wrong (real *Alexandrium* chains swim
faster than single cells).

---

## The lab: blocks × materials

**Blocks** are shapes and functions; **materials** (unlockable) set density, stiffness, cost and one special
property. The lab grows by adding materials, not new rules.

**Total freedom of placement** (author, 2026-10-23): any number of any block, anywhere: several flagella, springs
or spines on the body, parts on parts, at any point and angle. The design format already allows it; the editor
must too. Costs, not limits, keep designs in check.

**Room inside a cell is a real limit** (author, 2026-10-23): inclusions (droplets, vacuoles) can sit anywhere inside
the body but may not overlap, and together fill at most 90% of it. Space pushes the player to choose carefully.

**Parts need not be always active** (author, 2026-10-23): a flagellum can rest, a spring can wait cocked. The
physics already supports it (a motor can be off and holds its angle; a hinge can start latched until released).
**What switches a part on or off is open, for a future discussion with the author**: sensors (the Sensor block
below) are one proposal, not decided. Until then the sandbox switches parts by hand (Release button).
**First switch built (author asked, 2026-10-23):** a light sensor (eyespot) that motors and latched springs can be
wired to: a motor runs only while it is lit (or only while dark), a latched spring is released the first time it
holds. A stopped motor freezes mid-beat and resumes from there (each motor keeps its own clock). Wiring takes a
**range** of the reading (0-1): e.g. a tail that runs while the light is below 0.8 climbs until the cell has
enough light, then hovers there (the author's idea: stop once near the surface and catching enough light).
**Several conditions per part** (author, 2026-10-23): a part's wiring is a list of conditions (a sensor or the
energy level, and a range), and it runs (or fires) only while **all** of them hold, e.g. a tail that runs while energy
is above 0.3 AND the eyespot reads 0.1-0.8 AND a proximity sensor says no wall is near.
**OR and NOT** (built 2026-10-23, author's go-ahead): a condition can hold while its reading is **outside** its range
(the "inside / outside" button; the bar lights the outside), and "＋ or instead…" starts a new group: the part goes
when every condition of **any one group** holds, e.g. (energy above 0.5 AND eyespot dark) OR touch. In the design: a
condition's `not: true`, and `or: true` on the condition that starts a group (ignored on the first). Hysteresis is
unchanged (NOT flips a condition's held state).
**Touch and proximity sensors** (author asked, 2026-10-23) feel another species by default, or, set to feel
**anything**, any other cell and the tank's walls, floor and surface (a flagellum can be shut off before a wall). By
default they feel another species, not kin: touch on its spot,
proximity rising as a stranger comes within range (a spring wired to touch is an escape trigger). Clock, depth and
tilt switches are still open.

**Navigating at night, without light** (author's question, 2026-10-23; to check with the author, the biologist).
Real cells combine:
1. **Gravity (gravitaxis)**, day and night: *passive* (a bottom-heavy or asymmetric cell turns upright by itself,
   part of how *Chlamydomonas* orients; already in the sandbox, e.g. an oil droplet at the front) or *active* (e.g.
   *Euglena* senses the cytoplasm pressing on mechanosensitive channels). Going up or down is then a matter of
   reversing the response.
2. **An internal clock**: in dinoflagellates such as *Lingulodinium polyedra* migration is clock-driven, starting
   down before dusk and up before dawn even in constant conditions. The clock says *when*, gravity *which way*.
3. **Their own hunger**: in migrators such as *Heterosigma*, nitrogen-starved cells descend at night toward the
   nutrients, replete ones stay up: the cell reads its own state, not the outside gradient.
4. **Chemical gradients (chemotaxis)**: real but weak at water-column scale (gradients over metres are too gentle
   for one cell); more for finding patches than for setting depth.
5. Weaker or uncertain: moonlight, temperature, perhaps pressure (better known in zooplankton).
For the game, as sensor parts wired like the eyespot: a **clock** (needs a day/night cycle), a **hunger sensor**
(reads the cell's own stores; needs step 1's ecology) and a **chemical sensor** (reads local nutrient; needs step
1's nutrient field).
**No abstract gravity sensor** (author, 2026-10-23: "gravity seems more like magic... the light sensor is more
charming"). **Principle: prefer sensors the player can see working** (an eyespot lighting up) over parts that just
"know" something. Night descent can emerge instead: a cell heavier than water with its tail wired to its eyespot
stops swimming in the dark and sinks by its own weight toward the nutrients, and climbs back at dawn (its droplet
keeping it pointed up). If gravity sensing is ever needed, make it visible and physical: a dense grain loose in a
chamber that rolls to the lower wall (statolith-like; e.g. the mineral grains of the ciliate *Loxodes*).

**Reserves and vacuoles change (open design, author 2026-10-23).** In the sandbox an oil droplet is a fixed float;
in real cells stores fill and empty: oil (light, compact, slow; builds up when light is plenty and nutrients short,
burned in long hunger), starch or chrysolaminarin (heavy, quick; filled by day, burned at night), the sap vacuole
(nitrate stock by luxury uptake; ion swaps for buoyancy cost energy), gas vesicles (built slowly, crushed too deep).
Rules to give them: stores fill from a budget (an energy pool with photosynthesis income and the spending already
tracked; nitrate from the water), buoyancy as a side effect of what is stored (daily migration out of eating, like
*Trichodesmium*'s carbohydrate ballast), speed vs density (starch fast but heavy and bulky, oil compact and light but
slow), shared room (reserves take space from plastids and vacuole), reserves buy time (survive dark or poor water),
division splits them. This is the bridge into step 1 (plastids, light as food, growth, starving, dividing).
**Decided (author, 2026-10-23): automatic, wiring optional.** Stores fill with surplus and are burned when short, on
their own (the player chooses which stores and how big); a player who wants to can wire a store to the cell's
**energy level** to set when it fills or burns.

**Metabolism v0 (built 2026-10-23; sim/metab.js, sim/light.js).** Energy only (nitrogen and silica later), in pJ,
round numbers tuned for play (PARAMS.metab). A **plastid** (an inclusion) earns by the light where it is,
saturating; upkeep is paid for the body (by volume), segments (by length) and plastids and stores (by size); motors'
and pumps' real power counts too, sped up like every flow (a sandbox day is 600 s, flows x144). The cytoplasm holds
a small **pool** (about a minute of upkeep). **Stores, automatic:** above 80% of the pool, surplus goes into starch
(quick, heavy) then oil (slow, light, denser energy); below 30%, starch then oil are burned. A store's weight follows
its fill, so a cell full of starch sinks faster at dusk (measured 2.4x). **Starving** (empty pool) stops motors and
pumps. Measured: a cell 16 µm across with one plastid and a starch granule lives day and night 100 µm down and starves
1.5 mm down. **The energy level is built into every cell**
(author, 2026-10-23: hunger is not a part you place): any flagellum or spring can be wired to it like a sensor
(e.g. a tail that rests below half energy). Not yet: wiring stores to it (decided optional), death, growth and division (step 1).

**Escape jumps: the burst organ (decided, author 2026-10-23).** The author's target: a ~20 µm spring should throw
the cell **at least 200 µm**, a high burst of energy that feels rewarding. A single push can't (at low Reynolds
number one push moves the cell by an amount set by the shape change, not the force: a released spring hops ~5 µm,
a 30 µm ejectisome ~6 µm, a 200 µm one ~71 µm), and momentum would break the physics. Chosen (option B over keeping
short jumps or adding momentum for jumps only): a **burst organ**, a ~20 µm coiled tail that waits charged and,
fired (by hand or by a sensor such as touch), beats extremely fast for a moment (like *Mesodinium*'s escape), then
stops dead and recharges (3 s). Default 500 Hz for 0.8 s: ~210 µm. **500 Hz is ~5x faster than any real flagellum
(made playable)**; the stroke physics is real. A burst costs as much energy as ~50 s of ordinary swimming.
**Eyespot cone width** (author, 2026-10-23): chosen per eyespot, 20-180°. Narrow sees only when pointed almost
straight at the light (precise), wide falls off gently (vague). Planned trade-off for when costs exist: a narrow
cone needs a bigger pigment shield and catches less light.

| Block | What it is | What the physics does with it |
|---|---|---|
| **Body** | the cell: round or elongated, any size | holds most of the mass; everything attaches to it |
| **Segment** | a stiff piece with length and thickness: spine, flagellum piece, plate | direction-dependent drag: steers, slows sinking, gives a stroke something to push on |
| **Joint** | hinge between pieces: free, or springy (stiffness, rest angle) | flexing; a springy joint is what makes a single beating part swim |
| **Motor** | drives one joint on a rhythm: beat rate, swing, stroke/recovery speed ratio | the only source of push; its energy cost is the power it delivers (force × speed) |
| **Inclusion** | something held inside the cell, with a volume and a fill level | changes density, so the cell rises or sinks with no push; off-centre, it turns the cell |
| **Pad** | adhesive patch on a piece | whatever touches it sticks through a spring that **snaps** if pulled too hard |
| **Sensor** | reads light (per colour), depth, tilt (gravity direction) or a day clock | turns a motor or an inclusion up or down (threshold or proportional, can invert) |

**A light-direction sensor** (author, 2026-10-23): a part that tells the cell **which way the light comes from**,
not just how bright it is, like the eyespot (stigma) of *Chlamydomonas* and many dinoflagellates, a pigment
shield beside a photoreceptor that the cell's own rotation sweeps across the light. Swimming toward or away from
light (phototaxis) would then come out of a built part, not a rule. Like all sensors, how it switches parts is
open (see above).

**Pads and chains:** a **kin-binding** pad (interlocking setae, surface recognition) is strong and sticks only to
the same species; a **mucus** pad is weak and sticks to anything (strangers, marine snow, a passing swimmer:
hitch-hiking). Chains form when kin meet (or, after v0, at division); where the pads sit decides the colony's
shape (straight, ring, star). **Hidden backstop: at most 32 cells per chain** (it only blocks a new link; real
chains should stay far below it).

**Materials:**

| Material | Density | Special | Real basis | In v0 |
|---|---|---|---|---|
| Protein / cellulose | ~neutral | flexible, cheap | thecal plates, flagella | yes |
| Glass | heavy | stiff; needs silica (later) | diatom frustules, setae | yes |
| Sap (ion vacuole) | **pumpable** light ↔ heavy | stores nutrient (later) | centric diatoms, *Noctiluca* | yes |
| Oil | light | energy store (later) | lipid droplets, copepod oil sacs | yes |
| Chalk | heavy | grazing shield | coccoliths | later |
| Mucus | ~neutral | sticky, swells | *Phaeocystis*, *Thalassiosira* threads | later |
| Sugar | heavy | energy store burned at night (daily ride up and down) | *Trichodesmium* | later |
| Gas | very light | crushes below a depth (one-way) | cyanobacterial gas vesicles | later |

**Storage doubles as ballast** (after v0): an oil-storing cell gets lighter as it fills, a sugar-storing cell
heavier by day and lighter at night, so vertical migration can come out of metabolism with no sensor.

### Later blocks (designed, not in v0)

- **Plastid, with pigments as materials** (v1). Light has colour: red goes in the first metres, the deep is blue,
  coastal water is green, and a bloom eats its own colour out of the water below. Chl *a* alone (blue + red,
  cheap); + fucoxanthin / peridinin (blue-green); + phycoerythrin (green; costly nitrogen-rich protein that
  doubles as an N store); + phycocyanin (orange-red). Real coexistence mechanism: species share water by eating
  different colours (Stomp et al. 2004). **Chromatic acclimation is built, not given:** a colour sensor wired to
  a plastid shifts its pigment mix slowly, at a cost. A species looks the colour of the light it doesn't eat.
- **Peduncle** (v2): a pad that pierces. On contact it latches and **drains** (energy, nutrients: mixotrophy,
  *Dinophysis*'s myzocytosis), **steals plastids** (kleptoplasty: they keep working, then fade, 1/e in ~240 s as in
  MONAD, and bring the prey's pigments with them) or **damages** (toxins, *Polykrikos*-like nematocysts).
  Physics does the rest: latching ties you to the prey (a strong swimmer drags its attacker; tug of war), long
  spines keep a peduncle from the body, glass resists piercing, a chain hides its middle cells.

---

## Step 0: the physics sandbox (current)

A plain visual sandbox in the browser to build a cell from blocks, press play and watch it; the same simulation
runs headless in Node for tests (and later the optimiser).

### v0 scope
- **Blocks:** Body, Segment, Joint (hinge, motor, extend), Inclusion, Pad, Sensor. **Materials:** protein, glass,
  sap, oil, starch, plastid.
- **Water: still.** A tall tank with gravity, walls and floor. A simple **shear or eddy flow** comes later as a
  switch.
- **Light from above** (author asked for it, 2026-10-23, to wire an eyespot). It **fades with depth over the tank**
  (to 5% at the floor): the 2 mm tank's light is a water column squeezed, made playable, so sensors can tell how
  close to the surface they are. A switch turns it off; a day/night cycle (10 minutes) dims it. Coloured light
  (blue, green, red bands for pigments) is for later.
- **Metabolism v0** (see above): energy only; nothing dies, grows or divides yet.
- **Sandbox view:** plain shapes; trails; numbers (speed, depth, light, energy budget) behind an info button, a line
  on the tank with time, energy and stores; pause, step, speeds 0.1-20x; several cells (copies are kin, presets are
  other species); tweezers (drag to move, wheel or Q/E or buttons to turn); presets in the Add-cell menu; the design
  as JSON under Advanced.

### v0 passes if
1. **The physics is honest** (automatic, in Node):
   - a stiff flap beating the same way out and back nets ~zero distance (scallop theorem), whatever its
     stroke/recovery speed ratio;
   - the same flap on a springy joint moves (flexible oar);
   - sinking speed grows with size² and density excess; long spines and flat shapes slow it;
   - a cell that stops pushing stops at once; a spring-burst moves it only a short way;
   - a bottom-heavy cell turns upright by itself;
   - the same design and seed give the same path, bit for bit.
2. **It is fun and has depth** (the author, playing):
   - a first swimmer can be built in a few minutes without reading instructions;
   - "reach the top from the bottom" or "hold mid-depth" can be solved in **at least 3 clearly different ways**
     (swimming, buoyancy, a sensor trick, a chain);
   - **at least one build surprises the author**: it works or fails for a reason not expected but recognised as
     real.
3. **It is cheap:** one design living 1 simulated minute costs well under 1 ms headless (a target to measure,
   so the optimiser can later score thousands of designs over many seeds).

### Tech
- **Plain JavaScript ES modules, HTML and Canvas 2D; no framework, no build step** for now (TypeScript or
  WebAssembly for the hot loop later only if needed). Served by a one-command local server. Node 24.
- **Layout:**
  ```
  sim/        pure simulation, no DOM: params, rng, dmath, materials, build (design -> cell), physics (overdamped
              solver, motors, bursts, pumps), interact (contact, pads, chains), sense (sensors, wiring), light (sun,
              depth), metab (energy, stores), world (step order), presets
  sandbox/    index.html, main.js (viewer, Build panel, wiring editor), parts.js (part templates, categories)
  tools/      check.mjs (physics-law checks), serve.mjs (local / Wi-Fi server)
  ```
- **Deterministic, as in MONAD:** all randomness through one seeded PRNG (mulberry32, state in the open); fixed
  timestep decoupled from rendering; maths limited to `+ − × ÷`, `sqrt`, and MONAD's custom `dexp` and `dsin`
  (copy them; never `Math.exp/sin/cos/pow` in `sim/`). Same seed, same world, on any engine.
- **All tunable numbers in one `PARAMS` object** (`sim/params.js`). No magic numbers scattered through the code.
- `sim/` never touches the DOM, so the browser and Node run the identical code.
- **Run:** `node tools/serve.mjs` then open http://localhost:5180/sandbox/ (`?preset=Wave%20tail` opens a preset).
  `node tools/serve.mjs --lan` also serves phones on the same Wi-Fi (prints the address; Windows asks once to allow
  Node through the firewall). The server shares only sandbox/ and sim/.
  `node tools/check.mjs` runs the physics-law checks (~2 min). Port 8080 is taken on the author's machine.
- **Integration:** midpoint method, dt 1 ms. Simple Euler leaked a drift proportional to dt into strokes that should
  go nowhere (measured, 2026-10-23); keep a second-order method.
- **Speed (measured 2026-10-23):** ~3 ms per simulated second for a 5-piece cell, ~9 ms for a 6-piece motorised
  tail: fine for watching, ~100x too slow for scoring designs over many seeds by brute force. Likely plan for
  step 1: measure each design's swimming, sinking and turning once in full physics, and let the ecology use those
  numbers (to discuss with the author).
- Copy from MONAD; never share code with it (MONAD stays one finished file).

---

## Roadmap

0. **Physics sandbox** (above). ← now, nearly done
1. **Headless prototype of the lab:** plastids and coloured light, growth, death and division, costs, 3–4 types
   of water, an optimiser (an evolutionary search over designs). Passes if it finds **different winners in
   different water**, **no single design wins in all of them**, and **at least one part combination does
   something nobody planned.** Still to decide with the author: the types of water, what a match is (how many
   species, how long, how dominance is scored), how the optimiser searches.
2. **Design doc:** what one play session is, how materials unlock, how dominance is scored.
3. **The lab on the phone.**
4. **Your own ocean as a pet** (MONAD's catch-up: the world lives on while the app is closed).
5. **Matches against other players' designs:** a server runs the same deterministic simulation.

### Notes to carry into step 1
- **Test balance with an optimiser,** not judgement: players find dominant strategies within days. A match is
  chaotic, so **score every design over many seeds**.
- **Cause-of-death log per lineage** from the first ecological prototype (MONAD's notebook ledger is the seed).
- **Score dominance over time,** not the literal last cell; grazing that hits whoever is winning, and
  kill-the-winner viruses, keep monopolies hard (MONAD needed silicate, host-specific viruses, immigration,
  self-shading, temperature, seasons and more before no group held >= 90% of the water).
- **Neighbours:** *Thrive* (open source, microbe stage with a part editor) and *Spore*'s cell stage. What is new
  here: real plankton physiology, real low-Reynolds physics, designs competing in one deterministic ocean.
- **Parked idea:** viruses that track genotypes; lineages with more mutation and diversity resist them (Red
  Queen), a real trade-off if players choose a mutation rate.
- **Parked idea (author, 2026-10-24): a "brain box" for modules.** An empty rectangle where the player drops sensor and
  logic modules (and fits them in by hand, like a puzzle), so its size limits how many the cell can carry and how much
  wiring it can do. The box grows with points or longevity: a bigger box is a more intelligent, more advanced cell.
  Open: whether it scales with cell size (sensors and logic need little room; plastids and vacuoles need a lot);
  the clash with placing organelles inside the cell by hand. **Decided (author, 2026-10-24): the box is the
  nucleus**, an organelle placed and sized inside the cell like the others, so a bigger "brain" takes room from
  plastids and vacuoles (an honest cost; dinoflagellates do carry huge nuclei); the modules and all the wiring fit
  inside it, and the player keeps the freedom to size and place everything in the cell. Progress unlocks how big a
  nucleus may get. How it works (author, 2026-10-24): every sensor placed on the cell (an eyespot on the surface, a
  statolith in its chamber) also has its **module inside the nucleus**, like its part of the brain; logic and timers
  are modules there too. **Cables run only between modules inside the nucleus** and are never drawn on the cell.
  **Tapping the nucleus opens the patch view**: the nucleus opened up, its size the board's edge.
  **Queued to build** (author, 2026-10-24: not yet, after trying the current sandbox).
- **Stores and vacuoles show their level (for later, author 2026-10-24):** a reserve drawn like a container filling
  with liquid (e.g. a starch granule filling with a coloured liquid by day and visibly emptying as it is burned; colours
  to decide), instead of today's shrinking disc in a faint outline. The same for buoyancy: a sap vacuole showing how
  light or heavy it is now, gas vesicles intact or crushed (already drawn).
- **Pads that sense and attract (for later, author 2026-10-24):** a pad tells the cell whether it is stuck, so the
  wiring can use it: a cell whose two pads are both used is in the middle of a chain and may not need all its tails
  (only the ends steer or push), and so on; sticking to another species' pad can trigger something too (a pad
  reading: free / stuck to kin / stuck to a stranger). Also some **attraction** so pads find each other and connect
  (a short-range pull), not only when cells happen to touch. Fits the "no chain rule" principle: chains still come
  from pads and meetings, the wiring just reads them.
- **Division (for notes, author 2026-10-24; step 1):** a cell divides when it reaches a certain energy store, size or
  other parameter (which, and whether the player chooses or wires the trigger like a part's rule, to discuss).
  Division splits stores (already noted under reserves), and chains can form at division.
- **Progress across generations (decided, author 2026-10-24): the safer form.** No mutations that stray from the
  player's design ("can be frustrating"). A species that survives long earns upgrades the player can use when
  designing its next version (e.g. a bigger nucleus, new module types), so generations feel improved while the design
  stays the player's; matches and the optimiser score a design as designed. Open: how many cables a module takes;
  Claude's suggestion (not decided): no hard cap, each cable costs a little upkeep (regulation is proteins), and the
  nucleus limits how many modules fit.
- **Research: what other sandbox games teach (Claude, 2026-10-28; the author: "all valid, save them in notes"; priority
  now is that building a cell and wiring it are intuitive, then the brain box).** From Claude's knowledge, no fresh search:
  1. **Challenges with stars** (Bad Piggies, Poly Bridge, Cell Lab, Zachtronics): short goals, several ways to win
     (reach it; without part X; under a budget). E.g. hold 400-700 µm for a day; 3 days without gas; floor to light by
     noon; only 2 parts. Turns v0 test 2 into play. Claude's top pick for after the brain box.
  2. **Compare on graphs** (Opus Magnum histograms): upkeep, nights survived, parts used; own designs first, others later.
  3. **Logic takes room** (Stormworks microcontrollers, Carnage Heart chips, Minecraft redstone): the brain box idea, proven.
  4. **Few parts, free combination, energy as the limit** (Zelda TotK); its Autobuild suggests saving a sub-assembly
     (e.g. a pair of legs with their wiring) as a module to reuse.
  5. **Honest failure teaches; planning readouts; unlocks by doing** (Kerbal: delta-v readout, science tree): finish
     challenges to unlock materials.
  6. **Life cycle as a design** (Cell Lab, the closest app): genome modes set cell type, when to split, what each
     daughter becomes, and whether daughters stay stuck (adhesin) so shapes emerge. Model for step 1's division and
     chains at division.
  7. **Stories from simulation** (Dwarf Fortress, RimWorld): grow the trouble log into a lineage's life story.
  8. **Live signals and stepping back** (Factorio wires, Zachtronics stepping): add rewind/scrub of the last minute.
  9. **Layers by density** (Oxygen Not Included): stratification from physics in step 1's water.
  10. **Share as a link** (Algodoo, Poly Bridge replays, Opus Magnum GIFs): a design URL on the website.
  Avoid: parts as stat bonuses (Spore cell stage, partly Thrive); brains the player doesn't control (Bibites,
  Creatures; mutations already declined); open-ended with no goals (Algodoo, Spore creature creator).
- **The niche radar** (MONAD's species page, eight traits scored 0–4) is a natural way to compare designs.
- **Tips while building** (author, 2026-10-23): when a player places a part or picks a material, a short true tip
  says what it does physically ("gas is much lighter than water: it floats the cell, but crushes below a certain
  depth"; "a stiff flap that beats back and forth goes nowhere: try a springy joint"), so the player is never
  completely in the dark. Like MONAD's curiosity facts: sourced, plain, never contradicting the model; they hint at
  the physics without giving away the builds.
- Whether TinyGod keeps MONAD's generative music is open.

## The engine to copy from: MONAD

`C:\CLAUDE PROJECTS\MONAD` (https://github.com/vitorhugo1992/monad), finished 2026-10-23. Its `CLAUDE.md` holds
every rule and its measured effect. Useful here: the deterministic core (mulberry32, `dexp`, `dsin`, fixed ticks,
exact save and restore, verified bit-identical desktop vs Android); the water (light with self-shading, nutrients,
silicate, upwelling, temperature, mixing and stratification, tides, seasons) for step 1; the forms' trade-offs and
real facts (`facts.json`) as a source of parts and materials; `tools/` (`sim-check.mjs`, `probe.mjs`,
`bench.mjs`) as the model for headless checks; the author's tuning method (parallel one-parameter sweeps against
written targets).

---

## Working with the author

- **Plan first, then wait for an explicit go-ahead** before building anything. Present choices with a
  recommendation.
- Ask **one question at a time** when several decisions are open.
- Explain plainly; avoid jargon or define it.
- **Give tools, not finished solutions:** the author wants to mount builds themselves ("give me the tools, and I'll
  try to do it"). Offer a build to try, don't build it for them.
- **UI:** one or two taps, buttons visible, no long texts (tooltips instead), phone-first (the author tests on a
  phone over Wi-Fi). Changing a setting should not reset the tank unless the cell's structure changes.
- **Check in the real page before reporting:** drive the sandbox headless (Edge over the DevTools protocol, phone
  size too) and look at screenshots; several bugs were only visible that way. Kill leftover headless browsers.
- **Gameplay balance first, biology gives the shape; no rabbit holes** (see Principles).
- Commit with git after each finished step. Commits use the GitHub noreply address
  (`vitorhugo1992@users.noreply.github.com`); never commit a personal email. GitHub user: `vitorhugo1992`.
