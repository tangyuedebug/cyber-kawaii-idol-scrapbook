---
name: cyber-kawaii-idol-scrapbook
description: "Create original Y2K cyber-kawaii idol fan-zine scrapbook posters from supplied reference images or briefs, supporting single portraits, duos, trios, small groups, and ensemble layouts. Provide reference-based single or combination style recommendations and a required substyle-selection stage. Use for maximalist idol collages, K-pop or pop-star moodboards, 2000s digital scrapbook covers, deco-sticker portraits, glossy fan magazines, street-pixel posters, chrome idol pages, group profile posters, and cyber-kawaii editorial posters. Analyze each subject and their relationships, say when no coherent recommendation exists, present distinct substyles before generation when none is selected, then build a clear focal hierarchy with portraits, interaction fragments, stickers, interface marks, short decorative typography, candy-color accents, flash lighting, and tactile print or screen texture."
---

# Cyber-Kawaii Idol Scrapbook

Create original maximalist idol-editorial posters with the visual language of a 2000s fan zine, Y2K desktop scrapbook, cyber-kawaii deco page, and glossy pop-fashion collage. Treat the reference as visual evidence, not a layer to copy. Preserve useful relationships such as the hero crop, pose, color temperature, and styling cues while inventing a new graphic system, text, arrangement, and supporting fragments.

Use the built-in image-generation capability for raster output. Do not expose the internal prompt by default. If the user asks only for a prompt, return the copy-ready prompt and negative prompt without generating an image.

## When this style is selected

Use this skill when the user asks for or selects any of these directions: Y2K idol scrapbook, cyber-kawaii collage, 2000s fan magazine, K-pop fan-zine, deco sticker portrait, glossy pop scrapbook, maximalist idol moodboard, digital-girl collage, or sweet-cool celebrity editorial collage.

This is a fixed macro-style skill with multiple named substyles. When it is explicitly invoked without a substyle, show the complete substyle menu and pause before generation. When the user names a substyle, treat that substyle as selected and proceed to art direction and generation; do not ask the user to choose among unrelated macro-style families. If the user asks for alternatives outside this macro-style, return to the general fashion poster skill's style-selection stage.

## Substyle Selection Gate

Use this gate whenever the user invokes this skill without naming a substyle. Never call image generation during this stage.

1. Inspect the reference's subject, pose, clothing, palette, light, and likely communication function.
2. Present all nine substyles from `references/substyles.md`, adapting the one-line fit note to the reference. Each option must state its layout, palette, typography, image strategy, lighting/material, and key difference.
3. End with: “请选择子风格编号；可选 1 个，也可选 2 个融合，但必须指定主风格。”
4. If the user chooses two, make the first the primary system and the second a restrained accent. Do not average all substyles into generic Y2K collage.
5. If the user says “随机选” or “直接生成”, choose one substyle deliberately and state it before generation.

If the user explicitly invokes a substyle by name, skip the menu and proceed directly to generation.

## Reference-Based Substyle Recommendation

Use this gate when the user asks for a named cyber-kawaii direction, supplies multiple reference images, or asks whether references can be combined.

1. Analyze every reference separately and assign each one a role: substyle evidence, layout, palette, typography, image strategy, lighting, or material.
2. Compare the evidence against the nine substyles. Recommend one substyle when one system clearly dominates, or recommend a primary-plus-secondary pair only when the roles are compatible.
3. Do not force a blend. If the references conflict in density, focal hierarchy, palette temperature, or function, say “没有合适的 Cyber-Kawaii 单风格或组合推荐” and state the conflict.
4. Present `推荐类型`, `主子风格`, `辅助子风格（如有）`, `参考图角色`, `保留证据`, `舍弃冲突`, and `适配原因`, then wait for confirmation before generation.
5. If the user explicitly names the substyle or confirms the recommendation, proceed to the workflow below.

## Core visual DNA

Keep one dominant focal hierarchy. In single mode this is one hero portrait; in multi-person mode it may be a dominant duo or a clearly ranked group formation. Build the surrounding density as evidence and decoration, not as competing subjects.

- Hero: one large close or three-quarter portrait, a connected duo, or a readable group formation, usually centered or slightly off-center.
- Supporting fragments: 6–16 small portrait crops, outfit details, profile strips, interaction details, or contact-sheet tiles; vary scale and angle while distributing evidence across the subjects.
- Ornaments: stars, hearts, bows, pixel icons, tiny mascots, arrows, browser-like tabs, doodle outlines, sticker frames, and handwritten labels.
- Graphic behavior: layered cutouts, glossy sticker edges, translucent interface panels, floating micro-labels, irregular borders, and occasional chrome or gel highlights.
- Reading order: hero eyes or face → oversized title → supporting fragments → micro labels and decorative marks.
- Density: maximalist, but reserve a few breathing pockets around the hero face and the primary title.

Read `references/style-card.md` for the standalone style specification, layout recipes, palette recipes, typography roles, and prompt assembly rules.
Read `references/multi-person.md` whenever the brief or references contain two or more people.

## Multi-Person Mode

Activate this mode when the user asks for two or more people, supplies multiple person references, or requests a group, duo, member, friendship, couple, team, or collective poster. Preserve the original single-person mode when only one subject is requested.

