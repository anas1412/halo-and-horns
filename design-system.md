# Halo & Horns: design system

The single source of truth for how the game looks: screens, HUD and characters. Any UI or model change starts here. If the code and this file disagree, fix one of them in the same commit.

## 1. Principles

1. **Show, don't describe.** A hero's movement is a grid, not a sentence. A faction is a portrait, not a label. Text is for what pictures can't say.
2. **Faction is the theme.** Picking Angels or Demons re-tints the whole interface through one variable (`--fx`). Blue is always Angels and ember is always Demons, everywhere: UI, 3D discs, banners, minimap, kill log.
3. **Gold means "you" and "act".** Gold marks the player, the primary button, ult-ready and your own strike squares. Nothing else is gold.
4. **The scene is the hero.** HUD panels stay small, dark and translucent, and sit at the screen edges. Nothing covers the centre of the board during play.
5. **One dark theme.** The game is played over a lit 3D board, so the UI is always dark, whatever the OS theme. Light panels over a 3D scene glare and read worse.

## 2. Color tokens

All tokens live on `:root` in `index.html`.

| Token | Value | Use |
| --- | --- | --- |
| `--ink-0` | `#09080d` | Page background behind the canvas |
| `--ink-1` | `#121019` | Cards, roster tiles |
| `--ink-2` | `#1a1724` | Raised surfaces, ability rows |
| `--ink-3` | `#252131` | Key caps, tally cells |
| `--line` / `--line-2` | white 9% / 16% | Hairlines / control borders |
| `--text` | `#f4efe6` | Primary text (warm white) |
| `--text-2` | `#bdb5c8` | Secondary text |
| `--text-3` | `#8b8498` | Captions, eyebrows (≥ 4.5:1 on `--ink-1`) |
| `--gold` / `--gold-2` | `#e8b84a` / `#f7d88a` | Player, primary action, ult |
| `--gold-ink` | `#1c1406` | Text on gold |
| `--angel` / `--angel-2` | `#5aa9ff` / `#bfe1ff` | Angels: main / light |
| `--demon` / `--demon-2` | `#ff5a2e` / `#ffb08a` | Demons: main / light |
| `--hp` | `#4fd187` | Your health |
| `--danger` | `#ff5468` | Clock in the last minute, incoming-hit squares |
| `--fx`, `--fx-2`, `--fx-glow` | angel or demon set | The selected faction, set by `body[data-faction]` |

The 3D colors mirror these in `TEAMC` (JS): `ivory → 0x5aa9ff`, `obsidian → 0xff5a2e`. Change both together.

## 3. Typography

| Role | Font | Size / weight |
| --- | --- | --- |
| Display (title, result) | Cinzel | 900, `clamp(30px, 4.2vw, 52px)` |
| Hero name (stage) | Cinzel | 900, 40px (30px on phones) |
| Card titles, team names | Cinzel | 700–800, 13–18px |
| UI body | Barlow Semi Condensed | 400–500, 15px / 1.4 |
| Buttons, labels | Barlow Semi Condensed | 700, 13–18px |
| Eyebrows | Barlow Semi Condensed | 700, 11px, uppercase, `.16em` tracking |

Numbers that change (scores, HP, timers) use `font-variant-numeric: tabular-nums`, so they don't jitter.

## 4. Space, radius, depth

- **Spacing:** a 4px base. Use 4, 6, 8, 10, 12, 14, 18, 24 and 28.
- **Radius:**
  - `--r-s` 8px: controls and rows
  - `--r-m` 14px: tiles and HUD panels
  - `--r-l` 20px: cards and the detail panel
  - 999px: pills
- **Depth:** `--shadow` (`0 18px 50px rgba(0,0,0,.45)`) on cards and the detail panel only. A selected tile gets a faction glow instead of a shadow.
- **Touch targets:** at least 44px. Strike is 92px, skill and ult are 64px, and the joystick is 128px.

## 5. Components

