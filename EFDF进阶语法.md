# EFDF 进阶语法

[基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95)

以下示例仅用于演示 EFDF 语法及其编译结果。接入游戏前，需要按目标游戏版本补齐字段、引用和资源，并验证实际效果。

## 带参数的 `&define`

定义中用 `${参数名}` 标出需要调用者提供的值。调用时把命名实参写在紧跟宏名的括号里，实参之间用逗号，可以保留尾逗号。宏名、参数名使用英文字母、数字和下划线，首字符为字母或下划线。

把以下内容保存为 `parameterized.txt.efdf`。

```efdf
&define = {
    ship_entry = {
        ship%${id} = {
            id = ship_${id}
            name = f"${label}"
            speed = ${speed = 12}
            roles = ${roles}
            requirements = ${requirements = []}
        }
    }
}

&use = @ship_entry(id = scout, label = "Scout", roles = (patrol))
&use = @ship_entry(id = escort, label = "Escort", speed = 19, roles = (escort patrol))
```

执行 `paraweave compile parameterized.txt.efdf`，得到以下 PDX。

```pdx
ship = {
    id = ship_scout
    name = "Scout"
    speed = 12
    roles = { patrol }
    requirements = []
}
ship = {
    id = ship_escort
    name = "Escort"
    speed = 19
    roles = { escort patrol }
    requirements = []
}
```

| 位置                                          | 行为                                                          |
| ------------------------------------------- | ----------------------------------------------------------- |
| `roles = ${roles}`                          | 独立占位符保留值的类型和引号，可接收对象、数组或标量。                                 |
| `id = ship_${id}`、`ship%${id}`              | 在裸值、键名或虚拟后缀中插入标量文本。                                         |
| `name = f"Ship ${id}"`、`id = f'ship_${id}'` | 格式串插入标量。双引号形式生成带引号文本，单引号形式生成一个 PDX 裸词。格式串内用 `$$` 写字面的 `$`。  |
| `${speed = 12}`、`${label = 'scout'}`        | 给当前占位符指定标量默认值。可用数字、单引号裸词或双引号字符串。缺少该参数时才使用默认值，双引号默认值会保留引号属性。 |
| `${requirements = []}`                      | 独立占位符也支持方括号数组默认值，但不支持小括号数组。显式传入空数组同样算已提供参数。                 |

普通双引号字符串中的 `${id}` 是字面文本。需要插值时加 `f`，需要原样传入一个带引号的实参时直接写 `${label}` 即可。
没有提供参数且当前位置没有默认值时，编译报错。显式传入的同名实参优先于调用处继承的参数。

带参数的定义沿用[基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95)中的 `&define` 作用域。未限定的宏名从调用处查找，模板内部的本地引用从模板声明处查找。显式实参在调用位置求值，再进入被调用模板的展开过程。

## `&repeat` 批量生成

用 `items` 列出数据行，用可选的 `default` 集中填写默认参数，用 `template` 描述每次要生成的内容。`items` 接受圆括号或方括号形式的对象数组。每一行先继承外层参数，再应用 `default` 和该行的参数，后者优先。`index` 由当前循环绑定，不建议使用其作为自定义参数。`index` 从 `0` 开始，嵌套循环各自计数。

把以下内容保存为 `repeat.txt.efdf`。

```efdf
fleet = {
    &repeat = {
        items = [
            { id = scout }
            { id = escort speed = 19 }
        ]
        default = { speed = 12 }
        template = {
            ship%${index} = {
                id = ${id}
                speed = ${speed}
            }
        }
    }
}
```

执行 `paraweave compile repeat.txt.efdf`，得到以下 PDX。

```pdx
fleet = {
    ship = {
        id = scout
        speed = 12
    }
    ship = {
        id = escort
        speed = 19
    }
}
```

数据已有稳定 ID 时优先使用 ID，需要按行区分时可用 `%${index}`。同一数组需收集各行结果时，可以在模板中用 `+=` 逐行追加。

