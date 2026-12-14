# Devzvn

把学习过程整理成能直接读的站点：一篇回答一个问题，能跑代码的地方给代码，给不出判据的结论不写。

## 目录导航

| 入口 | 类型 | 讲什么 | 状态 |
|---|---|---|---|
| [设计模式笔记](https://devzvn.github.io/design-patterns/) | 站点 | 23 个 GoF 模式 + 简单工厂，分导引、创建型、结构型、行为型、索引与辨析五组 | 34 篇目录，已上线 2 篇 |
| [大模型数学基础](https://devzvn.github.io/llm-math-foundations/) | 站点 | 看模型之前要补的数学：向量与矩阵、秩与逆、链式法则与梯度、分布 | 8 篇，已全部上线 |
| [design-patterns](https://github.com/Devzvn/design-patterns) | 源码 | 设计模式站点的 Astro 工程，正文在 `src/content/notes/` | 已部署 Pages |
| [llm-math-foundations](https://github.com/Devzvn/llm-math-foundations) | 源码 | 数学站点的 Astro 工程，同一套笔记站结构 | 已部署 Pages |
| [notes-template](https://github.com/Devzvn/notes-template) | 模板 | 笔记站模板：改 `src/site.ts` 的分组与 `src/content/notes/` 的 Markdown 即可开工 | 未部署 |

## 站点

### 设计模式笔记

https://devzvn.github.io/design-patterns/

- 23 个 GoF 模式各一篇，另加简单工厂；每个模式都按同一套体例写：模式动机、模式定义、结构图、代码实现、优点缺点、适用环境、实例与应用。
- 全站先给地图再进分支：导引讲清模式是什么、背后的设计原则、读结构图要用的 UML；之后按创建型 → 结构型 → 行为型推进。
- 每组结束有一篇「索引与辨析」，负责反向查询——从代码症状（if-else 爆炸、类爆炸、网状依赖）反查该翻哪几篇。
- 结构图用 Mermaid 画，代码以 Java 为主并尽量配 Client；`published: false` 的篇目在目录里标「即将发布」，不生成正文页。

### 大模型数学基础

https://devzvn.github.io/llm-math-foundations/

- 按「先补数学，再看模型」的顺序组织：线性代数的向量、矩阵运算与变换、秩与逆，微积分里的链式法则与梯度下降，以及概率里的分布。
- 每篇只保留推导中真正会用到的部分，公式之后跟一句「这在模型里对应什么」。

## 读法

先读导引建立地图，再按创建型、结构型、行为型逐组读，最后用索引页收口。文章顶部的 EP 编号就是建议顺序；只想解决眼前问题的话，从「按坏味道选模式」进入更快。

## 仓库约定

- 正文是 Markdown + frontmatter：`section` 对应分组名，`order` 从 1 连续递增，决定 EP 编号与阅读顺序。
- `published: false` 的篇目只出现在目录里，不生成正文页；写完把它改回 `true`。
- 推送到 `main` 后由 GitHub Actions 构建并发布到 Pages，不需要手动上传 `dist/`。
