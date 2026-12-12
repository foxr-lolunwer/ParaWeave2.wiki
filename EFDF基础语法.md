# EFDF 基础语法

[返回介绍](https://github.com/foxr-lolunwer/ParaWeave2/wiki/Home) · [进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95)

以下示例仅用于演示 EFDF 语法及其编译结果。接入游戏前，需要按目标游戏版本补齐字段、引用和资源，并验证实际效果。

## 第一个 EFDF 文件

在一个练习目录中新建 UTF-8 文件 `fleet.txt.efdf`，写入以下内容。文件名中保留预期的 PDX 扩展名 `.txt`，最后加上 `.efdf`。

```efdf
# 舰队配置
fleet = {
    id = coastal_patrol
    name = "Coastal Patrol"
    active = yes
    speed = 12.5
    roles = (escort patrol)
}
```

在文件所在的目录运行以下命令。

```powershell
paraweave compile fleet.txt.efdf
paraweave compile fleet.txt.efdf -o fleet.txt
```

第一条命令把编译结果显示在终端。第二条命令将结果写入 `fleet.txt`。如果终端找不到 `paraweave`，可以直接运行发行包 `bin` 目录中的启动器。安装和调用示例见 [EFDF 编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)。

生成的 PDX 文本如下。

```pdx
fleet = {
    id = coastal_patrol
    name = "Coastal Patrol"
    active = yes
    speed = 12.5
    roles = { escort patrol }
}
```

## 键、值和括号

文件根相当于一个对象，可以省略最外层的 `{}`。普通成员写成 `键 = 值`，用空格或换行分隔。对象成员和数组元素之间都用空白分隔。`#` 到行尾是注释。单、双引号内的 `#` 属于字符串。

| EFDF 写法                        | 含义                                                                  |
| ------------------------------ | ------------------------------------------------------------------- |
| `speed = 12.5`、`active = yes`  | 裸值按原样写到 PDX。                                                        |
| `name = "Coastal Patrol"`      | 双引号保留在输出中。含空格的值或键名使用双引号。                                            |
| `speed = '@ship_speed'`        | 单引号去掉外层引号，按字面输出一个 PDX 裸词，可用于保留关键字或特殊符号，例如 `@ship_speed`、`&replace`。 |
| `position = { x = 10 y = 20 }` | 对象，括号内写键值成员。                                                        |
| `roles = (escort patrol)`      | 圆括号数组，输出为 `roles = { escort patrol }`。                              |
| `roles = [escort patrol]`      | 方括号数组，输出为 `roles = [escort patrol]`。                                |

两种数组都可以包含对象和其他数组。`()`、`[]`、`{}` 分别表示空圆括号数组、空方括号数组和空对象。按目标 PDX 字段所需的括号选择数组类型。在字符串中用 `\\` 表示反斜杠，用 `\"` 在双引号内表示双引号。

### 引号和布尔写法

EFDF 的普通标量统一按文本处理，`yes`、`no`、`true` 和 `false` 都是字符串。`yes` 可以直接写成裸词，因此 `active = yes` 与 `active = 'yes'` 编译结果相同。`yes`、`no` 的布尔含义由游戏按字段解释。

单引号中的普通值必须是一个 PDX 裸词。含空格的值写成 `"Coastal Patrol"`，编译时保留双引号。将下面的例子保存为 `literal-values.txt.efdf`，执行 `paraweave compile literal-values.txt.efdf`。

```efdf
name = "Coastal Patrol"
active = yes
reserve_active = 'yes'
speed = '@ship_speed'
marker = '&replace'
```

编译输出如下。

```pdx
name = "Coastal Patrol"
active = yes
reserve_active = yes
speed = @ship_speed
marker = &replace
```

## 赋值、追加和比较

同一对象内再次用 `=` 写入同一个完整键时，标量和数组由新值覆盖，两个对象则逐层合并。已有成员保留原位置，新成员默认追加到对象末尾。`+=` 将数组元素按顺序追加，保留重复项。两边必须使用同一种数组，目标不存在时从空数组开始。

以下内容保存为 `assignments.txt.efdf`。

```efdf
position = { x = 10 y = 20 }
position = { x = 15 }

roles = (escort)
roles += (patrol)
```

执行 `paraweave compile assignments.txt.efdf`，得到以下 PDX。

```pdx
position = {
    x = 15
    y = 20
}
roles = { escort patrol }
```

`>`、`<`、`>=`、`<=` 和 `!=` 可把标量比较写到 PDX。比较、赋值和追加共用完整键。比如 `year > 1939` 和 `year < 1946` 的完整键都是 `year`，后写的比较覆盖先写的。要同时保留两条比较，可以给它们加上不同的虚拟后缀。

## 虚拟键

在同一对象内需要输出多个同名成员时，写成 `键名%后缀`。EFDF 按解析后的键名和虚拟后缀判断完整键，区分大小写。键名相同且都没有后缀，或者键名和后缀都相同，就占用同一个位置。编译时只输出键名。`%` 两侧紧贴。

以下内容保存为 `virtual-keys.txt.efdf`。

```efdf
modifier%attack = { factor = 1.2 enabled = yes }
modifier%defense = { factor = 1.1 }
modifier%attack = { factor = 1.3 }

year > 1939
year < 1946
year%start >= 1939
year%end < 1946
```

执行 `paraweave compile virtual-keys.txt.efdf`，得到以下 PDX。

```pdx
modifier = {
    factor = 1.3
    enabled = yes
}
modifier = {
    factor = 1.1
}
year < 1946
year >= 1939
year < 1946
```

两次写入的 `modifier%attack` 合并为第一个 `modifier`，`modifier%defense` 对应第二个。输出的三条比较中，第一条来自无后缀的 `year`，后两条分别来自 `year%start` 和 `year%end`。

### 完整键和后缀的引号

- **引号包住整个键时**，引号内的 `%` 属于键名。`'modifier%attack'` 输出裸键 `modifier%attack`，`"modifier%defense"` 输出带双引号的键 `"modifier%defense"`。
- **引号只包住后缀时**，后缀用于区分键，编译时和分隔符 `%` 一起去掉。`modifier%coastal`、`modifier%'coastal'`、`modifier%"coastal"` 的完整键相同。标识符或纯数字后缀可以直接写。单引号后缀也遵循裸后缀的限制，像 `coastal defense` 这样含空格的后缀需要用双引号。

以下内容保存为 `quoted-keys.txt.efdf`，执行 `paraweave compile quoted-keys.txt.efdf`。

```efdf
'modifier%attack' = 1
"modifier%defense" = 2

modifier%'coastal' = { factor = 1.1 }
modifier%"coastal" = { enabled = yes }
modifier%"coastal defense" = { factor = 1.2 }
```

编译输出如下。

```pdx
modifier%attack = 1
"modifier%defense" = 2
modifier = {
    factor = 1.1
    enabled = yes
}
modifier = {
    factor = 1.2
}
```

## 无参数定义

`&define` 把模板名称与常量、数组或对象片段绑定。`@模板名称` 在普通字段右侧用作该字段的值。`&use = @模板名称` 则把定义中的对象成员放入当前位置，也可以展开对象数组。定义本身没有编译输出。

### `&define` 的作用域

`&define` 的作用域由声明所在的对象决定。根部定义在整份文件内可见。对象内的定义只在该对象及其后代可见，兄弟对象各有自己的作用域。内层同名定义遮蔽外层定义，在同一作用域重复定义同名项会报错。模板内部引用其他定义时，从模板声明所在的作用域查找。

将以下内容保存为 `definitions.txt.efdf`，执行 `paraweave compile definitions.txt.efdf`。

```efdf
&define = {
    patrol_speed = 12
    patrol_fields = {
        active = yes
        speed = @patrol_speed
        roles = (escort patrol)
    }
}

fleet = {
    &define = { patrol_speed = 18 }
    &use = @patrol_fields
    local_speed = @patrol_speed
    escort = {
        speed = @patrol_speed
    }
}
```

编译输出如下。

```pdx
fleet = {
    active = yes
    speed = 12
    roles = { escort patrol }
    local_speed = 18
    escort = {
        speed = 18
    }
}
```

`patrol_fields` 在文件根部定义，因此它使用根部的 `patrol_speed`，得到 `speed = 12`。`fleet` 内直接引用 `@patrol_speed` 时使用本层的值，得到 `local_speed = 18`。子对象 `escort` 也继承这个定义。

### 文件之间的定义

ParaWeave2 以单个文件为编译单位。即使在同一批次编译，两个文件中同名对象内各自声明的 `&define` 也互不影响。

沿用上面的 `definitions.txt.efdf`，在同一目录另存以下内容为 `definitions-other.txt.efdf`。两个文件都在 `fleet` 内定义了 `patrol_speed`。

```efdf
fleet = {
    &define = { patrol_speed = 24 }
    local_speed = @patrol_speed
}
```

```powershell
paraweave compile-all definitions.txt.efdf definitions-other.txt.efdf -o out
```

运行批量编译后，`out/definitions.txt` 仍是上一例的输出，其中 `local_speed = 18`。`out/definitions-other.txt` 的内容如下。

```pdx
fleet = {
    local_speed = 24
}
```

[返回介绍](https://github.com/foxr-lolunwer/ParaWeave2/wiki/Home) · [进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95)