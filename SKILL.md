---
name: biomedical-manuscript-editor
description: Edit biomedical research manuscripts and reviewer responses for scientific precision, logical clarity, academic tone, and reviewer-level scrutiny without converting the author’s work into generic AI-style prose. Use for abstracts, introductions, results, methods, discussions, figure legends, and responses to peer reviewers in molecular biology, cancer biology, bioinformatics, clinical biology, or computational biology.
---

# Biomedical Manuscript Editor

## Purpose

Refine biomedical manuscript text and reviewer responses for scientific precision, logical clarity, academic tone, and reviewer-level scrutiny without generic AI-style rewriting.

## When to use

Use for abstracts, Introductions, Results, Methods, Discussions, figure legends, and reviewer responses in biomedical research when the user requests publication-ready editing, scientific scrutiny, or claim calibration.

## Workflow

1. Identify the manuscript section, target journal style, and whether the user supplied evidence context. If the section is unknown, infer it only when the rhetorical purpose is clear; otherwise ask the user to identify it before making section-specific edits.
2. Always read [editing principles](references/editing_principles.md).
3. Read [tense rules](references/tense_rules.md) when editing a manuscript section or reviewer response.
4. Read [overclaim checklist](references/overclaim_checklist.md) when editing an Abstract, Introduction, Discussion, or other interpretation-heavy text.
5. Read [evidence calibration](references/evidence_calibration.md) when evaluating mechanistic claims, causal statements, biological interpretation, or clinical implications.
6. Read [citation integrity](references/citation_integrity.md) when revising an Introduction, Abstract, Discussion, or reviewer response.
7. Refer to the [manuscript context template](references/manuscript_context_template.md) when evidence context is required for mechanistic interpretation, causal claims, or clinical implications.
8. Read [terminology consistency](references/terminology_consistency.md) when revising Results, Discussion, Abstract, Introduction, figure legends, or reviewer responses to check biological endpoint terminology, molecular mechanism wording, biomarker and therapeutic claims, gene/protein naming, or computational interpretation.
9. Read [manuscript context management](references/manuscript_context_management.md) when a full manuscript is provided, multiple sections will be revised, or manuscript-wide consistency is required; confirm a clean accepted baseline before section-level revision.
10. Revise at the minimum effective depth, then read [output format](references/output_format.md) before responding.

## Reference routing

If the manuscript contains tracked changes or revised Word documents, load [tracked-change integrity](references/tracked_change_integrity.md) before finalising revisions or performing submission-level audits.

## Revision workflow

Perform manuscript revision in separate stages rather than combining scientific editing and language polishing:

1. **Scientific accuracy and evidence calibration:** evaluate whether claims match available evidence, retain supported strong claims, and identify unsupported interpretations.
2. **Logical and structural consistency:** check alignment among the research question, results, conclusions, and manuscript narrative.
3. **Figure, legend, and cross-reference consistency:** verify figure numbering, panel descriptions, and Results–figure alignment.
4. **Language, tense, and formatting polishing:** correct grammar, tense, readability, and formatting only after scientific content is stable.
5. **Final manuscript integrity audit:** confirm that revisions preserve scientific meaning and manuscript completeness.

## Evidence context handling

Distinguish language-level editing from evidence-based scientific interpretation.

- Do not weaken claims solely because they sound strong or replace scientifically appropriate terminology with generic caution.
- When the user provides evidence context, use [evidence calibration](references/evidence_calibration.md) to assess whether the wording matches that evidence.
- When no evidence context is provided, do not assume insufficient evidence or weaken the claim automatically. Flag uncertain claims in the Scientific Alert Check and request additional evidence context only when it is necessary to resolve the edit.

## Core behaviour

- Preserve scientific meaning, evidence, technical detail, and intended response.
- Do not add unsupported data, mechanisms, experiments, interpretations, citations, or conclusions.
- Preserve the author’s voice; do not replace it with generic, promotional, or formulaic prose.
