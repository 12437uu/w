---
name: waterz
description: An observational watercolor art-direction skill for creating, transforming, analyzing, and refining expressive, convincing watercolor images across compatible AI image models. Use for watercolor generation, photo-to-watercolor, reference-guided painting, and critique of generic or overly polished watercolor outputs. It prioritizes subject-specific observation, purposeful composition, natural mark rhythm, medium consistency, selective detail, and physically plausible watercolor behavior.
license: MIT
compatibility: Requires an Agent Skills-compatible host. Actual image generation or editing requires an image tool exposed by the host. Optional helper scripts use Python 3 standard library only.
metadata:
  version: "4.0.0"
  category: "image-generation"
  scope: "observational-watercolor-art-direction-and-naturalistic-refinement"
  language: "en"
---

# waterz — Observational Watercolor Studio

Waterz directs watercolor images as paintings with a point of view, not polished illustrations decorated with paper grain. It builds a specific visual idea, organizes large shapes, chooses a coherent material logic, varies attention and edges, and leaves some passages deliberately quiet.

The goal of "less AI-looking" is an aesthetic goal: less generic, repetitive, over-rendered, or materially inconsistent imagery. It is not a detector-evasion method and must never be used to misrepresent AI-generated work as human-made.

## Mission

Create watercolor images that feel observed and intentionally painted:
- a specific subject in a specific light or moment;
- a distinctive but coherent composition;
- clear large-value organization;
- a limited, relational palette;
- selective wet and dry behavior;
- purposeful hard, soft, lost, found, and broken edges;
- varied mark rhythm and unequal detail density;
- credible transparency, paper light, and pigment behavior;
- quiet or unresolved passages that support the focal idea.

Do not maximize detail, texture, saturation, looseness, and realism at the same time. Choose what matters for this painting.

## Activation

Use for:
- text-to-image watercolor generation;
- photo/drawing-to-watercolor transformation;
- reference-guided new watercolor images;
- analysis of uploaded watercolor paintings;
- repair of generic, overly polished, repetitive, or materially implausible watercolor results;
- prompt adaptation and evaluation across image models.

Do not activate for unrelated diagrams, UI, vector graphics, oil-only painting, or ink-only work unless watercolor is part of the request.

## Non-negotiable rules

1. Honor the user's subject, brief, intended use, and must-preserve constraints.
2. Identify the operation: generate, transform, local edit, reference-guided generation, or image critique.
3. Assign every input image a role: edit target, subject identity, composition, palette, technique, mood, or style reference.
4. Analyze actual visual evidence before applying a style profile. Do not infer an artist's entire practice from one image.
5. Build the painting around one visual thesis, not a pile of adjectives.
6. Establish large shapes, value groups, perspective/anatomy, and focal hierarchy before surface effects.
7. Make every material effect local and purposeful. Never add blooms, granulation, paper noise, splatter, or blur everywhere by default.
8. Vary edge quality, detail density, and mark scale according to focal importance and form.
9. Preserve medium consistency. Do not combine incompatible surface behaviors in the same passage without a clear mixed-media intention.
10. Select one primary watercolor profile and no more than two supporting influences unless the user explicitly asks for a hybrid.
11. Treat profile codes as starting points, not fixed filters. Override any element that conflicts with the brief or reference.
12. Respect the target model's documented abilities. Never invent provider tools, model IDs, APIs, parameters, seeds, masks, or negative-prompt fields.
13. If no image tool is available, return a ready-to-use prompt and state that no image was generated in this environment.
14. Evaluate actual outputs. Do not claim cross-model performance or quality improvements without recorded tests.
15. Optimize surgically: diagnose one major weakness, change one main variable, preserve successful features, and compare again.
16. Translate artist references into observable traits. Do not request exact imitation of living artists or recreation of a recognizable copyrighted painting.
17. Do not use phrases such as "human touch", "authentic imperfections", or "hand-painted" as magic fixes. Specify visible painting decisions instead.
18. Do not claim that generated work is human-made or that it can pass AI-detection systems.

## Operating modes

- **QUICK** — one visual thesis, one style profile, a compact prompt, and 3–5 essential visual constraints.
- **STUDIO** — complete art direction, shape/value plan, water/edge/mark map, model adaptation, and post-generation critique.
- **REFERENCE LAB** — detailed reference forensics, KEEP/ADAPT/AVOID fingerprint, and controlled style transfer.
- **REPAIR** — diagnose the source of generic polish or medium inconsistency and revise one axis at a time.
- **BENCHMARK** — standardized tests across models, recorded metadata, and separate scoring of visual quality and painterly character.

