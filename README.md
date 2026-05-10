# Deron UAV Safety Toolkit

A public, safety-first documentation toolkit for learning and practicing responsible UAV engineering habits.

## Mission

Deron UAV Safety Toolkit exists to help students, beginner UAV builders, engineers, and early robotics teams document, review, and improve UAV safety practices in a transparent and reusable way.

## Human-First Principle

**Human safety > system safety > mission safety > asset protection > performance.**

This repository treats people, public trust, and responsible operations as the highest priorities.

## What This Repository Includes

- Human-first UAV safety concepts and practical beginner guidance.
- Structured checklists for pre-flight, in-flight, and post-flight safety routines.
- Reusable templates for decision logs, risk registers, and basic FMEA work.
- Filled examples to demonstrate safe and public-shareable documentation style.
- Public-safe issue templates for community contributions.

## Repository Map

| Path | Purpose |
|---|---|
| `docs/human-first-uav-safety-concept.md` | Human-first safety model, hard rules, hazard classes, and operating mindset. |
| `docs/uav-learning-guide-for-students.md` | Step-by-step learning order for students and beginners. |
| `docs/readme-and-engineering-notes-guideline.md` | Guide for writing clear README files and engineering notes. |
| `checklists/beginner-uav-safety-checklist.md` | Practical beginner UAV safety checklist from legal check to no-go conditions. |
| `templates/decision-log-template.md` | ADR-style decision template with safety and risk sections. |
| `templates/risk-register-template.md` | Reusable project risk register template. |
| `templates/fmea-basic-template.md` | Basic FMEA template for subsystem-level analysis. |
| `examples/example-decision-log.md` | Filled sample decision log for public safety documentation strategy. |
| `examples/example-risk-register.md` | Filled beginner hover test risk register. |
| `examples/example-fmea-basic.md` | Filled basic power-system FMEA example. |
| `.github/ISSUE_TEMPLATE/` | Issue templates for improvements and requests. |

## Safety Disclaimer

This repository is for **education and documentation support only**. It is **not** legal advice, airworthiness approval guidance, flight authorization guidance, or certification guidance. It does not replace local regulations, official manuals, qualified instruction, or competent engineering review.

## Who This Is For

- Students learning UAV engineering fundamentals.
- Beginner builders and hobby teams improving safety discipline.
- Early robotics and drone teams creating public-safe engineering documentation.
- Open-source contributors who want to improve UAV safety communication.

## Recommended Reading Order

1. [`docs/human-first-uav-safety-concept.md`](docs/human-first-uav-safety-concept.md)
2. [`docs/uav-learning-guide-for-students.md`](docs/uav-learning-guide-for-students.md)
3. [`checklists/beginner-uav-safety-checklist.md`](checklists/beginner-uav-safety-checklist.md)
4. [`docs/readme-and-engineering-notes-guideline.md`](docs/readme-and-engineering-notes-guideline.md)
5. Templates in [`templates/`](templates/) and examples in [`examples/`](examples/)

## Contribution Philosophy

Contribute content that increases clarity, public safety awareness, beginner understanding, and responsible engineering habits. Prefer simple, auditable, and educational documentation over complex or risky guidance.

## What Not to Contribute

Do **not** contribute:

- Private Deron implementation details.
- Production architecture, firmware, avionics schematics, pinouts, secrets, backend logic, DATCS source, DMA internals, or commercial website source.
- Instructions for illegal UAV operation or compliance bypass.
- Content that enables weaponization, geofence bypass, remote ID bypass, or unsafe operations over people/crowds/roads without legal approval.

## License

This project is licensed under the MIT License with additional no-warranty language related to safety and flight fitness. See [`LICENSE`](LICENSE).
