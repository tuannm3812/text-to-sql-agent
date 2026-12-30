# Presentation delivery checklist

Deck and review date __________

Requested outputs and delivery location __________

Kit and engine revisions used __________

Final PDF SHA-256 from output/qa-report.json __________

Tick a step after recording evidence. For a partial delivery or an inapplicable check, record the reason and what the recipient can rely on. Keep prior reviews when revising a deck.

- [ ] **Scope.** Record the audience, objective, duration or reading context, and deliverables in slide-brief.md.
- [ ] **Project.** Confirm the intended pins and local overrides. Identify the baseline for an existing deck.
- [ ] **Evidence.** Record source locators, cutoff, substantive numeric claims, units and limitations. Check asset credits and affiliation where applicable.
- [ ] **Authoring.** Review the reader question, supported message, layout, exact copy, source and presenter notes for each slide. Check that overview point count follows the message, optional next/takeaway blocks add distinct value, and sources/notes/legends have separate roles. Verify bold Source:/Note: labels and matching figure/chart superscripts placed after Note:, equal 20 pt overview gaps, appropriate 40/52 pt horizontal takeaways and actual encoding keys above figures/charts. For an actual project, replace cover/deck-title placeholders and copied sample labels; confirm subject/work label, title and subtitle have distinct roles. In worked examples, verify the input, rule, result, source-note mapping and evidence scope.
- [ ] **Build and export.** Run build, export and final PDF check in order. Record the page count, report locations and PDF hash.
- [ ] **Visual and content review.** List reviewed pages and any corrections. Check palette A section/theme mappings and the independent Viridis data scales. Verify each agenda row against the actual section and its first and last pages in the exported PDF. Check the whole story and inspect all new or changed pages at presentation size.
- [ ] **HTML and sources.** Exercise navigation, notes, source links and PDF download from the delivery copy. Record which files or links were checked.
- [ ] **Handoff.** Open the requested deliverables. Record paths, companion files, outstanding checks and their impact.

See the [agent workflow](https://github.com/tuannm3812/uts-deck-kit/blob/main/AGENT-WORKFLOW.md) in the private kit for the decision paths and commands.

## Review record, 19 November 2026

- Pages reviewed by eye: all 23 (cover, agenda, summary, 13 body slides, sources, close, five appendix slides).
- Kit build, export_pdf, check_deck, audit_layout and check_markers: 0 findings.
- Links: live demo and repository on the close; eight source links on page 17.
- Colour: Viridis key in DESIGN.project.md on every figure; cover and close art keep the earlier palette-A colours at the owner's request.
- Limitations: the demo is a still screenshot, not the GIF; numbers carried from the Google deck were spot-checked, not all re-derived.

## Review record, 21 November 2026 (final pass before push)

- 24 pages: cover, agenda, summary, 13 body slides, sources, close, six appendix slides (schema selection, full flow, scoring, engines, technology, glossary).
- Kit v0.6.0 (latest; dc2f12f). build, export_pdf, check_deck, audit_layout and check_markers: 0 findings.
- Every number on the slides is in claims-register.md; per-difficulty question counts verified against the 2026-10-10 run reports.
- Notes follow the kit's **Note:** ¹ rule; red markers carry a white ring; ticks green and crosses red.
- Speaker notes present on every slide; notes for changed slides (architecture, trials) rewritten to match.
- Links: tool docs on other tools, chart sources to result pages, Spider 2.0 paper, live demo and repository on the close, QR codes on demo and close.
- Limitations: the demo is a still crop, not the GIF; the appendix flowchart is a rendered image (make_flow.py), so its text is not checked by check_deck; some carried-over numbers were spot-checked rather than re-derived.

## Review record, 25 November 2026 (after the 22 to 23 November restructure)

- 28 pages (output/qa-report.json: 0 problems, PDF SHA-256 1aaf6a5790248c0ade2a34b821aefc71304ec8b9697320285be321256f5900e8).
- A1 posters, portrait and landscape, built by poster/make_poster.py --render; output/poster-portrait.pdf and output/poster-landscape.pdf.
- Poster dot-chart captions reworded from "dot area is" to "bigger dot" wording, because the radius has a 6 pt floor, so area is not proportional (external review, 25 November). Posters re-rendered; the landscape poster reports no automated problems, the portrait poster one spacing warning (18 mm unused at the bottom of the 21 % trap card).
- Not done in this record: a page-by-page review by eye of the 28-page deck.

## 28 December 2026: kit 0.11.0

The owner asked for the 0.11.0 release to be applied to the decks. `kit-pin.json` records kit 0.11.0 (69d6e9f) and engine baebfb1. No slide changes. `output/deck.pdf` and its small records are replaced. The PDF was the 22 November build, so it now also shows the card padding of 26 December (pages 7, 9, 10 and 11). `output/deck.html` (14 MB) is still the 22 November build.

Checked: built and exported on a copy, every page compared as an image with a 0.10.0 build. `check_deck` reports 0 problems, `check_markers` 0 findings and `audit_layout` 2 findings, the same as on 0.10.0. No line runs through a word. Not checked: browser navigation; no external review. Photos, category colours and the slide structure were not added, because finished charts and stories stay as they are.

## 30 December 2026: kit 0.12.0

The owner asked for one style for notes, superscripts, links and footers in every deck. `kit-pin.json` records kit 0.12.0 (bfcb2ee) and engine 80208d7, and the brief sets `"reference_style": "linked"`. Page numbers in the text and agenda rows open their page. The footer is now the project name and the author. Slide 7 now shows the note for its ¹ mark, and the "BI dashboards" label sits lower, clear of the heading. Slides 3, 6, 9, 10 and 16 give each mark its own line. `output/deck.pdf` and its small records are rebuilt. `output/deck.html` (14 MB) is still the 22 November build.

Checked: built and exported on a copy, and compared page by page with a build of the old brief. Only pages with links or reset notes change, apart from the footer. `check_deck` reports 0 problems, `check_references` 0 and `check_markers` 0 findings, and `audit_layout` 2 findings (2 before). Not checked: every changed page by eye; no external review.

## 30 December 2026: new closing slide, kit 0.14.0

The owner approved the closing text after seeing before and after pages. Slide 21 now uses the kit's `closing_summary` layout: the headline, one result, its limit, the next step, two links and the author. Its picture is a 400 × 540 crop, `closing-slide`, of a picture the deck already had. `kit-pin.json` records kit 0.14.0 (806a8f6) and engine c12f070; the kit's other changes since 0.12.0 are opt-in and not used here. `output/deck.html` (14 MB) is still the earlier build.

Checked: built and exported in place. Only page 21 of the PDF differs from the last commit. `check_deck` reports 0 problems; `check_markers`, `check_references` and `check_text_overlap` 0 findings. The closing slide was viewed. Not checked: browser navigation; no external review.
