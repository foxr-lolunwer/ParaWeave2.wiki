# EFDF 介绍

> **初步开发阶段。** EFDF 目前处于实验阶段，不适合立即用于正在开发的模组。语法和工具行为仍可能变化。

EFDF 是一种面向 Paradox 游戏模组的数据语言。用 EFDF 编写数据，再用 ParaWeave2 生成游戏读取的 PDX 文本。例如，`common/example.txt.efdf` 可以编译为 `common/example.txt`。游戏字段的名称、层级和取值仍遵循对应游戏及版本的规则。

全套文档中的示例仅用于演示 EFDF 语法和 ParaWeave2 的编译行为。示例可以用来核对生成的 PDX。实际接入游戏时，需要按目标游戏版本验证数据、引用、资源和游戏内效果。

## EFDF 的特点

- **键值结构明确。** 对象里的普通成员由键和对应的值组成。用 `=` 赋值，用空白分隔成员。对象与数组各有自己的写法，结构一眼可辨。
- **覆盖同名键。** 同一对象内用 `=` 再次写入同一个完整键时，标量和数组由新值覆盖，两个对象则逐层合并。需要保留多个同名 PDX 成员时，给各成员加上不同的虚拟后缀，例如 `modifier%attack` 和 `modifier%defense`。编译时按完整键区分，输出时去掉后缀。
- **复用共同的数据。** 可以用 `&define` 在当前对象及其子对象内复用常量和对象片段，也可以把跨文件共用的定义放到独立引用文件。规则一致的数据可以由一张表和一个模板批量生成。
- **局部覆盖现有文件。** 可以以原生 PDX 或 EFDF 文件为底稿，只写需要改动的部分。编译结果仍是一份完整的 PDX 文件。

## 上手难度与要求

会写基础 PDX 或能读懂 Paradox 模组的键值块，就可以从单文件练习开始。第一次只需掌握键值、括号、引号和普通定义。模板参数、跨文件依赖和底稿覆盖需要额外理解作用域、合并规则和生成顺序，建议用短例子逐项验证。

准备一个能保存 UTF-8 文本的编辑器和 ParaWeave2。本文以 **ParaWeaveEngine 2.9.0** 为准。运行此版本的命令行发行包需要 Java 21 或更新且兼容的运行环境。可选用 JetBrains 插件获得高亮、预览与编译入口。学到游戏相关实例时，再准备目标游戏或模组的 PDX 文件。编译通过后，游戏内的表现仍需在目标版本中验证。

## 阅读顺序

1. [EFDF 基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95)从一个可编译文件开始，练习值、容器、虚拟键和无参数定义。
2. [EFDF 进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95)讲解模板、批量生成、跨文件配置和局部覆盖。
3. [EFDF 示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95)通过完整案例展示如何组合已学过的语法。
4. [EFDF 编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)说明 ParaWeave2 的安装、编译、提升和插件操作。
5. [EFDF 编写规范](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E5%86%99%E8%A7%84%E8%8C%83)给出以易读为核心的排版、命名和复用规则。
