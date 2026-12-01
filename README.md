# Malachi Rugby

Malachi Rugby is a React + TypeScript + Three.js rugby game.

## Run locally
1. Install Node.js 20.19+ (or a compatible current LTS release).
2. Install dependencies with `npm install`.
3. Copy `.env.example` to `.env.local` and add the required keys only for services you intend to use.
4. Run `npm run dev` for local development.
5. Run `npm run build` for the production web build.

## GitHub Android build
The repository includes `.github/workflows/build.yml`.
1. Upload the extracted project contents to a GitHub repository.
2. Open **Actions** and select the `build` workflow.
3. Run the workflow (or push a commit to trigger it).
4. If the workflow succeeds, download the `apk` artifact from that run.

The workflow currently creates a debug APK for testing. It is not a signed Play Store release. A store release needs a private signing key stored as GitHub Actions secrets.

## This upgrade
This update builds on the original game rather than replacing it. It retains the existing teams, tournament/career systems, player rigs, kit identities, match controls, stadium layout, goalpost placement, rugby laws and set-piece systems.

Changes in this package:
- More fabric-like jersey material and subtle kit seam details while preserving team colors, patterns, numbers and sponsor marks.
- More natural capsule-shaped crowd silhouettes and a higher crowd instance count at each stadium tier.
- Richer, darker turf stripe colors to reduce the overly bright mint-green appearance in the supplied gameplay screenshot.
- Slightly more restrained rendering exposure for better contrast under day and night lighting.
- More matte goalpost finish and a slightly strengthened crossbar.
- More controlled oval-ball bounce energy and lateral bounce variation, while retaining spin, flight, trail and grubber behavior.
- More competitive away-team AI: capped tier-based movement pace and reaction boost, stronger attack intent, and an additional defensive presser at the highest tiers.

## AI tuning notes
The away AI pace multiplier is capped at 1.14 and scales with `aiSkillMult`; it does not teleport players or change the human-controlled side's base movement. Defensive pressure increases from one/two pressers to three only at the highest AI tier. AI attack intent is modestly scaled by tier.

## Verification status
The ZIP archive is checked for integrity. A full dependency install, production build, Android Gradle build and live-match visual test must still be run in GitHub Actions / on the target Android device before treating this package as release-ready.

## Security
Do not commit `.env.local`, private API keys, Firebase service-account files, or Android signing keys. Use GitHub Actions secrets for private build credentials.
