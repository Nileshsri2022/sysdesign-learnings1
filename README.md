# sysdesign-learnings

Study notes on system design, generated from lecture/talk transcripts.

## Layout

```
*.srt              transcripts (drop new ones anywhere in the repo root or transcripts/)
notes/<name>.md    the notes generated from <name>.srt
```

Each transcript `foo.srt` gets exactly one companion `notes/foo.md`.

## Notes

| Notes | Source transcript |
|---|---|
| [Scalability](notes/scalability.md) | `scalability.srt` |
| [Scalability for Dummies](notes/scalability-for-dummies.md) | `scalability-for-dummies.srt` |

## Automation

A Devin Automation watches pushes to `main`. When a push touches a `*.srt` file, it writes notes for
every transcript that has no matching `notes/<name>.md` onto the `devin/notes` branch and opens a
pull request into `main` for review. Add a new `.srt` file to `main` and the notes PR shows up on its
own.

Notes follow the structure of [notes/scalability.md](notes/scalability.md): a source/summary header,
a timestamped table of contents, one section per topic with tables and ASCII diagrams, key
takeaways, a glossary, and a list of tools mentioned.
