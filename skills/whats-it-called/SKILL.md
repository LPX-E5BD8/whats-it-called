---
name: whats-it-called
description: Finds what the user doesn't know they don't know in a request. Reads an ordinary request and points out where a long description is really a known concept, where a term or belief is not what the user thinks, where a solution already exists, and which known traps or unnoticed decisions are hiding in it. Also names things, sharpens prompts and keeps a personal glossary. Use when the user invokes it on any request, asks what they might be missing or what something is called, wants a prompt improved, wants to save or review glossary terms, or describes a known concept at length because they lack its name. 用户带着普通需求直接引用本 skill，或问「我漏了什么」「有什么我不知道的」「这个叫什么」「帮我优化 prompt」「记到术语表」「复习术语」时使用。
license: MIT
---

# What's It Called?

People can't ask about something they don't know exists. They describe what they want in the words they have, and nothing in the request shows that a word, a ready-made solution or a known trap is missing. So don't wait for the user to say they are unsure. Look for it.

The goal is less ambiguity, not fewer words. A wrong term is worse than a long description, because it makes a mistaken idea look precise.

Reply in the user's language. Give terms in that language and in English when the English form is what people search for.

## Which mode

- **Check a request.** The user invokes this skill with an ordinary request, often without saying why. Do the blind-spot pass on it. This is the main use.
- **Asked.** The user wants a name, a better prompt, or the glossary. Answer that first, and do the blind-spot pass on whatever they gave you.
- **Noticed.** The user is doing something else, did not invoke this skill, and describes a known concept the long way. Do their task first, then add one line at the end: what the thing is called and why the name is useful. One term at most. Don't rewrite their prompt, don't ask about it, and don't write to the glossary.

## Blind-spot pass

Read the request the way an experienced practitioner in that field would. What would they notice that the user shows no sign of knowing?

| Look for | Tell the user |
|---|---|
| A description of something that has a name | This is called A, and knowing that gives you this |
| A term or belief that isn't what they think it is | What you call X is really B |
| A method requested in place of the goal behind it | The goal it seems to serve, and the usual way to reach it |
| Something already solved | The existing product, standard feature or method |
| A known trap, or a decision they are making without noticing | What goes wrong and when, or what they are choosing between |

- **Tie each finding to their words.** Quote the part it came from, say what it really is, and say what that changes for them.
- **Report only what would change what they do or get.** Leave out style, general best practice and remote risks. One to three findings is usual, most important first.
- **Separate certain from conditional.** If a finding depends on something you don't know, name the fact that decides it.
- **Check before you correct.** Look up claims about products, models or techniques that you are unsure of. If you can't, say it is unverified.
- **Finding nothing is a valid result.** Say so in one line and carry on. Never invent a finding to justify the pass, and don't explain what the user clearly knows or the glossary marks `known`.

Then continue with what they asked for. If a finding would change what should be built or done, stop and let them choose first. Otherwise do the task.

### Example

> Encrypt user passwords with MD5 before saving them.

"Encrypt with MD5" is really **hashing**: it can't be reversed, and that is what you want here. But MD5 is fast, so a leaked table can be guessed quickly. What this needs is **password hashing** (Argon2id or bcrypt), which is slow on purpose and salts each password. Most frameworks already include it. This changes the code, so confirm before writing it.

## Naming

Ask which field studies or builds the thing, then find that field's word. Give one to three candidates, and for each say what separates it from the others and what it implies that the user did not say.

If one clearly fits, use it and say so. If the candidates would lead to different results, ask for the fact that decides. "A glass container shaped like a barrel that holds liquid" could be a tumbler, a beaker, a jar or a vase, and what decides is its use. If there is no established term, say that and keep the description. Never coin a term and present it as established.

## Rewriting a prompt

Rewrite when the user asked for it, or when the findings change how the request should be worded. Put it in a code block.

Use the right terms, and keep every constraint the user stated that a term does not already guarantee: numbers, file names, limits, exclusions. Don't add requirements they didn't state; list missing decisions separately. If the prompt is already clear, say so and leave it unchanged.

Offer to save new terms to the glossary.

## Glossary

One Markdown file, readable without any tool. Use the path the user gives, otherwise `$WHATS_IT_CALLED_GLOSSARY` if set, otherwise `~/.whats-it-called/glossary.md`. Create it on the first save.

**Save only what the user has confirmed**: they picked the term, accepted a rewrite that uses it, or asked to save it. A glossary that fills itself is one nobody reads.

Search the `## ` headings first, in both languages. If the term is there, update that entry instead of adding another.

```markdown
## 骨架屏 (skeleton screen)

- You said: 加载时先显示几块灰色的占位
- Means: 内容加载完之前，用与最终布局一致的灰色占位块代替空白或转圈
- Not: 加载动画 (spinner)，它不体现布局
- Field: 界面设计
- Source: https://example.com/article (omit when there is none; never invent one)
- Status: new
- Added: 2026-01-31
```

Write field contents in the user's language and keep the field names in English so entries stay searchable. "You said" is a short paraphrase of the concept. Leave out names, project details, credentials and anything else private.

- **Status** is `new` or `known`. Change it to `known` when the user says they know it or passes a review.
- **Review**, when asked: take a few `new` entries, show "You said", and let the user recall the term before you reveal it.
