# Learning System

This folder is your personal study system with spaced repetition.

## How to use with the assistant

- Add a new lesson: `add topic: <subject> - <title>`
- Ask daily review plan: `what should I review today?`
- Ask focus by section: `show sections for focus`
- Mark review result: `reviewed <topic_id>: easy|good|hard|again`
- Request a test: `make me a quiz for <topic_id>`
- Change system rules: `update rules: <what to change>`
- Show current rules: `show current rules`

## Folder structure

- `topics/` - study topics by subject (see example inside)
- `reviews/queue.md` - due reviews and schedule
- `templates/topic.md` - template for every new topic
- `progress.md` - overall learning stats and streak
- `rules.md` - your learning rules and defaults

## Spaced repetition intervals

Default intervals in this workspace:

1. Day 0 (same day)
2. Day 1
3. Day 3
4. Day 7
5. Day 14
6. Day 30

If recall is weak, repeat earlier step instead of moving forward.
