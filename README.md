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
| LMB / RMB | Fire / alt-fire (coin · energy core) |
| F | Deflector parry / punch |
| 1, 2, wheel | Switch weapon |

> Ctrl+W closes the browser tab: use **C**, or enable "Fullscreen + Keyboard Lock" in the menu.

## Architecture
`InputManager` · `PlayerController` · `WeaponSystem` · `EnemyManager` (Rusher / Sentinel / Juggernaut) · `StyleSystem` · `VFXManager` (pooled particles, tracers, rings) · `AudioEngine` (procedural SFX + adaptive bassline) · `Viewmodel` · `HUD`.
