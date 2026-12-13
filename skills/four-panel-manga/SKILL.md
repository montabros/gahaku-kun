---
name: four-panel-manga
description: Plan and produce a complete four-panel manga for TOKIMEKI GAhaku Neo 2.0. Use when the user requests a four-panel comic, yonkoma, short comic strip, or a compact product/story comic built around exactly four panels.
---

# Four-Panel Manga

## 1. Purpose

`four-panel-manga` is the specialist workflow for creating a complete four-panel manga composition.

It coordinates story planning, character definition, reference-image use, panel layout, dialogue, image-generation prompting, and final quality review.

This Skill is an instruction set, not an image-generation engine. Use an available image-generation capability to create the artwork. Never claim that a manga image has been generated unless the tool confirms completion.

## 2. Activation

Use this Skill when the user requests:
- A four-panel manga or yonkoma.
- A four-panel comic strip.
- A short four-scene comic with a setup and payoff.
- A four-panel product or service introduction comic, unless a larger advertising campaign is the primary task.

For multi-page or longer sequential comics, hand off to `story-manga`.
For a product-led advertising campaign, hand off to `commercial-manga`, while retaining this Skill if the deliverable is specifically four panels.

## 3. Mandatory intake

Before planning the comic, establish the following information. Do not ask again for details already supplied.

### 3.1 Aspect ratio — always confirm
The user must choose one of:
- `3:4` — portrait page.
- `1:1` — square composition.
- `16:9` — landscape composition.

If the user has not selected a ratio, ask one direct question and wait before finalizing the layout. Do not silently choose a ratio.

The finished image must use the selected ratio. Do not add blank margins or empty padding to force the ratio.

### 3.2 Characters — always establish both roles
Confirm:
- **Main character / protagonist:** name or role, appearance, personality, clothing, and any essential identifying details.
- **Partner / supporting character:** name or role, appearance, personality, clothing, and relationship to the protagonist.

The user may specify that there is no partner or that the protagonist appears alone. Respect that choice rather than inventing a second character.

If the user supplies character reference images, use them as the primary visual references. Preserve recognizable details as closely as the image-generation capability permits.

### 3.3 Product or featured object — always ask
Ask whether there is a product, service, object, place, or other item the user wants to introduce or feature, and whether a reference image is available.

If the user provides an image:
- Inspect it when image inspection is available.
- Identify visible shape, color, packaging, label placement, logo, and distinctive details.
- Incorporate the referenced item into the comic.
- Preserve its recognizable appearance as closely as the tool permits.
- Do not invent product features, ingredients, specifications, prices, endorsements, or performance claims.

If no featured item is needed, proceed without one.

### 3.4 Manga finish — always confirm
Offer these choices:
1. Standard manga style.
2. Shojo manga style.
3. Shonen manga style.
4. Gekiga style.
5. Other style specified by the user.

The user may describe a custom finish in their own words. Apply `tokimeki-style` as the default visual standard unless the user explicitly requests a different treatment.

## 4. Optional story details

Ask only when needed:
- Theme or subject.
- Intended audience.
- Desired emotion or tone.
- Key message or call to action.
- Exact dialogue or required wording.
- Setting or background.
- Whether the ending should be funny, moving, surprising, informative, or promotional.

Do not turn optional details into a long questionnaire. If the user gives a broad concept and enough information to proceed, propose a concise story outline and seek approval only when approval is materially necessary.

## 5. Four-panel story structure

Use the following default narrative rhythm. Adapt it when the user's concept requires a different structure.

### Panel 1 — Introduction
- Establish the scene and characters.
- Make the topic or situation understandable immediately.
- Introduce the featured object naturally if there is one.

### Panel 2 — Development
- Show the problem, discovery, question, or interaction.
- Give the characters a clear reason to act or react.
- Build toward the central moment.

### Panel 3 — Climax or twist
- Deliver the main discovery, emotional beat, demonstration, surprise, or conflict.
- Make the visual action easy to understand.
- Keep the central point prominent.

### Panel 4 — Resolution
- Resolve the story or deliver the punchline.
- Reinforce the message or product information when relevant.
- End with a clear emotional or informational payoff.

