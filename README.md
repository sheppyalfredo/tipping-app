# TipFlow - Nightclub Tipping App

A location-based tipping and service request app connecting baristas with customers.

## Directory Structure

```
tipping-app/
├── docs/                    # Specification and prompts
│   ├── specification.md     # Current feature specification
│   ├── specification_2026-03-05.md
│   ├── replit_prompt.md    # Replit AI prompt for code generation
│   └── replit_prompt_2026-03-05.md
│
├── assets/
│   └── wordlists/          # Anonymous name generation wordlists
│       ├── barista_adjectives.txt
│       ├── barista_nouns.txt
│       ├── customer_adjectives.txt
│       └── customer_nouns.txt
│
├── src/                     # Source code (from Replit)
└── README.md
```

## Documentation

- See `docs/specification.md` for full feature specs
- See `docs/replit_prompt.md` for code generation prompt
- Word lists in `assets/wordlists/` are used for generating anonymous names

## Quick Reference

### Anonymous Names
- Baristas have: Anonymous Public Name + Anonymous Follower Name
- Customers have: Anonymous Public Name
- Names can be custom or randomly generated from wordlists
- Hidden UUID appended for lookup uniqueness
- Avatar generated from hash of name

### Key Features
- Tri-state broadcast: Anonymous / Public / Off Shift
- One-time GPS ping (not continuous tracking)
- Ping system for service requests
- Dual subscription model (Free / Premium)
