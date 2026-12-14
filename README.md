[![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/wanyingagent/tactics-game/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/wanyingagent/tactics-game/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

# ⚔️ Bannerfall Tactics

A complete, original turn-based tactics game in a **single static HTML file** —
no build step, no external assets, no network requests. Open `game/index.html`
in any desktop browser and play, with mouse or keyboard.

## How to play

Five heroes hold the banner against rising enemy waves on a 10×8 battlefield:

- 🛡️ **Ser Branna, Knight** — tanky melee bruiser; *Whirlwind* strikes every adjacent enemy.
- 🏹 **Fenwick, Archer** — range 2–3; *Arrow Rain* shoots every enemy in range.
- 🔮 **Odessa, Mage** — fragile, devastating; *Meteor* blasts all enemies within 2 tiles.
- 🕊️ **Mother Sable, Cleric** — click a wounded ally to heal, or *Mass Heal* the squad.
- 🗡️ **Vex, Rogue** — fastest (move 5); *Assassinate* finishes the weakest nearby foe.

Click a hero to see movement (blue), attack (red) and heal (green) ranges.
Move, then attack, use a skill, or wait — each hero acts once per turn, and a
survivor counterattacks if you end inside its range, so positioning matters.
The turn-order panel lists every unit by speed.

## Terrain & tactics

- 🌲 **Forest** — +2 defense, costs 2 movement to enter.
- ⛰️ **Mountain** — +2 attack when striking from it, costs 2 to enter.
- 🌊 **River** — impassable; cross at the bridge and hold the chokepoint.

Damage includes variance and 10% critical hits (×2), shown as floating
numbers over HP bars, with a full battle log.

## The enemy AI

Goblins, orcs, skeletons, warlocks and ogres advance every turn. Each one
scores every reachable tile: it prefers a killing blow, then a hit on a
wounded hero, values forest cover and high ground, and otherwise closes on
your nearest hero — no standing around.

## Progression

Clear a level and the squad recovers 40% HP, gains +2 max HP and +1 attack —
but the next level fields more, tougher enemies on a new battlefield (three
rotating maps). How long can the banner stand?

## Controls

- **Mouse:** click heroes, tiles and enemies; on-screen Skill / Wait / End Turn / Restart.
- **Keyboard:** arrows or WASD move the cursor, Enter/Space confirms, 1–5 select a
  hero, Q skill, E end turn, Esc deselect.

## Run it

Just open `game/index.html`, or hand the entry in with Node 22:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
