# EFDF 编译器与提升器

[基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95) · [编写规范](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E5%86%99%E8%A7%84%E8%8C%83)

ParaWeave2 提供命令行工具。编译把 EFDF 变成 PDX，提升把现有 PDX 转写成 EFDF。两种操作都会重新排版，源码注释不会出现在产物中。本文命令以 ParaWeaveEngine 2.9.0 为准。

配套的 JetBrains 插件使用同一引擎，在 IDE 中提供编辑、预览、编译和提升功能。

## 安装和确认版本

准备 Java 21 或更新且兼容的运行环境。解压 ParaWeave2 的命令行发行包。Windows 使用 `bin\paraweave.bat`，Linux 和 macOS 使用 `bin/paraweave`。将 `bin` 加到 `PATH` 后，可以从任意目录运行以下命令。

```powershell
paraweave --version
paraweave --help
```

也可以直接调用启动脚本。下面以 Windows 为例，请按实际解压位置调整路径。

```powershell
& 'C:\Tools\ParaWeave2\bin\paraweave.bat' --version
```

如果已经取得 ParaWeave2 源码，可在其项目根用 JDK 21 和 Gradle Wrapper 构建命令行工具。

```powershell
.\gradlew.bat :engine:installDist :engine:distZip
.\engine\build\install\paraweave\bin\paraweave.bat --version
```

Windows 启动脚本在 `engine/build/install/paraweave/bin/`，发行 ZIP 在 `engine/build/distributions/`。Linux 和 macOS 可用 `sh gradlew :engine:installDist :engine:distZip` 构建。

## 单文件编译

把基础语法的第一个示例保存为 `fleet.txt.efdf`。省略 `-o` 时，编译结果写到终端。指定 `-o` 时，结果写到该路径。两个方向的输入和输出都使用 UTF-8。

```powershell
paraweave compile fleet.txt.efdf
paraweave compile fleet.txt.efdf -o out/fleet.txt
```

带跨文件依赖的源文件需要提供相应的编译输入。`--reference` 可以重复使用，`--paths` 接收一张路径表。`--paths` 只能指定一次，一个文件。下面两条命令分别使用[进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95)中的引用例和路径表示例。

```powershell
paraweave compile reference-demo.txt.efdf --reference fleet.ref.efdf -o out/reference-demo.txt
paraweave compile overlay.gui.efdf --paths local.paths.efdf -o out/example.gui
```

`.ref.efdf` 用于共享定义，`.paths.efdf` 用于本机路径，`.mod.efdf` 用于记录模组名称、作者、兼容版本等信息。编译目标应选择可生成 PDX 的数据文件。模组信息清单的字段用于记录项目元数据。

## 批量编译目录结构

`compile-all` 接收显式列出的数据源文件，`-o` 指定输出目录。以下示例假设已将基础示例另存到 `src/common/fleet.txt.efdf`，并将示例写法中的 `patrol.gui.efdf` 与 `base/patrol.gui` 一同放到 `src/interface/` 下。

```powershell
paraweave compile-all src/common/fleet.txt.efdf src/interface/patrol.gui.efdf --root src --jobs 2 -o out
```

输出为 `out/common/fleet.txt` 和 `out/interface/patrol.gui`。批量编译去掉文件名末尾的 `.efdf`。`--root` 保留输入相对该目录的层级，省略时产物直接放在输出目录下。`--jobs` 可指定并行工作数。引用文件和路径表仍通过 `--reference`、`--paths` 传入，按各输入文件自己的声明解析。

批量编译仍以每份数据文件为独立的编译单位。不同文件中同名对象内的本地 `&define` 各自生效。

有些文件编译失败时，同批中成功的文件仍可能写出。检查命令退出状态和逐文件诊断，再使用整批产物。检查覆盖时，将 `-o` 指向产物目录，保留底稿供比较。引擎会拒绝将产物写到已读取的覆盖底稿路径上。

## 将原生 PDX 提升为 EFDF

