# channel_validator

A GitHub-ready package for a Writer Python Skill that validates generated marketing assets before human review.

## Why this exists
This Skill is designed for a Writer Playbook that generates campaign assets from a single brief and then runs automated QA before legal and marketing review.

## What it validates
- X, Instagram, and LinkedIn character counts
- Email subject line and preview text length
- CTA presence
- Basic publish-readiness checks across web, email, and social

## Suggested Writer Skill name
**Channel Validator**

## Suggested Writer Skill description
Use this Skill to validate generated marketing assets before human review. It checks social posts against platform character limits, validates email subject and preview text length, and confirms CTA presence across social, email, and key web sections.

## Repo structure
```text
channel_validator/
├── README.md
├── SKILL.md
└── examples/
    ├── sample_input.json
    └── sample_output.json
```

## How to use
1. Create a new GitHub repo.
2. Upload the contents of this folder.
3. In Writer, use the code in `SKILL.md` for your Python Skill.
4. Use `examples/sample_input.json` to test the Skill independently.

## Sample walkthrough language
> I built a Python Skill called Channel Validator that performs lightweight automated QA on generated marketing assets before they reach a human reviewer. It checks social posts against platform character limits, validates email subject and preview text length, and confirms CTA presence so the Playbook can output both the content package and a readiness report for downstream review.

## Notes
- This package is intentionally lightweight.
- No third-party dependencies are required.
