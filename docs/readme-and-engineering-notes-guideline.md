# README and Engineering Notes Guideline

## Purpose

This document helps contributors produce clear, reviewable, and safety-aware project documentation.

> **Educational Disclaimer**: This guideline is educational only and is not legal, airworthiness, flight approval, or certification guidance.

## README Structure

1. Project name and short description.
2. Safety scope and explicit non-production statement.
3. System overview (public-safe, high level).
4. Setup and usage (if applicable).
5. Documentation map and contribution links.
6. License and disclaimer.

## README Checklist

- [ ] Scope is clear and public-safe.
- [ ] Safety disclaimer is visible.
- [ ] No private implementation details are exposed.
- [ ] Navigation links are valid.
- [ ] Contribution and license references are present.

## Engineering Note Structure

- **Title**
- **Date and owner**
- **Context**
- **Decision or observation**
- **Safety impact**
- **Risks and mitigations**
- **Follow-up actions**

## Writing Rules

- Use plain language and concrete statements.
- Separate facts, assumptions, and decisions.
- Avoid unexplained abbreviations.
- Show uncertainty explicitly when data is incomplete.

## Decision Notes

Decision notes should explain alternatives and why one option was selected, especially when safety margins or public exposure are affected.

## Safety Notes

Safety notes should capture hazards, triggers, controls, and residual risk. If residual risk is unclear, do not proceed to flight.

## Final Rule

If documentation is incomplete for a safety-critical step, pause work and document first.
