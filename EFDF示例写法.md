# EFDF 示例写法

[进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95) · [编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)

以下案例可以分别在空目录中编译，适合对照 EFDF 与生成的 PDX。案例用于演示源码组织和展开结果，游戏内加载与效果需要结合完整模组及资源另行验证。

## 系列装备配置共用一份条目模板

同一系列的条目结构固定，变动集中在编号、生产成本和速度。把条目模板交给各个数据文件共用，每份数据文件直接列出自己的行。舰船用途等差异较大的字段留在对应数据文件中维护。

`equipment.ref.efdf` 存放项目共用的定义。

```efdf
&export = "equipment_templates"

&define = {
    patrol_ship = {
        ship%${id} = {
            id = ${id}
            name = f"Patrol Ship ${id}"
            build_cost = ${cost}
            speed = ${speed}
        }
    }
}
```

`patrol_ships.txt.efdf` 保持数据一行一项，基础成本和速度集中在 `default`。

```efdf
&import = ["equipment_templates"]

equipment = {
    &repeat = {
        items = [
            { id = coastal_01 }
            { id = coastal_02 cost = 26 }
            { id = coastal_03 cost = 31 speed = 22 }
        ]
        default = { cost = 20 speed = 18 }
        template = @equipment_templates::patrol_ship
    }
}
```

```powershell
paraweave compile patrol_ships.txt.efdf --reference equipment.ref.efdf -o out/patrol_ships.txt
```

`out/patrol_ships.txt` 的内容如下。

```pdx
equipment = {
    ship = {
        id = coastal_01
        name = "Patrol Ship coastal_01"
        build_cost = 20
        speed = 18
    }
    ship = {
        id = coastal_02
        name = "Patrol Ship coastal_02"
        build_cost = 26
        speed = 18
    }
    ship = {
        id = coastal_03
        name = "Patrol Ship coastal_03"
        build_cost = 31
        speed = 22
    }
}
```

添加同系列第四个条目时，只需在 `items` 中追加一行并重新编译。若其中一项逐渐出现独有的结构，可从表里移除该行，再单独写成显式对象，沿用原有的虚拟后缀。

## 在原有面板里插入提示图标

已有面板同时包含背景、关闭按钮和旧图标。目标是让新提示图标紧随背景，移动关闭按钮的横坐标，并移除旧图标。把原文件放在 `base/patrol.gui`。

```pdx
guiTypes = {
    containerWindowType = {
        name = "patrol_window"
        iconType = {
            name = "background"
            spriteType = "GFX_patrol_bg"
        }
        iconType = { name = "old_hint" }
        buttonType = {
            name = "close"
            position = { x = 170 y = 12 }
        }
    }
}
```

用 `paraweave lift base/patrol.gui` 确认定位键，再将修改集中写在 `patrol.gui.efdf`。

```efdf
&modifier_file = "base/patrol.gui"

guiTypes = {
    containerWindowType = {
        iconType%status_hint = {
            &after = iconType%background
            name = "status_hint"
            spriteType = "GFX_patrol_hint"
            position = { x = 16 y = 12 }
        }

        buttonType = {
            position = { x = 210 }
        }

        &delete = [iconType%old_hint]
    }
}
```

```powershell
paraweave compile patrol.gui.efdf -o out/patrol.gui
```

`out/patrol.gui` 的内容如下。

```pdx
guiTypes = {
    containerWindowType = {
        name = "patrol_window"
        iconType = {
            name = "background"
            spriteType = "GFX_patrol_bg"
        }
        iconType = {
            name = "status_hint"
            spriteType = "GFX_patrol_hint"
            position = {
                x = 16
                y = 12
            }
        }
        buttonType = {
            name = "close"
            position = {
                x = 210
                y = 12
            }
        }
    }
}
```

更新底稿后，重新提升并检查完整键和编译结果。接入游戏时，用项目里已声明的 `spriteType` 并检查实际布局。

## 合并来自不同内容块的分类

基础内容和两个扩展分别贡献分类，`TC_NAVAL` 同时出现在基础内容和舰船扩展中。每个内容块维护自己的追加项，最终的根对象负责合并和去重。

```efdf
&define = {
    naval_categories = {
        categories += (TC_NAVAL TC_SHIP_DESIGN)
    }
    industry_categories = {
        categories += (TC_INDUSTRY)
    }
}

categories = (TC_BASE TC_NAVAL)
&use = @naval_categories
&use = @industry_categories
&unique = [categories]
```

保存为 `categories.txt.efdf`，执行 `paraweave compile categories.txt.efdf`。预期结果如下。

```pdx
categories = { TC_BASE TC_NAVAL TC_SHIP_DESIGN TC_INDUSTRY }
```

增加内容块时，把 `&use` 放在它应该贡献分类的位置，检查编译结果里每个分类首次出现的顺序。只有一两条追加且没有复用需求时，可以直接把 `+=` 放在数组定义下方。

## 高级写法示例一： FLTE 科技节点组合共享模板

这个例子取自 FLTE 的军械科技文件 `common/technologies/zz_FLTE_ordn.txt.efdf` 及其引用文件 `_refs/common_data.ref.efdf`。示例只保留一个节点及它调用的三个定义。节点和路径在科技文件中显式列出，坐标在 `technologies` 内定义。引用文件集中维护路径结构、基础配置和 AI 权重。

在空目录中将所用定义保存为 `common_data.ref.efdf`。