### Selection screen (`#menu`)
- **Desktop (> 900px):** two columns.
  - Left: brand, faction picker, hero roster, footer buttons.
  - Right: a detail panel with the live 3D stage and the hero's info.
- **Phone:** one column, with a sticky footer holding "How to play" and "Start match".

| Component | Spec |
| --- | --- |
| **Brand** | Halo-and-horns emblem (SVG) + title with a white-to-parchment gradient + one-line pitch. |
| **Faction button** | Leader portrait 52px + name (Cinzel 18) + "Guard the Archangel / Demon Lord". Selected: the faction border, a 135° faction gradient fill and a glow. `aria-pressed`. |
| **Hero tile** | Square portrait rendered from the real 3D model + name + role eyebrow. Selected: `--fx` border, inset ring, glow, lifted 2px, and the role turns `--fx-2`. Never invert to white. |
| **Stage** | A live WebGL preview of the selected hero on a pedestal with a faction ring, turning slowly. A faction radial glow behind it. The name and role sit bottom-left. |
| **Stat bars** | Health, Damage, Reach, Mobility. 6px track, filled `--fx → --fx-2`, with the value on the right. |
| **Pattern grid** | A 7×7 board with the hero in the centre (white dot). Filled `--fx` = can move, gold outline = can strike, filled with a gold outline = both. Shape, not hue, tells them apart, so it reads on either faction. A legend underneath. |
| **Ability row** | Key cap (Q or R) + name + one sentence. The ult key cap is gold. |
| **Primary button** (`.btn.cta`) | Gold gradient, `--gold-ink` text, 48px or taller. One per screen. |
| **Secondary button** (`.btn`) | `--ink-1` fill, `--line-2` border. |

### HUD (`#hud`)
| Component | Spec |
| --- | --- |
| **Scoreboard** (top centre) | Team name with a colour pip, the leader's health bar (8px, faction gradient), the leader's name, takedowns per team in team colours, and the clock. The clock counts down the 13:00 limit and turns `--danger` in the last minute. |
| **Player panel** (top left) | Hero portrait + name (+ promotion timer in gold) + HP bar 14px + ult bar 12px. The ult bar glows gold when ready. |
| **Minimap** (top right) | Portrait orientation, your base at the bottom. Team dots in faction colours; you are gold with a white ring. |
| **Announcer** (`#feed`) | A centred pill under the scoreboard. One message, fades after 2.6s. For match events and your own actions only. |
| **Kill log** (`#log`) | Right side, newest first, at most 4 entries, each fading after 5s. Killer and victim in faction colours; "You" in gold. |
| **Controls** | Joystick bottom-left. Action cluster bottom-right: Strike (92px, faction ring), Skill and Ult (64px). Cooldown shows as a conic dim plus a seconds number. The ult ring turns gold when ready. |
| **Board cursor** (mouse) | Default arrow over the board. A gold sword over an enemy (its model or its square): click to attack. A pointer over a gold skill square while aiming. |
| **Target marker** | The enemy you are attacking gets a pulsing gold ring at its feet and a gold sword floating over its head. Both follow it until it falls or you give another order. |
| **Downed** | Centred caption "You fell" + countdown over a red vignette. |

### Overlays
- **How to play:** a card with a controls table (key caps) and a short rules list. It opens from the menu and closes with the button or Esc.
- **Result:** an eyebrow (match time), then "Victory" (gold glow) or "Defeat" (muted). One sentence on why. A tally: team takedowns, your takedowns, match time. Two buttons: **Play again** (same picks, starts at once) and **Change hero**.

## 6. Characters

Both factions share one rig, so the sizes are fair and readable: legs or robe, torso with a tabard and belt, shoulders, arms and head. **The faction changes the materials and the silhouette.** **The class changes the gear.**

### Faction language

