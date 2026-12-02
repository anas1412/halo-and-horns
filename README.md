# Halo & Horns

A 5v5 angels-versus-demons arena game in a single HTML file. The Angels guard their Archangel, the Demons their Demon Lord. Break through the enemy lines and bring theirs down.

Built with [three.js](https://threejs.org/), bundled inline. No build step and no server: open `index.html` and play.

## Play

- **Online:** hosted on Vercel (link in the repo's About section).
- **Offline:** download `index.html` and open it in any modern browser. Works on desktop and touch devices.

## How it works

- Pick a side, **Angels** or **Demons**, and a hero: **Warrior**, **Tank**, **Rogue** or **Mage**.
- Each leader fires on any enemy inside its castle walls, so break in with care.
- Every takedown also chips the fallen side's leader.
- Respawns get slower as the match goes on.
- At **13:00** the healthier leader wins.
- The **Warrior** is the pawn: 1 square straight (2 near your base), strikes the diagonals.
- **Promote:** the Warrior's ult, as in chess. It becomes a **Queen** for 12 seconds: moves any distance in all 8 directions and strikes all 8 squares around it. The ult doesn't charge while promoted, so it recharges from zero afterwards.

## Controls

| Action | Keyboard / mouse | Touch |
| --- | --- | --- |
| Move | WASD (your hero's movement pattern) | Left stick |
| Walk to a spot | Right-click (right-click only moves, never attacks) | Tap the ground |
| Attack an enemy | Left-click it. The cursor turns into a sword over enemies; a sword marks your target and you keep attacking it until it falls or you give another order | Tap it to walk there, then Strike |
| Strike | Space or left-click the ground: hits the best target in reach, or runs in to the nearest one | Strike button |
| Skill | Q: fires at the best target. With nobody in reach, left-click a gold square to use it to move | Skill button |
| Ultimate | R | Ult button |

Red squares warn of an incoming hit: step off them to dodge.

## Design

The look of the game (UI tokens, components, the angel and demon character art direction, and the two-realm map) is specified in [design-system.md](design-system.md). Change it there first, then in `index.html`.

## Deploy

The site is a static `index.html`. Vercel deploys it as-is from `main` with no build settings.

## Notes

- The only external request is Google Fonts (Cinzel, Barlow Semi Condensed). Without a network the game falls back to system fonts.
- The interface is always dark: it sits over a lit 3D board. Your side and hero are remembered between visits.
