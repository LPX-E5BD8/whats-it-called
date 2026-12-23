# What's It Called?

**English** | [简体中文](README.zh-CN.md)

You don't know what you don't know. Give this agent skill an ordinary request, and it shows you what is hiding in it: the word you were missing, the assumption that doesn't hold, the solution that already exists, the trap you couldn't have asked about.

## Why

You can't ask about something you don't know exists. These gaps are called unknown unknowns, and from the inside a request that has one looks perfectly normal. Information science has a related idea, Belkin's [anomalous state of knowledge](https://en.wikipedia.org/wiki/Nicholas_J._Belkin): people often can't specify what they need, because the gap is in the very knowledge they would need to describe it.

So this skill doesn't wait for you to say you are unsure. You describe what you want as usual, and it looks for the gaps.

## What it looks for

| In your request | What you learn |
|---|---|
| A long description of something | It has a name: this is A |
| A term or belief that is a little off | What you call X is really B |
| A method, when the goal is something else | The usual way to reach that goal |
| Something you are about to build | It already exists |
| A trap, or a decision you didn't notice making | What goes wrong and when |

It is told to report only what would change what you do, and to say so when it finds nothing. If a finding changes the direction of the work, it asks before going ahead.

It also names things on request, sharpens prompts while keeping your limits and numbers, and saves the terms you confirm to a glossary you can review later.

## Example

> I want to train a model to remember our 200 internal documents so employees can ask it questions. The documents change every week. List the training steps.

In a trial run, the skill pointed out three things:

- This doesn't call for training. It calls for **retrieval-augmented generation (RAG)**, which looks up the relevant passages for each question, so weekly changes don't mean retraining.
- Ready-made products for this already exist.
- "Employees can ask" assumes everyone may see every document. If not, retrieval has to respect permissions.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for Claude Code, Codex, Cursor and other agents:

```bash
npx skills add LPX-E5BD8/whats-it-called
```

As a Claude Code plugin:

```bash
claude plugin marketplace add LPX-E5BD8/whats-it-called
claude plugin install whats-it-called@whats-it-called
```

## Use

Call the skill and state your request as you normally would. You don't need to say what you are unsure about:

```text
/whats-it-called Write a script that copies our live SQLite file to a backup folder every night.
```

In Claude Code, the plugin version is `/whats-it-called:whats-it-called`. In other agents, mention the skill by name.

You can also ask directly:

- "What am I missing here?"
- "What is it called when the next scene's sound starts before the picture changes?"
- "Sharpen this prompt: ..."
- "Save that to my glossary."
- "Quiz me on my new terms."

While you are working on something else, the skill may add one line naming a concept you described the long way. Your agent decides when to load it, so this won't happen every time.

## Glossary and privacy

The glossary is one Markdown file at `~/.whats-it-called/glossary.md`. Set `WHATS_IT_CALLED_GLOSSARY` to keep it somewhere else.

The skill is a single instruction file. It contains no scripts, hooks or servers and collects nothing. Your agent reads and writes the glossary file, and may use its own web search to check a fact. The instructions tell it to save only terms you confirm and to leave out private details.

## Status

Version 0.2.0. It has not yet been measured against an agent without the skill, so treat it as an early release. A clean result means it found nothing, not that nothing is there. If it misses something or gets it wrong, please [open an issue](https://github.com/LPX-E5BD8/whats-it-called/issues) with your request and what you expected.

## License

[MIT](LICENSE)
