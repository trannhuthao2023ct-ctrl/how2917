# Tu Tiên 3D — Sơn Môn Khởi Nguyên

A browser-based 3D xianxia cultivation game prototype.

## Stack
- Three.js WebGL runtime
- Spline for 3D environment and art direction
- GitHub for source control
- Render Static Site for hosting

## Current vertical slice
- Third-person character movement
- Keyboard and mobile virtual joystick
- Camera orbit
- Mountain sect gate, temple, terrain, forest, stone path and lanterns
- Spirit beast pursuit and basic melee / qi skill
- Qi meditation and cultivation realm progression

## Level art — Level 001: Buried Ancient Capital
- Palace forecourt, ruler's palace, ruined city walls and overgrown trees
- Dungeon stair entrance beneath the palace forecourt
- Editable 3D environment reference: https://www.magnific.com/app/tools/environment/O6xR52Bynm
- Level brief: [LEVEL_001_ANCIENT_CITY.md](LEVEL_001_ANCIENT_CITY.md)

The Magnific environment is currently a separate level-art reference; it has not yet been exported or integrated into the Three.js runtime.

## Controls
- WASD: move
- Shift: run
- Space: jump
- E: meditate
- F: sword attack
- Q: qi palm
- Drag the screen: rotate camera
- Mobile joystick: up = move forward in the camera's facing direction; down = back; left/right = strafe relative to camera. Drag the 3D view to orbit.
- Collision: player movement resolves against tree trunks, rocks, gate supports, temple columns/wall and the spirit beast; movement slides along blockers.
- Character motion: eased turn-in, walk/run gait, arm swing, jump, melee, qi-cast and meditation poses.
- Combat FX: hand-held sword slash arc, qi projectile, impact burst and expanding ground ring.

This is an early playable prototype, not a finished AAA game. Art, animation, combat, performance and save systems will be improved in verified milestones.
