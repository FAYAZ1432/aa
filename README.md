# VOLTRUSH

Retro low-poly first-person movement shooter in a single HTML file (Three.js r160 + Web Audio).

## Run
Open `index.html` in a modern browser (needs internet for the Three.js CDN), or serve the folder:
```
npx serve .
```

## Controls
| Key | Action |
|---|---|
| WASD | Move |
| Space | Jump / wall-jump |
| Shift | Dash (3 charges, i-frames) — Dash + Jump = long hop |
| C / Ctrl | Slide (ground) · Slam (air) |
| LMB / RMB | Fire / alt-fire |
| F | Deflector parry / punch |
| 1-5, wheel | Switch weapon |

> Ctrl+W closes the browser tab: use **C**, or enable "Fullscreen + Keyboard Lock" in the menu.

## Arsenal
| Slot | Weapon | Primary | Alt (RMB) |
|---|---|---|---|
| 1 | Marksman | Hitscan shot | Coin — shoot it to ricochet into weak points (chains) |
| 2 | Breacher | 12-pellet blast + knockback | Energy core — shoot it for a supercharged blast |
| 3 | Nailstorm | Rapid nails | Magnet anchor — bends nails toward it |
| 4 | Railspike | Charged piercing beam (3.2 s recharge) | — |
| 5 | Hellbore | Rockets (shoot them to detonate) | Freeze-frame: hold rockets in mid-air |
| F | Deflector | Parry projectiles / lunges, punch cores | — |

## Graphics
Menu → GRAPHICS: **ULTRA** (bloom, soft shadows, 4x MSAA, ACES tone mapping), **HIGH** (bloom), **RETRO** (raw pixels). Lower PIXEL SCALE on weaker GPUs.

## Architecture
`InputManager` · `PlayerController` · `WeaponSystem` · `EnemyManager` (Rusher / Sentinel / Juggernaut) · `StyleSystem` · `VFXManager` (pooled particles, tracers, rings) · `AudioEngine` (procedural SFX + adaptive bassline) · `Viewmodel` · `HUD`.