对现有 `.txt`、`.gui` 或 `.gfx` 等 PDX 文本使用 `lift`。它可用于迁移数据，也可用来查看覆盖所需的虚拟键。提升器会把只含列表项的非空花括号块转成 EFDF 圆括号数组，把对象中的同名成员分配到不同的虚拟键。对象中如果混有赋值、裸条目或匿名块，提升器保留原有结构，并用 `&bare` 表示裸条目和匿名块。

```powershell
paraweave lift original.gui
paraweave lift original.gui -o lifted/original.gui.efdf
paraweave compile lifted/original.gui.efdf -o out/original.gui
```

可以使用[进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95)的 `original.gui` 重现这组命令。对比回编译结果中的字段、同名成员的数量与顺序、数组和引号。排版和注释会发生变化。继续修改时编辑提升得到的 EFDF 源文件。

### 提升同时含有赋值和列表项的对象

把这段原生 PDX 保存为 `mixed.txt`。

```pdx
roles = { escort patrol }
mixed = {
    active = yes
    unit
    { x = 1 }
}
```

执行 `paraweave lift mixed.txt`，得到以下 EFDF。

```efdf
roles = (
    escort
    patrol
)
mixed = {
    active = yes
    unit = &bare
    &bare: {
        x = 1
    }
}
```

`roles` 是纯列表，所以提升为圆括号数组。`mixed` 中的 `active = yes` 保持为普通赋值，`unit` 和无键名的 `{ x = 1 }` 则用 `&bare` 保留。提升器输出的 `&bare:` 使用了指令的冒号形式，手写时可按文档规范统一写 `&bare =`。

### 强制生成虚拟键

需要把单独出现的原生键也提升为虚拟键时，在 `lift` 和直接覆盖原生底稿的 `compile` 中传相同的 `--virtual-key` 选项。以下命令沿用进阶篇的底稿和相对路径覆盖。覆盖中的两处 `buttonType` 完整键应先改成 `buttonType%close`，即按钮对象的键和 `&before` 的锚点。

```powershell
paraweave lift original.gui --virtual-key buttonType
paraweave compile overlay.gui.efdf --virtual-key buttonType -o out/example.gui
```

## JetBrains 插件

如果使用 JetBrains IDE，可以在插件设置里从磁盘安装 ParaWeave 的插件 ZIP。源码项目可运行 Gradle 任务 `:jetbrains-plugin:buildPlugin`，从 `jetbrains-plugin/build/distributions/` 取得 ZIP。打开右侧 ParaWeave 工具窗口，使用下面的入口。

| 入口 | 用法 |
| --- | --- |
| **References** | 添加引用文件并勾选启用。文件内仍需声明对应的 `&import`。 |
| **Paths** | 为当前项目选择一份 `.paths.efdf`，供预览和编译共用。 |
| **Preview** | 查看当前 EFDF 的编辑内容生成的 PDX 和诊断。 |
| **Compile File** | 编译当前数据文件，产物写在源文件旁，去掉 `.efdf` 后缀。 |
| **Compile Mod** | 扫描项目内可编译的 EFDF 数据文件并编译，产物各自写到源文件旁。 |
| **Lift File** 或 **Lift to EFDF** | 提升 `.txt`、`.gfx` 或 `.gui` 文件，在同目录生成追加 `.efdf` 的文件。 |

## 看懂编译诊断

命令行诊断包含源文件、行号、列号和消息。引用缺失时对照 `&export`、`&import` 和 `--reference`。路径别称找不到时检查传入的路径表和底稿目录。覆盖结果多出同名成员时，重新运行 `lift` 并核对完整键。编译通过后，游戏字段的合法性和实际效果以目标游戏及模组测试为准。

[基础语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E5%9F%BA%E7%A1%80%E8%AF%AD%E6%B3%95) · [示例写法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%A4%BA%E4%BE%8B%E5%86%99%E6%B3%95) · [编写规范](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E5%86%99%E8%A7%84%E8%8C%83)
