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

## Multi-Reference Intent Gate

Run this gate whenever the user supplies two or more images, even if the images might show the same person. Ask before selecting a substyle or generating:

“这些图片是要做多人合照/多人海报，还是要做单人海报并把其他图片仅作为风格、构图或材质参考？”

- If the answer is **单人海报**, assign exactly one image as the identity reference for `Subject A`; treat every other image only as evidence for layout, palette, typography, lighting, pose, or material. Never introduce a second face from a style reference.
- If the answer is **多人合照/多人海报**, confirm the exact number of intended people, map each person reference to one subject, and activate Multi-Person Mode. Do not infer the final subject count solely from the number of uploaded files.
- If the user has already stated “single person” or “group of N”, use that statement as the answer but still write the mapping explicitly before generation.
- Pause after asking or confirming this intent. Do not rank substyles, write a final prompt, or call image generation until the intent and subject count are clear.

## Substyle Selection Gate

Use this gate whenever the user invokes this skill without naming a substyle. Never call image generation during this stage.

1. Inspect the reference's subject, pose, clothing, palette, light, and likely communication function.
2. Compare all nine substyles against the visible evidence, rank them by fit for the specific reference and intended function, and place the best-fitting option first. Mark the first option clearly as `最推荐 / Top Recommendation`; do not preserve the library's numeric order when it conflicts with the reference.
3. Present all nine substyles from `references/substyles.md` in that ranked order. Every style heading must show the official English name and a concise Chinese translation in the same title, such as `Glossy Fan-Zine Archive｜亮面粉丝杂志档案`. Adapt the fit note to the reference. Each option must state its layout, palette, typography, image strategy, lighting/material, and key difference.
4. After the nine single-style options, always add a `融合推荐 / Fusion Recommendations` section. Recommend 2–3 concrete primary-plus-secondary pairs when the reference supports them; rank the pairs by fit and mark the best pair `最推荐融合 / Top Fusion Recommendation`. For every pair, state the primary style, secondary style, suggested blend ratio such as `70/30`, the exact dimensions affected by the secondary style (maximum two: layout, palette, typography, image strategy, lighting, or material), the preserved anchors, the conflict being restrained, and the resulting visual proposition.
5. If no coherent fusion is supported, explicitly say `没有合适的 Cyber-Kawaii 融合推荐` and explain whether the conflict is density, palette temperature, focal hierarchy, image function, or material language. Still present the single-style ranking.
6. End with: “请选择单一子风格编号，或选择一个融合方案；融合时必须指定主风格。”
7. If the user chooses two styles, make the first the primary system and the second a restrained accent. Apply the secondary style only to the declared dimensions and keep the primary style dominant at roughly 60–80%. Do not average all substyles into generic Y2K collage.
8. If the user says “随机选” or “直接生成”, choose either the highest-fit single style or the highest-fit fusion pair deliberately. State the bilingual title(s), identify whether the result is `单一风格` or `主风格 + 辅助风格`, and explain in one sentence why it leads.

If the user explicitly invokes a substyle by name, skip the menu and proceed directly to generation.

## Reference-Based Substyle Recommendation

Use this gate when the user asks for a named cyber-kawaii direction, supplies multiple reference images, or asks whether references can be combined.

1. Analyze every reference separately and assign each one a role: substyle evidence, layout, palette, typography, image strategy, lighting, or material.
2. Compare the evidence against the nine substyles. Recommend one substyle when one system clearly dominates, and separately test whether a primary-plus-secondary pair improves the result without creating visual conflict.
3. Do not force a blend. If the references conflict in density, focal hierarchy, palette temperature, function, or material language, say “没有合适的 Cyber-Kawaii 融合推荐” and state the conflict; retain the strongest single-style recommendation.
4. Present both recommendation types when applicable: `单一风格推荐` and `融合风格推荐`. For the fusion recommendation include `主风格（中英双语）`, `辅助风格（中英双语）`, `融合比例`, `辅助风格影响维度（最多两个）`, `参考图角色`, `保留证据`, `舍弃冲突`, `适配原因`, and `风险控制`. Rank the fusion pairs and mark one `最推荐融合 / Top Fusion Recommendation` when a pair clearly leads.
5. If the user explicitly names the substyle or confirms either the single-style or fusion recommendation, proceed to the workflow below. If two styles are selected, treat the first as primary and the second as a restrained accent; do not blend more than two styles.