| | Angels | Demons |
| --- | --- | --- |
| Shape | Round, upward, feathered | Sharp, downward, hooked |
| Armor | Ivory plate `0xf3efe6`, gold trim | Obsidian plate `0x2c2732`, crimson trim |
| Cloth | Sky blue | Blood red |
| Skin / eyes | Warm skin, ice-blue glowing eyes | Red skin, ember glowing eyes |
| Head mark | Spinning gold **halo** | Curved bone **horns** |
| Back | **Feathered wings**: 6 tapered feathers, gold leading edge | **Bat wings**: bone spars, scalloped membrane |
| Extra | None | Shoulder spikes, **tail** with a spade tip |
| Glow | Gold-white | Ember orange |

Wings flap gently (±0.14 rad). Leaders flap slower. Leader wings stay at about 1.05× the base wing size (the leader is already scaled 1.5×), so they never hide heroes standing in the castle.

### Class silhouettes

| Class | Role | Scale | Gear | Reads as |
| --- | --- | --- | --- | --- |
| Warrior | Fighter | 1.00 | Open helm with crest, longsword, round shield | Balanced knight (the pawn) |
| Queen | Warrior promoted (12s) | 1.00 | The Warrior's gear with a gold crown of five glowing points instead of the crest, plus a gold ring at the feet | Promoted pawn |
| Tank | Tank | 1.12 | Great helm with a glowing visor slit, huge pauldrons, tower shield with faction emblem, mace | Wall |
| Rogue | Assassin | 0.95 | Pointed hood, face mask, short cape, twin reverse-grip daggers | Lean and fast |
| Mage | Ranged | 1.00 | Full robe, deep hood with glowing eyes, staff with a floating orb (angel: gold crescent; demon: bone claws) | Caster |
| Archangel | Leader | 1.50 | Gold crown, sun-ray halo, big wings, flaming greatsword | Boss |
| Demon Lord | Leader | 1.50 | Crown of spikes, giant horns, giant bat wings, tail, ember greataxe | Boss |

Rules:
- Every glowing material is flagged `userData.glow`, so the hit-flash never overrides it.
- The model faces +Z. The right hand is at +X.
- Keep a hero under about 70 meshes.
- Layered parts (shield rim, face plate and emblem; stacked feathers) must never share a face plane. Offset each layer by at least 0.004 units, or the GPU can't tell which is in front and the surface flickers (z-fighting).

## 7. World

The board is a floating island at twilight, split down the river. The layout (tiles, heights, walls, blockers) is gameplay and stays identical on both sides. Only the look changes, so balance never moves with the art.

| | Angel half (west, x < 12) | River | Demon half (east, x ≥ 12) |
| --- | --- | --- | --- |
| Ground | Luminous meadow, light green with variation | Clear water, wooden bridges | Scorched ash, about 1 in 5 tiles with **glowing lava cracks** (pulsing) |
| Shore | Pale sand | | Dark ash sand |
| High ground | White marble | | Black basalt |
| Base floor | Checkered marble with gold | | Checkered obsidian |
| Walls | Marble, gold capstones | | Basalt, ember-tipped spikes |
| Trees | Silver-bark trees with pale canopy and blossom | | Dead charred trees with ember tips |
| Rocks | Glowing blue crystals | | Obsidian shards with a lava core |
| Leader dais | Marble disc, gold ring | | Basalt disc, lava ring |
| Below the island | A sea of clouds | | A lava sea (emissive, slow pulse) |
| Air | Drifting gold motes | | Rising embers |
| Light | Cool fill from the west | | Warm ember point light over the base |

- **Sky:** a twilight gradient (deep indigo above, violet horizon). Fog matches the horizon.
- **Minimap:** uses the same palette, so each half reads instantly.

## 8. Motion

- UI transitions: 150–300ms, ease. Nothing bounces.
- `prefers-reduced-motion: reduce` turns off CSS transitions.
- The 3D stage spins at about 0.4 rad/s on the menu and stops rendering once a match starts.

## 9. Accessibility

- All picks are `<button>`s with `aria-pressed`. Focus shows a 2px `--gold-2` ring, offset 3px.
- Text contrast is at least 4.5:1 on its surface. Faction colours are never the only signal: names and labels go with them.
- Keyboard labels follow the detected layout (QWERTY or AZERTY).
