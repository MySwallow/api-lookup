# API Lookup

一个 [Claude Code](https://claude.ai/claude-code) Skill，快速查阅 Swagger/OpenAPI 接口文档。

**它是什么：** 一个接口文档的搜索引擎。不用手动翻阅几百个接口的 Swagger JSON，直接搜你要的接口、字段，或对比接口差异。

**怎么用：** 在 Claude Code 中说「帮我查一下用户相关的接口」「swagger 里有没有 phone 字段」「create 和 update 有什么区别」即可触发。

**核心功能：**
- 搜索接口 -- 模糊搜索、按模块/标签/路径查找
- 搜索字段 -- 在接口入参出参中搜索特定字段
- 接口对比 -- 对比两个接口的字段差异（如 create vs update）
- 变更检测 -- 对比新旧 Swagger 版本，找出新增/删除/变更的接口和字段
- 快照管理 -- 本地保存 Swagger 快照，支持持续跟踪后端变更

## Quick Start

```bash
# 检测 Python 环境（首次使用前执行一次）
command -v python3 >/dev/null 2>&1 && PYTHON=python3 || PYTHON=python

# 模糊搜索接口
$PYTHON scripts/fetch_api.py --file swagger.json --search "用户"

# 搜索字段
$PYTHON scripts/fetch_api.py --file swagger.json --field "status"

# 对比两个接口的字段差异
$PYTHON scripts/fetch_api.py --file swagger.json --diff /api/user/create /api/user/update

# 检测 Swagger 版本变更
$PYTHON scripts/fetch_api.py --compare old-swagger.json new-swagger.json
```

## 功能列表

| 命令 | 说明 |
|------|------|
| `--list` | 按 tag 分组列出所有接口 |
| `--search "关键词"` | 模糊匹配路径、名称、描述、标签 |
| `--module "模块名"` | 匹配 tag 名或 URL 路径段 |
| `--path /api/user/get` | 精确或模糊路径匹配 |
| `--tag "标签名"` | 精确或模糊标签匹配 |
| `--field "字段名"` | 在入参/出参中模糊搜索字段 |
| `--diff PATH1 PATH2` | 对比两个接口的字段差异 |
| `--compare OLD NEW` | 对比两个 Swagger 文件的变更 |
| `--detail` | 配合 `--path` 展示完整接口定义 |
| `--terms "词1,词2"` | 关键词扩展，提高跨语言匹配率 |
| `--save 路径` | 保存 Swagger 快照到本地 |

数据源支持 `--file` 本地文件和 `--url` 远程地址两种方式。

## 用法示例

### 接口搜索

```bash
# 列出所有接口
$PYTHON scripts/fetch_api.py --file swagger.json --list

# 按模块搜索
$PYTHON scripts/fetch_api.py --file swagger.json --module "user"

# 精确路径查询 + 完整定义
$PYTHON scripts/fetch_api.py --file swagger.json --path /api/user/get --detail

# 从远程 URL 搜索
$PYTHON scripts/fetch_api.py --url http://host/swagger/doc.json --search "媒体"
```

### 字段搜索

```bash
# 全局搜索含 status 字段的接口
$PYTHON scripts/fetch_api.py --file swagger.json --field "status"

# 指定接口内搜字段
$PYTHON scripts/fetch_api.py --file swagger.json --path /api/user/get --field "phone"

# 搜接口 + 搜字段组合
$PYTHON scripts/fetch_api.py --file swagger.json --search "用户" --field "手机"

# 关键词扩展（推荐，解决中英文字段名不一致问题）
$PYTHON scripts/fetch_api.py --file swagger.json --field "手机" --terms "手机,phone,mobile,tel"
```

`--field` 可与 `--path`、`--search`、`--module`、`--tag` 任意组合。

### 接口对比（diff）

对比两个接口的字段差异，输出标记：`=` 相同、`+` 仅后者有、`-` 仅前者有、`~` 类型变化。

```bash
$PYTHON scripts/fetch_api.py --file swagger.json --diff /api/user/create /api/user/update
```

### 版本变更检测（compare）

对比两个版本的 Swagger 文件，找出新增、删除、变更的接口和字段。参数支持本地文件和 URL 混用。

```bash
# 本地快照 vs 远程最新版
$PYTHON scripts/fetch_api.py --compare .claude/swagger-snapshot.json http://host/swagger/doc.json
```

### 快照管理

Swagger URL 始终指向最新版本，无法直接对比历史差异。通过本地快照解决这一问题。

**工作流程：** 首次获取并保存快照 -> 后端更新后用 `--compare` 对比快照与远程 -> 确认后更新快照。

```bash
# 1. 建立基线快照
$PYTHON scripts/fetch_api.py --url http://host/swagger/doc.json \
  --save .claude/swagger-snapshot.json --list

# 2. 检测变更
$PYTHON scripts/fetch_api.py --compare .claude/swagger-snapshot.json http://host/swagger/doc.json
```

**手动模式 vs 自动模式：** 通过 `.claude/api-lookup-config.json` 配置：

```json
{ "auto_snapshot": false }
```

- **手动模式**（默认，`auto_snapshot: false`）：`--compare` 完成后提示是否更新快照，由用户确认后执行。
- **自动模式**（`auto_snapshot: true`）：`--compare` 完成后自动更新本地快照，无需确认。

## 目录结构

```
skills/api-lookup/
├── SKILL.md              # 技能定义（Claude Code 读取）
├── README.md             # 本文件
├── scripts/
│   └── fetch_api.py      # 核心执行脚本
├── evals/
│   └── evals.json        # 评估用例
└── references/
    └── swagger-guide.md  # Swagger 2.0 / OpenAPI 3.x 格式参考
```

## 安装

将技能目录复制到 Claude Code 的 skills 目录即可：

```bash
# 项目级安装（仅当前项目生效）
cp -r skills/api-lookup .claude/skills/api-lookup

# 全局安装（所有项目生效）
cp -r skills/api-lookup ~/.claude/skills/api-lookup
```

## 环境要求

- Python 3.x
- Claude Code CLI
