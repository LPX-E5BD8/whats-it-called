# 这个叫什么？（What's It Called?）

[English](README.md) | **简体中文**

你不知道自己不知道什么。照常说出你的需求，这个 skill 会告诉你里面藏着什么：你缺的那个词、不成立的假设、已有的现成方案，以及你没法主动问起的坑。

## 为什么需要它

人没法询问自己不知道存在的东西。这类盲区叫「未知的未知」（unknown unknowns），从当事人的角度看，带着盲区的需求完全正常。信息科学里有个相关的理论，Belkin 的[知识异常状态](https://en.wikipedia.org/wiki/Nicholas_J._Belkin)（anomalous state of knowledge）：人常常说不清自己需要什么，因为缺的正是描述它所需的知识。

所以它不等你说「我不确定」。你照常描述需求，由它来找缺口。

## 它找什么

| 你的需求里有 | 你会知道 |
|---|---|
| 一长串描述 | 它有名字：这其实是 A |
| 有点偏差的术语或认识 | 你说的 X 其实是 B |
| 指定了做法，但目的是另一件事 | 达到这个目的通常怎么做 |
| 打算自己做的东西 | 已经有现成的 |
| 一个坑，或一个你没意识到的决定 | 什么情况下会出什么问题 |

它被要求只说会影响你怎么做的发现，没发现就直说。如果某个发现会改变方向，它会先问你再动手。

它也可以回答「这个叫什么」、在保留限制和数字的前提下改写 prompt，并把你确认过的词记进术语表，方便以后复习。

## 例子

> 我想训练一个模型，让它记住我们公司 200 篇内部文档，员工提问就能回答，文档每周都会更新。帮我列一下训练步骤。

在一次试运行里，它指出了三点：

- 这件事不需要训练模型，需要的是 **RAG（检索增强生成）**：每次提问先查出相关段落再回答，所以文档每周更新也不用重新训练。
- 这类系统已经有现成的产品。
- 「员工提问就能回答」默认了所有人都能看全部文档。如果不是，检索时就要按权限过滤。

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

引用这个 skill，然后照常说需求，不用说明自己哪里不确定：

```text
/whats-it-called 帮我写个脚本，每天凌晨把线上 SQLite 数据库文件复制到备份目录。
```

在 Claude Code 里用插件方式安装时，命令是 `/whats-it-called:whats-it-called`。其他 Agent 里直接提到 skill 的名字即可。

也可以直接问：

- 「我这个想法漏了什么？」
- 「下一个镜头的声音先进来，画面过一会儿才切，这个叫什么？」
- 「帮我优化这段 prompt：……」
- 「记到术语表里。」
- 「考考我最近的新词。」

你在忙别的事时，如果绕着描述了一个有名称的概念，它可能会在回答末尾用一行告诉你那个词。是否加载由 Agent 决定，所以不会每次都出现。

## 术语表与隐私

术语表是一个 Markdown 文件，默认在 `~/.whats-it-called/glossary.md`，可以用环境变量 `WHATS_IT_CALLED_GLOSSARY` 换位置。

这个 skill 只有一份说明文件，没有脚本、hook 或服务，也不收集任何数据。读写术语表的是你自己的 Agent，它可能会用自带的联网搜索核对事实。说明里要求它只保存你确认过的词，并略去隐私内容。

## 状态

当前版本 0.2.0，还没有和「不装这个 skill」做过效果对比，请当作早期版本使用。没有发现只代表它没找到，不代表没有问题。如果它漏了或说错了，欢迎[提 issue](https://github.com/LPX-E5BD8/whats-it-called/issues)，附上你的需求和你期望的结果。

## 许可证

[MIT](LICENSE)
