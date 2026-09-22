---
tags: [chinese, text]
---

# 如何设置中文字体的斜体？

中文基本没有斜体的习惯，一般用[`*strong*`](https://typst.app/docs/reference/model/strong/)加粗强调。如果您实在想用[`_emph_`](https://typst.app/docs/reference/model/emph/)，请参考下文。

## 用其它字体代替

一般使用其他字体（如楷体）代替斜体：

```typst
-- #set page(height: auto, margin: 1em)
-- #let 西文字体 = (name: "Libertinus Serif", covers: "latin-in-cjk")
#show emph: set text(font: (西文字体, "KaiTi"))
孔乙己_上大人_
```

## 用其它样式替代

可以考虑放弃`_下划线_`的斜体功能，直接把它当成下划线的快捷语法用：

```typst
-- #set page(height: auto, margin: 1em)
#set underline(offset: 0.3em, stroke: 0.05em)
#show emph: underline
孔乙己_上big人_

// 如想一同去除西文斜体：
#show emph: it => underline(it.body)
孔乙己_上big人_
```

也可以改成[高亮](https://typst.app/docs/reference/text/highlight/)、[波浪线](./wave-underline.md)、[着重号](https://github.com/typst-doc-cn/clreq/issues/29)之类的样式。

## 另法：强行倾斜

伪斜体也可使用[`skew`函数](https://typst.app/docs/reference/layout/skew/)：
```typst
-- #set page(height: auto, margin: 1em)
#skew(ax: -12deg)[111]111
```
但是针对一大段效果并不好。
```typst
#skew(ax: -12deg)[
  Typst 是可用于出版的可编程标记语言，拥有变量、函数、包管理与错误检查等现代编程语言的特性，同时也提供了闭包等特性，便于进行函数式编程。以及包括了 [标记模式]、{脚本模式} 与 数学模式 等多种模式的作用域，并且它们可以不限深度地、交互地嵌套。并且通过 包管理，你不再需要像 TexLive 一样在本地安装一大堆并不必要的宏包，而是按需自动从云端下载。
]
```

---

另请参考：[如何控制嵌套`emph`和`strong`的样式？](./strong-emph.md)