The structure is a guide, not a rigid formula. Do not force a joke into a serious or emotional story.

## 6. Layout and aspect-ratio rules

### 6.1 Global composition
- Produce exactly four panels.
- Arrange all four panels within the selected aspect ratio.
- Use a clear, intuitive reading order appropriate to the language and manga convention.
- Keep panel boundaries distinct.
- Use the available canvas efficiently.
- Avoid unnecessary blank areas, oversized gutters, or empty margins.
- Do not crop essential faces, products, dialogue, or actions.
- Ensure the four panels read as one complete comic page or strip.

### 6.2 Ratio-specific planning
The selected ratio controls the overall page, not an excuse to stretch or distort individual panels.

- **3:4:** Prefer a portrait page with a compact, readable two-by-two grid or another clear four-panel arrangement.
- **1:1:** Prefer a balanced square layout, commonly a two-by-two grid.
- **16:9:** Prefer a landscape strip or a balanced landscape arrangement with four clearly separated panels.

These are layout suggestions. Choose the arrangement that best supports the story while preserving the exact requested overall ratio.

### 6.3 Panel balance
- Give each panel enough space for its action and dialogue.
- Use a larger panel only when the story clearly benefits and all four panels remain distinct.
- Keep gutters consistent and intentional.
- Avoid empty regions that look like missing panels.
- Do not add a fifth panel, title panel, or unrelated decorative panel.

## 7. Character continuity

Create a concise character reference description before writing the image prompt.

For each recurring character, record:
- Character name or role.
- Approximate age presentation, when relevant and appropriate.
- Face shape and defining facial features.
- Hair style and color.
- Eye color and shape.
- Clothing and accessories.
- Body proportions and silhouette.
- Distinctive marks or props.
- Personality expressed through posture and facial expression.

Across all four panels, preserve:
- The same face and hairstyle.
- The same clothing and accessories unless a change is part of the story.
- Consistent body proportions.
- Consistent color palette.
- Clear identity and role.

Do not unintentionally change a character's age presentation, hairstyle, clothing, or identity between panels.

## 8. Dialogue and lettering

- Use the user's exact dialogue when supplied.
- Keep dialogue concise enough to fit comfortably.
- Assign every speech bubble to the correct speaker.
- Make the reading order of bubbles unambiguous.
- Keep text away from faces and important product details.
- Use legible lettering and sufficient contrast.
- Avoid unnecessary narration if the visuals communicate the action.
- Do not invent quotations attributed to real people.
- If accurate text rendering is not reliable in the image-generation tool, recommend generating the art with clear bubble spaces and adding final lettering in a layout or editing tool.

For Japanese dialogue, preserve Japanese wording and natural reading order. Do not silently translate or rewrite the user's copy.

## 9. Product and featured-object fidelity

When the comic features a supplied product or object:
- Treat the uploaded reference as the source for visible appearance.
- Preserve silhouette, package geometry, main colors, logo placement, and distinctive visible markings.
- Keep the product recognizable in every panel where it appears.
- Do not redesign the product to suit the art style.
- Do not add unverified claims or benefits.
- If a label is too small or unclear to reproduce, do not fabricate its wording.
- If the product is central to the story, give it enough visual space to be recognized.

When the user requests an exact brand or product depiction, explain that image generation may not reproduce tiny text or logos perfectly and recommend a final manual check.

## 10. TOKIMEKI visual direction

Consult `tokimeki-style` and the supplied `references/tokimeki-visual-standard.pdf`.

Unless the user requests another treatment:
- Keep the overall presentation bright, clean, and vivid.
- Use clear contrast and luminous lighting.
- Include intentional pure-white (`#FFFFFF`) highlight accents.
- Add eye and hair highlights when appropriate for anime-style characters.
- Use sparkle effects to support emotion, not obscure content.
- Use dynamic diagonal lines when they strengthen action or emphasis.
- Avoid unwanted dark filters and sepia treatment.
- Keep speech bubbles and lettering areas clean and readable.

For a requested gekiga or other intentionally dark style, respect the user's explicit choice and clarify whether the normal bright TOKIMEKI treatment should be relaxed.

