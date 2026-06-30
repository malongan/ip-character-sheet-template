# 🎨 IP 角色设定集图片生成模板

> 可复用的提示词模板和工作流文档，供其他 Agent / 用户快速生成 IP 角色设定图（Character Sheet）

---

## 📖 这是什么？

这个仓库提供一套**标准化的 IP 角色设定集图片生成方案**，包括：

1. **提示词模板** — 可直接复制使用的 prompt 结构
2. **工作流文档** — 从参考图到成图的完整流程
3. **风格指南** — 一致性控制、表情/动作/服装规范
4. **示例脚本** — 自动化处理图片的 Python 脚本

适用场景：
- 🖼️ 为 IP 角色生成设定集（Character Sheet）
- 📐 保持角色在不同姿势/表情下的视觉一致性
- 🤖 Agent 自动化批量生成角色图
- 👥 团队协作时统一角色形象标准

---

## 🚀 快速开始

### 方式一：直接引用模板（推荐）

其他 Agent 通过 raw 链接读取模板文件：

```python
# 读取角色设定集 prompt 模板
import urllib.request
url = "https://raw.githubusercontent.com/malongan/ip-character-sheet-template/main/templates/character_sheet_prompt.md"
template = urllib.request.urlopen(url).read().decode()
```

### 方式二：Clone 到本地

```bash
git clone https://github.com/malongan/ip-character-sheet-template.git
```

### 方式三：GitHub Pages 浏览

访问 [https://malongan.github.io/ip-character-sheet-template/](https://malongan.github.io/ip-character-sheet-template/) 在线浏览文档。

---

## 📁 仓库结构

```
ip-character-sheet-template/
├── README.md                          # 本文件
├── templates/
│   ├── character_sheet_prompt.md      # 角色设定集 prompt 模板
│   ├── expression_grid.md             # 表情矩阵 prompt 模板
│   └── costume_variants.md            # 服装变体 prompt 模板
├── guides/
│   ├── consistency_guide.md           # 角色一致性控制指南
│   ├── workflow.md                    # 完整工作流文档
│   └── best_practices.md             # 最佳实践
├── scripts/
│   ├── process_sheet.py              # 设定集图片处理脚本
│   └── batch_generate.py             # 批量生成脚本
└── examples/
    └── sample_output.md              # 示例输出说明
```

---

## 📝 Prompt 模板

### 角色设定集（Character Sheet）

```
A professional character reference sheet for [角色名], showing the character in
multiple views and poses on a clean white background.

Views included:
- Front view (full body, standing pose)
- 3/4 view (dynamic pose)
- Back view (showing outfit details)
- Close-up portrait (expression detail)

Style: [风格描述, e.g., "cute cartoon", "realistic anime", "3D render"]
Color palette: [主色调]
Key features: [角色关键特征]

Consistent design elements:
- Hair: [发型描述]
- Eyes: [眼睛描述]
- Outfit: [服装描述]
- Accessories: [配饰描述]
- Signature elements: [标志性元素]

Quality: high detail, professional illustration, clean line art,
         consistent proportions across all views
```

### 表情矩阵（Expression Grid）

```
A character expression sheet for [角色名], showing various facial expressions
in a grid layout on a clean background.

Expressions:
1. Happy / Joyful
2. Sad / Melancholy
3. Angry / Frustrated
4. Surprised / Shocked
5. Thinking / Puzzled
6. Excited / Enthusiastic
7. Shy / Embarrassed
8. Determined / Confident

Style: [风格描述]
Maintain consistent character design across all expressions.
Same hair, eyes, outfit, and proportions in every cell.
```

### 服装变体（Costume Variants）

```
A costume design sheet for [角色名], showing the character in multiple outfits.

Outfits:
1. Casual wear — [日常装描述]
2. Formal wear — [正装描述]
3. Sportswear — [运动装描述]
4. Seasonal — [季节装描述, e.g., winter coat, summer dress]

Each variant shown in a standing pose with slight angle variation.
Maintain consistent character features (face, hair, body type).
Style: [风格描述]
```

---

## 🔄 工作流

### Agent 自动化流程

```
1. 读取 IP 档案（YAML）
   ↓
2. 选择 prompt 模板（character_sheet / expression_grid / costume_variants）
   ↓
3. 填充模板变量（角色名、风格、特征等）
   ↓
4. 调用图像生成 API（即梦/Midjourney/SD 等）
   ↓
5. 后处理（裁切、转 WebP、缩放）
   ↓
6. 上传到 GitHub Pages / Gallery
```

### 手动流程

1. 复制上方 prompt 模板
2. 替换 `[角色名]`、`[风格描述]` 等占位符
3. 粘贴到图像生成工具
4. 检查一致性（参考下方一致性指南）
5. 微调后保存

---

## 🎯 角色一致性控制

### 关键原则

| 原则 | 说明 |
|------|------|
| **固定描述词** | 每次生成都使用相同的角色描述核心词 |
| **参考图引导** | 用已有的角色参考图作为风格锚点 |
| **种子值复用** | 相同 seed 可提高一致性（如工具支持） |
| **特征锁定** | 头发、眼睛、体型等核心特征不要在模板间变化 |
| **允许变化的** | 表情、动作、服装、场景可以自由变化 |

### 推荐做法

- ✅ 先生成一张"锚点图"（正面、标准表情）
- ✅ 后续生成都以锚点图为参考
- ✅ 使用相同的风格/模型/参数
- ❌ 不要在不同生成间改变角色的核心外观
- ❌ 不要混用不同风格的 prompt 结构

---

## 🤖 其他 Agent 集成指南

### 推荐引用方式

**最佳方式：raw 链接（无需 clone）**

```python
# Agent A（如 content-creator）读取模板
import urllib.request

def get_template(name: str) -> str:
    base = "https://raw.githubusercontent.com/malongan/ip-character-sheet-template/main"
    url = f"{base}/templates/{name}.md"
    return urllib.request.urlopen(url).read().decode()

template = get_template("character_sheet_prompt")
```

**备选方式：Clone + 本地缓存**

```bash
# 首次使用
git clone https://github.com/malongan/ip-character-sheet-template.git /tmp/ip-template

# 后续更新
cd /tmp/ip-template && git pull
```

**适合场景：**
| 场景 | 推荐方式 |
|------|----------|
| 单次读取模板 | raw 链接 |
| 频繁读取 + 本地处理 | Clone |
| 需要脚本执行 | Clone |
| 只看文档 | GitHub Pages |

---

## 📜 License

MIT — 自由使用、修改、分发。

欢迎贡献新的模板和最佳实践！提 PR 即可。

---

## 🔗 相关仓库

- [malongan/ip-library](https://github.com/malongan/ip-library) — IP 角色档案库（私库）
- [malongan/ip-gallery](https://github.com/malongan/ip-gallery) — IP 角色展示页
- [malongan/style-source](https://github.com/malongan/style-source) — 风格模板库
