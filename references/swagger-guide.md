# Swagger / OpenAPI 解析指南

正确解析 Swagger 2.0 和 OpenAPI 3.x 文档的参考指南，特别关注这些项目中常见的 Go 后端 Swagger 模式。

## 目录

1. [版本检测](#版本检测)
2. [主要差异](#主要差异)
3. [$ref 解析](#ref-解析)
4. [Go 后端 Swagger 模式](#go-后端-swagger-模式)
5. [类型名称清理](#类型名称清理)
6. [模块名称推导](#模块名称推导)
7. [提取接口定义](#提取接口定义)
8. [自定义扩展](#自定义扩展)
9. [质量评估](#质量评估)
10. [处理大型 Swagger 文档](#处理大型-swagger-文档)
11. [获取策略](#获取策略)

## 版本检测

检查顶级字段：
- `"swagger": "2.0"` → Swagger 2.0
- `"openapi": "3.0.x"` 或 `"openapi": "3.1.x"` → OpenAPI 3.x

大多数 Go 后端（使用 swaggo/gin-swagger）生成的是 Swagger 2.0。

## 主要差异

### 请求体

**Swagger 2.0**：使用 `"in": "body"` 的参数
```json
{
  "parameters": [
    {
      "in": "body",
      "name": "body",
      "schema": {
        "$ref": "#/definitions/MediaAddReq"
      }
    }
  ]
}
```

**OpenAPI 3.x**：独立的 `requestBody` 字段
```json
{
  "requestBody": {
    "content": {
      "application/json": {
        "schema": {
          "$ref": "#/components/schemas/MediaAddReq"
        }
      }
    }
  }
}
```

### Schema 位置

| | Swagger 2.0 | OpenAPI 3.x |
|---|---|---|
| 定义 | `#/definitions/Name` | `#/components/schemas/Name` |
| 参数 | `#/parameters/Name` | `#/components/parameters/Name` |
| 响应 | `#/responses/Name` | `#/components/responses/Name` |

### 响应 Schema

**Swagger 2.0**：
```json
{
  "responses": {
    "200": {
      "schema": { "$ref": "#/definitions/MediaResp" }
    }
  }
}
```

**OpenAPI 3.x**：
```json
{
  "responses": {
    "200": {
      "content": {
        "application/json": {
          "schema": { "$ref": "#/components/schemas/MediaResp" }
        }
      }
    }
  }
}
```

## $ref 解析

引用指向同一文档的其他部分。通过跟随 JSON 指针路径来解析它们。

示例：`"$ref": "#/definitions/proto.MediaAddReq"` → 在根文档中查找 `definitions["proto.MediaAddReq"]`。

需要注意：
- **带点号的名称**：Go 生成的 Swagger 使用包限定名称，如 `proto.MediaAddReq`。`definitions` 中的键包含点号 —— 你必须查找 `definitions["proto.MediaAddReq"]`，而不是 `definitions.proto.MediaAddReq`（后者会尝试遍历两层）。
- **嵌套 $ref**：解析后的 schema 本身可能包含 $ref 字段。需要递归解析。
- **循环引用**：一个 schema 直接或间接引用自身。当遇到已经访问过的路径时，停止递归。

## Go 后端 Swagger 模式

这些项目使用 Go 后端（通常是 gin + swaggo），生成的 Swagger 2.0 文档具有特定特征：

### 路径结构

路径遵循 `/api/{audience}/{module}/{action}` 模式：
```
/api/app/media/home        → audience: app, module: media, action: home
/api/app/media/short/care  → audience: app, module: media, action: short/care
/api/app/user/login        → audience: app, module: user, action: login
```

`audience` 段（`app`、`web`、`admin`）表示客户端类型。`module` 段（索引 2，从零开始）用于文件分组。

### 全 POST API 风格

这些后端的常见模式：几乎所有端点都使用 POST，即使是读取操作。Swagger 文档反映了这一点 —— 大多数路径只有 `post` 方法。不要假设列表/查询端点使用 GET。

### 请求/响应命名约定

Go 后端通常在 Swagger 定义中使用 `{Action}Req` / `{Action}Resp` 命名：
```
MediaPageReq / MediaPageResp
MediaPlayReq / MediaPlayResp
ActorDetailReq / ActorDetailResp
```

这些名称在 `definitions` 中带有包前缀（参见下方的类型名称清理）。

### 中文描述

Swagger 的 `summary` 和 `description` 字段经常是中文的。原样保留它们 —— 它们对团队有意义。示例：
```json
{
  "summary": "视频首页",
  "description": "视频首页",
  "tags": ["视频"]
}
```

### 安全注解

部分端点有 `"security"` 条目（在生成的代码中显示为 `@secure`），部分没有。这个区别很重要 —— 它表明端点是否需要认证令牌。在提取的接口中保留此信息。

## 类型名称清理

Go 生成的 Swagger 定义包含 Go 包前缀，在生成 TypeScript 类型名称时应将其去除。实际项目使用以下正则表达式模式：

```typescript
const reg = /^.*(Proto|MadouAppService|Yms|Pubdef)/
typeName.replace(reg, '')
```

这会去除直到并包括最后一个这些前缀的所有内容。示例：

| Swagger 定义名称 | 清理后的 TypeScript 名称 |
|---|---|
| `proto.MediaPageReq` | `MediaPageReq` |
| `proto.MadouAppServiceUserInfo` | `UserInfo` |
| `proto.YmsOrderResp` | `OrderResp` |
| `proto.PubdefPageInfo` | `PageInfo` |
| `proto.ActorDetailReq` | `ActorDetailReq` |

清理规则：
1. **`proto.` 前缀**：最常见的 —— 几乎所有类型都有。完全去除 `proto.`。
2. **服务前缀**（`MadouAppService`、`Yms`、`Pubdef`）：这些是 Go 包或服务级别的前缀。连同之前的所有内容一起去除。
3. **贪婪匹配**：正则表达式使用 `.*`，因此会去除尽可能长的前缀。`proto.MadouAppServiceUserInfo` 变为 `UserInfo`，而不是 `MadouAppServiceUserInfo`。
4. **无前缀**：某些定义名称没有前缀 —— 原样保留。

生成代码时，对所有类型引用（请求参数、响应类型和嵌套字段类型）应用相同的清理规则。

## 模块名称推导

文件按模块分组，模块从 URL 路径推导。实际项目使用 `moduleNameIndex: 2`（从零开始），即第 3 个路径段：

```
/api/app/media/home       → module: "media"    → file: ApiMedia.ts
/api/app/user/login       → module: "user"     → file: ApiUser.ts
/api/app/comics/list      → module: "comics"   → file: ApiComics.ts
/api/app/media/short/care → module: "media"    → file: ApiMedia.ts（同一模块）
```

模块名称的转换过程：
1. 首字母大写：`media` → `Media`
2. 添加 `Api` 前缀：→ `ApiMedia`
3. 这同时作为类名和文件名

路由命名空间遵循相同模式，但首字母小写：`apiMedia`、`apiUser`。

## 提取接口定义

给定一个路径 + 方法，提取以下结构：

```
{
  path: "/api/app/media/home",
  method: "POST",
  summary: "视频首页",
  description: "视频首页",
  tags: ["视频"],
  secure: true,
  module: "media",
  parameters: [
    // query、path、header 参数（非 body）
    // 在全 POST API 中很少见，但可能存在
  ],
  requestBody: {
    // 从 $ref 解析，使用清理后的类型名称
    typeName: "MediaPageReq",
    originalRef: "proto.MediaPageReq",
    fields: [
      { name: "pageNum", type: "number", required: false, description: "" },
      { name: "pageSize", type: "number", required: false, description: "" },
      { name: "categoryId", type: "number", required: false, description: "分类ID" }
    ]
  },
  response: {
    // 从 200 响应的 $ref 解析
    typeName: "MediaPageResp",
    originalRef: "proto.MediaPageResp",
    fields: [
      { name: "mediaList", type: "MediaInfo[]", description: "视频列表" },
      { name: "total", type: "number", description: "" }
    ]
  }
}
```

要点：
- 始终解析 `$ref` 以获取实际字段列表 —— 不要将 `$ref` 字符串传递给生成器。
- 使用上述前缀去除规则清理类型名称。
- 跟踪 `originalRef`，以便在需要时可以交叉引用回 Swagger 定义。
- 从端点的安全注解中跟踪 `secure`。
- 嵌套对象字段本身可能是 `$ref` —— 递归解析，但为每个跟踪清理后的类型名称。

## 自定义扩展

Go 生成的 Swagger 文档可能包含自定义 `x-` 扩展：

| 扩展 | 含义 |
|---|---|
| `x-enum-comments` | 将枚举值映射到人类可读的描述 |
| `x-enum-varnames` | 将枚举值映射到 Go 变量名 |
| `x-enumNames` | 类似于 `x-enum-varnames`（某些生成器使用） |
| `x-order` | 定义文档中字段的显示顺序 |

解析时，保留 `x-enum-comments` 和 `x-enum-varnames` —— 它们对于生成具有正确名称的枚举类型很有用。`swagger-typescript-api` 工具使用 `enumNamesAsValues` 来控制 `x-enumNames` 的值是否成为枚举成员的值。

## 质量评估

解析时，检查以下质量问题：

| 问题 | 严重程度 | 处理方式 |
|-------|----------|--------|
| 端点既无 requestBody 也无 parameters | 警告 | 对某些端点来说是正常的（如健康检查）。仅当看起来像操作端点时才询问用户。 |
| 字段没有 `type` | 警告 | 尝试从 `example`、`default` 或 `enum` 值推断 |
| 字段没有 `description` | 提示 | 在 Go 生成的文档中很常见。原样使用字段名，不要编造描述。 |
| `$ref` 指向不存在的定义 | 错误 | 报告给用户，无法解析。可能表明 Swagger 来自不同的构建版本。 |
| 响应没有 schema | 警告 | `400`/`500` 响应常见（通常只是 `string`）。仅对 `200` 响应有问题。 |
| 非常大的 schema（>50 个字段） | 提示 | 询问用户是否需要所有字段还是子集 |
| 定义名称没有可识别的前缀 | 提示 | 原样使用名称，不进行去除 |
| `summary` 和 `description` 相同 | 提示 | 对 Go 生成的文档来说是正常的 —— swaggo 注解经常重复。使用 `summary`。 |
| 所有端点都是 POST | 提示 | 对这些 Go 后端来说是预期的。不要警告 —— 这是有意为之，不是错误。 |
| 标签是中文的 | 提示 | 预期行为。如果使用了 `moduleNameFirstTag`，则原样保留用于模块组织。 |
| 属性上缺少 `required` 字段 | 提示 | Go 生成的 Swagger 经常省略 `required` 数组。除非明确标记为必需，否则将所有字段视为可选。 |

在生成代码之前报告质量问题。如果严重程度为错误，则停止并请求用户手动输入。

## 处理大型 Swagger 文档

这些 Go 后端的 Swagger JSON 可能有 1-5 MB，包含数百个端点。为避免上下文溢出：

1. **首先提取端点清单。** 仅解析 `paths` 键以及每个路径的 `summary` 和 `tags`。这会生成一个紧凑的列表，如：
   ```
   POST /api/app/media/home — 视频首页 [视频]
   POST /api/app/media/play — 视频播放 [视频]
   POST /api/app/user/login — 用户登录 [用户]
   ```

2. **让用户选择**需要哪个端点，或按模块/标签过滤。

3. **按需提取定义。** 仅为选定的端点解析 `$ref` 链。对于典型端点，这意味着解析 2 个定义（Req + Resp）加上它们的嵌套类型 —— 通常总共不超过 50 个字段。

4. 如果用户需要多个端点，**缓存已解析的文档**。将完整 JSON 存储在临时位置，而不是每个端点都重新获取。

5. **模块批量提取**：当用户请求"所有 media 端点"时，按模块段（`/api/app/media/*`）过滤路径，然后一次性解析所有匹配路径的定义。对共享类型进行去重。

## 获取策略

### URL 来源

Swagger JSON 通常在 `{backend-base-url}/swagger/doc.json` 提供。常见模式：
- 生产环境：`https://api.example.com/swagger/doc.json`
- 开发环境：`http://localhost:25311/swagger/doc.json`
- 预发布环境：`http://192.168.x.x:25312/swagger/doc.json`

### 服务器离线时

如果 Swagger URL 不可达（ECONNREFUSED、超时）：

1. **检查本地副本。** 项目中可能在 `scripts/`、`docs/` 或项目根目录有缓存的 `swagger.json` 或 `doc.json`。
2. **检查已生成的输出。** 如果已经运行过 `swagger-typescript-api` 或类似工具，生成的 TypeScript 文件包含足够的信息（类型名称、路径、请求/响应类型），可以在没有原始 Swagger 的情况下重建接口定义。
3. **询问用户**提供本地副本或可用的 URL。

### 解析获取的 JSON

```
1. 获取 URL 或读取本地文件
2. 解析为 JSON
3. 检测版本（swagger 与 openapi 字段）
4. 验证基本结构（paths、definitions/components 是否存在）
5. 提取端点清单
6. 按需：解析特定端点及其 $ref 链
```

如果 JSON 格式错误或被截断，清楚地报告解析错误 —— 不要尝试猜测结构。
