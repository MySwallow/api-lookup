---
name: api-lookup
description: >
  快速查阅 Swagger/OpenAPI 接口文档。支持接口搜索、字段搜索、接口对比、版本变更检测。
  当用户需要查找接口、搜索字段、对比接口差异、检查 Swagger 变更时使用此 skill。
  触发场景包括：「帮我查一下这个接口」「swagger 里有没有 xxx 字段」「找一下用户相关的接口」
  「create 和 update 有什么区别」「后端更新了 swagger，改了什么」「对接接口」「查接口文档」
  即使用户没有明确提到 Swagger 或 OpenAPI，只要涉及查阅后端接口文档就应该激活。
---

# API Lookup — 快速查阅接口文档

快速搜索、浏览、对比 Swagger/OpenAPI 文档中的接口和字段。

## 核心能力

| 能力 | 命令 | 说明 |
|------|------|------|
| 列出所有接口 | `--list` | 按 tag 分组展示 |
| 搜索接口 | `--search "关键词"` | 模糊匹配路径、名称、描述、标签 |
| 按模块搜索 | `--module "模块名"` | 匹配 tag 名或 URL 路径段 |
| 精确路径查询 | `--path /api/user/get` | 精确或模糊路径匹配 |
| 按标签筛选 | `--tag "标签名"` | 精确或模糊标签匹配 |
| **搜索字段** | `--field "字段名"` | 在接口入参/出参中模糊搜索字段 |
| **接口对比** | `--diff PATH1 PATH2` | 对比两个接口的字段差异 |
| **版本变更检测** | `--compare OLD NEW` | 对比两个 Swagger 文件的变更 |

## 执行工具：`scripts/fetch_api.py`

通过脚本执行，避免将大型 Swagger JSON 全量加载到对话上下文。

**Python 命令检测（首次调用前必须执行）：**

```bash
command -v python3 >/dev/null 2>&1 && PYTHON=python3 || PYTHON=python
```

### 接口搜索

```bash
# 列出所有接口
$PYTHON scripts/fetch_api.py --file swagger.json --list

# 模糊搜索
$PYTHON scripts/fetch_api.py --file swagger.json --search "用户"

# 按模块搜索
$PYTHON scripts/fetch_api.py --file swagger.json --module "user"

# 精确路径 + 完整定义
$PYTHON scripts/fetch_api.py --file swagger.json --path /api/user/get --detail

# 从 URL 获取
$PYTHON scripts/fetch_api.py --url http://host/swagger/doc.json --search "媒体"
```

### 字段搜索

在接口的入参和出参中模糊搜索字段名、描述、类型。

```bash
# 全局搜索：在所有接口中找含 status 字段的接口
$PYTHON scripts/fetch_api.py --file swagger.json --field "status"

# 精确接口 + 搜字段
$PYTHON scripts/fetch_api.py --file swagger.json --path /api/user/get --field "phone"

# 搜接口后再搜字段
$PYTHON scripts/fetch_api.py --file swagger.json --search "用户" --field "手机"

# 带关键词扩展
$PYTHON scripts/fetch_api.py --file swagger.json --field "手机" --terms "手机,phone,mobile,tel"
```

`--field` 可与 `--path`、`--search`、`--module`、`--tag` 任意组合，也可单独使用。

### 接口对比

对比两个接口的字段差异，快速了解 create/update/detail 等接口的区别。

```bash
$PYTHON scripts/fetch_api.py --file swagger.json --diff /api/user/create /api/user/update
```

输出标记：`=` 相同、`+` 仅后者有、`-` 仅前者有、`~` 类型变化。

### Swagger 变更检测

对比两个版本的 Swagger，找出新增、删除、变更的接口和字段。`--compare` 的每个参数可以是本地文件或 URL。

```bash
# 文件 vs 文件
$PYTHON scripts/fetch_api.py --compare old-swagger.json new-swagger.json

# 本地快照 vs 远程最新版
$PYTHON scripts/fetch_api.py --compare .claude/swagger-snapshot.json http://host/swagger/doc.json
```

### 快照管理

Swagger URL 永远指向最新版本，无法直接对比「旧版 vs 新版」。通过本地快照解决：

```
首次获取 → --save 保存快照
后端更新 → --compare 快照 URL → 看差异 → 更新快照
```

**配置文件**：`.claude/api-lookup-config.json`

```json
{
  "auto_snapshot": false
}
```

**手动快照模式（默认，auto_snapshot = false）：**

脚本在 `--compare` 完成后会输出快照提醒。此时 Claude 应主动询问用户：「是否更新本地快照？」
- 用户确认 → 执行 `--url <URL> --save <快照路径>` 更新快照
- 用户拒绝 → 不操作

每次执行 `--compare` 都要询问，确保用户不会遗忘更新快照。

**自动快照模式（auto_snapshot = true）：**

`--compare` 完成后，Claude 自动执行 `--url <URL> --save <快照路径>` 更新快照，并告知用户：「✓ 快照已自动更新到 xxx」。

**首次使用流程：**
```bash
# 1. 建立基线快照
$PYTHON scripts/fetch_api.py --url http://host/swagger/doc.json --save .claude/swagger-snapshot.json --list

# 2. 后续检测变更
$PYTHON scripts/fetch_api.py --compare .claude/swagger-snapshot.json http://host/swagger/doc.json
```

**关键词扩展（推荐）：**

使用 `--search` 或 `--field` 搜索时，建议通过 `--terms` 传入扩展关键词，提高跨语言匹配率：

```bash
# 用户的中文术语可能和 Swagger 中的英文字段名不一致
$PYTHON scripts/fetch_api.py --file swagger.json --search "签到" \
  --terms "签到,checkin,sign,check-in"
```

扩展步骤：
1. 将搜索词拆分为独立概念
2. 对每个概念生成同义词（中文近义词、英文翻译、缩写）
3. 用 `|` 连接不同概念（AND），用 `,` 连接同义词（OR）

## 附带资源

| 资源 | 何时阅读 |
|------|---------|
| `references/swagger-guide.md` | 需要了解 Swagger 2.0 / OpenAPI 3.x 格式差异时 |
