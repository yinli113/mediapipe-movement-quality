---
name: mediapipe-movement-quality
description: Build, review, debug, and improve browser-based human movement analysis apps that use MediaPipe or 2D pose landmarks. Use when working on video ingestion, frame sampling, pose tracking, overlay rendering, landmark quality, event detection, movement-phase sequencing, derived metrics, cautious biomechanics terminology, dashboard filtering, developer diagnostics, or regression tests for golf, gait, posture, rehab, sport, or similar movement apps.
---

# MediaPipe Movement Quality

Use this skill as the engineering and product-quality layer for MediaPipe-based movement apps. It helps Codex preserve analysis integrity while improving overlays, event displays, diagnostics, charts, and user-facing wording.

## Operating Principles

1. Inspect the current pipeline before editing: video ingestion, frame timing, pose sampling, smoothing, metrics, event detection, display filtering, charts, reports, and tests.
2. Separate visualisation changes from biomechanics/event logic unless the user explicitly asks to change detection.
3. Distinguish `signal detected` from `valid event confirmed`. A detected timestamp is not automatically safe to show to users.
4. Preserve raw observations and rejected candidates for developer diagnostics; keep ordinary dashboards clean.
5. Use cautious language for video-only inference. Say movement proxy, centre proxy, pelvis-height change, knee movement, or lead-side movement. Do not claim force, pressure, load, muscle activation, or true whole-body COM unless the measurement model supports it.
6. Validate phase order and event windows before displaying events as confirmed findings.
7. Keep charts, overlays, side panels, and reports aligned to the same event contract.
8. Verify with tests and, for UI/overlay changes, browser screenshots or visual checks across relevant frames and backgrounds.

## Workflow

### 1. Map the Pipeline

Identify the authoritative source for:
- sampled video frames and timestamps
- raw, interpolated, and smoothed landmarks
- scale references and lead/trail mapping
- metric series
- swing or movement phase anchors
- biomechanical movement events
- dashboard event filtering
- chart event labels
- overlay drawing
- report generation

Use one authoritative draw path for uploaded-video overlays when possible. Prefer `requestVideoFrameCallback` or timestamp-synchronised rendering for replay, with interpolated display samples if needed. Keep smoothed samples for analytics when the project already uses them.

### 2. Protect Event Semantics

For a complete golf swing, phase anchors must be chronological before they are displayed as confirmed:

`address < takeaway_onset < top_of_backswing < transition/early_downswing < impact_proxy < finish`

If a phase anchor violates this order, hide it from the main dashboard and chart labels. Do not move it to a guessed timestamp. In developer mode, retain the rejected value with a reason such as `occurred before takeaway onset` or `occurred before top of backswing`.

For secondary biomechanical events, use broad phase windows instead of one rigid universal sequence. Examples:
- lead foot stabilisation: late backswing to transition
- lead knee maximum flexion: late backswing to early downswing
- lead knee extension onset: after lead knee maximum flexion, before impact
- lead hip rise onset: transition to mid-downswing
- pelvis targetward translation onset: late backswing to early downswing
- torso-centre targetward shift onset: late backswing to early downswing
- pelvis/thorax orientation reversal: around top to early downswing
- upper-lever reversal: around top to early downswing
- radius shortening onset: early downswing to impact
- peak hand speed or shortest radius: late downswing to around impact

Display an event only when:
- the signal exists
- tracking confidence is adequate
- it is inside its permitted phase window
- sustained-motion criteria pass
- prerequisite events are valid
- timing does not contradict confirmed phase anchors

Never replace an invalid timestamp with a convenient one.

### 3. Design The Main Dashboard

Keep the always-visible event story short and biomechanically useful. For golf, prefer roughly:

- Address
- Takeaway onset
- Lead foot stabilisation
- Lead knee maximum flexion
- Top of backswing
- Pelvis targetward translation onset
- Lead knee extension onset
- Pelvis rotation reversal
- Thorax rotation reversal
- Upper-lever reversal
- Radius-shortening onset
- Impact proxy
- Finish

Move secondary events to a details panel or developer diagnostics, such as torso-centre shift, lead hip rise, thorax translation, peaks, shortest radius, and raw ankle details.

Use three states:
- Confirmed: shown normally.
- Detected but sequence-inconsistent: hidden from ordinary users; shown in developer diagnostics with reason and possible cause.
- Not detected: omitted without inventing a timestamp.

### 4. Keep Terminology Honest

Use these names unless the implementation truly supports stronger claims:
- `Torso centre` or `2D torso-centre proxy`: midpoint or weighted centre derived from shoulders and hips.
- `Whole-body COM proxy`: only when calculated from segment-mass-weighted trunk, pelvis, thighs, lower legs, arms, and head.
- `Pelvis centre`: midpoint between left and right hip landmarks.
- `Leadward movement` or `targetward movement`, not force.
- `Pelvis-height change`, not vertical force.
- `Knee movement` or `knee flexion/extension proxy`, not muscle activation.
- `Impact proxy` when ball contact is not directly detected or manually confirmed.

If an overlay label and marker refer to the same proxy, compute both from the exact same coordinate helper.

### 5. Build Movement-First Overlays

For face-on golf overlays, prioritize movement paths over reference lines:
- fixed address references: thin, dashed, medium opacity, with subtle halo
- only essential fixed vertical references by default: trail ankle, lead ankle, torso-centre proxy at address
- fixed address pelvis-height line separate from the moving current hip line
- motion trails: solid, 0.4-0.6 s history, drawn behind markers and skeleton, fading backward
- current markers: larger than trail points, high-contrast outline
- directional cue or arrowhead near newest trail segment
- moving hip line: solid line joining current left and right hip landmarks
- short trails for torso centre, pelvis centre, lead knee, and trail knee
- numeric labels: side panel or compact legend, not stacked over the head, torso, or arms
- body-angle callouts may remain visible when the user wants them, but they must not obscure movement trails

Test visibility over bright clothing, dark shirts, grass, sky, and crowd backgrounds. Preserve scaling and alignment when the video is resized.

### 6. Diagnose Failures Before Tuning

Classify problems before changing code:
- `VIDEO_INPUT`
- `TIMING_NORMALIZATION`
- `VIEW_ORIENTATION`
- `HANDEDNESS_MAPPING`
- `LANDMARK_VISIBILITY`
- `LANDMARK_CONTINUITY`
- `LANDMARK_JITTER`
- `GEOMETRIC_PLAUSIBILITY`
- `EVENT_SIGNAL_MISSING`
- `EVENT_SIGNAL_CONFLICT`
- `EVENT_ORDER_INVALID`
- `BOUNDARY_DETECTION`
- `DERIVED_METRIC_DEPENDENCY`
- `SMOOTHING_OR_FILTERING`
- `CONFIDENCE_CALIBRATION`
- `UI_ONLY`

Do not globally loosen thresholds to make one clip pass. Prefer windowed validation, better diagnostics, manual anchors, or display filtering.

### 7. Verification Standard

For implementation work, run the project’s relevant unit tests plus build/lint where available. Add focused regression tests for:
- invalid phase anchors being hidden
- rejected events appearing only in developer diagnostics
- lower-body events displaying when valid
- terminology mappings such as COM proxy to torso-centre when appropriate
- overlay coordinate consistency and resize alignment when feasible

For UI overlay work, capture before/after screenshots at meaningful frames: address, top, early transition, and impact.

## References

- Read `references/dashboard-contract.md` when changing dashboard, chart, side-panel, or diagnostic JSON behavior.
- Read `references/diagnostic-playbook.md` when investigating a failed analysis, replay issue, low tracking confidence, or suspicious event ordering.
