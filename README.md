# Muse China Shopping｜Muse 中国大陆智能购物助手

让 Muse 接入中国大陆电商平台（淘宝、京东、拼多多）的开源方案：通过什么值得买「海纳」MCP Server 做商品搜索、好价查询、跨平台比价、参数与口碑分析。

Connect Muse to mainland China e-commerce (Taobao, JD, Pinduoduo) through the Zhidemai Haina MCP Server: product search, verified good prices, cross-platform comparison, parameters and reviews.

版本 / Version: v1.0.0（2026-11-29）

> 非官方项目声明：本项目为社区项目，与 Meta、Muse、什么值得买（海纳）及淘宝、京东、拼多多不存在官方隶属、赞助或背书关系。商标与品牌名称归各自权利人所有。
>
> Unofficial project: this is a community project, not affiliated with, sponsored or endorsed by Meta, Muse, Zhidemai / SMZDM (Haina), Taobao, JD or Pinduoduo. Trademarks and brand names belong to their respective owners.

---

## 中文

### 这是什么

本项目把一次真实跑通过的接入做成了可复用的包：一个 Muse 自定义连接器、一份购物助手 Skill、一份 MCP 配置模板和一份真实验收报告。目标是让其他 Muse 用户不用重复踩坑，直接用官方渠道查中国大陆电商的商品数据。

它不下单、不付款、不登录任何购物账号，只读公开商品数据。

### 包含什么

| 仓库内路径 | 安装后路径 | 说明 |
|---|---|---|
| `SKILL.md`、`skill.yaml` | `~/workspace/custom-skills/china-shopping-assistant/SKILL.md`、`skill.yaml` | 购物助手 Skill：搜索、比价、推荐、降价监控的方法 |
| `connectors/custom.zhidemai-haina/` | `~/workspace/custom-connectors/custom.zhidemai-haina/` | 连接器文档、描述文件和 MCP 客户端（`bin/client.py`，Streamable HTTP，`list-tools` / `call-tool`） |
| `mcp-config.example.json` | 仅作模板，不直接安装 | 给其他 MCP 客户端用的配置模板，填入自己的 Key 即可 |
| `docs/VERIFICATION.md` | 仅作参考，不直接安装 | 2026-11-29 的真实验收记录，8 个工具逐一验证，三项验收测试用真实数据通过 |
| `docs/android-emulator-retrospective.md` | 仅作参考，不直接安装 | 在 Muse 虚拟机里跑安卓模拟器操作购物 App 的失败实验复盘 |
| `.gitignore` | 仓库根目录 | 防止误提交真实配置、凭证、日志与原始响应 |

### 一键安装提示词（自然语言）

把仓库链接交给 Muse 时，直接复制下面这段话，把 `<仓库链接>` 换成实际的 GitHub 仓库地址：

```text
请帮我安装这个仓库：<仓库链接>

按 README 的安装教程，把连接器装到 ~/workspace/custom-connectors/custom.zhidemai-haina/，
把 Skill 装到 ~/workspace/custom-skills/china-shopping-assistant/，
然后用安全凭证流程向我要海纳 API Key，不要让我在聊天里明文发 Key。
装好后运行 list-tools 验证 8 个工具，告诉我结果。不要下单、不要付款。
```

### 安装教程

