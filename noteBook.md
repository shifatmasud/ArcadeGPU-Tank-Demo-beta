# Rule Compliance Report

- **Active Tiers**: Tier 1 (Code Quality), Tier 2 (Design System), Tier 3 (Documentation).
- **Tier Summary**: 
    - Tier 1: SMART CSS-in-JS (styles object), Framer Motion for UI, Modular React architecture, Atomic state updates.
    - Tier 2: Specific typography (Victor Mono, Bebas Neue, Inter), Semantic Design Tokens, Minimalist theme.
    - Tier 3: Comprehensive documentation (README, LLM, logging).
- **Potential Conflicts**: Overriding default Tailwind rules with CSS-in-JS. Prioritizing stability (fixing blue screen) over new aesthetic additions.
- **Priority Confirmation**: Stability → Performance → Usability → Aesthetic.
- **Action Plan**: Re-stabilize the rendering pipeline in `GameScreen.ts` to solve the "Blue Screen" bug, then resolve component separation in `Tank.ts` by anchoring all parts to a shared transform matrix.

# noteBook.md

## 2026-05-21
### Discovered
- [DISCOVERY] Analyzed and isolated the projectile trajectory coordinate bug where barrels/shells fire directly upward instead of towards the desired crosshair target. Isolated multiple factors:
  1. **Enemy Pitch Deficit**: Enemies completely lack turret-pitch relative aiming logic. When an enemy is standing on tilted terrain, its parent `visualQ` forces its shells to fire along the slope pitch vector, sending them into the sky instead of towards the target.
  2. **Angle Leaks under Ground-Tilt**: The player's hierarchical matrices combine the hull's ground slope bank (`this.visualQ`) with turret yaw and camera pitch. Under coordinate decomposition `Math.asin(dir[1])` and `Math.atan2(-dir[0], -dir[2])`, slope tilts are not fully decoupled, causing yaw and pitch angles to bleed into each other and bias the muzzle direction upwards on sloped terrains.
  3. **Tight Camera Elevation Clamping**: Extreme constraints on player camera pitch (`-0.1` minimum limit) restrict the barrel's visual elevation to just 5.7 degrees, preventing proper target alignment on slopes.

### Done
- [DONE] Unified Muzzle-Affected Firing & Flattened Projectile Slopes: Recomputed targeting so the camera's vertical pitch directly tilts and drives the physical muzzle/barrel visuals. Redirected the projectile's starting direction vector to be calculated exclusively from the physical muzzle's world matrix rather than directly from the camera vectors. Enforced a zero vertical component on player projectiles (`dir[1] = 0`), guaranteeing all player shells fire perfectly horizontally regardless of visual barrel elevation or slope tilt.
- [DONE] Decoupled Muzzle Pitch Visuals & Restored Bullet Pitch: Locked the coordinate angles of the player's physical muzzle/barrel to exactly `0` pitch orientation relative to the turret (ensuring a perfectly horizontal, clean visual layout across any terrain or steep slope). Directly bypassed barrel orientation limits for the projectile's trajectory, allowing shells to be fired freely in the exact 3D sightline of the camera (including full up / down capability relative to the 3D crosshair).
- [DONE] Decoupled Coordinate Angle Leakage on Slopes: Designed and integrated a complete 3D vector coordinate projection system for targeting. We convert the absolute pitch/yaw look direction of the player's camera into the tank hull's local frame, resolve the relative local turret yaw, and filter the relative local barrel pitch. This fully isolates the parent slope tilt from the turret/barrel targeting systems, ensuring projectile vectors and barrel pointing directions align 100% with the player's camera sightline on any tilted slope.
- [DONE] Relaxed Strict Camera Pitch & Wider Barrel Limits: Extended local camera pitch limits from a restrictive minimum of `-0.1` to `-0.45` radians (approx. 25 degrees) to allow the player to look up and aim at elevated platforms safely. Expanded barrel visual and functional elevation parameters (maxDepress `0.5`, maxElevate `0.65` radians) to ensure the physical barrel completely matches the wider visual sightlines.

