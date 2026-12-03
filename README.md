# Seam Cricket Mobile — Stage 1: Test Sandbox

Stage 1 is deliberately small: **one proper pitch and ground, a bowler, a batter, nine fielders and a keeper, with real ball dynamics**, so bowling, batting and fielding can be tested and tuned. Menus, matches, tournaments, saves and store builds come in later stages (see `Docs/FEATURE_MATRIX.md`).

## Run it
1. Unity Hub → Add project → `SeamCricketMobile` (Unity **6000.6.11f1**, URP).
2. Open `Assets/_Project/Scenes/Sandbox.unity` (or menu **Seam Cricket → Create or refresh Sandbox scene**).
3. Press **Play**. The mouse stands in for touch.

## Controls (touch-first, landscape)
| Mode | What you do |
|---|---|
| **You bat** (default) | Press **NEXT BALL**. When the ball is close, **swipe**: up = straight, right = off side (screen right), left = leg side, down = behind. Faster swipe = more power. Hold **LOFT** to hit in the air, tap **DEFEND** for a dead-bat block, drag the **FOOTWORK** pad to shift your line. No swipe = leave the ball. |
| **You bowl** | Switch mode (top right). Tap the **pitch map** to choose where it lands, choose delivery (Fast / Medium / Off-spin / Leg-spin / Mixed), pace, swing and accuracy, press **BOWL**. An AI batter plays it. |
| Both | **Camera** cycles behind-batter / bowler-end / broadcast / top-down. **Slow-mo** for inspecting contact. **Setup** changes pitch type, batter hand, assist level, AI skill, field, ball condition, wind, boundary. **Replay same ball** repeats the last delivery exactly. |

The left panel explains every ball: where it pitched, swing and turn, bat contact region and sweet-spot %, bat and ball speed, timing error, launch angle, catch/drop odds, LBW reasoning.

## What is real in this stage
- **Ball**: RK4 flight at 240 Hz with gravity, drag, Magnus (spin drift/dip) and a *separate* seam-swing model (conventional and reverse swing driven by seam angle, speed, shine and wear). Bounce uses restitution plus Coulomb friction on a spinning ball, so grip, skid and turn come from physics. Four pitch types.
- **Bat contact**: swept test of a bat that moves and rotates during the step against a ball with real radius; regions (middle, edges, toe, shoulder, handle); effective-mass impulse; exactly one response per impact. Unity physics is **not** used for the ball.
- **Batting**: swipe → swing plan (direction, elevation, power, timing). Assist levels Beginner / Balanced / Simulation are bounded; contact still decides the outcome.
- **Fielding**: role-based placements, interception planning, bounded speed/acceleration/reaction, catch and drop odds with a stated reason, throws to the stumps, keeper, run-outs.
- **Dismissals**: bowled, caught, LBW (with reasoning), run-out.

## Characters and animation
Players are the **Mixamo "Remy"** rigged, textured humanoid driven by Mixamo animation clips (batting stance, two hit swings, pitching, catches, throw, run), played through an Animator with hand IK onto the physics bat. Bowling uses the free HK "Cricket Bowling Animations Pack" (8 real cricket bowling clips, Humanoid): the whole run-up and delivery plays with its own root motion, the release moment is measured from the clip, and the ball leaves the real hand height (Setup: right/left arm, pace/spin picks the clip). Batting swings are time-aligned so the clip's peak hand speed lands on the physics contact / release moment. Fielders use a real ready stance, dive left or right (one mirrored clip), scoop ground balls, play the throw clip timed to the release, and celebrate wickets; left-handers use mirrored batting clips. Primitive mannequins remain only as a fallback if the files are missing. Credits and licence notes: `Docs/ASSET_MANIFEST.md`.

## Look
Filmic post-processing (ACES tonemapping, restrained bloom, contrast/saturation, vignette, SMAA), a Poly Haven HDRI sky and PBR ground, and per-player variety (height, skin tone, hair colour). Settings are in `SandboxController.SetupPostProcessing`; reduce or remove them for low-end phones (not measured on a device).

## What is still a placeholder
- **Batting and fielding still use substitutes.** Batting uses Mixamo baseball swings (mirrored for left-handers) and fielding uses soccer-keeper clips. Only bowling has real cricket animation, from the free HK pack.
- **Kit:** everyone wears Remy's casual T-shirt and shorts. No pads, gloves, helmet or team colours yet.
- **Bat, stands, sight screens, crowd and sky** are plain procedural geometry.
- No sound, no menus, no saves. Scoring is a sandbox tally, not the full rules engine.
- Dives, scoops and celebrations are Mixamo soccer-goalkeeper and generic clips, not cricket fielding. Catch/dive reach and timing are not yet matched to the clip poses.

## Tests
```bash
Tools/run_tests.sh          # EditMode physics tests, headless
```
Scripted end-to-end run (plays real deliveries, saves screenshots to `Logs/shots`, report to `Logs/capture_report.txt`):
```bash
SEAM_CAPTURE=1 "/Applications/Unity/Hub/Editor/6000.6.11f1/Unity.app/Contents/MacOS/Unity" -batchmode -projectPath . -executeMethod SeamCricket.Editor.CaptureRun.Run -logFile Logs/capture.log
```

## Code map
`Assets/_Project/Scripts/Core` — pure simulation (ball, impact, bat contact, swing planning, delivery solving, stumps geometry).
`Assets/_Project/Scripts/Gameplay` — scene building, players, fielding AI, camera, HUD, sandbox controller.
`Assets/_Project/Scripts/Editor` — setup and capture tooling. `Assets/_Project/Tests` — EditMode tests.

World convention: +Z runs from the bowler's end to the batter's end, +Y up; seen from behind the batter, screen-right is world −X (off side for a right-hander).

## Android / iOS
See `Docs/BUILD_STATUS.md`: this Mac currently lacks the Unity Android module, a JDK and Xcode, so no phone build has been produced yet.
