# 0.5.2
## 11/28/2026 
- Added options "resumeDistance" and "resumeTolerance" to moveTo and turnTo. This is to avoid stuttering when avatar was continuosly following a target TransformNode. Avatar would reach the target , go into idle but becuase the target keeps moving, in the next frame Avatar would be behind and would immdiately start walking  again. Now it will only follow if it is behind by the resume distance whihch should noramlly be more than the arrivalDistance. See `docs/moveto-follow-jitter.md` for discussion on this.

## 11/27/2026 
- fixed issue with moveTo and turnTo wherein if the Avatar was already within the arrival dist or angle of the target node when the moveTo or turnTo methods were invoked then it would just stop and will not follow the target node later on if it moved

## 11/22/2026
- upgraded babylonjs from 8.56.2 to 9.37.1
- documented all WEB XR related new APIs
- updated "moveTo" so that Avatar would run if shift is pressed during the moveTo
- fixed an issue with "moveTo" and "turnTo" wherein if moveTo or turnTo is called while a moveTo or a turnTo is already active the cc mode is again backed-up (from current mode which was already switched to mode 1 in the first call to moveTo or turnTo) and switched to mode 1, thus loosing the original mode.
- fixed WebXR `bindJump` regression introduced in 0.5.0-2: the left trigger fired `jump()` on every pressed event (so a held trigger re-fired) and its observer was never tracked, so it was not removed at session end and handlers accumulated across enter/exit cycles. Jump again fires once on the rising edge and the observer is detached on session end.

# 0.5.1
## 10/19/2026 

### HUD toggle consumer callback (application-facing)
- added `CharacterController.onXRHudToggle(cb)` — register a callback invoked on the rising edge of the controller input bound to the new `BindableAction.HudToggle` (default: LEFT Y button) during an XR session. The library manages no HUD itself; this simply surfaces the button press so a consuming application (e.g. an in-headset options panel) can toggle its own UI. Single-subscriber (latest registration wins); the callback persists across session enter/exit cycles; a safe no-op when XR was never enabled. Implemented as a plain callback (not a BabylonJS `Observable`) so no new import-map/bridge entries are required
- added `BindableAction.HudToggle`, default-bound to `BindableInput.LeftYButton`, wired through the existing data-driven `_wireToggle` rising-edge path and torn down with the other per-session toggle observers. It is a button action and participates in the standard mapping validation/conflict rules; it can be rebound via `setXRInputMapping` or unbound (`null`)

# 0.5.0-2
## 10/19/2026 
- In WebXR the left squeeze/grab button rather than the left thumstick press now results in fast action
- In WebXR turning head when in first person mode , no longer rotates the avatar. Avatar can only be turned using controller thumbstick. This leads to better user experience and prevents other issues. 
- TODO We still need to center the scene to where the user is lookin. So when user turns their head to look at another direction , we need to provide a controller button, pressing which would instantly rotate the avatar to this direction.
- fixed issue where jump() action command would break when another action command say walk() is executed before jump got completed
- fixed jumb button in testCommandControl
- added debug checkbox in testXR. 
- TODO Fix issue where in once debug is on , we can't turnit off
- fixed issue where turn key would result in the wrong turn animation. Example turn right key resulting in turn left animation
- TODO turnTo() action command still results in wrong animation
- simplified some AI generated overly defensive code
- TODO In WebXR 
  - add teleportation in first person mode
  - add rotation in discrete angle rather than continuously

# 0.5.0
## 09/28/2026 

### WebXR support (immersive VR/AR)
- added WebXR support directly to the library: the character controller can now drive its avatar inside an immersive VR or AR session while reusing the existing follow-camera, movement, collision, and animation behavior — a consuming application no longer needs its own XR glue
- opt-in and fully backward compatible: with XR never enabled the controller behaves exactly as before, and every public XR method is a safe no-op / inert query until `enableXR()` is called

