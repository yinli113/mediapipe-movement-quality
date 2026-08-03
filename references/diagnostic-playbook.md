# Movement Analysis Diagnostic Playbook

## A. Video Replay Or Frame Sampling Fails

Check:
1. Whether uploaded-video sampling is seeking deterministically and restoring playback state on failure.
2. Whether stale seek queues remain after setting address, setting finish, toggling developer overlays, or replaying trimmed swing.
3. Whether analysis and replay use source timestamps, clip timestamps, or normalized timestamps consistently.
4. Whether a failed sampling run leaves `isCapturing`, progress, or abort state stuck.

Expected fix pattern: cancel stale seeks, isolate offline sampling from replay state, and preserve manual anchors without forcing a resample unless needed.

## B. Overlay Lags Behind Video

Check:
1. Whether rendering is tied to React state updates instead of video-frame callbacks.
2. Whether displayed landmarks are selected by current video time, not last analysed frame.
3. Whether interpolated samples are available for display while smoothed samples remain reserved for analytics.
4. Whether canvas size, video intrinsic size, and CSS size are synchronized.

Expected fix pattern: use timestamp-synchronised overlay drawing with one authoritative draw path.

## C. Event Sequence Is Physically Impossible

Example: transition at 167 ms and takeaway at 389 ms.

Check:
1. Whether phase anchors are independently validated before display.
2. Whether secondary events clustered at one phase boundary are being snapped rather than detected independently.
3. Whether the main dashboard is showing raw detected events instead of confirmed events.
4. Whether developer diagnostics retain rejected timestamps and reasons.

Expected fix pattern: hide invalid anchors from customer dashboard and chart labels; keep rejected candidates only in developer mode.

## D. Lower-Body Transition Story Is Missing

Check for kinematic proxy events:
1. Lead foot stabilisation: lead ankle/heel horizontal movement falls below threshold in late backswing/transition.
2. Lead knee maximum flexion: maximum valid knee flexion estimate in late backswing/early downswing.
3. Lead knee extension onset: first sustained reduction in knee flexion after maximum flexion.
4. Lead hip rise onset: pelvis/lead-hip height begins rising relative to address context.

Do not label these as ground force, pressure, load, or muscle activation. Treat them as movement proxies that help explain sequencing.

## E. COM Or Centre Labels Are Misleading

Check:
1. Is the marker a shoulder/hip torso midpoint? Label it `Torso centre` or `2D torso-centre proxy`.
2. Is it a segment-mass-weighted model using trunk, pelvis, legs, arms, and head? Label it `Whole-body COM proxy`.
3. Is it the midpoint between left and right hips? Label it `Pelvis centre`.
4. Do the address reference line, marker, trail, and label use the same coordinate helper?

Never call a torso-centre proxy true COM.

## F. Dashboard Is Too Noisy

Check:
1. Are every reversal, peak, and onset shown as permanent rows?
2. Are phase anchors mixed with biomechanical analysis events without grouping?
3. Are invalid or low-confidence events visually identical to confirmed events?
4. Are chart labels crowding the axis?

Expected fix pattern: keep a short main movement story, move secondary events to details/developer mode, and show diagnostic exclusions only when developer mode is enabled.

## G. Visual Overlay Is Hard To Read

Check:
1. Fixed references should be dashed, thin, medium opacity, with halo.
2. Trails should be more prominent than references and fade backward.
3. Current markers should be larger with high-contrast outlines.
4. Labels should be compact and avoid covering the golfer.
5. Angles can remain visible when requested, but should not dominate movement trails.
6. Test over white trousers, dark shirts, grass, sky, and crowd backgrounds.

## Acceptance Test Template

- Existing successful fixtures retain event order and public outputs.
- Invalid phase anchors are hidden from ordinary dashboard labels.
- Rejected events remain available in developer diagnostics with reasons.
- Lower-body transition events appear when valid and are omitted when not detected.
- Torso-centre, pelvis-centre, and COM proxy terms are distinct.
- Overlay markers, trails, and reference lines stay aligned after resizing.
- Replay still works after setting address, setting finish, and toggling developer trajectory mode.
- Tests include both face-on and down-the-line examples when features are view-specific.
