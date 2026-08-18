# Multi-Person Cyber-Kawaii Poster Guide

Use this reference whenever a cyber-kawaii scrapbook poster contains two or more people. The goal is not merely to add faces; it is to make the number of people, their relationship, and the image hierarchy readable at a glance.

## Modes by group size

### Duo interaction — 2 people

- **Best for:** friends, members, partners, paired editorial portraits.
- **Hierarchy:** one foreground anchor and one slightly behind, or a balanced left/right pair with one visual lead.
- **Useful relationships:** shoulder-to-shoulder, leaning toward, facing each other, linked sleeves, shared prop, mirrored gesture, or one person looking at the other while the other looks at camera.
- **Fragments:** paired eyes, side profiles, hands/sleeves, shared accessory, two-person contact sheet, one intimate detail crop.
- **Guardrail:** separate the faces by scale, overlap depth, hair silhouette, or frame; do not let the heads fuse.

### Trio triangle — 3 people

- **Best for:** three-member profile, friendship triangle, editorial cover.
- **Hierarchy:** one center anchor plus two staggered side subjects, or a diagonal front/middle/back arrangement.
- **Useful relationships:** central member linked to both sides, two members facing the center, mirrored outer poses, or a triangular shared prop.
- **Fragments:** one crop per person plus two pair interactions and one full-trio strip.
- **Guardrail:** keep the three faces on different depth planes or in clearly separated frames.

### Small-group formation — 4–6 people

- **Best for:** group profile, comeback teaser, team or unit archive.
- **Hierarchy:** central anchor pair or center member, with secondary members in stepped rows, arcs, or diagonals.
- **Useful relationships:** coordinated gesture, alternating gaze, hand-on-shoulder chain, linked sleeves, mirrored stance, or shared object.
- **Fragments:** representative face/detail crops for every person, plus 3–5 pair or group interaction fragments.
- **Guardrail:** assign each person one stable location and one distinctive visible cue; do not duplicate faces to fill tiles.

### Ensemble contact sheet — 7+ people

- **Best for:** full roster archive, fan-zine member index, large event poster.
- **Hierarchy:** one main group image or anchor pair, followed by clearly labeled member cards and a secondary contact sheet.
- **Useful relationships:** coordinated pose, formation, synchronized gaze, repeated prop, or color-coded member positions.
- **Fragments:** prioritize individual profile cards over a crowded single hero; keep the title and roster logic readable.
- **Guardrail:** never force every member into one close-up. Use smaller but distinct cards and state the exact count.

## Relationship planning matrix

Before generation, write a compact plan with these fields:

```text
Subject count: exactly [N]
Subject mapping: A = reference 1, B = reference 2, C = reference 3...
Mode: [duo interaction / trio triangle / small-group formation / ensemble contact sheet]
Primary hierarchy: [A foreground, B behind / center A with B and C sides / anchor pair + secondary members]
Distance: [touching / near / conversational / separated in frames]
Contact: [linked sleeves / hand on shoulder / shared prop / no contact]
Action: [specific body action for each subject]
Gaze: [camera / toward each other / alternating / synchronized]
Emotion: [playful / intimate / competitive / celebratory / calm]
Individual cues: [hair, garment, accessory, color, pose for each person]
```

Avoid vague direction such as “make them close” or “show teamwork”. Replace it with visible geometry and behavior: “B leans from the rear right, cheek near A’s shoulder, one hand lightly holding A’s sleeve; A faces camera; B looks toward A.”

## Reference and identity rules

- Assign each supplied person image to one subject before writing the prompt.
- Preserve each person’s distinctive hair shape, face proportions, garment silhouette, accessory, and color cue.
- Use the group reference for pose and spacing only if it does not override the individual references.
- Use a style reference for layout, material, color, typography behavior, and density—not for identity, exact text, logo, or exact arrangement.
- Repeat identity anchors in the main hero and only a few supporting fragments; excessive repeated close-ups increase face drift.
- If the references have incompatible visual temperatures or image quality, normalize them through the selected substyle’s lighting and material system rather than inventing a new person.

## Substyle adaptation for groups

- **Sweet Deco Pop:** use linked bows, heart frames, pair stickers, and rounded spacing; keep the interaction warm and legible.
- **Cyber Chrome Idol:** use a profile card per person, chrome separators, and a lower group information rail.
- **Street Sport Pixel:** use formation, diagonals, garment/sneaker evidence, and a team stat bar.
- **Soft Pastel Diary:** use overlapping translucent cards and gentle pair moments; leave more breathing room.
- **Glossy Fan-Zine Archive:** make the duo or anchor group the main cover image, then distribute paired details and member archive cards around it.
- **Black-Pink Cyber Doll:** use chain, lace, hard rim light, and asymmetrical depth; prevent black backgrounds from swallowing faces.
- **Botanical Y2K Memory:** use shared sunlight, leaves, and paired outdoor gestures without replacing the natural setting.
- **Browser Profile Archive:** give each member a distinct profile window or avatar tile and keep the relationship in a shared tab or header.
- **Hyperpop Colorburst:** use one dominant color field for the formation and secondary color accents to distinguish people; do not flatten them into silhouettes.

## Prompt insert

```text
Show exactly [N] people, using reference image [mapping] for each individual subject. Preserve distinct identity cues: [A cue], [B cue], [C cue]. Compose them as [mode]. [Describe foreground/background or center/side hierarchy]. Their distance is [distance]; their physical relationship is [contact]; their actions are [action]; their gazes are [gaze]. Keep every face, hairstyle, garment silhouette, hand, and limb clearly separated and anatomically correct. Create supporting fragments only from these same subjects: [fragment list]. Do not add unrelated people, duplicate a face, merge heads, swap identities, or leave limb ownership ambiguous.
```

## Multi-person QA checklist

- Exact number of people is visible in the main composition and fragments.
- Each person has a recognizable, non-duplicated identity cue.
- Faces do not merge; eyes, hairlines, hands, and shoulders have clear ownership.
- Distance, contact, action, and gaze match the relationship plan.
- The selected substyle remains dominant after adding group information.
- Supporting fragments reinforce the relationship rather than adding random faces.
- Title and labels do not cover eyes, mouths, hands, or the interaction point.
- Light direction, skin highlights, color temperature, and shadows agree across all people.