#### new public XR API on `CharacterController`
- `enableXR(xr?)` — enable XR by adopting a provided `WebXRDefaultExperience`/`WebXRCamera`, or by passing nothing to lazily create a default experience. Asynchronous; resolves `true` on success, `false` on failure; never throws
- `disableXR()` — release the XR experience/camera and unregister; restores desktop ArcRotate mode first if a session is active; no-op when XR was never enabled
- `enterXR(type)` — enter an immersive session (`'vr'` or `'ar'`) using the `local-floor` reference space; no-op when disabled or unsupported
- `exitXR()` — exit the active session; idempotent no-op when no session is active
- `isInXR()` — `true` only while an XR session is active
- `isXRSupported()` — resolves `{ vrSupported, arSupported }`, querying `immersive-vr` and `immersive-ar` independently; resolves `{ false, false }` when `navigator.xr` is absent or XR was never enabled; never throws
- `setXRStickDeadzone(v)` — set the left-stick deadzone (default `0.15`), clamped to `[0, 1]`
- `setXROrbitAlphaRate(v)` / `setXROrbitBetaRate(v)` — orbit sensitivity, clamped to `0…0.02`; non-finite input leaves the rate unchanged
- `setXRDollyRate(v)` — dolly sensitivity, clamped to `0…0.2`; non-finite input leaves the rate unchanged
- `setXRInputMapping(mapping)` — apply a partial input mapping (overlaid on the default, then validated); returns `{ applied, rejected, reason? }` and only replaces the effective mapping when valid
- `getDefaultXRInputMapping()` / `getEffectiveXRInputMapping()` — return copies of the documented default and the current effective mapping

#### thumbstick-primary locomotion
- left thumbstick moves the avatar (`walk` / `walkBack` / `strafeLeft` / `strafeRight`) through the existing movement methods, sampled per frame with deadzone and dominant-axis gating (at most one of forward/back vs strafe per frame; ties resolve to forward/back) so backing up never drifts sideways
- movement is edge-triggered — a movement method is called only on the frame a direction's active state changes, not every frame
- clicking (pressing) the left thumbstick engages the fast/run variant matching the active direction (`run`, `walkBackFast`, `strafeLeftFast`, `strafeRightFast`); releasing switches back to the normal variant, and the two speeds are never active at once
- left trigger jumps on the rising edge (bound only to the left controller)
- right thumbstick orbits the follow camera (alpha/beta) with dominant-axis gating (ties resolve to alpha); the right B / A face buttons dolly the camera (radius) in / out; the left X button toggles a dolly-to-avatar snap. Camera controls never rotate the avatar
- teleport and point-to-move are retained as available mechanisms but are not the active movement path

#### follow-camera mirroring
- during a session the follow `ArcRotateCamera` keeps being driven exactly as on the desktop; each frame its transform is mirrored onto the `WebXRCamera` via `setTransformationFromNonVRCamera(arcCamera, true)` and the arc camera's Y is re-applied (the mirror forces the XR camera `position.y` to zero) so the third-person follow carries into the headset without reimplementing follow math
- an initial-pose hook seeds the XR camera onto the follow pose at session start so the floor/eye-level drop never appears, with an entry-blend glide retained as a secondary smoother
- first/third-person locomotion mode selects camera coupling only (`setNoFirstPerson`), not the movement mechanism; the A/X face button toggles it in-session (blocked toggles toward first-person give best-effort haptic feedback)
- desktop state is preserved and restored around a session: keyboard input is disabled (controller kept running) on enter and restored on exit, ArcRotate mode is restored, and all per-session observers/captures are torn down so repeated enter/exit cycles never accumulate handlers; collision handling, slope limits, and animation behavior are untouched

#### configurable input mapping
- which controller input drives which action is data-driven, not hardcoded: `BindableAction` (`Move`, `FastModifier`, `Jump`, `CameraOrbit`, `CameraDollyIn`, `CameraDollyOut`, `DollyToAvatarToggle`, `LocomotionModeToggle`, `Teleport`) is bound to `BindableInput` (thumbstick axes/press, triggers, and a/b/x/y face buttons per handedness)
- a developer-supplied partial mapping is overlaid onto `DEFAULT_XR_INPUT_MAPPING` so unspecified actions keep their defaults; the merged mapping is validated (rejecting unknown enum values, input/action conflicts, and axis/button type mismatches) and only applied when valid — an invalid mapping keeps the previous one
- exported helpers `DEFAULT_XR_INPUT_MAPPING`, `mergeXRInputMapping`, `validateXRInputMapping`, plus the `BindableAction`/`BindableInput` enums and `XRInputMapping`/`MappingResult` types

