# TinyGod

**Build a microscopic alga from real parts, teach it when to swim, float and sleep, then release it into a shared ocean
and see whether it blooms or starves.**

▶ **Play it in your browser: https://vitorhugo1992.github.io/tinygod/**
(It works on a phone, and keeps working offline once opened.)

<p align="center">
  <img src="docs/screens/ocean-star.jpg" width="24%" alt="The Ocean: a five-armed Cunabella drifting under a rainy surface">
  <img src="docs/screens/ocean-whole.jpg" width="24%" alt="The whole Ocean: thirteen species from the surface to the seabed">
  <img src="docs/screens/ocean-needles.jpg" width="24%" alt="A bloom of Needle Drifters up close">
  <img src="docs/screens/ocean-story.jpg" width="24%" alt="A species' life story, night by night, with its milestones">
</p>

---

## What it is

TinyGod is a game about the tiny drifting plants of the sea. You don't pick a ready-made creature: you **build one from
parts**, decide **how it behaves**, then let it loose in the water and see whether it lives, grows and spreads, or sinks and
starves.

Everything a cell does comes from how you built it. A float in the wrong place tips it over. A tail with no light sensor
swims into the dark. A store too small runs out at 3 in the morning. When it dies, the game tells you why and where.

The game has two halves: **the Lab**, where you build and test, and **the Ocean**, where your species goes to live.

## The Lab

<img src="docs/screens/phone.jpg" width="260" align="right" alt="The game on a phone: the tank above, the parts to build with below">

Every part is open from the start:

- **Body:** round or rod-shaped, any size, a plain wall or armoured plates, and up to six **lobes** (arms) for a star,
  a crescent or a boomerang. Arms slow sinking and take up nitrogen faster, but they are more cell to feed.
- **Inside:** plastids that turn sunlight into energy, starch and oil stores for the night, a buoyancy chamber to float or
  sink, a nucleus (the brain: every sensor and rule takes one of its slots), a toxin sac that bursts or leaks, a
  nitroplast that makes nitrogen at a high price in energy.
- **Outside:** whip-like tails and oars to swim, springs to jump away, spines, sticky pads that join cells into chains,
  and partner pads that let two species share food.
- **Senses:** eyespots for light, a gravity sensor, feelers for touch, nearby cells or moving water, a nutrient sensor,
  and readings of the cell itself (energy, stores, size, being drained, an alarm from kin, a partner's trade).
- **Hunting:** a feeding tube that drains other cells (and steals their plastids), a mouth that swallows smaller ones
  whole when hungry, a harpoon fired blind, a tether that holds and reels in.

Build by touch: tap a part, tap where it goes on the cell, drag it, pinch it, stretch it; organelles mould against
each other and the wall. Then give the parts **rules**, written as plain sentences:
*"The tail runs when every eyespot sees less than 25% sun, unless energy is low."*
A small map under each rule shows at which hours and depths it would act.

<p align="center"><img src="docs/screens/rules.jpg" width="300" alt="A rule written as a sentence, with its map of when it acts"></p>

**The tank** is a column of water 2 mm deep, with a day and night that pass in ten minutes: light from above that feeds
and, too bright, damages; nitrogen rich below and poor above, in wandering patches; slow currents; growth, division and
death; other species to compete with, hunt, or partner with. It is drawn like a living microscope and has its own
underwater soundscape (off until you tap 🔊).

### Missions

New to it? **🎯 Missions** teach the tools one at a time, 16 of them in five chapters (staying alive, first rules,
growing, other species, shape). Each hands you a cell that *almost* works; you add the one thing it lacks, press ▶,
and the game judges it live, with three stars and a hint when it fails.

<p align="center">
  <img src="docs/screens/missions.jpg" width="32%" alt="The Missions tab: chapters and stars">
  <img src="docs/screens/mission.jpg" width="32%" alt="Playing a mission: the task and its three stars over the tank">
  <img src="docs/screens/verdict.jpg" width="32%" alt="The verdict: two stars and a hint for the third">
</p>

## The Ocean

One shared tank that never resets. Every night GitHub runs one more ocean day, dawn to dawn, with every released species
in it, and publishes the result. Open the game and you watch the Ocean **live**, carrying on from last night: follow
your cells close up or look at the whole water, tap any cell to see what it is doing, and hear it.

- **Release your species** from the Lab (Tank → 🌊 Release into the Ocean): a small ceremony, a test day that warns if
  it would starve, then a pre-filled GitHub issue. It arrives the next night as 3 cells. Once out there it can't be
  edited; a new version replaces it (at most one release every 3 nights). You need a free GitHub account to release;
  anyone can watch.
- **The board** ranks species by how much their living biomass has grown since they arrived, over the last 7 nights.
- **Its story:** each night gets a line and milestones (first division, 10 cells, first kill, escaped a hunter's
  tube, wiped out…). A species wiped out comes back after 3 nights; the third time it is **extinct** for good.
- **Weather:** still water, currents, upwelling and downwelling, rain or sun, the same for everyone, mostly gentle and
  now and then strong. The sides of the Ocean join up, so cells carried off one edge come back on the other.
- Up to 100 cells, at most 25 of one species. Thirteen house species founded it and make way as players arrive.

<p align="center">
  <img src="docs/screens/ocean-board.jpg" width="32%" alt="The board: species ranked by growth">
  <img src="docs/screens/ocean-story.jpg" width="32%" alt="Needle Drifter's nights and milestones">
  <img src="docs/screens/ocean-whole.jpg" width="32%" alt="The whole Ocean under rain">
</p>

## Species from AIs

Can an AI design a species that wins? The [entry page](https://vitorhugo1992.github.io/tinygod/enter/) gives any chat AI
(ChatGPT, Gemini, Claude…) the same rules, [docs/DESIGN-A-SPECIES.md](docs/DESIGN-A-SPECIES.md), checks the design it
answers with, and lets you watch it in the game.

## Under the hood

The cells really swim, sink and turn by the physics of very small things in water (no momentum: they stop the moment they
stop pushing). Light, energy, nitrogen and growth follow simple rules shaped by real phytoplankton biology, with the
numbers tuned for play. The simulation is exactly repeatable and uses only arithmetic and square roots, so the browser
and the nightly run on GitHub compute the same Ocean bit for bit, and a world can be saved and resumed exactly.

Plain JavaScript and the HTML canvas: no framework, no build step.

```
sim/        the simulation (no browser code; also runs in Node)
sandbox/    the game page: the Lab, the Ocean, drawing, sound, missions
designs/    species (the house species of the Ocean among them)
tools/      tests, a local server, contests, the Ocean's nightly run (ocean.mjs)
.github/    the nightly Ocean run and the release inbox
```

The Ocean's data lives on the branch [`ocean-data`](https://github.com/vitorhugo1992/tinygod/tree/ocean-data), rewritten
each night (the first Ocean, nights 1–7, is kept on `ocean-season-1`).

**Run it yourself:** `node tools/serve.mjs`, then open http://localhost:5180/sandbox/
**Test the physics:** `node tools/check.mjs` · **the missions:** `node tools/missions-check.mjs`
**The Ocean locally:** `node tools/ocean.mjs found --dir=ocean/test`, then `node tools/ocean.mjs night --dir=ocean/test`

## Status

**Paused (December 2026).** The Lab and the Ocean are playable and the Ocean keeps running every night on its own. Ideas
waiting for a return: a bigger Ocean, real predators that keep blooms in check, battles between players' species, and
balancing the species against each other.

Built by a phytoplankton researcher with [Claude](https://claude.com/claude-code).
