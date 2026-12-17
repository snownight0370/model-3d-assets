# 如何利用 AI 帮你建模

仓库包含一份[通用三维建模 Skill](model-3d-assets/SKILL.md)、[12 份提示词模板](prompts/)和[4 份完整示例](prompts/examples/)。模板可以单独使用，也可以配合 Skill 调用。

[下载完整 ZIP](https://github.com/snownight0370/model-3d-assets/archive/refs/heads/main.zip)　·　[查看 Skill 文件夹](model-3d-assets/)　·　[查看全部专题](model-3d-assets/references/)

## 建模提示词模板

选择一份与任务对应的模板，把 `〔 〕` 里的内容换成你的需求。每份都是可直接复制的 TXT 文本。

| 模板 | 适用任务 |
| --- | --- |
| [01　通用主提示词](prompts/01_通用主提示词.txt) | 从参考图到可编辑工程，覆盖完整建模过程 |
| [02　先出参考图和风格稿](prompts/02_先出参考图和风格稿.txt) | 先确定外观、材料和多视角参考 |
| [03　室内与沿街建筑](prompts/03_室内与沿街建筑.txt) | 检查门窗、家具、动线和室内外视线 |
| [04　庭院与开放场景](prompts/04_庭院与开放场景.txt) | 规划建筑、景物与不同机位的空间关系 |
| [05　器物家具与产品](prompts/05_器物家具与产品.txt) | 细化轮廓、连接、厚度和表面工艺 |
| [06　机甲与可动硬表面](prompts/06_机甲与可动硬表面.txt) | 规划转轴、拆件、联动与活动间隙 |
| [07　水景植物与自然细节](prompts/07_水景植物与自然细节.txt) | 处理水面、岸线、叶片与变形纹理 |
| [08　UV展开与密度检查](prompts/08_UV展开与密度检查.txt) | 检查接缝、拉伸、方向与像素密度 |
| [09　PBR材质与贴图制作](prompts/09_PBR材质与贴图制作.txt) | 制作材质小样，核对贴图通道与烘焙 |
| [10　局部返修与防止改坏](prompts/10_局部返修与防止改坏.txt) | 锁定已确认的部分，只修指定问题 |
| [11　减面与跨软件交付](prompts/11_减面与跨软件交付.txt) | 优化面数，回导检查单位、朝向和资源 |
| [12　同机位白模与成品对照](prompts/12_同机位白模与成品对照.txt) | 用相同机位对比白模、成品和修改前后 |

## 已填好的示例

[转角咖啡馆](prompts/examples/A_转角咖啡馆.txt)　·　[雨后庭院](prompts/examples/B_雨后庭院.txt)　·　[原创巡检机甲](prompts/examples/C_原创巡检机甲.txt)　·　[折叠阅读灯](prompts/examples/D_折叠阅读灯.txt)

## 已经安装了 Skill

如果你的助手支持按名称调用，并且已识别这份 Skill，可以直接这样写。

> 用 `$model-3d-assets` 检查这个模型的 UV。窗框木纹在转角处变形了。请先换成带字母的方格图，找出拉伸或翻转的位置。只修有问题的部分，保留其余材质和原机位，另存一份工程，给我看同角度的修前修后图。

## 遇到具体问题，直接看对应章节

| 想解决的问题 | 参考文件 |
| --- | --- |
| 多张参考图互相矛盾，风格说不清 | [参考、比例与风格](model-3d-assets/references/01-reference.md) |
| 房间动线、家具比例、植物与水景 | [空间与物件](model-3d-assets/references/02-forms.md) |
| 铰链卡住、关节穿插、甲片拆分 | [可动机械与硬表面](model-3d-assets/references/03-mecha.md) |
| 木纹拉伸、贴图接缝、材质像塑料 | [UV、贴图与材质](model-3d-assets/references/04-surface.md) |
| 减面、局部返修、换软件后丢图或侧倒 | [检查与交付](model-3d-assets/references/05-check.md) |

本仓库提供工作说明和示例。实际出图、操作三维软件或导出工程，需要当前环境具备对应工具。