## Core visual DNA

Keep one dominant focal hierarchy. In single mode this is one hero portrait; in multi-person mode it may be a dominant duo or a clearly ranked group formation. Build the surrounding density as evidence and decoration, not as competing subjects.

- Hero: one large close or three-quarter portrait, a connected duo, or a readable group formation, usually centered or slightly off-center.
- Supporting fragments: 6–16 small portrait crops, outfit details, profile strips, interaction details, or contact-sheet tiles; vary scale and angle while distributing evidence across the subjects.
- Ornaments: stars, hearts, bows, pixel icons, tiny mascots, arrows, browser-like tabs, doodle outlines, sticker frames, and handwritten labels.
- Graphic behavior: layered cutouts, glossy sticker edges, translucent interface panels, floating micro-labels, irregular borders, and occasional chrome or gel highlights.
- Reading order: hero eyes or face → oversized title → supporting fragments → micro labels and decorative marks.
- Density: maximalist, but reserve a few breathing pockets around the hero face and the primary title.

Read `references/style-card.md` for the standalone style specification, layout recipes, palette recipes, typography roles, and prompt assembly rules.
Read `references/multi-person.md` whenever the brief or references contain two or more people or two or more portrait images.

## Multi-Person Mode

Activate this mode only after the Multi-Reference Intent Gate confirms a multi-person composition, or when the user explicitly requests two or more people. Preserve the original single-person mode when multiple images are confirmed as references for one person.

Use these fixed group-size modes:

- **1 person｜单人海报**: one hero portrait with supporting detail fragments from the same person.
- **2 people｜双人互动**: duo interaction with explicit foreground/background or left/right hierarchy.
- **3 people｜三人三角构图**: one center anchor plus two staggered side subjects or a front/middle/back triangle.
- **4–6 people｜多人编队**: central anchor pair or center member with stepped rows, arcs, or diagonals.
- **7+ people｜成员档案墙**: roster-led layout with an anchor group image plus distinct member profile cards; do not force everyone into one close-up.

Before writing the prompt, create a relationship plan covering exact count, reference mapping, position, distance, physical contact, action, gaze direction, and emotional relation. Read `references/multi-person.md` for the mode recipe, substyle adaptation, prompt template, and QA checklist.

1. Count the intended subjects exactly and label them consistently as `Subject A`, `Subject B`, `Subject C`, and so on. Map each person reference to exactly one subject, state the mapping in the prompt, and never let one reference silently define the whole group.
2. Select a relationship structure before writing the prompt: `single-person poster`, `duo interaction`, `trio triangle`, `small-group formation`, or `ensemble contact sheet`. Record the intended positions, distance, body contact, gaze direction, pose/action, emotional relation, and visual hierarchy.
3. Give every subject a readable face, silhouette, hair/clothing cue, and position. Use a foreground/background or center/side hierarchy rather than placing every face at equal scale.
4. Describe physical relationships concretely: shoulder-to-shoulder, leaning toward, facing each other, linked sleeves, shared prop, staggered depth, mirrored pose, or coordinated movement. Do not rely on vague words such as “close” or “bonded”.
5. Keep the exact subject count explicit in the prompt and negative prompt. State `exactly one person`, `exactly two people`, `exactly three people`, `exactly four to six people`, or `exactly [N] people`, and forbid unrelated extra people.
6. Generate supporting fragments from the same subjects: paired eye crops, hands, sleeves, jewelry, shared props, side profiles, mirrored poses, and contact-sheet moments. Do not invent unrelated faces to fill space.
7. For groups of four or more, use a two-level hierarchy: one anchor pair or central cluster plus secondary members. Keep enough spacing between faces to prevent merging and preserve individual identity cues.
8. In the final QA, check count, identity separation, pose/action, planned positions, distance/contact, gaze, emotional relation, limb ownership, repeated faces, and whether the selected substyle still reads clearly after adding people.

For the detailed relationship matrix, group-size recipes, and multi-person prompt template, read `references/multi-person.md`.

## Workflow

