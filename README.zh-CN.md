# 这个叫什么？（What's It Called?）

[English](README.md) | **简体中文**

说不出名字的东西，帮你找到那个词，写进 prompt，记进术语表。

## 为什么需要它

没有人懂所有领域的术语。不知道那个词的时候，只能描述它的形状或行为，而同一段描述往往对得上好几样东西。一个准确的术语能直接指向已有的知识，包括现成的工具。

用错术语比啰嗦更糟，因为它会让错误的想法看起来很精确。所以这个 skill 追求的是减少歧义，不是把 prompt 写短。

## 它做什么

- **找词**：给出一到三个候选术语，并说明区别。
- **核对前提**：指出 prompt 里不成立的说法，以及和描述对不上的术语。
- **改写 prompt**：换上术语，保留你写明的限制、数字和排除项。本来就清楚的 prompt，应当直说并原样保留。
- **维护术语表**：只收你确认过的词，连同你当时的说法一起记下，方便以后复习。

不限领域：软件、设计、电影、统计、日常物品都可以。如果没有通行的术语，它应当直说，而不是编一个。

## 例子

> 我需要一个玻璃的、桶状、有底的容器，里面可以放水或其他液体。

最容易想到的是「杯子」，但烧杯、玻璃罐、花瓶也都符合。缺的信息是用途，所以它应当问清楚，而不是悄悄替你选一个。

## 安装

用 [skills CLI](https://github.com/vercel-labs/skills)，支持 Claude Code、Codex、Cursor 等 Agent：

```bash
npx skills add LPX-E5BD8/whats-it-called
```

作为 Claude Code 插件安装：

```bash
claude plugin marketplace add LPX-E5BD8/whats-it-called
claude plugin install whats-it-called@whats-it-called
```

## 使用

直接用自己的话说：

- 「下一个镜头的声音先进来，画面过一会儿才切，这个叫什么？」
- 「帮我优化这段 prompt：……」
- 「记到术语表里。」
- 「考考我最近的新词。」

你在忙别的事时，如果绕着描述了一个有名称的概念，它可能会在回答末尾用一行告诉你那个词。是否加载由 Agent 决定，所以不会每次都出现。

## 术语表与隐私

术语表是一个 Markdown 文件，默认在 `~/.whats-it-called/glossary.md`，可以用环境变量 `WHATS_IT_CALLED_GLOSSARY` 换位置。

这个 skill 只有一份说明文件，没有脚本、hook 或服务，也不收集任何数据。读写术语表的是你自己的 Agent，它可能会用自带的联网搜索核对事实。说明里要求它只保存你确认过的词，并略去隐私内容。

## 状态

当前版本 0.1.0，还没有和「不装这个 skill」做过效果对比，请当作早期版本使用。如果它给错了词，欢迎[提 issue](https://github.com/LPX-E5BD8/whats-it-called/issues)，附上你的描述和你期望的词。

## 许可证

[MIT](LICENSE)
