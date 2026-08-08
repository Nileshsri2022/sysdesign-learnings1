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

## Daily automation

A scheduled Devin Automation runs once a day, looks for any `*.srt` in the repo that has no
matching `notes/<name>.md`, writes notes for each new transcript, and opens a pull request. Add a
new `.srt` file to the repo and the notes show up on the next run.

Notes follow the structure of [notes/scalability.md](notes/scalability.md): a source/summary header,
a timestamped table of contents, one section per topic with tables and ASCII diagrams, key
takeaways, a glossary, and a list of tools mentioned.