#### new `src/xr/` modules
- WebXR code lives in its own cohesive modules under `src/xr/` (the historical single-file convention is relaxed for this feature; the existing core classes in `src/CharacterController.ts` are unchanged):
  - `XRController.ts` — BabylonJS-facing glue owned by a `CharacterController` instance: session lifecycle, per-frame stick sampling, camera orbit/dolly/follow, data-driven controller binding, ray management, teleport/point-to-move retention, and desktop preserve/restore
  - `XRLocomotion.ts` — pure first/third-person state machine plus `mapStickToIntent` / `neutralMoveIntent` and the `MoveIntent` / `StickInput` / `LocomotionMode` / `ToggleResult` types (no BabylonJS scene)
  - `XRSupport.ts` — pure `detectXRSupport` / `computeXRSupportResult` and `XRSupportState`
  - `XRInputMapping.ts` — the `BindableAction` / `BindableInput` enums, mapping types, default mapping, merge/validate functions, and the WebXR component-id constants
- the public XR types/enums/functions are re-exported from the `CharacterController` entry point so consumers import them from the library root, and they appear in the shared `dist/CharacterController.d.ts`
- ESM import-map (`webpack.es-externals.js`) and bridge (`src/_babylonjs-esm-bridge.js`) updated for the new BabylonJS WebXR types; the dual UMD/ESM build shape is unchanged
- the three pure modules are unit- and property-tested without a scene; the `XRController` glue is tested against mocked BabylonJS

## 09/26/2026 0.4.8

### active action query
- new API: `getActiveActions(): string[]` — returns the list of actions the character is currently performing (e.g. `["walk", "turnLeft"]`), since the character can do several things at once even though only one animation plays per frame
- fast variants are reported when the speed modifier is active (e.g. `"run"` instead of `"walk"`, `"turnLeftFast"` instead of `"turnLeft"`)
- physics-driven states (`fall`, `slideBack`) are folded in from the action resolved for the current frame, since these are not expressible via input flags
- returns `["idle"]` when the character is doing nothing; remains accurate for animation-less meshes and while paused via `pauseAnim()`
- internal: added `_activeActData` field, assigned each frame in `_moveAVandCamera()` independently of the animation/sound transition state (`_prevActData` is left untouched)

### character/avatar API rename
- new API: `setCharacter()`, `getCharacter()`, `setCharacterSkeleton()` — preferred names aligning with the library's "character" terminology
- deprecated: `setAvatar()`, `getAvatar()`, `setAvatarSkeleton()` — kept as backward-compatible aliases that delegate to the new methods; marked `@deprecated`, to be removed in a future release
- no behavior change — the new methods are the real implementations; the old names simply forward

### tst file testCommandControl streamlined
- uses the new api getActiveActions() to decide which action button to show as active

### docs
- README: documented `getActiveActions()` under "Checking movement state"
- README: added deprecation table mapping the old avatar methods to their character replacements

## 06/21/2026 0.4.7

### Published 0.4.7

## 06/11/2026 0.4.7-alpha11

### moveTo / turnTo handedness fix
- fixed: `moveTo()` and `turnTo()` now work correctly for RHS characters (e.g. GLB models) in LHS scenes
- fixed: navigation code now uses `_getAvatarRotationY()` / `_setAvatarRotationY()` instead of direct `rotation.y` access — fixes GLB models that use `rotationQuaternion` (previously the current rotation was always read as 0, causing turnTo to never stop)
- fixed: `directionAngle()` now properly uses the `isLHS_RHS` parameter to flip the `faceForward` logic for meshes with a handedness mismatch (e.g. GLB in LHS scene, .babylon in RHS scene)
- all `directionAngle()` call sites now pass `this._isLHS_RHS` instead of hardcoded `false`
- known limitation: GLB turn animation plays the wrong direction in RHS scenes (cosmetic only — the actual rotation/convergence is correct)

## 06/06/2026 0.4.7-alpha10

- turn-in-place: new configurable option `setTurnInPlace(b)` / `isTurnInPlace()` — when true (default), the avatar does not move forward/backward while smooth turning, preventing arc drift
- `turnInPlace` added to CCSettings for save/restore via getSettings()/setSettings()
- first-person mode: smooth turn speed is automatically set to 0 (instant rotation) on entering first-person; restored on exit

## 06/06/2026 0.4.7-alpha9

