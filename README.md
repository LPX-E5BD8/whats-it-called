# What's It Called?

**English** | [简体中文](README.zh-CN.md)

You can describe it, but you don't know what it's called. This agent skill finds the word, puts it into your prompt, and saves it to your own glossary.

## Why

Nobody knows the vocabulary of every field. When you lack the word, you describe the thing by its shape or behaviour, and the description fits several things at once. The established term points straight at what is already known about it, including tools that already exist.

The wrong term is worse than a long description, because it makes a mistaken idea look precise. So this skill aims for less ambiguity, not shorter prompts.

## What it does

- **Names it.** Gives one to three candidate terms, with what separates them.
- **Checks the premise.** Points out claims in your prompt that don't hold, and terms that don't match what you describe.
- **Rewrites the prompt.** Uses the term and keeps the limits, numbers and exclusions you stated. If your prompt is already clear, it should say so and leave it alone.
- **Keeps a glossary.** Saves the terms you confirm, in your own words, so you can review them later.

It is not tied to one field: software, design, film, statistics and everyday objects are all fair game. If there is no established term, it should say so instead of inventing one.

## Example

> I need a glass container shaped like a barrel, with a bottom, that holds water or other liquids.

"Cup" is the obvious guess, but a tumbler, a beaker, a jar and a vase all fit. The missing fact is what it is for, so the skill should ask instead of silently picking one.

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

Ask in your own words:

- "What is it called when the next scene's sound starts before the picture changes?"
- "Sharpen this prompt: ..."
- "Save that to my glossary."
- "Quiz me on my new terms."

While you are working on something else, the skill may add one line naming a concept you described the long way. Your agent decides when to load it, so this won't happen every time.

## Glossary and privacy

The glossary is one Markdown file at `~/.whats-it-called/glossary.md`. Set `WHATS_IT_CALLED_GLOSSARY` to keep it somewhere else.

The skill is a single instruction file. It contains no scripts, hooks or servers and collects nothing. Your agent reads and writes the glossary file, and may use its own web search to check a fact. The instructions tell it to save only terms you confirm and to leave out private details.

## Status

Version 0.1.0. It has not yet been measured against an agent without the skill, so treat it as an early release. If it gives you a wrong term, please [open an issue](https://github.com/LPX-E5BD8/whats-it-called/issues) with your description and the word you expected.

## License

[MIT](LICENSE)