空 `items` 数组会跳过循环执行。`template` 可以写对象、对象数组或宏引用。直接把 `template` 写成数组时，编译器先用第一项模板遍历全部数据行，再用下一项模板遍历。可用 `${rows = []}` 作为 `items`，让调用者省略 `rows` 时跳过这组生成。

## 跨文件引用 `.ref.efdf`

在 `fleet.ref.efdf` 根部用一个 `&export` 声明引用标识，并用 `&define` 列出共享定义。引用文件根部只放这两类指令。标识使用英文字母、数字和下划线，首字符为字母或下划线，同一次编译中应保持唯一。

```efdf
&export = "fleet_templates"

&define = {
    patrol_speed = 12
    patrol_fields = {
        active = yes
        speed = @patrol_speed
    }
}
```

在 `reference-demo.txt.efdf` 根部声明所需的 `&import`，调用时使用 `@标识::定义名`。标识取自 `&export`，同一份引用文件中的定义可以用 `@名称` 相互引用。

```efdf
&import = ["fleet_templates"]

fleet = {
    &use = @fleet_templates::patrol_fields
    reserve_speed = @fleet_templates::patrol_speed
}
```

编译时显式提供引用文件。有多份引用文件时，可重复写 `--reference`。引用文件本身没有 PDX 产物。

```powershell
paraweave compile reference-demo.txt.efdf --reference fleet.ref.efdf -o reference-demo.txt
```

`reference-demo.txt` 的内容如下。

```pdx
fleet = {
    active = yes
    speed = 12
    reserve_speed = 12
}
```

## `&modifier_file` 局部覆盖

在数据文件开头写一条 `&modifier_file = "底稿路径"`。例如 `&modifier_file = "original.gui"` 会读取同目录的底稿。相对路径以声明它的 EFDF 文件所在目录为起点，也可使用绝对路径。底稿可为原生 PDX 或 EFDF。前者由引擎先提升再合并，后者先求值再合并。编译结果包含合并后的整份PDX文件。

覆盖按完整键定位。以下原生内容保存为 `original.gui`，供本节和下一节使用。

```pdx
guiTypes = {
    iconType = { name = "background" }
    iconType = { name = "obsolete" }
    buttonType = {
        name = "close"
        position = { x = 10 y = 20 }
        legacy_offset = 4
        style = { color = blue glow = yes }
    }
}
```

执行 `paraweave lift original.gui` 查看覆盖时可用的完整键。提升后的 EFDF 如下。

```efdf
guiTypes = {
    iconType%background = {
        name = "background"
    }
    iconType%obsolete = {
        name = "obsolete"
    }
    buttonType = {
        name = "close"
        position = {
            x = 10
            y = 20
        }
        legacy_offset = 4
        style = {
            color = blue
            glow = yes
        }
    }
}
```

两个 `iconType` 使用各自的 `name` 作为后缀，这是提升器的特殊提升规则。重复项若没有可用的 `name`，会得到数字后缀。同键同名时会在名称后加`_编号`，例如 `iconType%badge_1`、`iconType%badge_2`，并跳过已占用的名称。

如果需要强制给没有触发重复键规则的 `buttonType` 加后缀，提升和覆盖编译两条命令都传 `--virtual-key buttonType`。本例沿用默认键名。

### 插入、重置与删除

| 写法                           | 作用范围和执行时机                                                          |
| ---------------------------- | ------------------------------------------------------------------ |
| `&before = 锚点`、`&after = 锚点` | 写在要插入的新对象内，锚点是同一父对象下另一个对象的完整键。每个新对象只能指定一条定位指令。                     |
| `&replace = true`            | 清空当前对象此前累积的成员及删除、去重清单。通常放在要重置的对象开头，接着写完整内容。用于模板时，清空模板中当前对象此前累积的内容。 |
| `字段 = &delete`               | 将当前完整键标记为删除，编译后会移除这个键值对。后续对同一键赋值可以重新建立该字段。                         |
| `&delete = [字段 键名%后缀]`       | 批量删除。生成与合并完成后，按完整键删除当前对象中的成员。                                      |

