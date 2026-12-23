---
name: whats-it-called
description: Finds the established term for something the user can describe but not name, rewrites prompts around that term without losing their constraints, and keeps a personal glossary of what they learn. Use when the user asks what something is called, wants a prompt improved or sharpened, wants to save, look up or review glossary terms, or spends a sentence describing a known concept because they lack its name. 用户问「这个叫什么」「帮我优化 prompt」「记到术语表」「复习术语」，或在绕着描述一个已有名称的概念时使用。
license: MIT
---

# What's It Called

People can want something precisely and still not know its name. The right term points at everything already known about the thing: how it works, what it is confused with, and what has already been built. The wrong term is worse than a long description, because it makes a mistaken idea look precise.

So the goal is less ambiguity, not fewer words.

Reply in the user's language. Give terms in that language and in English when the English form is what people search for.

## Which mode

- **Asked.** The user wants a name, a better prompt, or the glossary. Do the full pass.
- **Noticed.** The user is doing something else and describes a known concept the long way. Do their task first. Then add one line at the end: what the thing is called and why the name is useful. One term at most. Don't rewrite their prompt, don't ask about it, and don't write to the glossary.

If the user already uses the right term, or the glossary marks it `known`, don't explain it.

## Full pass

1. **Find the long way round.** Look for spans that describe a thing by its shape, behaviour or purpose. Leave everything that is already clear as it is.
2. **Name it.** Ask which field studies or builds this, then find that field's word. Give one to three candidates. For each, say what separates it from the others and what it implies that the user did not say. If the thing already exists as a product, library or standard feature, say so.
3. **Check the premises.** Look for claims about how a product, model or technique works, and for terms the user uses that don't match what they describe. Correct these before rewriting. Look up anything you are unsure of; if you can't, say it is unverified.
4. **Settle on one.** If one candidate clearly fits, use it and say so. If the candidates would lead to different results, ask the user to choose. If there is no established term, say that and keep the description. Never coin a term and present it as established.
5. **Rewrite, if a prompt was given.** Use the term, and keep every constraint the user stated that the term does not already guarantee: numbers, file names, limits, exclusions. Don't add requirements they didn't state; list useful missing decisions separately. If the prompt is already clear, say so and return it unchanged.
6. **Offer to save** new terms to the glossary.

Lead with the answer. A typical reply is the term, one or two sentences on why it fits and what it is confused with, any corrected premise, then the rewritten prompt in a code block.

### Example

> I need a glass container shaped like a barrel, with a bottom, that holds water or other liquids.

"Glass" (the cup) is the tempting answer, but the description fits several things: a **tumbler** is for drinking, a **beaker** has a spout and volume marks, a **jar** has a lid, a **vase** is for flowers. The missing fact is what it is for, so ask that. Once the user says "drinking", write "a glass tumbler": the material stays, because "cup" alone would lose it.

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