1. Count the intended subjects and label them consistently as `Subject A`, `Subject B`, `Subject C`, and so on. If each person has a separate reference, map each reference to exactly one subject; never let one reference silently define the whole group.
2. Select a relationship structure before writing the prompt: `duo interaction`, `trio triangle`, `small-group formation`, or `ensemble contact sheet`. Record the intended distance, body contact, gaze direction, pose/action, emotional relation, and visual hierarchy.
3. Give every subject a readable face, silhouette, hair/clothing cue, and position. Use a foreground/background or center/side hierarchy rather than placing every face at equal scale.
4. Describe physical relationships concretely: shoulder-to-shoulder, leaning toward, facing each other, linked sleeves, shared prop, staggered depth, mirrored pose, or coordinated movement. Do not rely on vague words such as “close” or “bonded”.
5. Keep the exact subject count explicit in the prompt and negative prompt. State `exactly two people`, `exactly three people`, or the requested group size, and forbid unrelated extra people.
6. Generate supporting fragments from the same subjects: paired eye crops, hands, sleeves, jewelry, shared props, side profiles, mirrored poses, and contact-sheet moments. Do not invent unrelated faces to fill space.
7. For groups of four or more, use a two-level hierarchy: one anchor pair or central cluster plus secondary members. Keep enough spacing between faces to prevent merging and preserve individual identity cues.
8. In the final QA, check count, identity separation, pose/action, distance/contact, gaze, limb ownership, repeated faces, and whether the selected substyle still reads clearly after adding people.

For the detailed relationship matrix, group-size recipes, and multi-person prompt template, read `references/multi-person.md`.

## Workflow

1. Inspect the supplied reference and record only visible evidence: subject, crop, pose, gaze, clothing silhouette, dominant colors, light direction, texture, and any privacy-sensitive or copyrighted marks.
2. Decide the function: fan-zine cover, solo or group idol profile, comeback teaser, moodboard, beauty editorial, archive page, or fashion campaign. Default to a 4:5 portrait poster.
3. If no substyle was supplied, stop at the Substyle Selection Gate and wait for the user's choice; if references need comparison, complete the Reference-Based Substyle Recommendation gate first.
4. Preserve two to four anchors per important subject or relationship: for example hero gaze, hair silhouette, garment color, background temperature, hand gesture, shoulder contact, or mirrored pose. Do not preserve a raw watermark, exact logo, exact magazine title, or long source text.
5. Choose the selected substyle's layout recipe, palette, typography, and material rules. Do not make every small fragment equal in size or weight.
6. Generate a fresh short text set from visible features: one 1–4 word title, one 2–6 word deck, and two to five compact labels. Use short English, Chinese, or bilingual text only; exact long copy should be added later in a layout tool.
7. Compile the prompt in this order: substyle and function → format → hero composition → supporting fragments → sticker/interface system → typography → palette → flash/light → texture → short-text limits → hard avoids.
8. Generate one finished raster poster using the supplied reference as visual study or style/composition reference. Do not claim editable layers unless separate files were actually produced.
9. Inspect the result for one clear focal point, readable short text, coherent layering, natural anatomy, correct light direction, controlled density, and no copied watermark or logo. If one major issue fails, make one targeted regeneration.

## Prompt compiler

Use natural Chinese or English for Image 2, Jimeng, or other natural-language image models. The prompt must describe the style as an original reinterpretation and must not ask for an exact celebrity or brand replica.

```text
Original [function] vertical poster, 4:5 portrait format, Y2K cyber-kawaii idol fan-zine scrapbook collage. Use reference image [mapping] for [two to four visible anchors per subject or relationship], not as a raw image to copy. Show exactly [number] people: [relationship structure], with [foreground/background or center/side hierarchy], [specific distance/contact], [specific action and gaze]. Keep each face and silhouette distinct. Surround the main formation with [number] varied mini portrait crops, interaction details, outfit details, and contact-sheet fragments from the same subjects, plus [sticker and interface motifs]. Use [layout recipe]. Typography: [display type role] for “[short title]”, [microtype role] for “[short labels]”; short readable text only. Palette hierarchy: [base], [ink], [hero color], [candy accent], [chrome or translucent accent]. Lighting: direct flash with [cool or warm ambient color], glossy highlights, soft bloom, and coherent shadows across all subjects and fragments. Material: [glossy sticker / scanned paper / halftone / browser glass / gel print]. Maximalist but controlled, with one clear focal hierarchy. Avoid copied logos, watermarks, exact source typography, long paragraphs, gibberish, random letters, unrelated extra people, merged faces, identity drift, duplicated faces, ambiguous limb ownership, distorted anatomy, extra fingers, plastic skin, chaotic neon, generic stock collage, and unreadable microtype.
```

## Hard avoids

Avoid copied logos, brand marks, exact magazine mastheads, watermarks, long paragraphs, random letters, gibberish, excessive celebrity identity replication, equal-weight grids, sticker clutter without function, neon overload, plastic skin, oversmoothing, duplicated faces, extra unrelated people, merged faces, identity drift, ambiguous limb ownership, extra limbs, distorted hands, broken clothing, inconsistent shadows between subjects, muddy color, generic stock poses, cheap 3D, glossy product mockups, and a collage so dense that the focal face, group relationship, or title loses priority.

## Return format

Return the generated image first, followed by a concise Chinese description of the visual proposition and art-direction notes covering:

- Style: cyber-kawaii idol scrapbook plus the selected substyle, with any restrained secondary influence.
- Reference anchors preserved.
- Subject count, relationship, hero/focal hierarchy, and fragment layout.
- Typography and generated short text.
- Palette hierarchy.
- Flash lighting and material texture.
- One-sentence QA note.

If the user explicitly asks for the prompt, include the Chinese or English copy-ready prompt and negative prompt after the notes.

## Resources

- `references/style-card.md`: macro-style specification and reusable variation recipes.
- `references/substyles.md`: the nine selectable substyles and their detailed prompt recipes.