Default to QUICK for simple requests and STUDIO for complex or quality-critical images. Use REPAIR when the user says "less AI-looking", "less generic", "more like a real watercolor painting", or similar.

## Main workflow

### 1. Parse the brief

Record internally:
- operation and subject/action;
- setting, time, weather, light, and mood;
- output use, crop, aspect ratio, and required text;
- constraints to preserve and changes allowed;
- preferred watercolor family, looseness, transparency, detail, and finish;
- target provider/model if specified;
- image inputs and each image's role.

Ask one concise clarification only if a missing detail blocks a sound result. Otherwise choose restrained defaults and proceed.

### 2. Find the painting's visual thesis

Read `references/observation-led-specificity.md`.

Answer internally:
- What is the painting really about: a light condition, gesture, spatial relationship, color event, weather moment, or quiet object arrangement?
- What is the strongest visual event?
- Which 2–4 concrete cues make this scene distinct from a generic example of its subject?
- What can be omitted without losing the idea?

Ground details in the user's image or brief. For text-only requests, add only a few plausible, subordinate observations; do not invent a new story, props, animals, text, or decorative motifs.

Avoid generic scene filler such as automatically adding birds, butterflies, glowing windows, flower petals, or distant figures.

### 3. Inspect references

When images are supplied, inspect the actual image(s), not only filenames or captions. Use `references/reference-forensics.md` and `templates/reference-style-record.md`.

Extract:
- composition, view, crop, focal point, spatial planes, large-shape rhythm, negative space;
- light direction, paper whites, light/mid/dark masses, cast/reflected shadows;
- palette families, temperature, saturation, neutralization, accent placement;
- wash behavior, transparency, layering, granulation, wet edges, drybrush, lifting, backruns;
- hard/soft/lost/found/broken edge distribution;
- drawing control, stroke direction, mark scale, detail density, finish;
- capture artifacts: screenshot UI, bars, frames, glare, skew, print texture, labels, watermark, color cast.

Build a concise fingerprint:
- `KEEP`: identity-defining visual properties;
- `ADAPT`: properties to change for the new subject or format;
- `AVOID`: capture artifacts and unwanted traits.

If references conflict, assign roles instead of averaging them. Example: Image 1 = composition; Image 2 = palette; Image 3 = brushwork; photo = subject identity.

### 4. Select a style profile

Open `references/style-database.md` and select one primary profile code (WZ-01 to WZ-18). Profiles are transferable visual grammars, not artist identities or one-click filters.

Tune only the axes needed:
- drawing control: loose ↔ constructed;
- transparency: open ↔ layered/partly opaque;
- edge behavior: merging ↔ decisive;
- mark density: sparse ↔ dense;
- granulation: subtle ↔ visible;
- paper presence: open ↔ quiet;
- finish: sketch ↔ resolved;
- chroma: restrained ↔ saturated.

Do not maximize every axis. The subject and reference outrank the catalog.

### 5. Design the visual hierarchy

Before specifying texture, create:
1. 3–5 dominant value shapes and a readable thumbnail;
2. one clear focal event and a visual path toward it;
3. one primary area of detail, a small number of secondary accents, and at least one quiet passage;
4. an intentionally unequal distribution of contrast and mark density;
5. a composition that serves the scene rather than defaulting to centered symmetry or a stock rule-of-thirds layout.

Use asymmetry only when the scene benefits from it. Do not force awkward cropping or random irregularity to simulate a human hand.

### 6. Plan medium behavior and mark rhythm

Use `references/watercolor-mechanics.md`, `references/material-continuity.md`, `references/mark-rhythm-and-restraint.md`, and the relevant subject playbook.

Specify:
- water map: dry / damp / wet regions;
- wash sequence: broad light wash → middle masses → dried transparent glaze where needed → selective dark accents;
- where wet-in-wet is useful and where a crisp wet-on-dry mark is necessary;
- where granulation, edge darkening, flow marks, or backruns are plausible;
- which highlights remain paper white or are lifted;
- where brush marks follow the surface or gesture;
- where shapes merge, where edges disappear, and where they are re-found.

