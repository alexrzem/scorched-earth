# Scorched Earth

A web-based remake of the classic DOS turn-based artillery game. Two tanks face off on a destructible landscape — aim, judge the wind, and blow your opponent off the map.

## Play

Open `index.html` in any modern browser. No build step, no dependencies.

## How to Play

1. **Choose a mode** — 2 Players (hot-seat) or Player vs CPU.
2. On your turn, set your **Angle** (0°–180°) and **Power** (1–100%) using the sliders, then tap **FIRE!**
3. The projectile follows a realistic arc affected by **wind** (shown each turn).
4. A direct hit or nearby explosion deals damage. First tank to 0 HP loses.
5. **Terrain is destructible** — craters form on every impact.

## Controls

| Control | Description |
|---------|-------------|
| Angle slider | Barrel direction (0° = right, 90° = straight up, 180° = left) |
| Power slider | Shot velocity |
| FIRE! | Launch projectile |

A faint dotted trajectory preview helps you gauge your shot.

## Features

- Procedurally generated rolling terrain
- Destructible terrain with crater physics
- Wind changes every turn
- Explosion particle effects and shockwave animation
- Synthesised audio (shoot, boom, miss) via Web Audio API — no external files
- Simple CPU opponent with aim simulation
- Optimised for **iPhone landscape** (large touch targets, safe-area aware)
- Single `index.html` file — runs offline
