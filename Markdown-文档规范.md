> :warning: 本文档仍在编辑之中。![](https://img.shields.io/badge/完成度-10%25-red)
>
> 在阅读本文档前，您需要先阅读 :scroll: [网页布局与覆盖](网页布局与覆盖)。

在本文档中，您可以了解到：

- GitHub 所采用的 GFM 与通常所言的 Markdown 有什么区别；
- 头信息是什么，如何在 Markdown 文档中填写头信息；
- 怎样撰写 Markdown 文档足称「规范」。

## 关于 GFM
许多 Markdown 用户不知道的是：Markdown 仅仅是一种文档格式，需要「处理」成其他格式（一般是 HTML）才能呈现为美观的页面。这使得 Markdown 的「解释」绝非唯一的，以下几个因素都能导致最终结果的差异：

- 处理程序可以由不同的编程语言实现，用 C 语言，用 Python，用 Javascript，都能够完成这转换过程。这自然可以造成差异。
- 即使用同一种编程语言来编写「处理」Markdown 文档的程序，也存在着搜索方式不同、匹配或执行顺序不同的问题。
- 除了以上两点外，最常见的差异往往来源于各种「附加功能」，如表格、超链接、代码高亮等。

Markdown 在创立之初并没有制定语法标准，这导致 Markdown「方言」层出。幸好，对于绝大多数「中规中矩」的文档而言，这些差异可以忽略不计。这也正是许多用户不知 Markdown 有「方言」一说的原因。

简单来说，以下四个 Markdown「方言」是需要读者了解的：

- `markdown.pl`：最早的 Markdown 版本，从文件名可以看出其用 Perl 语言写成。最初，它被作为事实上的 Markdown 标准；但由于这份代码中错漏不少，又停止了更新，因此已经失去其价值。
- CommonMark：一个「无歧义」（unambiguous）的 Markdown 语法规范，你可以将其比喻为 Markdown 世界中的「普通话」。许多的 Markdown「方言」都是基于 CommonMark 所做的拓展。
- GitHub Flavored Markdown（GFM）：GitHub 上采用的 Markdown 语法规范，与 CommonMark 相容，并根据 GitHub 的需要增添了诸多新特性。由于 GitHub 的影响力日渐增大，GFM 已经成为许多人学习的第一种（及唯一一种）Markdown「方言」。
- Kramdown：它本来是一个实现 Markdown 与其他


## 头信息
## 排版规范

> :book: 关于目前较为通行的中文排版规范，可参考这篇博文：[中文文案排版指北](https://mazhuang.org/wiki/chinese-copywriting-guidelines/)。

## 使用插件
在学辅信息站中，已经引入一批高质量的「插件」，有助于提高 Markdown 文档的写作效率，提升最终的呈现效果。

> :scroll: 这里并不打算讨论这些「插件」的使用方法，请移步另一份文档：[辅助工具](辅助工具)。

## 其他