```efdf
&export = "common_data"

&define = {
    TECH_set_path = {
        path%${tech} = {
            research_cost_coeff = ${cost_coeff = 1}
            leads_to_tech = ${tech}
        }
    }
    TECH_set_base_node = {
        start_year = ${tier}
        research_cost = ${cost = 1}
        folder = {
            name = folder_flte_${field}
            position = { x = ${x} y = ${y} }
        }
        dependencies = {
            tech_flte_tier_${field}_${tier} = 1
            &repeat = {
                items = ${dependencies = []}
                template = { ${dependency} = 1 }
            }
        }
        categories = (tc_flte_tier_${tier} tc_flte_tier_${field}_${tier})
        &repeat = {
            items = ${categories = []}
            template = { categories += (${category}) }
        }
        &unique = [categories]
    }
    TECH_set_ai_will_do = {
        ai_will_do = {
            base = ${base = 1}
            &repeat = {
                items = ${modifiers}
                template = { modifier%${id} = ${block} }
            }
        }
    }
}
```

将这个科技节点保存为 `ordnance-demo.txt.efdf`。

```efdf
&import = ["common_data"]

technologies = {
    &define = {
        rifle_branch = 6
        tier1_3 = 2
    }

    tech_flte_rifle_parts_standardization = {
        &use = @common_data::TECH_set_path(tech = tech_flte_bolt_action_rifle_1)
        &use = @common_data::TECH_set_base_node(
            field = ordn,
            tier = 1,
            x = @rifle_branch,
            y = @tier1_3,
            categories = [{ category = tc_flte_infantry_weapons }]
        )
        &use = @common_data::TECH_set_ai_will_do(modifiers = [
            { id = a block = { factor = 3 } }
            { id = b block = { factor = 30 } }
        ])
    }
}
```

```powershell
paraweave compile ordnance-demo.txt.efdf --reference common_data.ref.efdf
```

```pdx
technologies = {
    tech_flte_rifle_parts_standardization = {
        path = {
            research_cost_coeff = 1
            leads_to_tech = tech_flte_bolt_action_rifle_1
        }
        start_year = 1
        research_cost = 1
        folder = {
            name = folder_flte_ordn
            position = {
                x = 6
                y = 2
            }
        }
        dependencies = {
            tech_flte_tier_ordn_1 = 1
        }
        categories = { tc_flte_tier_1 tc_flte_tier_ordn_1 tc_flte_infantry_weapons }
        ai_will_do = {
            base = 1
            modifier = {
                factor = 3
            }
            modifier = {
                factor = 30
            }
        }
    }
}
```

节点的 `x`、`y` 由调用文件的局部定义提供。基础模板为该节点生成默认前置和分类，再追加节点单独指定的分类。两个 AI `modifier` 在模板中用不同的虚拟后缀区分，输出仍是两个同名的 PDX 对象。

## 高级写法示例二：在 `items` 中展开数据行

本例改编自 FLTE 的 `interface/countrytechtreeview.gfx.efdf`。保留科技项背景的命名和素材路径写法，把两种状态先组装成数据行，再共用一个背景模板。例子可以在空目录单独编译，使用独立的输出文件名。

保存为 `ordnance-sprites.gfx.efdf`。

```efdf
spriteTypes = {
    &define = {
        state_row = {
            state = ${row_state}
            texture = ${row_texture}
        }
        item_background = {
            spriteType%technology_folder_flte_${field}_${variant}${state}_item_bg = {
                name = f"GFX_technology_folder_flte_${field}_${variant}${state}_item_bg"
                textureFile = f"gfx/interface/techtree/${texture}.dds"
            }
        }
        doctrine_items = {
            &repeat = {
                items = [
                    {
                        &use = @state_row(
                            row_state = available,
                            row_texture = ${available_texture}
                        )
                    }
                    {
                        &use = @state_row(
                            row_state = researched,
                            row_texture = ${researched_texture}
                        )
                    }
                ]
                template = @item_background
            }
        }
    }

    &use = @doctrine_items(
        field = ordn,
        variant = small_,
        available_texture = tech_doctrine_available_item_bg,
        researched_texture = tech_landdoctrine_researched_item_bg
    )
}
```

```powershell
paraweave compile ordnance-sprites.gfx.efdf
```

```pdx
spriteTypes = {
    spriteType = {
        name = "GFX_technology_folder_flte_ordn_small_available_item_bg"
        textureFile = "gfx/interface/techtree/tech_doctrine_available_item_bg.dds"
    }
    spriteType = {
        name = "GFX_technology_folder_flte_ordn_small_researched_item_bg"
        textureFile = "gfx/interface/techtree/tech_landdoctrine_researched_item_bg.dds"
    }
}
```

`state_row` 把调用实参 `row_state`、`row_texture` 写成每行的 `state`、`texture`。`item_background` 读取这两个行字段，同时继承外层 `doctrine_items` 调用提供的 `field`、`variant`。追踪输出时，可以从 `name` 和 `textureFile` 反查到具体数据行及外层调用。

[进阶语法](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E8%BF%9B%E9%98%B6%E8%AF%AD%E6%B3%95) · [编译器与提升器](https://github.com/foxr-lolunwer/ParaWeave2/wiki/EFDF%E7%BC%96%E8%AF%91%E5%99%A8%E4%B8%8E%E6%8F%90%E5%8D%87%E5%99%A8)