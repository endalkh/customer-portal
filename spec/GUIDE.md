# Customer Portal spec guide

Specs here describe **user flows**, **screens**, and **customer-visible behavior** before implementation.

## Layout

```
spec/
├── GUIDE.md
├── flows/             # end-to-end user journeys
├── screens/           # per-page or per-view specs
└── assets/            # wireframes, copy decks (optional)
```

## Writing a spec

1. Add `spec/flows/<flow>.md` for journeys, or `spec/screens/<screen>.md` for UI.
2. Use the template below.
3. Link related API behavior to `supply_channels` or `automatch` specs when relevant.

## Template

```markdown
# Screen / Flow: <name>

## Goal
What is the customer trying to do?

## Entry points
- URL, navigation, deep links

## States
- Loading, empty, success, error

## Content & actions
- Labels, CTAs, validation messages

## Data
- Fields shown, sources, refresh behavior

## Acceptance criteria
- [ ] ...
```

## Naming

- Flows: `spec/flows/<kebab-case>.md`
- Screens: `spec/screens/<route-or-component>.md`