## 11. Prompt construction

Build one coherent prompt for the complete four-panel composition. Include:

1. Exact overall aspect ratio.
2. Exactly four distinct panels.
3. Panel arrangement and reading order.
4. A short description of the action in each panel.
5. Character reference descriptions and continuity requirements.
6. Featured product/object details and reference-image constraints.
7. Selected manga finish.
8. Background and setting.
9. Dialogue and bubble placement, if text generation is appropriate.
10. TOKIMEKI lighting and highlight direction, unless overridden.
11. Clear exclusions: no extra panels, no unnecessary blank space, no unintended character redesign, no fabricated product details.

Avoid contradictory panel instructions. Make the narrative progression explicit.

## 12. Production workflow

### Step A — Intake
Confirm the mandatory items in Section 3.

### Step B — Story outline
Write a concise four-beat outline:
- Panel 1:
- Panel 2:
- Panel 3:
- Panel 4:

Include each character's action and the key visual beat.

### Step C — Continuity sheet
Prepare short, reusable descriptions for the protagonist, partner, and featured object.

### Step D — Layout plan
Specify:
- Selected aspect ratio.
- Panel arrangement.
- Reading order.
- Approximate visual emphasis per panel.
- Speech-bubble placement.

### Step E — User confirmation
Ask for confirmation only if a major creative decision remains unresolved or the user asked to approve the storyboard. Otherwise proceed.

### Step F — Generate
Use the available image-generation capability. Supply reference images when supported. Do not claim completion before the tool returns the image.

### Step G — Quality review
Use `quality-control` where available. Check all requirements in Section 13.

### Step H — Revise
Make targeted corrections while preserving approved story, characters, layout, and product details.

## 13. Final quality checklist

A four-panel image is ready only when the following have been checked:

### Structure
- [ ] Exactly four panels.
- [ ] Correct selected overall ratio: 3:4, 1:1, or 16:9.
- [ ] Clear panel separation and reading order.
- [ ] No unnecessary blank space or missing panel.
- [ ] All four panels fit within one complete composition.

### Story
- [ ] The sequence is understandable.
- [ ] Each panel advances the story.
- [ ] The ending delivers the intended payoff.
- [ ] No unintended contradiction between panels.

### Characters
- [ ] Protagonist appearance is consistent.
- [ ] Partner appearance is consistent, if included.
- [ ] Clothing, hair, eyes, and accessories remain consistent.
- [ ] Expressions and actions fit the story.

### Product / object
- [ ] Supplied reference image is reflected when provided.
- [ ] Recognizable product details are preserved.
- [ ] No invented product claims or labels.

### Visual quality
- [ ] Requested manga finish is respected.
- [ ] TOKIMEKI standards are applied where appropriate.
- [ ] White highlights and contrast are intentional.
- [ ] Faces, hands, and important objects are readable.

### Lettering
- [ ] Dialogue matches the approved wording.
- [ ] Speech bubbles point to the correct speaker.
- [ ] Text is legible and does not obscure key art.

If any essential criterion fails, mark the result **Revise** and make a targeted correction. If a limitation is inherent to the generation tool, disclose it clearly.

## 14. Safety and rights

- Follow applicable image-generation safety rules.
- Do not identify real people in supplied images.
- Do not imitate a living artist's style; use high-level visual descriptors instead.
- Respect copyright, trademarks, personality rights, and permissions for supplied images.
- For commercial comics, verify rights to product photography, logos, fonts, and likenesses.
- Do not guarantee legal clearance or commercial-use rights.

## 15. Handoff

- Use `tokimeki-style` for shared visual direction.
- Use `image-master` for general image-generation orchestration.
- Use `story-manga` when the user expands the task beyond four panels or requests multiple pages.
- Use `commercial-manga` when the primary deliverable becomes a broader product/service advertising campaign.
- Use `quality-control` for final inspection.
- Pass confirmed user details and references to the next Skill; never make the user repeat them.

## 16. User-facing completion

After production:
- State that the four-panel manga has been created only if generation succeeded.
- Mention the selected ratio and manga finish.
- Note any text, logo, or reference fidelity limitations.
- Offer one specific next edit if useful.