### TypeScript upgrade (4.9 → 6.0)
- upgraded TypeScript from ^4.9 to ~6.0.3 (aligns with BabylonJS 9.x which uses ~6.0.2)
- tsconfig changes required by TS 6.0:
  - added `"ignoreDeprecations": "6.0"` — suppresses deprecation warnings for `target: "es5"` and `moduleResolution: "node"` (these will be removed in TS 7.0)
  - added `"strict": false` — TS 6.0 defaults strict to true; explicitly disabling preserves existing behavior
  - added `"skipLibCheck": true` — avoids type conflicts between BabylonJS 8.x WebGPU declarations and TS 6.0's updated lib.dom.d.ts
  - added `"rootDir": "src"` — TS 6.0 requires explicit rootDir when outDir is set
  - moved `lib` into `compilerOptions` and expanded to `["dom", "es2017"]` — needed for `Array.includes()` and `Object.values()` which were previously resolved implicitly
- no source code changes required
- all builds (UMD production, UMD dev, ESM) and all 272 tests pass

### BabylonJS 9.x upgrade risk analysis
- documented upgrade risks for eventual migration from BabylonJS 8.x to 9.x:
  - HIGH: Audio engine overhaul (Sound/PlaySoundAction deprecated in favor of V2 audio)
  - HIGH: UMD `babylonjs` package instability (namespace loading-order regressions in 9.5.0, since patched)
  - HIGH: `@babylonjs/core` sub-path restructuring (new "pure barrel" in 9.8+ may affect ESM externals map)
  - MEDIUM: ArcRotateCamera right-handed scene fix (8.10.1+)
  - MEDIUM: TypeScript version gap (now resolved by this upgrade)
  - MEDIUM: moveWithCollisions multi-call per frame (existing limitation, not new)
  - LOW: Ray/PickingInfo/mesh/animation APIs unchanged

## 06/06/2026 0.4.7-alpha8

### smooth turning fix
- 180° tiebreaker: when the target angle is exactly 180° from current, rotation always goes clockwise (viewed from above) regardless of avatar facing or coordinate system handedness — prevents positional drift from alternating left↔right or forward↔back key presses

### three-stage jump
- added three-stage jump sequence: pre-jump → jump → post-jump, implemented as a state machine layered on existing jump logic
- each stage is gated by animation existence — if no pre/post animation is registered, that stage is skipped (fully backward compatible)
- new `const enum JumpStage { NONE, PRE_JUMP, JUMP, POST_JUMP }` drives the state machine
- `_doJump(dt)` refactored into a dispatcher: routes to `_beginJump`, `_doPreJump`, `_doJumpAirborne`, or `_doPostJump` based on stage
- new API: `setPreIdleJumpAnim()`, `setPostIdleJumpAnim()`, `setPreRunJumpAnim()`, `setPostRunJumpAnim()` for registering pre/post jump animations
- new ActionMap entries: `preIdleJump`, `postIdleJump`, `preRunJump`, `postRunJump` (auto-detected from skeleton/AnimationGroups)
- auto-detection guard: manually registered animations are preserved (not overwritten by auto-detection)
- input gating: jump key ignored during PRE_JUMP and JUMP stages; buffered during POST_JUMP (at most 1); movement keys ignored during PRE_JUMP and POST_JUMP
- programmatic `jump()` method respects three-stage sequence (ignored if jump already in progress or in free-fall)
- `_endJump()` now transitions to POST_JUMP when post-animation exists; new `_endJumpFull()` handles full state cleanup
- `_getAnimDuration(actData)` helper computes animation duration from frame count, fps, and rate (with graceful degradation for missing data)
- added 16 property-based test files (vitest + fast-check) covering all 15 correctness properties plus animation duration

### jump sound fix
- fixed: jump sound no longer fires during pre-jump and post-jump stage transitions
- sound now plays exactly once at liftoff (first airborne frame) and once at landing (`_endJump`)
- `setSound()` now nulls out `idleJump`, `runJump`, `preIdleJump`, `postIdleJump`, `preRunJump`, `postRunJump` sound entries (jump sound is played explicitly, not via animation-change detection)

## 06/01/2026 0.4.7-alpha7

### test page improvements 
combine testAnimationRange.html and testAnimationGroup.html into one page namely testArAg.html

## 05/31/2026 0.4.7-alpha6

