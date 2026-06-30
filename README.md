# 🎨 IP 角色设定集图片生成模板

> 一套标准化的 IP 角色设定图（Character Sheet）提示词模板，供其他 Agent / 用户快速生成一致的 IP 角色设定图。

## 快速使用

```python
import urllib.request

# Step 1: 读取模板
url = "https://raw.githubusercontent.com/malongan/ip-character-sheet-template/main/template.md"
template = urllib.request.urlopen(url).read().decode()

# Step 2: 替换角色名
prompt = template.replace("[IP_NAME]", "莉莉")

# Step 3: 调用生图 API（传 prompt + 参考图 URL）
# 参考图放在 image[0] 加强一致性
```

## 仓库结构

```
ip-character-sheet-template/
├── README.md       # 本文件
├── template.md     # ✅ IP 设定图 prompt 模板（核心文件）
└── variables.md    # 替换变量速查手册
```

## 使用说明

- **template.md** — 完整的 prompt 模板，`[IP_NAME]` 处替换为角色名即可
- **variables.md** — 所有可替换变量的说明
- 参考图通过生图 API 的 image 参数传入（不在 prompt 中）
