# UX Accessibility Auditor

AI-powered UX and accessibility review agent for interfaces, forms and web copy. It works as a portfolio-ready product concept for product designers who want to show AI-assisted UX review, accessibility thinking and actionable design critique.

![UX Accessibility Auditor](docs/demo-audit.svg)

## Product idea

UX Accessibility Auditor helps designers and builders detect usability and accessibility issues before shipping. Paste UI copy, form markup or interface descriptions and get a structured audit with severity, UX reasoning and practical fixes.

## What it reviews

- WCAG-oriented accessibility issues
- UX clarity problems
- Button and CTA wording
- Form usability
- Visual hierarchy
- UX writing
- Cognitive load
- Error prevention
- Actionable recommendations
- Issue prioritization

## Stack

- Python
- OpenAI Agents SDK
- dotenv
- CLI workflow
- GitHub-ready documentation

## Example use case

```txt
Analyze this button:
<button>Click here</button>
```

Example output:

```txt
Issue: Generic CTA label
Severity: Medium
Why it matters: The action is unclear for screen reader users and low-intent visitors.
Recommendation: Replace with a specific action such as “Start free audit” or “Download report”.
```

## Local setup

```bash
git clone https://github.com/Leyrecarr/ux-accessibility-auditor.git
cd ux-accessibility-auditor
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python3 main.py
```

## Environment variables

```env
OPENAI_API_KEY=replace_with_your_key
```

## Why this is portfolio-worthy

This project shows the intersection between product design, accessibility, UX research and AI engineering. It is intentionally positioned as a practical internal design-review assistant, not just a script.

## Roadmap

- Screenshot-based UI review
- Accessibility scorecards
- Severity tagging
- Exportable audit reports
- Web dashboard
- Figma plugin mode
- Batch review for multiple screens

## Positioning

**AI accessibility QA for product teams.**

Built by Leyre Carrascosa as part of an AI Product Builder portfolio.