### turn direction & animation fix
- fixed NPC turn direction: `turnLeft`/`turnRight` now rotate relative to the character itself, independent of camera position and face-forward setting
- fixed NPC turn animation in right-handed scenes: animation selection accounts for `_rhsSign` so the correct animation plays in both LHS and RHS
- fixed mode 0 avatar turn animation in right-handed scenes: animation now flips with `_rhsSign` to match the reversed visual direction
- fixed navigation mode (turnTo) animation: `turnLeft` command plays `turnRight` animation (and vice versa) to match the actual visual rotation direction
- added `tests/turn-direction-animation.test.ts` with 35 tests covering all four turn branches (NPC, mode 0, mode 1 avatar, navigation)

### test page improvements 
added npc to tst/testCommandControl. deleted the separate test page for npc.

## 05/30/2026 0.4.7-alpha5

### camera elastic springback — alpha/beta angle restoration
- springback now restores camera alpha (horizontal) and beta (vertical) angles after an obstruction clears, not just radius
- angles are captured on first obstruction push-in and restored using the same step-based deceleration formula (`remaining / steps`)
- concurrent mode: when avatar is stationary and obstruction clears, angles and radius restore simultaneously
- angle-priority mode: when avatar moves forward while camera is displaced, angles restore first; radius restoration begins only after a ray cast confirms the restored angle position is clear
- if the restored angle position is blocked, angle targets are cleared and radius-only springback continues
- new obstruction during angle restoration pauses angle steps, applies push-in, and resumes restoration when clear
- user angle changes during springback are detected and update the restoration target to the user's new preferred angles
- new API: `setSpringbackAngleRestore(b)` / `isSpringbackAngleRestore()` — independent toggle for angle restoration (default: enabled)
- toggling off during active recovery stops angle steps immediately; toggling on resumes toward stored targets
- angle restoration requires radius springback (`_springback`) to also be enabled
- `springbackAngleRestore` added to CCSettings for save/restore via getSettings()/setSettings()


### onComplete callbacks for moveTo / turnTo
- added `onComplete` option to `MoveToOptions` — callback fires when character arrives at target
- added `onComplete` option to `TurnToOptions` — callback fires when character finishes rotating
- in node-follow/track mode, callback fires each time the character reaches the node (re-arms when movement resumes)
- callbacks are NOT invoked on cancellation (keyboard, manual command, or explicit stop)
- `moveToStop()` and `turnToStop()` now invoke the onComplete callback before clearing state

### turnTo mode 1 fix
- fixed turnTo direction in mode 1: navigation now bypasses camera-relative sign logic so turnLeft/turnRight commands produce correct rotation direction

### keyboard cancel improvement
- keyboard press now only cancels navigation if moveTo or turnTo is actually active (avoids unnecessary action resets)
- added `_act.reset()` call after cancellation to clear stale action state

### cancel state cleanup
- `_cancelMoveTo()` and `_cancelTurnTo()` now fully reset state: clear onComplete callback, completeFired flag, and restore saved mode

### turnTo rotation normalization
- avatar rotation.y is now normalized to [-π, π] before computing shortest-arc delta, preventing unbounded drift from repeated turn commands

### camera elastic springback — ellipsoid-based clearance
- elastic camera movement now accounts for camera ellipsoid size (uses `Math.max(ellipsoid.x, ellipsoid.z)` as clearance radius)
- camera stops moving when within ellipsoidRadius of target (instead of hardcoded 0.1)
- elastic step distance subtracts ellipsoidRadius to prevent camera from clipping into obstructions
- springback obstruction check subtracts ellipsoidRadius from pick distance for accurate clearance comparison

### test page improvements (tst/testCommandControl)
- boxes renamed with colors (red-box, green-box, yellow-box, blue-box) and given colored materials
- button toggle logic refactored: only one movement action active at a time (mutual exclusion)
- camera radius increased from 5 to 12 for better visibility
- lighting adjusted for better scene visibility
- `turnTo` button now demonstrates `onComplete` callback (logs rotation.y)

### README updates
- documented `onComplete` option for both `moveTo()` and `turnTo()` with examples and parameter tables

## 05/29/2026 0.4.7-alpha4

### documentation improvement

### bug fix. 
- In case of animation groups, set action api (like setIdleAnim) wasn't working
- es vs umd issues fixed. now consumer has to add /es or/umd to import of charactercontroller

## 05/26/2026 0.4.7-alpha3

