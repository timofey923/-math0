# Intent and design direction

Page kind: greenfield single-page learning app. Audience: Russian-speaking beginners in grades 7–8 preparing for OGE. Delivery: static HTML/CSS/JS, no framework or external runtime dependencies. The supplied book contents photos are absent, so the curriculum follows the 2025 federal working program; individual textbook ordering remains a gap.

## Direction

- Surface `#F7F6F1` warm paper; raised `#FFFFFF` with `#E5E8E7` border.
- Ink `#172033` (~15:1 on surface); muted `#536273` (~6:1); accent `#176B62` dark teal for action/progress, sparingly; focus `#D68B32` (visible 3:1 border).
- Display: Georgia, 700, 32–48px, 1.12, slight negative tracking; body system sans, 400/500, 16–18px, 1.65, max 68 characters; utility system sans 12–14px, 600, compact labels and data.
- Layout: study desk: left course rail, central lesson canvas, compact right study tools. Widths 360px minimum; at 980px collapse right tools below content and course rail to horizontal chapter strip; at 680px all one column; max width 1480px. Spacing scale 4/8/12/16/24/32/48; owned by tokens. Radius 10px controls, 16px cards, no ornamental shadow except subtle raised panels.
- Inventory order: masthead/progress; course rail and search; lesson header; concept path; worked example; diagram; practice with three levels; checking/solution states; review queue; calculator/draft tools; source note.
- Interactions: rail/search select lessons; practice inputs check individually or all, hint and detailed solution buttons; mark lesson done; review missed items; calculator append/evaluate; canvas color/width/eraser/clear; localStorage progress. Every action keyboard-accessible and labelled.
- Signature: a large lesson path showing “понять → увидеть → попробовать → проверить”, each stage keyed to the lesson and accent teal. On narrow screens it becomes a vertical path. Motion only on progress/status feedback, 180ms; reduced motion disables transitions.

## Wireframes
Desktop 1360: 260px course rail | 650px lesson canvas | 300px tools; masthead spans top. At 980: 220px rail | flexible lesson canvas; tools below. Mobile 375: masthead/progress, horizontal course filters, lesson canvas, tasks, tools; 16px viewport gutters and no fixed positioning.

## Tried and critique
- Rejected generic centered hero + equal card grid: the primary task is to study a sequential lesson, so the rail and lesson column encode navigation and focus.
- Rejected dark gradient SaaS: no subject reason and poor long-form reading comfort. Paper-like ground mirrors notebook work; teal is reserved for action and progress.
- Nearest substitute considered: language-learning app. Its linear lesson path could fit; mutate by retaining explicit formulae, proof diagrams, calculator and coordinate grid, which are mathematics-specific.
- Missing facts: textbook TOC photographs were not present in the workspace; textbook-specific chapter sequence and wording cannot be verified.
- Contrast, spacing, responsive, content, and interaction checks are to be performed against actual renders before completion.