1. If two or more images are supplied, complete the Multi-Reference Intent Gate and clarify single-person versus multi-person use before any style recommendation or generation.
2. Inspect each supplied reference and record only visible evidence: subject, crop, pose, gaze, clothing silhouette, dominant colors, light direction, texture, and any privacy-sensitive or copyrighted marks. For multi-person work, map every image to one labeled subject.
3. Decide the function: fan-zine cover, solo or group idol profile, comeback teaser, moodboard, beauty editorial, archive page, or fashion campaign. Default to a 4:5 portrait poster.
4. If no substyle was supplied, stop at the Substyle Selection Gate and wait for the user's choice; if references need comparison, complete the Reference-Based Substyle Recommendation gate after intent is clear.
5. For multi-person work, choose the group-size mode and write the relationship plan before compiling the prompt. Preserve two to four anchors per important subject or relationship: for example hero gaze, hair silhouette, garment color, background temperature, hand gesture, shoulder contact, or mirrored pose. Do not preserve a raw watermark, exact logo, exact magazine title, or long source text.
6. Choose the selected substyle's layout recipe, palette, typography, and material rules. If a fusion was selected, declare the primary system first, apply the secondary style only to its approved dimensions, and preserve the stated blend ratio. Do not make every small fragment equal in size or weight.
7. Generate a fresh short text set from visible features: one 1–4 word title, one 2–6 word deck, and two to five compact labels. Use short English, Chinese, or bilingual text only; exact long copy should be added later in a layout tool.
8. Compile the prompt in this order: subject count and reference mapping → group-size mode and relationship plan → substyle and function → format → hero composition → supporting fragments → sticker/interface system → typography → palette → flash/light → texture → short-text limits → hard avoids.
9. Generate one finished raster poster using the supplied reference as visual study or style/composition reference. Do not claim editable layers unless separate files were actually produced.
10. Inspect the result for one clear focal point, readable short text, coherent layering, natural anatomy, correct light direction, controlled density, no copied watermark or logo, exact subject count, stable identity mapping, no face fusion, no identity drift, no repeated person, and no limb ownership errors. If one major issue fails, make one targeted regeneration.

## Prompt compiler

Use natural Chinese or English for Image 2, Jimeng, or other natural-language image models. The prompt must describe the style as an original reinterpretation and must not ask for an exact celebrity or brand replica.

```text
Original [function] vertical poster, 4:5 portrait format, Y2K cyber-kawaii idol fan-zine scrapbook collage. Use reference image [mapping] for [two to four visible anchors per subject or relationship], not as a raw image to copy. Show exactly [number] people: [relationship structure], with [foreground/background or center/side hierarchy], [specific distance/contact], [specific action and gaze]. Keep each face and silhouette distinct. Surround the main formation with [number] varied mini portrait crops, interaction details, outfit details, and contact-sheet fragments from the same subjects, plus [sticker and interface motifs]. Use [layout recipe]. Typography: [display type role] for “[short title]”, [microtype role] for “[short labels]”; short readable text only. Palette hierarchy: [base], [ink], [hero color], [candy accent], [chrome or translucent accent]. Lighting: direct flash with [cool or warm ambient color], glossy highlights, soft bloom, and coherent shadows across all subjects and fragments. Material: [glossy sticker / scanned paper / halftone / browser glass / gel print]. Maximalist but controlled, with one clear focal hierarchy. Avoid copied logos, watermarks, exact source typography, long paragraphs, gibberish, random letters, unrelated extra people, merged faces, identity drift, duplicated faces, ambiguous limb ownership, distorted anatomy, extra fingers, plastic skin, chaotic neon, generic stock collage, and unreadable microtype.
```

## Hard avoids

Avoid copied logos, brand marks, exact magazine mastheads, watermarks, long paragraphs, random letters, gibberish, excessive celebrity identity replication, equal-weight grids, sticker clutter without function, neon overload, plastic skin, oversmoothing, duplicated faces, extra unrelated people, merged faces, identity drift, ambiguous limb ownership, extra limbs, distorted hands, broken clothing, inconsistent shadows between subjects, muddy color, generic stock poses, cheap 3D, glossy product mockups, and a collage so dense that the focal face, group relationship, or title loses priority.

## Return format

Return the generated image first, followed by a concise Chinese description of the visual proposition and art-direction notes covering:

- Style: cyber-kawaii idol scrapbook plus the selected substyle, always naming the substyle in English and Chinese. If fused, name the primary and secondary styles, blend ratio, and the limited dimensions affected by the secondary influence.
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