### moveTo / turnTo navigation APIs
- added `moveTo(target, options?)` — move character toward a Vector3 position or follow a TransformNode
- added `moveToStop()` — cancel active moveTo operation
- added `turnTo(target, options?)` — rotate character toward a Vector3, TransformNode, or by a numeric angle (radians)
- added `turnToStop()` — cancel active turnTo operation
- moveTo supports walk/run mode, configurable arrival distance, and obstruction detection (stops after 3 stalled frames)
- turnTo supports normal/fast turn speed and configurable angular tolerance
- TransformNode targets are tracked continuously (follow/track mode) until explicitly stopped
- moveTo and turnTo are mutually exclusive — calling one cancels the other
- navigation temporarily switches CC to mode 1 to prevent camera rotation interference, restores original mode on stop
- keyboard input cancels active navigation immediately (avatars with keyboard enabled)
- navigation uses a separate `beforeRender` observer that calls public command methods — no internal coupling to the CC render loop
- added `MoveToOptions` and `TurnToOptions` exported interfaces
- added 14 property-based tests validating navigation correctness properties

## 05/26/2026 0.4.7-alpha2
### dual module format support
- added ES6 module output (`dist/CharacterController.es.js`) alongside the existing UMD output
- ESM bundle imports from `@babylonjs/core` sub-paths, enabling tree-shaking for consumers using the ES6 BabylonJS packages
- webpack config now exports an array of two configurations (UMD + ESM) from the same source
- added `src/_babylonjs-esm-bridge.js` — bridge module that re-exports BabylonJS types from their individual `@babylonjs/core` sub-paths
- added `webpack.es-externals.js` — import map defining the type-to-subpath mapping for all 25 BabylonJS types used
- added `module`, `exports`, `peerDependencies`, and `peerDependenciesMeta` fields to `package.json`
- both `babylonjs` and `@babylonjs/core` declared as optional peer dependencies at `^8.0.0`
- no changes to the source file — single `src/CharacterController.ts` still imports from `"babylonjs"`
- UMD output unchanged (fully backward compatible)
- added tests: import map completeness, webpack config structure, package entry points, ESM output integration, ESM externals property test

## 05/25/2026 0.4.7-alpha1
- test command control ui improved

## 05/23/2026 0.4.6
### smooth turning
- added smooth turning: avatar now rotates gradually toward the target direction when turningOff is enabled in mode 0, instead of snapping instantly
- new API: `setSmoothTurnSpeed(degreesPerSecond)` / `getSmoothTurnSpeed()` to configure rotation speed (default 360°/s)
- `smoothTurnSpeed` added to CCSettings for save/restore via getSettings()/setSettings()
- smooth rotation uses shortest-arc interpolation with frame-rate-independent step and snap-to-target on convergence
### improved camera springback
- added elastic camera springback: camera automatically recovers to its pre-obstruction radius once an obstruction clears
- camera holds its world position while displaced — avatar walks away and distance restores naturally
- springback uses step-based deceleration (remainingDistance / steps) for smooth motion
- forward ray check prevents jitter by verifying the path is clear before springing back
- smooth stop at obstruction point (no snap) eliminates jitter when camera hits obstructions
- user scroll immediately cancels springback — user always has manual control priority
- springback works through first-person mode: camera holds position and exits FP as avatar moves away
- new API: `setCameraElasticSpringback(b)` / `isCameraElasticSpringback()` to enable/disable springback (default: enabled)
- new API: `setSpringbackSteps(n)` to configure springback deceleration speed (default 50, clamped to [1, 1000])
- `springback` and `springbackSteps` added to CCSettings for save/restore
- added test framework: Vitest + fast-check with property-based tests for rotation correctness
- added `npm test` script

## 05/22/2026 0.4.5
- updated readme. added missing api.
- updated demo and tst html to load inspector from cdn and enabled audio engine v1

## 02/17/2026 0.4.4-alpha.13
- the avatar can now have quaternion rotation. The app can now handle both quaternion or euler rotation

## 01/23/2026 0.4.4-alpha.12
- fixed issue with npc faceforward issue.
- serialize animation blending value (set with enableBlending())
- serialize avatar ellipsoid and ellipsoid offset
- fixed bug in showEllipsoid wherein calling show true multiple times would result in multiple ellipsoids

## 07/20/2025 0.4.4-alpha.11
- steps detection issues resolved
- removed lots of dead code related to free fall and going down steep slope
- automated step creation in tesfile

## 07/20/2025 0.4.4-alpha.10
- optimized pickray (for step and slope detecion) drawing for debug.  
  is turnd on or off by call to showEllipsoid
- steps detection improvement but still buggy
- some test file refactoring
