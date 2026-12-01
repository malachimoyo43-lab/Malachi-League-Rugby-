# Malachi Rugby – Upgrade notes

## Visual direction
Realistic international rugby presentation, balanced with mobile performance.

## Files changed
- `src/game/rugby3dEngine.ts`: competitive away-AI pace/reaction, attack intent, tier-based defensive pressure, and controlled ball bounce.
- `src/game/stadiumBuilder.ts`: cloth-like jersey material, kit seam detailing, denser capsule-shaped crowd silhouettes, richer turf stripes, and goalpost finish.
- `src/components/PitchCanvas3D.tsx`: restrained renderer exposure for improved contrast.

## Preserved
Existing game modes, nation/team data, player rigs and animations, kit identities and numbers, stadium structure, pitch markings, goalpost positions, ball spin/flight/trail, match controls, set pieces, scoring, tournament and career systems.

## Important
The project has not been run through a complete browser or Android build in this environment. Run the GitHub Actions workflow and test a full match before release.