将下面的覆盖保存为同目录的 `overlay.gui.efdf`。

```efdf
&modifier_file = "original.gui"

guiTypes = {
    iconType%badge = {
        &after = iconType%background
        name = "badge"
    }

    iconType%hint = {
        &before = buttonType
        name = "hint"
    }

    buttonType = {
        position = { x = 40 }
        legacy_offset = &delete
        style = {
            &replace = true
            color = green
        }
    }

    &delete = [iconType%obsolete]
}
```

执行 `paraweave compile overlay.gui.efdf -o out/example.gui`。`out/example.gui` 的内容如下。

```pdx
guiTypes = {
    iconType = {
        name = "background"
    }
    iconType = {
        name = "badge"
    }
    iconType = {
        name = "hint"
    }
    buttonType = {
        name = "close"
        position = {
            x = 40
            y = 20
        }
        style = {
            color = green
        }
    }
}
```

定位顺序在模板展开和合并后确定。同一锚点同一侧的多个新对象保持展开顺序。也可以用本次覆盖新增的兄弟对象作锚点。已有对象保留原位。锚点缺失、已删除、有歧义、指向非对象或形成定位循环时，编译报错。缺少 `&modifier_file` 时，编译器警告并忽略定位指令。
`&replace` 和 `&delete` 命令不依赖 `&modifier_file` 命令，可以单独使用。

## 跨文件路径表 `.paths.efdf`

用路径表给安装目录或底稿目录起别称，便于在不同电脑上编译同一份覆盖。新建 `local.paths.efdf`，每条记录写成 `别称 = "绝对目录"`，同一别称只写一次。将下面的示例目录改为上一节 `original.gui` 所在的绝对目录。

```efdf
demo_base = "D:/EFDFPractice"
```

将 `overlay.gui.efdf` 的首行换成以下写法。

```efdf
&modifier_file = "!{demo_base}/original.gui"
```

`!{别称}` 只在 `&modifier_file` 的路径字符串中展开，展开后的目录末尾没有斜杠，所以示例显式写出 `/`。一条路径可以有多处别称。缺少相应别称会报错。

```powershell
paraweave compile overlay.gui.efdf --paths local.paths.efdf -o out/example.gui
```

`out/example.gui` 与上一节展示的编译结果相同。`--paths` 每次接收一份路径表。路径表与引用文件一样作为编译输入。

## `&unique` 与 `&bare`

`&unique` 在输出时按完整键对指定标量数组去重。它保留原括号和元素首次出现的顺序。判断重复时比较值的文本和引号属性，因此 `naval` 与 `'naval'` 相同，`"naval"` 会单独保留。目标缺失或已删除时跳过，目标为非数组或包含非标量元素时会报错。

`&bare` 用于保留原生 PDX 混合对象里的裸条目或匿名块。`unit = &bare` 输出裸条目 `unit`，`&bare = { x = 1 }` 在当前对象内输出无键名的块。普通列表用数组表示。混合对象的原生写法和提升结果见[编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)。日常编写优先使用对象、数组和虚拟键。

以下内容可保存为 `special-entries.txt.efdf` 并编译。

```efdf
categories = (TC_BASE TC_NAVAL)
categories += (TC_NAVAL TC_AIR)
&unique = [categories]

mixed = {
    unit = &bare
    &bare = { x = 1 }
}
```

编译后的 PDX 如下。

```pdx
categories = { TC_BASE TC_NAVAL TC_AIR }
mixed = {
    unit
    {
        x = 1
    }
}
```

`&import`、`&delete` 和 `&unique` 的方括号清单也接受逗号及尾逗号，本文统一用空白分隔。指令分隔符也可写 `:`，本文统一使用 `=`。

[基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95)