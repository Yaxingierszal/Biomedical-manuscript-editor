# Biomedical Manuscript Editor

A reusable Codex skill for editing biomedical research manuscripts and reviewer responses with scientific precision, logical clarity, academic tone, and reviewer-level scrutiny. It is designed to preserve the author's scientific meaning and voice rather than produce generic AI-style prose.

## What it supports

- Abstracts, introductions, methods, results, discussions, figure legends, and reviewer responses.
- Evidence-aware claim calibration that retains supported strong claims and flags unsupported interpretations.
- Terminology consistency across biological endpoints, molecular mechanisms, models, and computational analyses.
- Section-appropriate tense checking, citation integrity, and manuscript-wide consistency review.
- Manuscript context management for full-manuscript projects and tracked-change integrity audits before submission.

## High-level workflow

1. Establish a clean accepted baseline when Word tracked changes are present.
2. For full-manuscript projects, create and approve a manuscript context brief.
3. Review scientific accuracy, evidence calibration, and narrative consistency.
4. Verify figure legends, panel references, and cross-references.
5. Polish language, tense, and formatting after scientific content is stable.
6. Complete a final manuscript-integrity audit before submission.

## Usage

```text
Use biomedical-manuscript-editor skill.

Task: Revise this manuscript section.
Section: Discussion
Context: Biomedical research manuscript.
Evidence context: [provide relevant models, experiments, and endpoints when available]
Text:
[paste text]
```

For a full manuscript, begin by requesting a manuscript context brief before section-level revision.

## Limitations

This skill assists scientific editing and consistency review. It does not replace author verification of experimental evidence, statistical interpretation, literature accuracy, journal requirements, or final responsibility for manuscript content.