1. 申请 API Key：去[海纳开放平台](https://ai.zhidemai.com/)申请 API Key。登录是手机号加短信验证码，审核通过后在 API Key 管理页拿到测试 Key，并为该 Key 开通 MCP 能力（至少一项，全部 8 项均可开通）。测试额度免费，开发 Key 每天 1000 次调用。
2. 下载本仓库：克隆仓库，或下载 ZIP 后解压。不要把自己的 Key 写进仓库里的任何文件。
3. 安装连接器：把仓库里的 `connectors/custom.zhidemai-haina/` 整个文件夹复制到 `~/workspace/custom-connectors/`，安装后应为 `~/workspace/custom-connectors/custom.zhidemai-haina/CONNECTOR.md`、`connector.yaml`、`bin/client.py`。
4. 安装 Skill：把仓库根目录的 `SKILL.md` 和 `skill.yaml` 复制到 `~/workspace/custom-skills/china-shopping-assistant/`，安装后应为 `~/workspace/custom-skills/china-shopping-assistant/SKILL.md`。
5. 保存凭证：不要把 Key 写进代码、文档或聊天记录。让 Muse 通过安全凭证流程保存它：`credentials.request_api_access`，参数为 provider `zhidemai-haina`、api_hosts `gw-openapi.zhidemai.com`、auth_scheme `api_key`、placement `custom_header:x-api-key`。
6. 验证连接（见下节）。

### 验证连接

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py list-tools
```

应返回 8 个工具：`image_search`（图搜商品）、`universal_content_search`（内容检索 Pro）、`product_search_pro`（商品检索 Pro）、`discount_search`（好价检索 Pro）、`product_basic_search`（商品基础信息）、`product_parameter_search`（商品参数信息）、`product_comment_search`（商品评论信息）、`product_sku_search`（商品 SKU 信息）。第一次调用偶发超时，重试一次即可。

调用示例（参数写进 JSON 文件再传给客户端）：

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_search_pro --arguments-file args.json
```

```json
{"product_query": "日系宽松男士外套", "max_price": 200, "size": 10}
```

给其他 MCP 客户端用的配置见 `mcp-config.example.json`：服务地址 `https://gw-openapi.zhidemai.com/ai-mcp/streamable/mcp`，请求头 `x-api-key`，把 `YOUR_HAINA_API_KEY` 换成自己的 Key。注意：`mcp-config.example.json` 只是示例模板，真实填好 Key 的配置文件（如 `mcp-config.json`）不要提交到仓库，已由 `.gitignore` 排除。

### 验收结果（2026-11-29，真实调用）

- 日系宽松男士外套 200 元内：商品检索返回 10 条结果，好价检索返回京东 123 元、拼多多 88 元（百亿补贴）。
- Master8 1.0mm 吉他拨片：商品检索找到 10 条，10.5 元起；但基础信息和 SKU 两个实体工具返回空，小众商品存在覆盖缺口。
- 2K 显示器跨平台比价：华硕 VG27AQML5A，京东 1399 元、天猫 1449 元、淘宝换新补贴后 999 元。另有一条 857 元的检索结果与 SKU 数据对不上，购买前务必核对商品页。
- 图搜、内容检索、参数、评论 4 个工具同样验证通过。详见 `docs/VERIFICATION.md`。

### 结果分级：不要把三层混为一谈

本项目严格区分以下三个层级：

1. **工具调用成功**：MCP 返回了结果，没有报 `isError` 或 JSON-RPC 错误。这只说明调用本身通了，不等于数据有效。
2. **返回有效商品数据**：返回了非空商品行，包含标题、价格、商城、店铺、链接等。这只说明 API 给出了商品数据，不等于价格已核实。
3. **真实商品页面核验**：打开商品页，核对型号、款式、价格与优惠条件后，才能作为购买依据。

空响应（`error_code` 0 但 `data` 为空）属于覆盖缺口，不是成功，也不是已核实的价格。API 返回的价格是接口返回的标价 / 到手价描述，未经商品页核验前，不要将其描述为已核实的实际成交结果。

### 已知限制

- 开发 Key 每天 1000 次调用，每次工具调用计 1 次。超出免费额度后的价格没有公开价目表。
- 价格随款式、店铺、渠道变化，同一型号在不同工具里可能出现不同价格，下单前以商品页为准。
- 实体类工具（基础信息、参数、评论、SKU）需要精确的商品实体名，小众商品可能返回空。
- 图搜返回的是视觉相似商品，不保证是同一件。
- 连接器不能登录、下单或付款。

### 数据使用与合规

- 本包不含任何 API Key、个人信息、安全凭证或私人记忆，也不含原始 API 响应数据，只有汇总的验收结果和少量公开商品示例。验收时的原始请求与响应文件存放在本地 `calls/`，不在发布包内，也已由 `.gitignore` 排除。
- 截至 2026-11-29，海纳开放平台的公开页面（首页与 MCP 接入文档）没有给出可引用的数据再分发条款。请使用者自行申请 Key、遵守海纳平台条款与各电商平台条款，不要批量导出或再分发原始数据。
- 商品价格、链接有时效性，示例数据以验收当日为准。

### 客户端代码说明

`connectors/custom.zhidemai-haina/bin/client.py` 是基于 Muse 自定义连接器文档模板编写的通用 MCP 客户端（Streamable HTTP，`list-tools` / `call-tool`），仅包含本项目的通用调用逻辑，不含任何 API Key、凭证或 Muse 未公开的内部代码；它在运行时引用 Muse 连接器配置提供的 `dynamic_credentials` 导入路径，该文件本身不在本包内、不随包发布。

### 相关链接

- 海纳开放平台：https://ai.zhidemai.com/
- 海纳 MCP 接入文档：https://ai.zhidemai.com/haina-platform/haina_mcp
- 什么值得买：https://www.smzdm.com/

### 许可证

MIT，见 `LICENSE`。MIT 许可证仅覆盖本项目中有权授权的代码及文档（如连接器客户端、Skill 文本、配置模板、验收报告），不覆盖第三方商品数据、商品图片、商标、品牌名称及海纳与各电商平台的服务本身。使用第三方数据与服务时，须遵守其各自条款。

---

## English

### What this is

A reusable package from a real, working integration: a Muse custom connector, a shopping assistant skill, an MCP config template and a genuine acceptance report. It lets other Muse users query mainland China e-commerce product data through official channels, without repeating the same groundwork.

It never orders, pays or logs in to any shopping account. It only reads public product data.

### Contents

| Path in this repo | Path after installation | Notes |
|---|---|---|
| `SKILL.md`, `skill.yaml` | `~/workspace/custom-skills/china-shopping-assistant/SKILL.md`, `skill.yaml` | Shopping assistant skill: search, comparison, recommendations and price-drop monitoring |
| `connectors/custom.zhidemai-haina/` | `~/workspace/custom-connectors/custom.zhidemai-haina/` | Connector docs, descriptor and MCP client (`bin/client.py`, Streamable HTTP, `list-tools` / `call-tool`) |
| `mcp-config.example.json` | Template only, do not install as-is | Config template for other MCP clients. Fill in your own key |
| `docs/VERIFICATION.md` | Reference only | Acceptance record from 2026-11-29. All 8 tools verified one by one, three acceptance tests passed with real data |
| `docs/android-emulator-retrospective.md` | Reference only | Retrospective of the failed experiment to run shopping apps in an Android emulator inside a Muse VM |
| `.gitignore` | Repo root | Prevents accidental commits of real configs, credentials, logs and raw responses |

### One-click install prompt (natural language)

To install from this repo, paste the prompt below to Muse, replacing `<repo URL>` with the actual GitHub URL:

```text
Please install this repo for me: <repo URL>

Follow the installation guide in its README: install the connector to
~/workspace/custom-connectors/custom.zhidemai-haina/ and the skill to
~/workspace/custom-skills/china-shopping-assistant/. Then ask me for my
Haina API key through the secure credential flow; do not ask me to paste
the key in chat. After installation, run list-tools to verify all 8 tools
and tell me the result. Do not order or pay for anything.
```

### Installation

1. Get an API key: apply at the [Haina open platform](https://ai.zhidemai.com/). Sign in with a phone number plus SMS code. After approval, get a test key in API Key management and enable MCP capabilities for it (at least one; all 8 can be enabled). Test quota is free. A development key allows 1000 calls per day.
2. Download this repo: clone it, or download and unzip the ZIP. Never write your key into any file in the repo.
3. Install the connector: copy the whole folder `connectors/custom.zhidemai-haina/` to `~/workspace/custom-connectors/`. After installation you should have `~/workspace/custom-connectors/custom.zhidemai-haina/CONNECTOR.md`, `connector.yaml` and `bin/client.py`.
4. Install the skill: copy `SKILL.md` and `skill.yaml` from the repo root to `~/workspace/custom-skills/china-shopping-assistant/`. After installation you should have `~/workspace/custom-skills/china-shopping-assistant/SKILL.md`.
5. Save the credential: never write the key into code, docs or chat. Ask Muse to store it through the secure credential flow: `credentials.request_api_access` with provider `zhidemai-haina`, api_hosts `gw-openapi.zhidemai.com`, auth_scheme `api_key`, placement `custom_header:x-api-key`.
6. Verify the connection (see below).

### Verify the connection

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py list-tools
```

It should list 8 tools: `image_search`, `universal_content_search`, `product_search_pro`, `discount_search`, `product_basic_search`, `product_parameter_search`, `product_comment_search`, `product_sku_search`. A first call can time out once; retrying works.

Example call (write arguments to a JSON file first):

```text
python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py call-tool --name product_search_pro --arguments-file args.json
```

```json
{"product_query": "日系宽松男士外套", "max_price": 200, "size": 10}
```

For other MCP clients, see `mcp-config.example.json`. Endpoint: `https://gw-openapi.zhidemai.com/ai-mcp/streamable/mcp`, header `x-api-key`. Replace `YOUR_HAINA_API_KEY` with your own key. Note: `mcp-config.example.json` is only an example template. A real config filled with your key (such as `mcp-config.json`) must not be committed; it is already excluded by `.gitignore`.

### Acceptance results (2026-11-29, real calls)

- Japanese-style loose men's jacket under 200 CNY: product search returned 10 rows; good-price search returned JD 123 CNY and Pinduoduo 88 CNY (subsidy).
- Master8 1.0mm guitar picks: product search found 10 listings from 10.5 CNY, but the entity tools returned empty. Niche products have coverage gaps.
- 2K monitor cross-platform comparison: ASUS VG27AQML5A at JD 1399 CNY, Tmall 1449 CNY, Taobao 999 CNY with trade-in subsidy. One search listing at 857 CNY conflicts with the SKU results, so verify on the product page before buying.
- Image search, content search, parameters and reviews were verified too. See `docs/VERIFICATION.md`.

### Three levels of verification: do not conflate them

This project distinguishes three levels:

1. **Tool call succeeded**: the MCP call returned a result with no `isError` or JSON-RPC error. That only means the call itself worked, not that the data is valid.
2. **Valid product data returned**: the response contains non-empty product rows with title, price, mall, shop and link. That only means the API returned product data, not that the price is verified.
3. **Real product page verified**: only after opening the product page and checking the model, variant, price and promotion terms can the price be used as a basis for buying.

An empty response (`error_code` 0 with an empty `data` array) is a coverage gap, not a success and not a verified price. A price returned by the API is the listing / stated checkout price from the API; do not describe it as a verified actual transaction result until the product page has been checked.

### Known limits

- Development keys allow 1000 calls per day, one per tool call. No public price list exists above the free quota.
- Prices vary by variant, shop and channel. The same model can show different prices across tools. Verify on the product page before buying.
- Entity tools (basic info, parameters, reviews, SKU) need an exact product entity name. Niche products can return empty results.
- Image search returns visually similar products, not guaranteed to be the same item.
- The connector cannot log in, order or pay.

### Data use and compliance

- This package contains no API key, personal information, security credential or private memory, and no raw API response data. It only includes summarized acceptance results and a few public product examples. Raw request and response files from acceptance were kept in a local `calls/` folder only; they are not in this release and are excluded by `.gitignore`.
- As of 2026-11-29, the Haina platform's public pages (homepage and MCP docs) publish no quotable data redistribution clause. Get your own key, follow the Haina platform terms and each marketplace's terms, and do not bulk export or redistribute raw data.
- Prices and links change over time. Example data is as of the acceptance date.

### Client code note

`connectors/custom.zhidemai-haina/bin/client.py` is a generic MCP client (Streamable HTTP, `list-tools` / `call-tool`) written from Muse's documented custom-connector template for this project. It contains only this project's generic call logic, no API key, credential or unpublished Muse-internal code. At runtime it references the `dynamic_credentials` import path provided by Muse's connector setup; that file itself is not in this package and is not distributed with it.

### Links

- Haina open platform: https://ai.zhidemai.com/
- Haina MCP docs: https://ai.zhidemai.com/haina-platform/haina_mcp
- SMZDM: https://www.smzdm.com/

### License

MIT, see `LICENSE`. The MIT license covers only the code and documentation in this project that the authors are entitled to license (such as the connector client, skill text, config template and acceptance report). It does not cover third-party product data, product images, trademarks, brand names, or the Haina and marketplace services themselves. Using third-party data and services is subject to their own terms.
