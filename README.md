# MediaPipe Movement Quality

A reusable Codex skill for building, reviewing, and debugging high-quality movement-analysis apps powered by MediaPipe or 2D pose landmarks.

This skill helps AI coding agents work more consistently on video-based movement products: clean pose pipelines, trustworthy event displays, readable overlays, cautious biomechanics language, and diagnostics that explain what failed without hiding useful signals.

## Why This Exists

Movement apps are easy to make impressive and hard to make reliable.

A pose model can detect landmarks, but a product still needs disciplined engineering around timing, smoothing, confidence, event sequencing, visual overlays, and user-facing interpretation. Without that layer, dashboards can show physically inconsistent events, overlays can drift from the video, and proxy metrics can sound more certain than the evidence supports.

**MediaPipe Movement Quality** gives Codex a practical quality framework for that missing layer.

## What It Helps With

- Video ingestion, frame sampling, replay, and timestamp alignment
- MediaPipe landmark quality, continuity, jitter, and confidence handling
- Raw, interpolated, and smoothed landmark pipelines
- Movement event detection and display validation
- Phase-order checks for swing, gait, sport, rehab, and posture workflows
- Clear separation between detected signals and confirmed user-facing events
- Movement-first overlays with trails, reference lines, marker hierarchy, and resize-safe alignment
- Dashboard and chart filtering that keeps the main story readable
- Developer diagnostics for rejected events, missing metrics, and confidence failures
- Careful biomechanics wording for video-only inference
- Regression-test expectations for movement analysis apps

## Core Product Principle

The skill teaches agents to separate three things that are often mixed together:

1. **A landmark signal exists**
2. **A movement event was detected**
3. **A valid event should be shown to the user**

Only the third belongs in a clean customer-facing dashboard.

Rejected or sequence-inconsistent events should remain available in developer diagnostics, with reasons and evidence, instead of being silently guessed, moved, or displayed as if they were confirmed.

## Example Use Cases

Use this skill when asking Codex to:

- Fix a MediaPipe overlay that lags behind uploaded video playback
- Add movement trails while preserving analysis logic
- Validate whether event timestamps form a physically plausible sequence
- Improve a dashboard that shows too many biomechanical events
- Rename misleading COM labels to torso-centre or pelvis-centre proxies
- Add developer diagnostics for low-confidence landmarks or rejected event candidates
- Review a movement-analysis pipeline before changing thresholds
- Build tests for event filtering, phase order, and overlay alignment

## Biomechanics Wording Guardrails

This skill is intentionally careful with terminology.

For ordinary 2D video analysis, it prefers language such as:

- `Torso centre` or `2D torso-centre proxy`
- `Pelvis centre`
- `Whole-body COM proxy`, only when segment weighting is actually implemented
- `Leadward movement` or `targetward movement`
- `Pelvis-height change`
- `Knee movement` or `knee flexion/extension proxy`
- `Impact proxy`, unless ball contact is manually confirmed or directly detected

It avoids unsupported claims such as:

- true COM when only a torso midpoint is calculated
- ground force, pressure, load, or force transfer from video alone
- muscle activation from landmark motion alone
- exact causal claims from proxy timing

## Skill Structure

```text
mediapipe-movement-quality/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── dashboard-contract.md
    └── diagnostic-playbook.md
```

## Installation

Clone or copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/yinli113/mediapipe-movement-quality.git ~/.codex/skills/mediapipe-movement-quality
```

Restart Codex or reload skills if your environment requires it.

## Recommended Prompt

```text
Use the MediaPipe Movement Quality skill to review this movement-analysis app. Focus on video timing, pose landmark quality, event sequencing, overlay alignment, dashboard filtering, and cautious biomechanics wording. Do not change detection thresholds until you have identified the failing layer and proposed regression tests.
```

## Design Philosophy

This skill is built for movement apps where credibility matters as much as visual polish.

It encourages agents to:

- inspect before editing
- keep visualization work separate from event detection changes
- validate phase order before displaying events
- preserve raw and rejected diagnostics for developers
- keep customer dashboards readable
- test both engineering behavior and visual clarity
- avoid overclaiming what video-only pose estimation can prove

## License

Choose the license that fits your sharing goals before publishing broadly. MIT is a good default for open reuse.
