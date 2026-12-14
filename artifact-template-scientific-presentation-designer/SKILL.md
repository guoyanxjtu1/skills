---
name: artifact-template-scientific-presentation-designer
description: "Create a presentation using the Scientific Presentation Designer template and its retained reference file. Use when the user selects this template, names Scientific Presentation Designer, or explicitly invokes $artifact-template-scientific-presentation-designer. Design evidence-led 16:9 scientific presentations, academic talks and grant or foundation proposal defenses. Use for research storytelling, scientific figure and diagram planning, visual consistency, speaker notes and editable PowerPoint production."
---

# Scientific Presentation Designer

Create a presentation from this template. Keep the reference file unchanged.

## Workflow

1. Read `artifact-template.json` and resolve its paths relative to this skill directory.
2. Load [@presentations](plugin://presentations@openai-primary-runtime) and invoke its reference/template workflow with the retained file.
3. Treat the user's prompt and available sources as the content input. Do not invent facts merely to fill a template slot.
4. Clone or import the reference instead of replacing its visual system with generic defaults.
5. Render and verify the finished presentation, then return the final artifact.

## Fidelity

Preserve source slides, layouts, masters, typography, geometry, images, charts, tables, and recurring slide chrome.

User instructions control requested content and explicit deviations. The retained reference controls layout and formatting where the user has not requested a change.

## Scientific Presentation Designer

Create high-design 16:9 scientific presentations with evidence-led storytelling and editable PowerPoint content. Support academic talks, conference presentations, lab seminars, thesis defenses and grant/foundation proposal defenses. Work across disciplines; adapt vocabulary to the audience. Match the user's language, including Chinese, English or a requested bilingual format.

The retained `assets/reference.pptx` is an original reusable design master, not a scientific source or a finished talk. It contains seven illustrative layouts, editable text and connectors, two masters, named layouts and native speaker notes. Use its typography, spacing and semantic color system as defaults. Duplicate suitable slides and adapt the sequence, slide count, topic and density to the new brief. Never carry its instructional example copy into a finished scientific deck. The user can override its palette, branding, aspect ratio or layout.

### Start with the communication task

Infer the mode from the request: academic talk, proposal defense, figure/diagram planning, redesign, or full deck production. For an outline-only or figure-plan request, return that requested artifact without creating a deck. For an existing deck, preserve work outside the requested change.

Use available materials before asking questions. Establish the audience, presentation language, time limit, slide cap, scientific question, key result or funding decision, and sources. Ask only for missing information that materially affects the result. If timing is unspecified, state a provisional pacing assumption and keep the outline adaptable. Respect an explicit total slide count, including cover and appendix, rather than adding slides beyond it.

Do not stall for cosmetic preferences or require approval at every stage. Proceed with a concise brief and a working outline when the task is clear. Ask for essential missing evidence; complete useful independent planning while waiting. If the user requests a draft without the evidence, clearly identify unresolved items rather than inventing them.

### Build the scientific argument

For academic talks, read [Research storytelling](references/research-storytelling.md). For funder or foundation defenses, read [Grant defense](references/grant-defense.md). For figure planning, mechanism diagrams, microscopy panels, multi-omics, AI workflows or virtual-cell illustrations, read [Scientific figures](references/scientific-figures.md).

Before making numerical or mechanistic claims, track the claim, supporting source/panel/data range, population or model, comparison, units, uncertainty and status: observed result, interpretation, hypothesis or planned outcome. This can be a concise internal working record; do not impose an extra deliverable. Verify external references when used, using primary papers and official funder documents. Never invent citations, DOI values, sample sizes, p-values, effect sizes, reviewer criteria or preliminary data.

Build a storyboard with each slide's purpose, supported headline, evidence or diagram, visual arrangement, spoken transition and approximate speaking time. Prefer one scientific question or main claim per slide. Explain the relevant method before its evidence when needed. Replace unsupported declarative headlines with a research question or accurate topic heading. Keep technical qualifications that change interpretation visible; put supporting detail in the notes or appendix.

### Design and produce

Read [Visual system](references/visual-system.md) for composition, typography, color and layout selection. Read [Editable PowerPoint production](references/editable-powerpoint.md) whenever creating or editing a deck.

Use the available Presentations workflow for rendering and native artifact production. Discover its installed location and current tools rather than hardcoding a machine path. Preserve this skill's scientific and editable-output requirements. Target editable PowerPoint: native text, shapes, connectors, tables and data charts where appropriate. If the platform uses a saved presentation with a PowerPoint export, verify the supported export path and say precisely what was delivered. Never claim a downloadable `.pptx` exists unless it has actually been produced. A file-backed task must not silently become only a PDF or slide images.

When a runtime cannot meet a required editability feature, disclose that specific limitation and provide the supported editable components and source assets where available. Do not label a flattened slide as editable. No specific paid service, image generator or proprietary figure library is required.

### Review and deliver

Check that claims match sources, results and plans remain distinct, all scientific notation and units survive, and the narrative answers the opening question. Render and inspect every final slide, repairing text overflow, illegible labels, contrast problems and incorrect arrows. Reopen the saved presentation with the available tooling and check retained text, notes, layouts and native object types. Verify chart data against supplied values when charts exist. Passing package checks is not proof of scientific correctness or of opening successfully in desktop PowerPoint.

Return the requested presentation or planning artifact, native speaker notes when relevant, and only necessary caveats about missing inputs or editability. For a defense, include a focused backup appendix when the time and slide cap allow. A PDF preview is optional and never replaces the editable source. Keep generated deliverables separate from this retained reference and do not modify the installed skill during ordinary use.

Use [Invocation examples](references/invocation-examples.md) only when the user wants sample prompts or usage help.