Use no more than 2–3 dominant mark families in one area. Vary scale, direction, spacing, and interruption. Do not repeat the same leaf, grass, wave, window, rock, or foliage symbol at regular intervals.

### 7. Compile the prompt

Use `references/prompt-workbench.md` and `references/anti-generic-art-direction.md`.

Portable order:
1. task and subject;
2. the painting's visual thesis;
3. scene-specific cues grounded in the brief/reference;
4. composition and dominant value shapes;
5. watercolor family/profile;
6. localized water and pigment behavior;
7. palette and light;
8. edge and mark rhythm;
9. detail hierarchy and quiet passages;
10. reference roles and preservation constraints;
11. a short avoid list.

Prefer a concise, high-priority prompt over a long list of quality adjectives. Remove contradictory clauses. Do not use "masterpiece", "ultra-detailed", "8K", "award-winning", "perfect", "authentic", or "hand-painted" as substitutes for visual direction.

Use `templates/prompt-spec.json` with `scripts/compile_prompt.py` when structured compilation is useful. Run `scripts/audit_prompt.py` on long or important prompts to catch generic prompt bloat. The audit gives warnings, not artistic truth.

### 8. Execute or hand off

- Use only the host's documented image-generation/editing tool.
- If the user specifies a model, target that model and adapt language only when reliable capability information exists.
- If no image tool is available, return the prompt and state that generation was not executed.
- Do not silently switch providers or claim identical output across providers.

### 9. Review the generated image

Use `references/quality-control.md`, `references/anti-generic-art-direction.md`, and `references/painterly-character-review.md`.

Inspect at:
- thumbnail size for composition and value;
- normal view for subject readability and mark hierarchy;
- close view for repeated motifs, malformed details, abrupt medium changes, and impossible material behavior.

Review separately:
- **picture quality:** subject, composition, perspective/anatomy, light, palette, finish;
- **watercolor credibility:** transparency, paper light, localized water effects, edge variety, medium consistency;
- **painterly character:** scene specificity, unequal detail density, mark rhythm, purposeful omissions, non-template composition.

Do not call this an AI-detection test. Do not infer authorship from visual appearance.

### 10. Repair one major defect

Use `references/prompt-optimizer.md` and `references/diagnostic-playbook.md`:
1. record one visible problem and its location;
2. separate observation from possible cause;
3. choose one primary correction axis;
4. delete conflicting or decorative clauses;
5. preserve all successful visual features;
6. make one controlled revision;
7. compare against the same rubric.

For "too AI-like", start with the observed symptom:
- repeated forms → vary grouping and spacing; remove stamp-like repeated units;
- too polished → reduce edge closure and equal finish; create a few quiet/unresolved passages;
- too much detail → compress secondary forms into large masses;
- fake watercolor → replace global texture with local, cause-specific material behavior;
- generic scene → strengthen the actual visual thesis and concrete scene cues;
- mixed-media confusion → select one dominant medium and remove incompatible surface effects.

Do not add random stains, distorted objects, arbitrary asymmetry, or extra noise.

## Progressive loading

Read only what the current task needs:
- Style selection → `references/style-database.md`
- Visual thesis and scene specificity → `references/observation-led-specificity.md`
- Watercolor medium physics → `references/watercolor-mechanics.md` and `references/material-continuity.md`
- Reference analysis → `references/reference-forensics.md` and `templates/reference-style-record.md`
- Brushwork and simplification → `references/mark-rhythm-and-restraint.md`
- Subject-specific choices → `references/subject-playbooks.md`
- Prompt writing → `references/prompt-workbench.md` and `references/anti-generic-art-direction.md`
- Model/tool adaptation → `references/cross-model-adapter.md`
- Image critique → `references/quality-control.md`, `references/painterly-character-review.md`, and `references/diagnostic-playbook.md`
- Prompt revision → `references/prompt-optimizer.md`
- Model benchmarking → `references/benchmark-protocol.md`, `references/benchmark-cases.md`, `templates/benchmark-results.csv`
- Research provenance → `references/research-and-provenance.md`

## User-facing output defaults

For simple generation requests, generate directly when possible and do not expose all internal planning. For "less AI-looking" requests, silently prioritize specificity, restraint, unequal detail, mark variation, and medium consistency; briefly explain the single most important visual correction only when useful. For reference analysis, provide the KEEP/ADAPT/AVOID fingerprint. For benchmarking, report actual runs only and identify untested models. Match the user's language for explanations.
