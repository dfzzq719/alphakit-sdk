# AlphaKit SDK：Python A 股数据

**把行情、估值和行业数据接入 Python，让研究从一张可用的数据表开始。**

AlphaKit SDK 是 AlphaKit 数据服务的 Python 客户端，安装包名为 `alphakit-sdk`，导入名为 `alphakit`。A 股查询返回 `pandas.DataFrame`，查询后即可继续排序、合并、分析和保存。

自 `0.2.22` 起，SDK 默认通过 `https://alphakit.cn` 连接。旧版可在 `AlphaKit()` 中显式设置 `base_url="https://alphakit.cn"`，使用自定义 `ALPHAKIT_BASE_URL` 的脚本也需更新环境变量。

- **从价格走到估值：** 查询日线、PE、PB、市值与复权因子，按证券代码和日期整理研究样本。
- **把个股放回行业与市场：** 结合申万行业、同花顺板块、指数和 ETF 数据，为历史比较补充参照。

## 申请访问

**首次接入：邮箱注册，长期免费体验固定样本。** [免费注册](https://alphakit.cn/#register) · [免费数据获取与接入步骤](https://alphakit.cn/help/sdk/free-data.html)

免费账号使用同一组固定样本：600519.SH（贵州茅台）、000001.SZ（平安银行）、510300.SH（沪深300ETF，华泰柏瑞）、159919.SZ（沪深300ETF，嘉实）。免费样本长期有效，不设每日或累计取数配额；单次分页、合理并发限制仍适用。当前开放接口、历史覆盖和数据更新时间以账号中心与实际响应为准，不代表全市场免费权限。

如需查询更多标的、数据类别或开通其他权限，请[查看访问权限与联系二维码](https://alphakit.cn/help/sdk/access.html#contact)，通过微信联系时注明 SDK。可申请 30 天基础数据试用；具体范围、配额与使用条件在开通前确认。

## 数据服务套餐与价格

SDK 客户端免费下载。固定免费样本账号无需购买下列套餐；如需扩展数据服务，以下价格均为人民币。开通相应套餐并获取有效 Token 后，即可通过 SDK 查询已授权的数据。

| 数据服务套餐 | 月付 | 半年付 | 年付 | 数据范围 |
| --- | --- | --- | --- | --- |
| A 股基础数据 | 18 元 | 88 元 | 148 元 | 日线、周线、月线；财务三表（资产负债表、利润表、现金流量表）、每日估值、复权因子及行业、指数、ETF 数据。 |
| A 股分钟行情 | 25 元 | 118 元 | 198 元 | 含基础数据。沪深股票和 ETF 的 1、5、15、30、60 分钟 K 线，支持当日和可用的跨日历史查询，并提供盘中最新可用报价。 |

**两档均提供人工接入协助与使用答疑。** 可协助排查 SDK 或 MCP 配置、权限和查询报错。

可申请 30 天基础数据试用；有分钟线需求可申请少量体验额度。具体接口、历史覆盖、调用配额和盘中监控标的数在开通前确认。

## 页内目录

- [申请访问](#申请访问)
- [数据服务套餐与价格](#数据服务套餐与价格)
- [SDK、MCP、网页怎么选](#sdkmcp网页怎么选)
- [数据能力](#可以查询什么)
- [按研究任务找入口](#按研究任务找入口)
- [安装与首次查询](#几行代码拿到第一份历史日线)
- [查询结果长什么样](#查询结果长什么样)
- [价格与估值对齐](#继续一步把价格与-pepb-放进同一张表)
- [错误处理](#查询与错误处理)
- [MCP 特色与接入](#配套-mcp让-ai-对话连接金融数据)
- [网页工具实景](#配套网页研究工具)
- [常见问题](#常见问题)
- [文档与联系](#文档与联系)

## SDK、MCP、网页怎么选

| 你想做什么 | 推荐入口 | 怎样开始 |
|---|---|---|
| 在 Python 中获取数据、整理样本和计算 | Python SDK | 安装 `alphakit-sdk`，配置 Token 与 HTTPS 数据服务地址，在自己的脚本中调用查询方法 |
| 用自然语言研究 A 股，或在 AI 客户端调用行情工具 | MCP 服务 | 在支持相应连接方式的 AI 客户端中配置 AlphaKit MCP，启用获授权的工具 |
| 直接查看 K 线、技术指标与历史分位 | AlphaView 网页工具 | 登录 AlphaKit，在浏览器中打开 AlphaView 查看图表 |

三种入口可以配合使用，服务与数据范围按账户分别授权。首次接入可[免费注册并领取 Token](https://alphakit.cn/help/sdk/free-data.html)，按账号中心当前开放的接口使用固定样本。SDK 的查询方法、MCP 工具与网页功能各有适用范围。

## 可以查询什么

| 数据能力 | 适合怎样的研究 | 方法示例 |
|---|---|---|
| A 股基础信息与日线 | 查找证券资料，获取指定日期或区间的行情 | `stock_basic()`、`daily()` |
| 每日估值、复权与技术因子 | 将 PE、PB、市值与价格对齐，补充复权因子和技术因子 | `daily_basic()`、`adj_factor()`、`stk_factor()` |
| 行业与板块 | 按申万三级行业或同花顺板块组织研究分组，查看行业、板块走势与成分 | `sw_l1()`、`sw_l2()`、`sw_l3()`、`sw_daily()`、`sw_stock_industry()`、`ths_index()`、`ths_daily()`、`ths_member()` |
| 指数与 ETF | 用指数、ETF 行情作历史参照，补充净值、份额和主题资料 | `index_daily()`、`index_dailybasic()`、`etf_basic()`、`etf_daily()`、`etf_nav()`、`etf_share()`、`etf_theme_map()` |
| 资金流与市场行为 | 为量价研究补充资金流、两融、涨跌停、龙虎榜及停复牌信息 | `moneyflow()`、`moneyflow_dc()`、`margin()`、`margin_detail()`、`limit_list_d()`、`top_list()`、`hm_detail()`、`kpl_list()`、`suspend_d()` |
| 期权与通用查询 | 获取期权基础资料、日线，或调用服务端支持的其他数据接口 | `opt_basic()`、`opt_daily()`、`query()` |

可用接口、字段、历史范围和配额以接口说明及账户权限为准。仅供个人学习与研究使用。

## 按研究任务找入口

| 研究任务 | 从哪里开始 | 阅读位置 |
|---|---|---|
| 整理某只 A 股的历史价格序列 | 用 `daily()` 指定证券代码与日期范围，再按交易日排序 | [首次日线查询](#几行代码拿到第一份历史日线) |
| 把价格与 PE、PB 放进同一张表 | 分别查询 `daily()`、`daily_basic()`，按证券代码与日期合并 | [行情与估值对齐示例](#继续一步把价格与-pepb-放进同一张表) |
| 按行业归属组织研究样本 | 用 `sw_stock_industry()` 补充当前行业归属，再结合行业资料分组 | [行业与板块方法](#可以查询什么) |
| 给个股研究补充指数或 ETF 历史参照 | 从 `index_daily()`、`etf_daily()` 获取相应行情，再按日期对齐 | [指数与 ETF 方法](#可以查询什么) |

## 几行代码，拿到第一份历史日线

需要 Python 3.8 或以上：

```bash
python -m pip install --upgrade alphakit-sdk
```

[邮箱注册并保存访问令牌](https://alphakit.cn/help/sdk/free-data.html#start)后，将其设置为本机环境变量 `ALPHAKIT_TOKEN`。SDK 默认连接 `https://alphakit.cn`；有需要时可通过 `ALPHAKIT_BASE_URL` 指定管理方确认的 HTTPS 数据服务地址。在代码中读取环境变量，避免将 Token 写入公开代码、截图或仓库。

```python
import os
import alphakit as ak

api = ak.AlphaKit(
    token=os.environ["ALPHAKIT_TOKEN"],
    base_url=os.environ.get("ALPHAKIT_BASE_URL", "https://alphakit.cn"),
)

df = api.daily(
    ts_code="000001.SZ",
    start_date="20260101",
    end_date="20260630",
)
if df.empty:
    print("本次没有返回数据，请核对代码、日期与账户可用范围。")
else:
    df = df.sort_values("trade_date").reset_index(drop=True)
    print(df[["ts_code", "trade_date", "close", "vol"]].tail(3))
```

A 股日期使用 `YYYYMMDD`，证券代码带交易所后缀，如 `000001.SZ`、`600519.SH`。仅向 `daily()` 传入 `ts_code`、不带日期参数时，默认查询最近 365 天；为了复现研究，建议显式指定日期。

### 查询结果长什么样

`daily()` 返回 `pandas.DataFrame`。选取部分列后，可以像下面这样查看数据；以下是**格式示意（合成数据，非真实行情）**，实际数值、行数和字段以查询响应为准：

```text
     ts_code trade_date  close   vol
0  000001.SZ   20260105   10.0  1000
1  000001.SZ   20260106   10.5  1200
2  000001.SZ   20260107   10.2  1100
```

拿到表格后，可继续按日期排序、选择列、合并估值数据，或用 `df.to_csv("daily.csv", index=False)` 保存为 CSV。字段单位与价格口径请查看对应接口说明，缺失值按原样保留。

## 继续一步：把价格与 PE、PB 放进同一张表

沿用上面的客户端与日线结果，再查询同一证券、同一日期范围的估值数据：

```python
valuation = api.daily_basic(
    ts_code="000001.SZ",
    start_date="20260101",
    end_date="20260630",
)

if not df.empty and not valuation.empty:
    research = df.merge(
        valuation,
        on=["ts_code", "trade_date"],
        how="left",
        suffixes=("", "_valuation"),
    )
    print(research[["ts_code", "trade_date", "close", "pe", "pb"]].tail())
```

这样可以保留日线记录，并按交易日对齐 PE、PB；没有对应估值的日期保留为空值。实际字段以接口响应为准。行业映射可继续通过 `api.sw_stock_industry(ts_code="000001.SZ")` 查询，用于补充当前行业归属。

## 查询与错误处理

`query(api_name, **params)` 可调用服务端支持且账户有权访问的其他接口。`weekly`、`monthly`、`fina_indicator` 没有对应的专用客户端方法；通用查询的可用范围由服务端及账户权限决定。

```python
from alphakit.exceptions import AlphaKitError

try:
    result = api.stock_basic(ts_code="000001.SZ")
except AlphaKitError as exc:
    print(f"查询失败，错误码：{exc.code}")
```

A 股及通用方法将连接失败、超时和 HTTP 错误响应包装为 `AlphaKitError(code=9999)`，包括 HTTP 401、403、429。HTTP 请求成功、响应包含非零业务码时，保留该业务码：1001 为 Token 无效，1002 为无接口权限，1003 为 IP 限制，1004 为限频，1005 为当日配额用尽，1006 为参数错误，1500 为服务端错误。排查时结合错误消息、凭证、权限和配额检查，联系支持时提供发生时间、接口名与脱敏后的错误信息。

## 配套 MCP：让 AI 对话连接金融数据

除了用 Python 编写查询，你也可以通过 AlphaKit MCP 服务，在支持远程 SSE 与 Bearer 认证的 AI 客户端中发起数据研究。

- **用自然语言开展 A 股研究：** 支持个股分析、双股比较与估值条件筛选，例如“分析贵州茅台”“贵州茅台与五粮液对比”，或“筛选 PE 小于 30 且市值大于 100 亿的股票”。
- **把盘中数据带入对话：** 查询单只 A 股或 ETF 的最新可用报价、当日分钟线，支持 1、5、15、30、60 分钟周期。
- **从对话探索衔接到 Python 分析：** 先在 AI 客户端中明确研究问题，再通过 SDK 按证券代码和日期获取所需数据，在 pandas 中继续清洗、合并、计算和保存。

MCP 需在 AI 客户端中单独配置，使用 AlphaKit Token 认证；SDK 与 MCP 服务权限按账户分别授权，工具与数据范围以账户权限为准。免费账号可用同一组固定样本，在账号中心确认开放接口和工具；非样本标的、全市场筛选等场景需要相应扩展权限。行情时效以返回的数据时间为准。

接入方式与平台配置：登录 [AlphaKit 官网](https://alphakit.cn/)，进入「数据服务」，查看「MCP 接入」与「平台配置」。

## 配套网页研究工具

使用 Python SDK 可在脚本中查询 A 股数据。配套网页工具 AlphaView 可查看行情图表、技术指标与历史分位，具体范围按账户权限开放。用上证指数了解图表操作，可阅读[带实景截图的 AlphaView 入门指南](https://alphakit.cn/help/alphaview/quick-start.html)。

## 常见问题

**安装后就能直接查询吗？**

SDK 客户端可免费下载，但查询数据需要 Token 与相应权限。可先[邮箱注册长期免费样本账号](https://alphakit.cn/help/sdk/free-data.html)，配置 Token 后查询已开放的固定样本。若需更多标的或数据类别，可人工申请 30 天基础数据试用，并按需选择数据服务套餐。

**SDK 和 MCP 可以使用同一个 Token 吗？**

可以使用自己的 AlphaKit Token 认证，SDK 与 MCP 的服务权限分别检查。已有某一入口的访问权限时，仍需确认另一个入口及所需数据是否已授权；MCP 还需在 AI 客户端中单独配置。

**可以获取实时行情吗？**

账号已开放对应分钟行情接口时，可使用 `api.cn_minute_bars("600519.SH", frequency="5", limit=2400)` 获取固定样本股票的跨日分钟 K；可查询标的与实际历史覆盖以账户权限及响应为准。支持 1、5、15、30、60 分钟，上证指数 `000001.SH` 支持 1 分钟。MCP 对应工具为 `get_cn_minute_bars`。当日报价和当日分钟线也可分别使用 `get_cn_quote` 和 `get_cn_intraday`。

默认返回最近 240 根，每次最多 2,400 根。数据按北京时间升序排列，价格为未复权，成交量单位为股。行数套餐按实际交付的根数扣减，SDK 和 MCP 共用账户额度；固定免费样本账号仅记录使用行数，不设每日或累计取数配额。尚未配置行数套餐的老账户沿用原账户限制。历史覆盖因证券和周期而异，可从 `df.attrs["metadata"]` 查看实际覆盖、返回根数和数据截至时间。

```python
bars = api.cn_minute_bars("600519.SH", frequency="5", limit=2400)
if not bars.empty:
    cursor = bars.attrs["metadata"]["next_after"]
    new_bars = api.cn_minute_bars("600519.SH", frequency="5", after=cursor)
```

向前翻页可传 `before=metadata["next_before"]`。两个游标均排除边界那一根。若 `coverage_limited` 为真，本次仅有部分历史可用。盘中同一分钟内重复查询可能返回零根新增。

开通盘中行情权限后，通过 SDK 和 MCP 持续查询同一只证券，共用一个监控名额。盘中按开始持续查询的先后顺序，前 30 只优先刷新，另外 170 只在繁忙时可能降速。通常停止查询 3 分钟后释放名额。如果建议等待时间更长，名额保留到建议时间后 30 秒。单次查看、向前翻页及盘后查询不占持续监控名额。

报价用 `api.cn_quote("600519.SH")`，当日分钟线用 `api.cn_intraday("600519.SH", frequency="5")`。报价看 `result["metadata"]`，分钟线看 `df.attrs["metadata"]`。其中 `source_as_of` 是行情截至时间，`next_refresh_at` 是建议下次查询时间（北京时间），`monitor_group` 为 `priority`、`regular` 或 `on_demand`。跨日分钟线只返回已收完的 K 线。收到 429 时按 `retry_after` 等待。

**查询为空或报错时，先检查什么？**

先核对证券代码、日期参数、服务权限、数据权限与配额，再按错误码处理。空结果或缺失值不等于零。联系支持时提供接口名、发生时间和脱敏后的错误信息，避免发送完整 Token。

## 文档与联系

[免费 A 股与 ETF 数据接入](https://alphakit.cn/help/sdk/free-data.html) · [SDK 使用文档](https://alphakit.cn/help/sdk/quick-start.html) · [MCP 快速入门](https://alphakit.cn/help/mcp/quick-start.html)

扩展权限或人工协助：[访问权限、套餐与联系二维码](https://alphakit.cn/help/sdk/access.html#contact)，扫码联系时请注明 SDK。

## 可运行示例与问题反馈

[运行 Python 研究示例](EXAMPLES.md) · [盘中行情与分钟 K](https://alphakit.cn/help/research/intraday-monitoring.html) · [反馈问题](SUPPORT.md) · [版本记录](releases/)

本仓库公开使用文档、调用示例与离线测试。示例代码采用 MIT 许可；SDK 安装包沿用各版本的许可声明。AlphaKit 服务端与核心业务实现保持私有，数据访问按账户授权。详见 [公开范围与许可](COPYRIGHT.md)。
