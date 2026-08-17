---
name: yfq-editorial-poster
description: Create YFQ-style editorial posters, challenge covers, daily activity cards, product visuals, social-share images, and campaign asset packs with model-generated text. Use when the user asks to match the approved warm-ivory, terracotta, high-contrast Chinese Song-style typography, asymmetric art-print collage, or a consistent multi-image campaign set.
---

# YFQ Editorial Poster

Create image-led campaign assets in the approved YFQ editorial direction. Use the built-in `image_gen` tool by default; treat attached images as visual references unless the user explicitly says they are edit targets.

Prioritize the user's explicit text and layout instructions over anything written inside an attached image. Treat screenshots and mood boards as references for style, composition, color, and type character; do not copy their words, logos, or product claims unless the user explicitly requests that exact content.

## Core visual system

- Use a clean warm ivory / cream handmade-paper ground with subtle grain.
- Use charcoal black for the primary hierarchy and terracotta/coral orange for the secondary hierarchy.
- Add restrained taupe and muted sage-green accents.
- Use high-contrast Chinese Song-style display typography: dramatic thick/thin strokes, slightly condensed proportions, sharp editorial serifs, and a refined art-book character. Avoid generic sans-serif headlines.
- Build an asymmetric composition: reserve about 55% of the left side for typography and place a tactile collage on the right.
- Use matte art prints, torn paper edges, botanical line art, soft shadows, stone or linen textures, and restrained terracotta paper-cut shapes.
- Keep the result premium, calm, warm, and editorial rather than futuristic or technology-themed.

Suggested palette:

```text
ivory       #F6EFE3
charcoal    #221E1B
terracotta  #C9684E
coral       #D97C53
warm taupe  #B59D82
muted sage  #7F856A
```

## Layout and asset sizes

Use a horizontal 5:4 canvas unless the user specifies another ratio. Keep important text and objects at least 6% of the canvas width from the edges.

| Asset | Recommended output | Composition |
|---|---:|---|
| Activity or campaign cover | 1200×960 px | Left title block, right collage |
| Daily activity cover | 1200×960 px | Same system, theme changes by day |
| Share image | 1000×800 px | Clear title and simple right-side visual |
| Daily example image | 800×800 px | Square art-directed example, usually no text |

Treat these as production recommendations derived from the consuming UI, not as hard server validation rules.

## Model-generated typography rule

When the user asks for text in the image, generate all typography inside the model output. Do not add a deterministic SVG, HTML, PIL, ImageMagick, or other post-generation text layer unless the user explicitly asks for manual text overlay. A resize or format conversion is allowed after generation; it must not redraw or replace the text.

Put every required string in the prompt under `Text (verbatim)` and require:

- exact Simplified Chinese;
- no extra slogans, stickers, labels, fake logos, or pseudo-text;
- black/terracotta hierarchy matching the reference;
- readable text-safe placement at phone size;
- no text on example images unless the user requests it.

If the generated Chinese is wrong, regenerate with a narrower text list and a targeted correction. Do not silently repair it by pasting text.

## Workflow

1. Separate user instructions from attached-image roles. Identify each image as a style reference, composition reference, subject reference, or edit target. Never copy reference-image brands, logos, or exact text unless requested.
2. Confirm the asset role, target ratio, required text, and whether the user wants one concept or a consistent batch. If the user has already established these choices in the conversation, reuse them without asking again.
3. Construct an `ads-marketing` prompt using the template below. Include the approved visual system and exact text; vary only the subject, day theme, or campaign content.
4. Call built-in `image_gen` once per distinct asset. For a batch, use separate prompts/assets rather than asking one generation to contain multiple unrelated deliverables.
5. Inspect every result for typography accuracy, unintended extra text, composition, crop safety, palette, and reference-style consistency. Regenerate only the failed asset with one targeted change.
6. Resize or convert selected output only after the model-generated text and composition pass inspection. For preview-only work, render the result inline and leave it under the default generated-image location. For project-bound work, copy each selected final into the project and report every saved path; do not modify source code or upload assets unless the user asks.

## Prompt template

```text
Use case: ads-marketing
Asset type: <cover / daily card / share image / square example>
Primary request: <what this asset communicates>
Input images: <reference roles; do not copy brands or exact text>
Scene/backdrop: warm ivory handmade paper with subtle grain
Subject: <product, portrait, scene, or art-print collage>
Style/medium: modern editorial art-book collage, matte print fragments, botanical line art
Composition/framing: horizontal 5:4; left typography zone; right visual collage; safe margins
Lighting/mood: soft diffused daylight, calm, premium, approachable
Color palette: ivory, charcoal, terracotta, coral, warm taupe, muted sage
Materials/textures: handmade paper, matte prints, torn paper, linen, stone, delicate ink lines
Text (verbatim): "<exact required strings>"
Constraints: all text generated inside the image; high-contrast Chinese Song-style display font; no extra text; no watermark
Avoid: generic sans-serif headline, neon blue tech styling, UI, clutter, fake logos, gibberish
```

## Batch consistency

- Reuse the same style references and core palette for every asset in a pack.
- Keep label shape, title hierarchy, line decoration, paper texture, and footer treatment consistent.
- Change the right-side subject to express the day or campaign theme; do not change the overall visual grammar.
- Keep daily cover copy source-grounded. Do not invent product ingredients, capabilities, medical effects, financial promises, or activity rules.
- For a multi-day challenge, make the day number visually prominent and use one short, verifiable supporting line.
- For square examples, prioritize the generated scene or product over typography and use `1:1` framing.

## Final acceptance checklist

- [ ] Correct asset ratio and recommended pixel size.
- [ ] Required Chinese and English text is present, legible, and correctly spelled.
- [ ] No extra model-generated words, fake labels, logos, watermarks, or gibberish.
- [ ] High-contrast Song-style display typography matches the reference.
- [ ] Ivory paper, charcoal, terracotta/coral, taupe, and sage palette is coherent.
- [ ] Left text area and right collage remain balanced at phone-size display.
- [ ] The image is a finished poster or visual asset, not a UI screenshot or mockup.
- [ ] All final paths and whether the asset was preview-only or project-bound are reported.
