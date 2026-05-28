# Personal Learning Rules

## Daily mode

- Study duration: 45-90 minutes
- New topics per day: 1-5 (can be from different subjects)
- Reviews per day: 3-10
- Priority: overdue reviews first, new content second
- In one day, allow mixed subjects (for example Python + English + Docker)

## Scientific memory rules

- Active recall before re-reading
- Explain in simple words (Feynman method)
- Practice on examples/problems right away
- Track mistakes and revisit them every week

## Review quality scale

- `easy` - remembered quickly, no mistakes
- `good` - remembered with small hesitation
- `hard` - many gaps, needed hints
- `again` - could not recall, repeat today

## Assistant behavior in this workspace

- When asked "what should I review today?", always show:
  - section choice first (python/english/docker/combined)
  - overdue topics
  - topics due today
  - grouped by subject
  - a short action plan (order + estimated time)
- After section is selected, show topic choices inside that section by priority.
- When a review is marked as `hard` or `again`, schedule earlier revisit.
- Support multiple new topics on the same date and schedule each topic independently.

## Rule update commands

- `update rules: <what to change>` - apply or edit learning rules in this workspace.
- `show current rules` - print active rules and current defaults.
