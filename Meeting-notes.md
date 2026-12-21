**English** · [[Français|Comptes rendus]]

# Meeting notes

One page per meeting, titled `Meeting YYYY-MM-DD`, so the pages sort by date. Like every page of this wiki, it has a French version, titled `Réunion YYYY-MM-DD`, with a link at the top to switch language.

Add each new page at the top of the list below, and its French version at the top of the list on [[Comptes rendus]]. Copy titles from the pages themselves rather than typing them: GitHub turns the hyphens of a title into a look-alike character (‐), so a typed `-` gives a broken link.

## Meetings

<!-- Newest first, for example: - [[Meeting 2026‐12‐02]]: weekly meeting, room hotspots -->

- [[Meeting 2026‐12‐21]]: UI toolkit, next steps, v2 framing (agenda)
- [[Meeting 2026‐12‐11]]: content moderation scope (agenda)
- [[Meeting 2026‐12‐03]]: group progress, socket.io, who builds what in v1

## Template

Copy this into a new page:

```markdown
**English** · [[Français|Réunion YYYY‐MM‐DD]]

# Meeting YYYY-MM-DD

**Present:**
**Goal:**

## Decisions

-

## Action items

| Who | What | Issue |
|---|---|---|
|  |  | # |

## Open questions

-
```

## After the meeting

- Every action item becomes an [issue](https://github.com/Komorebi-32/Transcendance/issues), so it appears on the board and someone owns it.
- A decision that changes the stack, the data model or a contract also gets a decision record in [`documentation/decisions/`](https://github.com/Komorebi-32/Transcendance/tree/main/documentation/decisions), through a pull request. Link to it from the meeting page.
