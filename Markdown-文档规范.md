> :warning: 本文档仍在编辑之中。![](https://img.shields.io/badge/完成度-30%25-orange)
>
> 在阅读本文档前，您需要先阅读 :scroll: [网页布局与覆盖](网页布局与覆盖)。

在本文档中，您可以了解到：

- GitHub 所采用的 GFM 与通常所言的 Markdown 有什么区别；
- 头信息是什么，如何在 Markdown 文档中填写头信息；
- 怎样撰写 Markdown 文档足称「规范」。

## 关于 GFM
### Markdown 的「哲学」
Markdown 是一种「标记语言」，用于在一份纯文本中区分出标题、正文等不同的内容，便于之后的样式处理、格式转换（特别是转换到 HTML 文档）。正如 Markdown 的原作者 John Gruber 所言：

> A Markdown-formatted document should be publishable as-is, as plain text, without looking like it’s been marked up with tags or formatting instructions.
>
> 一份 Markdown 文档应能如纯文本一样「如实」反映其最终形式，而不应通篇充斥着标签或样式说明（以供转换）。

换句话说，与 HTML 相较，Markdown 追求文档的可读性，并要求其注重内容、隔绝样式。这便是 Markdown 的哲学。

### 「方言」现象
许多 Markdown 用户不知道的是：Markdown 仅仅是一种文档格式，需要「处理」成其他格式（一般是 HTML）才能呈现为美观的页面。这使得 Markdown 的「解释」绝非唯一的，以下几个因素都能导致最终结果的差异：

- 处理程序可以由不同的编程语言实现，用 C 语言，用 Python，用 Javascript，都能够完成这转换过程。这自然可以造成差异。
- 即使用同一种编程语言来编写「处理」Markdown 文档的程序，也存在着搜索方式不同、匹配或执行顺序不同的问题。
- 除了以上两点外，最常见的差异往往来源于各种「附加功能」，如表格、超链接、代码高亮等。

Markdown 在创立之初并没有制定语法标准，这导致 Markdown「方言」层出。幸好，对于绝大多数「中规中矩」的文档而言，这些差异可以忽略不计。这也正是许多用户不知 Markdown 有「方言」一说的原因。

> :warning: 有些 Markdown 处理器允许用户决定是否采用拓展功能，或部分支持其他语法，如 Pandoc、MultiMarkdown、Kramdown 等。这使得「方言」的判定更加复杂——对于这样的程序，可以归纳出好几种「方言」。

简单来说，以下四个 Markdown「方言」是需要读者了解的：

- `markdown.pl`：最早的 Markdown 版本，从文件名可以看出其用 Perl 语言写成。最初，它被作为事实上的 Markdown 标准；但由于这份代码中错漏不少，又停止了更新，因此已经失去其价值。
- CommonMark：一个「无歧义」（unambiguous）的 Markdown 语法规范，你可以将其比喻为 Markdown 世界中的「普通话」。许多的 Markdown「方言」都是基于 CommonMark 所做的拓展。
- GitHub Flavored Markdown（GFM）：GitHub 上采用的 Markdown 语法规范，根植于 CommonMark，并根据 GitHub 的需要增添了一些新特性。由于 GitHub 的影响力日渐增大，GFM 已经成为许多人学习的第一种（及唯一一种）Markdown「方言」。
- Kramdown：一种在 Markdown 基础上大幅拓展的 Markdown 语法（它自称为 Markdown 的「超集」），Jekyll 使用的 Markdown 渲染引擎就是 Kramdown。

因此，如果有人问你「GFM 与 Markdown 的区别」，你应该直觉地意识到这是一个「伪问题」，就像「汉语与粤语的区别」一样。（当然，在一些编辑器中，往往用「Markdown」这个名词指代某种基本或通行的 Markdown 语法，如 CommonMark，这就是另一回事情了。）

> :book: 关于上面的四种「方言」，你可以分别参考它们的语法文档：
>
> - `markdown.pl`：[Daring Fireball: Markdown Syntax Documentation](https://daringfireball.net/projects/markdown/syntax)
> - CommonMark：[CommonMark Spec](https://spec.commonmark.org/current/)
> - GFM：[GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
> - Kramdown：[Syntax \| kramdown](https://kramdown.gettalong.org/syntax.html)
>
> :book: 除此以外，你还可以在 [babelmark3](https://babelmark.github.io) 上比较不同「方言」对同一份 Markdown 文档的解释。

### GFM 的特性
通常而言，用 GFM 撰写 Markdown 文档是较为保险的做法：大多数 Markdown 引擎都兼容 GFM。不过，它们并非都完全支持 GFM 的所有拓展功能，特别是其在 CommonMark 基础上延伸出来的功能。GFM 的拓展特性包括：

拓展特性|说明
---|---
表格|这里用的就是表格。（大家都以为，表格是 Markdown 的「标准特性」。）
任务列表|与一般的项目列表类似，不过将 `-` 改为 `- [ ]` 或 `- [x]`，以实现类似于复选框（Combox）的表单项。
删除线|使用一对 `~~` 来标记出~~需要划掉的文本~~。
自动链接|将诸如 `www.github.com` 的文本自动转换为链接。
禁用部分 HTML 标签|GFM 不会处理诸如 `<title>`、`<script>` 等不应出现在正文中的标签。

## 头信息
## 排版规范

> :book: 关于目前较为通行的中文排版规范，可参考这篇博文：[中文文案排版指北](https://mazhuang.org/wiki/chinese-copywriting-guidelines/)。

## 使用插件
在学辅信息站中，已经引入一批高质量的「插件」，有助于提高 Markdown 文档的写作效率，提升最终的呈现效果。

> :scroll: 这里并不打算讨论这些「插件」的使用方法，请移步另一份文档：[辅助工具](辅助工具)。

## 其他

