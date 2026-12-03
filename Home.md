**English** · [[Français|Accueil]]

# Showcase Room: team wiki

Working notes for our ft_transcendence project. The code and the official documentation live in the [repository](https://github.com/Komorebi-32/Transcendance). This wiki holds the notes that change too often to go through a pull request.

> **This wiki is public**, like the repository. Never write passwords, tokens, personal data or private conversations here.

## What goes where

| Content | Where | How it changes |
|---|---|---|
| Decisions, platform docs, contracts, CONTRIBUTING | [`documentation/`](https://github.com/Komorebi-32/Transcendance/tree/main/documentation) in the repository | Pull request, reviewed with the code it describes |
| Meeting notes, glossary, how-tos | This wiki | Edited directly: no branch, no pull request |
| Tasks and bugs | [Issues](https://github.com/Komorebi-32/Transcendance/issues) | As in [CONTRIBUTING §6](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.md#6-issues) |

Rule of thumb: if a note describes how the code works, or records a decision the team has made, it belongs in the repository. Everything else can start here.

## Pages

- [[Meeting notes]]: one page per meeting, with its decisions and action items
- [[Glossary]]: the words of our stack, in plain language
- [[How-tos]]: short step-by-step guides

## Editing the wiki

- **In the browser:** "Edit" on any page, or "New page". The edit message becomes the commit message, so make it say what changed.
- **Locally:** `git clone https://github.com/Komorebi-32/Transcendance.wiki.git`, edit the Markdown files, then commit and push. The wiki is a separate repository, so these commits never touch `main`.
- A file's name is its page title, with hyphens for spaces: `Meeting-notes.md` is the page "Meeting notes".
- Link to another page with `[[Page name]]`, or `[[shown text|Page name]]`.
- Every page exists in English and in French, with a link at the top to switch. When you change one, update the other in the same edit. Meeting pages are the exception: write them in either language, they are not translated.
