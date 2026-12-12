---
name: party-theme-art-quality
description: "Party theme handoff art (Little Costa Rica): user wants top \"Hollywood\" quality, crisp fur/feathers, GPU cost irrelevant; overnight autonomy 2026-12-11"
metadata:
  node_type: memory
  type: project
  originSessionId: 49162e32-d0eb-432b-a7b0-dce38053fbed
  modified: 2026-12-12T06:54:10.376Z
---

The party theme handoff (~/agent-ci/party_theme_handoff, art from the Mac's RESUME.md) must be top quality: the user said
(2026-12-11) highly detailed, crisp fur and feathers "doesn't matter if it takes more effort", then "continue working
overnight on top images, Hollywood quality".

**Why:** the art goes on a public party site; the style bible demands accurate, precise animals and places.
**How to apply:** prefer the slow, full-quality path (full FLUX.2 dev refine, full Wan without the speed LoRA) over
speed; judge loops on >=300 px frames (faces fail at small size); decide picks alone overnight and log every decision in
HANDBACK.md. Never generate the Akamai logo (composite with tools/logo.py); remove painted signatures with
tools/unsign.py, never by FLUX inpaint (it paints new ones). The "fine light filigree" painted on every animal is the
HOUSE STYLE (docs/STYLE_BIBLE.md "Ornament lives on the fabric"), not a defect: never remove it (2026-12-12 I wrongly
repainted it off the hummingbird and had to revert). Read STYLE_BIBLE before calling any painted motif an artifact. Related: [[comfyui-two-instances]], [[autonomous-progression-policy]].
