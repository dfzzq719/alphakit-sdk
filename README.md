# AlphaKit SDK：Python A 股与 ETF 数据

AlphaKit SDK 是 AlphaKit 数据服务的 Python 客户端，支持 A 股、场内 ETF、指数和行业数据。安装包名为 `alphakit-sdk`，导入名为 `alphakit`。历史行情和估值等表格查询返回 `pandas.DataFrame`，可按证券代码和交易日整理、计算或绘图。

SDK 默认连接 AlphaKit 官网。连接配置与调用示例见[工作台接入指引](https://alphakit.cn/help/sdk/quick-start.html#configuration)。

- **历史研究**。对齐日线、PE、PB、市值和复权因子，按行业、板块或基准比较历史表现。
- **盘中复盘**。查询沪深股票与 ETF 的 1、5、15、30、60 分钟 K 线，核对交易日、实际覆盖和行情截至时间。

## 申请访问

邮箱注册后可获取 Token，长期免费体验固定的 2 只 A 股和 2 只场内 ETF。样本代码、注册步骤及使用规则见 [AlphaKit 免费数据指南](https://alphakit.cn/help/sdk/free-data.html)。

账号中心提供当前开放的数据类别与查询示例。需要查询其他标的或数据类别时，可通过 AlphaKit 联系支持，确认数据覆盖和账户权限。

## 页内目录

- [申请访问](#申请访问)
- [SDK、MCP、网页怎么选](#sdkmcp网页怎么选)
- [数据表与用途](#数据表与用途)
- [安装与接入](#安装与接入)
- [MCP 特色与接入](#配套-mcp让-ai-对话连接金融数据)
- [网页工具实景](#配套网页研究工具)
- [常见问题](#常见问题)
- [文档与联系](#文档与联系)

## SDK、MCP、网页怎么选

| 你想做什么 | 推荐入口 | 怎样开始 |
|---|---|---|
| 在 Python 中获取数据、整理样本和计算 | Python SDK | 安装 `alphakit-sdk`，按接入指引配置访问权限 |
| 用自然语言研究 A 股，或在 AI 客户端调用行情工具 | MCP 服务 | 在支持相应连接方式的 AI 客户端中配置 AlphaKit MCP，启用获授权的工具 |
| 直接查看 K 线、技术指标与历史分位 | AlphaView 网页工具 | 登录 AlphaKit，在浏览器中打开 AlphaView 查看图表 |

三种入口可以配合使用，服务与数据范围按账户分别授权。

## 数据表与用途

| 表名 | 用途 |
|---|---|
| 股票基本资料 | 核对证券代码、名称、所属市场和上市信息。 |
| 股票日线、周线、月线 | 获取开高低收、成交量和成交额，用于走势比较和历史研究。 |
| 每日估值 | 获取市盈率、市净率和市值，用于估值比较，也可按交易日将价格与估值对齐。 |
| 复权因子 | 按统一价格口径比较分红、送股等事件前后的历史行情。 |
| 技术因子 | 比较个股的技术指标和量价特征。 |
| 利润表、资产负债表、现金流量表 | 查看盈利、资产负债和现金流，按报告期开展基本面研究。 |
| 行业分类、个股行业归属、行业与板块行情及成分 | 按行业或板块整理研究样本，比较板块走势。 |
| 指数日线和每日指标 | 将个股表现与市场或行业基准对照。 |
| ETF 基本资料、日线、净值和份额 | 查看基金走势，比较市场价格与净值，观察份额变化。 |
| 资金流向、融资融券、龙虎榜、涨跌停和停复牌记录 | 为量价研究补充资金流和市场事件资料。 |
| 期权基本资料和日线 | 核对合约信息，查看日度价格和成交数据。 |
| 盘中报价、分钟 K 线 | 查看最新可用报价，以及沪深股票和 ETF 的 1、5、15、30、60 分钟 K 线，支持当日及可用的跨日历史。 |

可用标的、字段、历史范围和配额以账户授权为准。仅供个人学习与研究使用。

## 安装与接入

需要 Python 3.8 或以上。

```bash
python -m pip install --upgrade alphakit-sdk
```

获取 AlphaKit Token 后，按[工作台接入指引](https://alphakit.cn/help/sdk/quick-start.html#configuration)配置环境并运行首次查询。

### 按股票下载、断点续传与每日更新

从 0.2.43 起，扫描当前上市股票可用 `api.stock_basic(list_status="L")`。省略状态会保留退市证券。历史回测请用 `api.query("stock_basic_history", trade_date="20241031")` 获取当时在市的名单，避免漏掉后来退市的股票。空表表示本次查询没有可返回的记录，不能当作数值为零。

从 0.2.42 起，`download()` 按证券代码生成 CSV，显示完成比例、待补数量和预计剩余时间。首次运行请指定一个空目录。程序退出后重新运行同一段代码，已保存的分页和日期区间会继续使用。

```python
import os
from alphakit import AlphaKit

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    result = api.download(
        "daily",
        stocks=["600519.SH", "000001.SZ"],
        start_date="20250101",
        save_dir="data/daily",
        resume=True,
    )
    for code, path in result.files.items():
        print(code, path)
    for code, reason in result.failed.items():
        print("未完成", code, reason)
```

- 输出示例为 `data/daily/600519.SH.csv`。请保留目录里的隐藏进度文件，避免修改或移动受管理的 CSV。汇总时以本次 `result.files` 为准，目录中可能保留前一次名单里的文件。
- 具备名单及行情权限时可用 `stocks="all"`，按截止日在市、且当前账户可见的 A 股名单下载。每次运行重新查询名单并计入使用量。这个名单不包括截止日之前已退市的股票。免费试用请明确指定已授权的样本代码。
- 起止日期均包含在内。省略 `end_date` 时截至北京时间昨天，保持起始日期不变，每天重跑即可补充新增日期。显式指定今天时，下次会再查今天的数据。已完成区间不会自动检查历史修订，使用 `resume=False` 可重新下载。
- 支持 `daily`、`daily_basic`、`adj_factor`、`stk_factor`、`moneyflow`、`etf_daily` 和 `cn_minute_bars`。ETF 日线请指定 ETF 代码。分钟线支持沪深市场，传入 `frequency="5"` 可下载 5 分钟线。每种接口、周期和字段组合使用独立目录。
- 日频数据按最多 365 个自然日拆分，历史分钟线按时间窗口和游标翻页。输出按日期或时间升序排列。相同时间的重复行只保留一次。正常空表计为已查询，服务明确提示覆盖不完整时不会用本页替换旧文件。
- 单只证券出错时继续处理其他证券，可恢复的短暂故障在末尾再补一轮。账号、权限、额度或本地文件异常会暂停任务。未完成的请求可能再次计量。请检查 `result.failed`。历史数据范围以账户授权和实际返回为准。
- `progress=False` 可隐藏进度条。每只证券单独保存，单个进程顺序下载。请勿让多个任务同时使用同一目录。

### 普通循环查询

从 0.2.37 起，同一个客户端在当前线程内复用连接。用 `with` 管理连接，循环查询时将客户端放在循环外。使用 `fields` 指定需要的列和顺序，省略时沿用默认字段。按列取数可减少传输量，行数额度仍按实际交付行数计算。

```python
import os
from alphakit import AlphaKit, AlphaKitError

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    for day in ("20261126", "20261127"):
        try:
            frame = api.daily(ts_code="600519.SH", trade_date=day,
                              fields=["trade_date", "close"])
            print(frame)
        except AlphaKitError as exc:
            print(exc.message, exc.business_code, exc.retry_after)
            if exc.retryable:
                print("请按服务提示等待后再试")
            break
```

`api.query("daily", ...)` 等通用表格查询也支持 `fields`。

从 0.2.46 起，部分历史查询在服务器确认读取进度后，可自动继续原查询。等待期间不交付部分数据。连续两次没有新增进度、超过 48 次续读或等待已达 15 分钟时，SDK 停止发起续读并提示缩小日期范围。设置 `busy_retries=0` 可关闭自动续读。查询期间的权限和股票参与规则会重新校验。

从 0.2.45 起，SDK 在发送筹码分布查询前检查单个证券代码。仅传日期无法查询全市场筹码分布。批量下载会先检查整份清单，每只股票单独列一项。

```python
chips = api.query("cyq_chips", ts_code="600375.SH", trade_date="20261228")
```

### 中断后继续下载

从 0.2.41 起，可用 `download_batch` 按顺序下载一组查询。首次指定一个新的本地目录。若程序中途退出，使用相同的 Token、服务地址、任务清单和目录重新运行，SDK 会校验并跳过已保存的查询。

```python
import os
from alphakit import AlphaKit

tasks = [
    {"api_name": "daily", "ts_code": "600519.SH", "trade_date": day,
     "fields": ["trade_date", "close"]}
    for day in ("20261126", "20261127")
]
with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    paths = api.download_batch(tasks, "daily-20261126-27")
    for path in paths:
        print(path)
```

每项是一次通用表格查询，或一页 `cn_minute_bars` 历史分钟线。按清单顺序保存到 `000001/data.csv`、`000002/data.csv` 等文件，旁边的 `info.json` 记录行数、校验值和可用的响应元数据。分钟线请明确指定每页的查询范围或游标。SDK 不会自行推算历史覆盖或自动翻完所有页。

已完成的结果包括正常返回的空表。若要刷新、改变任务顺序或更换账号，请使用新目录。不要修改已保存的文件。下载中断时，尚未写完的那一项会在下次运行时重新请求，可能再次消耗额度。普通查询和已有的 `for` 循环不会自动写文件。

### 读取当日一根 1 分钟线

沪深 A 股用 `cn_live_minute` 读取当日最新一根已结束的分钟线。需要等待时传 `wait=True`。异步方法 `acn_live_minute` 默认等待，支持取消协程。每次调用只发一次请求，超时或网络中断后不会自动重试。

```python
import asyncio
import os
from alphakit import AlphaKit, MinuteTimeout, MinuteUnavailable

async def main():
    async with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
        try:
            bar = await api.acn_live_minute("000001.SZ", timeout=10)
            print(bar.to_string(index=False))
        except MinuteTimeout:
            print("本次等待已结束")
        except MinuteUnavailable:
            print("暂无对应分钟数据")

asyncio.run(main())
```

等待时默认锁定请求到达时最近已结束的交易分钟。也可用 `target_minute` 指定当日交易分钟的结束时间，传入带时区的 datetime 或北京时间字符串，如 `2026-12-30T09:35:00+08:00`。仅在 `wait=True` 时可传 `timeout`，单位为秒，范围为 0 到 15，默认 15。传 0 只检查一次。

结果为一行 DataFrame，六列依次为 `trade_date` 分钟结束时间、`open` 开盘价、`high` 最高价（参考）、`low` 最低价（参考）、`close` 收盘价和 `vol` 成交量。价格为不复权价，单位为元，成交量单位为股。旧方法 `cn_intraday` 的沪深 A 股 1 分钟调用继续可用，仍返回当日分时表。新方法每次返回一根，原来按日处理的程序应按股票和分钟结束时间保存并去重。跨日历史仍用 `cn_minute_bars`。

### 等待与重试

从 0.2.41 起，查询持续 5 秒时会在标准错误输出提示等待状态，之后提示重试和本次查询结果。传入 `AlphaKit(show_wait=False)` 可以关闭提示，不影响重试。批量下载遇到明确的短期限频提示（HTTP 429）时，也会在重试次数内按服务提示等待，最多接受 60 秒的等待提示。额度用尽不会自动重试。

从 0.2.40 起，通用表格、境内报价与历史分钟线、港美股只读查询遇到连接重置、网络超时、502、504 或可恢复的 503 时，默认最多自动重试两次。历史分钟线还会处理下载队列繁忙提示，并为归档排队预留更长时间。每次仅重试当前查询，失败后仍抛出 `AlphaKitError`。权限不足、额度用尽和参数错误不会自动重试。

重试会延长调用时间。SDK 遵循服务端的秒数提示。通用队列繁忙（1501）最多接受 10 秒，历史分钟线最多接受 60 秒，其他情况最多接受 30 秒。提示无效或超过上限时直接返回错误。网络中断时服务端可能已经完成原请求，重试可能再次消耗额度。若程序自行管理重试，可用 `AlphaKit(busy_retries=0)` 关闭自动重试。

短暂限频时请按 `retry_after` 提示等待。服务明确返回当日请求次数已用尽（业务码 1005）和等待秒数时，同一客户端会暂停该 Token 的通用表格请求，并立即抛出带剩余秒数的异常。额度提前调整后，可调用 `api.clear_quota_wait()` 重新检查。

从 0.2.39 起，通用表格查询默认携带随机调用编号和尝试序号。为区分重试成功与最终失败，同一客户端、线程、服务地址和 Token 的下一次表格请求会附带上一次调用的编号、尝试次数和结果类别。回执不包含查询参数、返回数据或错误原文，不增加请求次数。没有下一次调用时，最后一次结果保持未确认。可在创建客户端时传入 `AlphaKit(report_outcomes=False)` 关闭此功能，重试策略不受影响。

## 查询北交所和沪深报价

从 0.2.44 起，使用 `api.cn_quote("920438.BJ")` 查询最新可用报价。只有 `metadata.is_realtime` 为真时才能作为实时价使用。请同时检查 `metadata.source_as_of` 和 `metadata.freshness`。休市报价、延迟数据和静态参考价均不属于实时行情。

`api.cn_quotes(["920438.BJ", "600519.SH"])` 每批接受 1 至 200 个代码，逐只查询和计量。请分别检查 `quotes` 和 `failed`。各证券的报价时间可能不同。批量查询仍受账户权限、频率和持续监控数量限制。

## 配套 MCP：让 AI 对话连接金融数据

除了用 Python 编写查询，你也可以通过 AlphaKit MCP 服务，在支持远程 SSE 与 Bearer 认证的 AI 客户端中发起数据研究。

- **用自然语言开展 A 股研究：** 支持个股分析、双股比较与估值条件筛选，例如“分析贵州茅台”“贵州茅台与五粮液对比”，或“筛选 PE 小于 30 且市值大于 100 亿的股票”。
- **把盘中数据带入对话：** 查询单只 A 股或 ETF 的最新可用报价、当日分钟线，支持 1、5、15、30、60 分钟周期。
- **从对话探索衔接到 Python 分析：** 先在 AI 客户端中明确研究问题，再通过 SDK 按证券代码和日期获取所需数据，在 pandas 中继续清洗、合并、计算和保存。

MCP 需在 AI 客户端中单独配置，使用 AlphaKit Token 认证；SDK 与 MCP 服务权限按账户分别授权，工具与数据范围以账户权限为准。行情时效以返回的数据时间为准。

登录 [AlphaKit 官网](https://alphakit.cn/)，进入「数据服务」。先在「Agent 接入」选择并连接自己的 AI 助手，再到「MCP 接入」复制行情查询示例。

## 配套网页研究工具

使用 Python SDK 可在脚本中查询 A 股数据。配套网页工具 AlphaView 可查看行情图表、技术指标与历史分位，具体范围按账户权限开放。用上证指数了解图表操作，可阅读[带实景截图的 AlphaView 入门指南](https://alphakit.cn/help/alphaview/quick-start.html)。

## 常见问题

**安装后就能直接查询吗？**

使用有效的 AlphaKit Token 登录工作台，在「数据服务 → Python SDK」查看调用示例。证券、数据类别与历史区间以当前账户权限和实际覆盖为准。

**SDK 和 MCP 可以使用同一个 Token 吗？**

可以使用自己的 AlphaKit Token 认证，SDK 与 MCP 的服务权限分别检查。已有某一入口的访问权限时，仍需确认另一个入口及所需数据是否已授权；MCP 还需在 AI 客户端中单独配置。

采用行数额度的账户，SDK 和 MCP 共用账户额度。

**可以获取盘中行情吗？**

开通盘中行情权限后，可查看沪深股票和 ETF 的最新可用报价，以及当日和可用的跨日分钟 K 线。沪深股票和 ETF 支持 1、5、15、30、60 分钟，上证指数支持 1 分钟。

默认返回 240 根，每页最多 2,400 根，约合 10 个完整交易日。用 `before` 向前翻页，用 `after` 查询新增。最早可查日期见 `metadata.retention_start`。历史数据范围以账户授权和实际返回为准。缺失记录不能当作零成交。[盘中行情使用指南](https://alphakit.cn/help/research/intraday-monitoring.html)

**查询为空或报错时，先检查什么？**

先核对证券代码、日期参数、服务权限、数据权限与配额，再按错误码处理。空结果或缺失值不等于零。联系支持时提供所查数据表、发生时间和脱敏后的错误信息，避免发送完整 Token。

## 文档与联系

[Python SDK 快速入门](https://alphakit.cn/help/sdk/quick-start.html) · [MCP 快速入门](https://alphakit.cn/help/mcp/quick-start.html) · [AlphaKit 使用指南](https://alphakit.cn/help/)

## 可运行示例与问题反馈

[运行 Python 研究示例](EXAMPLES.md) · [盘中行情与分钟 K](https://alphakit.cn/help/research/intraday-monitoring.html) · [反馈问题](SUPPORT.md) · [版本记录](releases/)

本仓库公开使用文档、调用示例与离线测试。示例代码采用 MIT 许可；SDK 安装包沿用各版本的许可声明。AlphaKit 服务端与核心业务实现保持私有，数据访问按账户授权。详见 [公开范围与许可](COPYRIGHT.md)。
