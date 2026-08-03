# Movement Dashboard Contract

## 1. Display States

Every detected event should be classified before display:

- `confirmed`: show in ordinary dashboard.
- `detected_sequence_inconsistent`: hide from ordinary dashboard; show in developer diagnostics with timestamp, reason, and possible cause.
- `not_detected`: do not show a row and do not invent a timestamp.
- `manual`: show as user-confirmed and preserve provenance.

A displayed event should satisfy:

```text
tracking reliable
AND inside valid phase window
AND sustained for minimum duration
AND prerequisite event valid
AND timing does not contradict confirmed anchors
```

## 2. Main Event List

For golf, the main dashboard should stay readable and movement-story focused:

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

Keep secondary analysis events in a details panel or developer mode: torso-centre shift, lead hip rise, thorax translation, peak rotational velocities, peak hand speed, shortest radius, ankle details, and raw candidate events.

## 3. Phase Anchor Rule

Main phase anchors must be chronological:

`address < takeaway_onset < top_of_backswing < transition/early_downswing < impact_proxy < finish`

If an anchor violates this order, do not show it as confirmed. Developer diagnostics may show:

```text
Excluded event
Transition detected at 167 ms
Reason: occurred before takeaway onset or top of backswing
Possible cause: address movement, snapping to a phase boundary, or tracking noise
```

Do not automatically move an invalid anchor.

## 4. Chart Axis Rule

Keep chart axes readable. Always-visible labels should be limited to strong anchors such as:

- Address
- Top
- Impact proxy
- Early follow-through when available
- Finish

Optional phase labels may include Takeaway and Mid-downswing. Dense biomechanical events should be shown as tooltips, details rows, or optional developer markers rather than permanent axis clutter.

When comparing swings, labels may include both milliseconds and percentage of analysed swing duration, for example:

```text
Top
722 ms · 56.5%
```

## 5. Overlay Contract

For face-on movement overlays:

- Reference lines are fixed from address and visually secondary.
- Motion trails are solid, more prominent than references, and fade backward over about 0.4-0.6 seconds.
- Current markers have high-contrast outlines.
- The moving pelvis/hip line connects current left and right hip landmarks.
- The fixed address pelvis-height line is visually distinct from the moving hip line.
- Labels must not crowd the head, torso, or arms.
- Coordinate helpers must be shared between reference line, marker, trail, and label for the same proxy.

Use `Torso centre` or `2D torso-centre proxy` unless a segment-weighted whole-body COM proxy is actually implemented.

## 6. Diagnostic Export

Recommended event object shape:

```json
{
  "type": "upper_lever_reversal",
  "state": "detected_sequence_inconsistent",
  "timestampMs": 56,
  "frameIndex": 2,
  "confidence": 0.61,
  "displayOnDashboard": false,
  "reason": "occurred before takeaway onset",
  "possibleCause": "address movement or tracking noise",
  "dependencies": ["takeaway_onset", "top_of_backswing"],
  "evidence": {}
}
```

Developer mode may expose raw internal names and thresholds. Customer mode should show confirmed events, limitations, and actionable capture guidance only.
