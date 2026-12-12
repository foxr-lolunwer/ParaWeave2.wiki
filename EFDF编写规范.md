# EFDF 编写规范

[返回介绍](https://github.com/foxr-lolunwer/ParaWeave2/wiki/Home) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95) · [编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)

规范的核心是易读。读者打开源文件后，应能直接找到数据、判断改动范围，并推断会生成哪些 PDX 成员。下列规则用于日常编写和审阅。

## 排版

- 文件使用 UTF-8，保留目标扩展名，例如 `patrol.txt.efdf` 或 `patrol.gui.efdf`。
- 每级缩进用四个空格。多行对象的闭括号与其键所在行对齐。多行数组与宏调用的闭括号也与起始行对齐。
- `=`、`+=` 和比较运算符两边各留一个空格。指令统一写 `&define = {`、`&use = @shared_fields`，宏调用的实参也写成 `id = escort`。
- `%`、`::` 和宏名后的调用括号紧贴。实参使用逗号分隔，单行逗号后留一个空格。普通数组及指令的方括号清单用空白分隔。
- 通常一行写一个字段。`position = { x = 16 y = 12 }` 这类简短且成组的值可以同行。成组字段之间用空行分段，注释写在相关内容附近，说明来源、原因或必须保持的顺序。

## 命名与组织

- 定义、参数和别称使用能表明用途的名称，例如 `patrol_defaults`、`build_cost`、`vanilla`。参数名与读者看到的业务字段尽量一致。
- 虚拟后缀用含义稳定的标识，例如 `buttonType%close`。覆盖原生文件时沿用 `lift` 的实际完整键。
- 文件开头集中放底稿声明和跨文件导入，再放共享定义和正文。本机绝对目录集中维护在 `.paths.efdf` 中。
- 把模板要使用的关键值写在调用或数据行附近。多个调用都需要稳定且通用的字段时，再提取共享定义。

### `&define` 的放置位置

优先将 `&define` 放在文件根部，或放在直接隶属于文件根部的顶层对象开头。这样查找模板和值的来源时，可以从文件开头或对应的顶层对象入手。一般避免在更深的对象里声明 `&define`。例如，`a = { b = { … } }` 中的 `a` 是顶层对象，`b` 是嵌套对象。原本写在 `b` 内的定义建议放到 `a` 的开头。

## 控制复用复杂度

小段数据先直接写。几条对象结构接近时，可以用无参数 `&define` 提取共同片段，差异字段留在各自的对象里。存在足够多结构统一的行，且一张短表就能解释它们时，再使用 `&repeat`。

控制 `&repeat` 的数量。常规场景直接列出 `items`，把共用值写进 `default`，让读者能从循环看到每个值的来源。数据行本身有复用需求时，可以在 `items` 里通过带参数的 `&use` 组装行，再让 `template` 读取行内显式生成的字段。尽量减少这类间接展开，把行字段的名字写清楚。[示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95)展示了这种参数传递。

```efdf
&repeat = {
    items = [
        { id = scout speed = 18 }
        { id = escort speed = 16 }
    ]
    template = {
        ship%${id} = {
            id = ${id}
            speed = ${speed}
        }
    }
}
```

编译后的 PDX 如下。

```pdx
ship = {
    id = scout
    speed = 18
}
ship = {
    id = escort
    speed = 16
}
```

同一段正文中尽量减少循环嵌套、宏转发和来自多个层级的同名默认值。结构有明显差异的条目单独写。只有几行数据时，直接展开通常更清楚。预计统一追加的内容优先用可读的 `+=`，确有去重需求时再写 `&unique`。

## 避免手写 `&bare`

绝大多数 PDX 结构都能直接映射为 EFDF 的对象、数组和虚拟键。纯列表写数组，重复的同名成员加虚拟后缀。迁移或覆盖底稿时，只有遇到确实需要保留裸条目或匿名块的混合结构，才使用 `&bare` 表达原有布局。

## 让覆盖易于审阅

- 先用 `lift` 核对底稿完整键。覆盖文件只写业务上需要修改的字段。需要整体接管一个对象时，在该对象开头使用 `&replace = true`，并写齐替换后的内容。
- UI布局等对顺序敏感的对象用 `&before` 或 `&after` 标明位置，选有明确含义且稳定的同级锚点。
- 清理成员时写出完整键。多个删除目标可以在同级用一条 `&delete` 清单集中列出。
- 提交前编译受影响的源文件。用产物核对同名条目的数量、位置、引号、删除项和覆盖后的值。涉及原生底稿版本变化时，按新底稿重新核对完整键和输出。

[返回介绍](https://github.com/foxr-lolunwer/ParaWeave2/wiki/Home) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95) · [编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)