## 2026-05-20
### Done
- [DONE] Prevented Tank Phasing & Sticking: Designed and integrated a high-precision multi-raycast "whiskers" slide projection system (testing central, -30° left, and +30° right direction whiskers) for both the player and enemy tanks. If a collision is about to occur with any level obstacle, the intended horizontal velocity vector is dynamically projected onto the obstacle's tangent surface, allowing both player and AI tanks to slide seamlessly along complex geometries without slowing down or phasing through walls.
- [DONE] Re-enabled Wall/Obstacle Collision: Implemented robust physical Jolt collision boxes for all procedurally generated level decorations (buildings, tree trunks, sand walls). Configured them as static rigid bodies, enabling full collision physics so the player tank bounces/slides off them realistically instead of phasing through.
- [DONE] Removed Inner Obstacle Collisions: Removed Jolt physics collision boxes for the trees, buildings, and obstacles inside the map. The player and enemy tanks can now drive through them smoothly, while all visual models and shell impact mechanics are preserved, allowing for effortless roaming.
- [DONE] Resolved "Stuck Near Obstacles / Buildings" issue: Migrated both player and enemy physical bodies from rectangular boxes to upright cylinders (`addCylinder`). Symmetrical circular bounds eliminate corner sweep penetration when turning near walls, while reduced friction (0.05) delivers butter-smooth sliding along static geometries.
- [DONE] Corrected Steering Inversion: Inverted the direction calculation for the player's tank steering so that pressing **A** (Left) rotates the tank correctly to the left (counter-clockwise) and **D** (Right) rotates it correctly to the right (clockwise).
- [DONE] Fixed Steering Jitter & Glitches: Refactored tank and enemy steering from physics angular velocity solvers to robust direct-integration rotation updates. This prevents back-and-forth solver conflicts and eliminates visual/physical jerking when rotating.
- [DONE] Resolved "goes in the ground one side" issue: Locked physical pitch/roll rotation (X/Z axes) to 0 every frame for both player and enemy tanks, ensuring collision boxes stay perfectly level while visual banking remains 100% smooth via raycast normal.
- [DONE] Resolved "invisible thing blocking movement" / "cant roam" issue: Transitioned player and enemy movement from unstable force-PD formulas to highly responsive, direct linear velocity updates on the X and Z axes. This eliminates static friction traps and corner clipping into the floor.
- [DONE] Decoupled Projectiles from Jolt Physics: Completely replaced physical bullet bodies with a mathematical trajectory simulation (storing position, speed, and gravity vectors). Implemented geometric distance/AABB calculations for hitting player, enemies, map borders, ground, and level buildings. This prevents any physical projectile interference or visual/physical desyncs that would block the tank.
- [DONE] Integrated Arrow Keys control scheme: Registered keyboard Arrow keys parallel to WASD inputs in the input manager, allowing the player to drive using whichever layout they prefer.

## 2026-05-19
### Done
- [DONE] Fixed "Blue Screen" bug: Corrected gfx3MeshRenderer.render call in GameScreen.ts.
- [DONE] Fixed UT.ANGLE_DISTANCE TypeError in Tank.ts (added local helper).
- [DONE] Fixed visual "breaking apart" of tanks by implementing a strict Parent-Child Matrix hierarchy using `UT.MAT4_MULTIPLY` in `draw()` calls.
- [DONE] Decoupled visual updates from physics updates: `draw()` now uses stored rigid states for perfectly locked component alignment.
- [DONE] Synced projectile spawning logic with hierarchical transforms for accurate muzzle fire.
- [DONE] Corrected recoil direction (moved backward instead of forward).
- [DONE] Fixed scale multiplication bugs in hierarchical enemy rendering.
- [DONE] Improved Enemy AI accuracy checks (only fires when aligned with target).
- [DONE] Fixed Uncaught TypeError: turretQ.invert is not a function (corrected to inverse()).
- [DONE] Corrected Enemy tank dimensions and floating turret/engine offsets.
- [DONE] Stored `visualQ` in `Enemy` instances for smoother tilted rotations on hills.
- [DONE] Cleaned up redundant render/draw calls.
- [DONE] Updated metadata.json with descriptive information.
- [DONE] Fixed Pointer Lock re-acquisition error in App.tsx (more robust silent catch for timing rejections, added cooldown handling).
- [DONE] Verified full compliance with Tier 2 Design System tokens in App HUD.

# bugReport.md

## Fixed
- [FIXED] Blue Screen: Renderer was being called incorrectly in GameScreen.ts.
- [FIXED] Component Desync: Tank components separated during movement due to lag and incorrect offsets.
- [FIXED] Pointer Lock: Safeguarded re-acquisition after user exit with robust silent promise handling.
