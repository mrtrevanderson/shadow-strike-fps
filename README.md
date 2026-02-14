# Shadow Strike

A browser-based first-person shooter built with vanilla JavaScript and HTML5 Canvas using raycasting.

## Play

Open `index.html` in any modern browser. Click to start.

## Controls

| Key | Action |
|-----|--------|
| WASD | Move |
| Mouse | Look |
| Left Click | Shoot |
| R | Reload |
| Shift | Sprint |
| 1/2/3 | Switch Weapons |
| M | Toggle Minimap |

## Features

- **Raycasting 3D engine** with distance shading and textured walls
- **3 weapons**: Pistol, Shotgun, SMG — each with unique stats
- **Wave-based combat** with 4 enemy types (Grunt, Soldier, Heavy, Sniper)
- **Enemy AI** with line-of-sight detection and pathfinding
- **Pickups**: health and ammo spawns each wave
- **HUD** with health, ammo, score, kills, and wave counter
- **Minimap** with real-time enemy and pickup tracking
- **Particle effects**, muzzle flash, knockback, and damage feedback
- **Large multi-room map** with corridors and arenas

## Tech

Single HTML file, zero dependencies. Uses HTML5 Canvas 2D with a classic raycasting renderer.
