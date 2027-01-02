# 从第一张数据表开始

这两个示例帮助你完成实际的数据整理：查询一只股票的历史日线，以及把价格、PE、PB 按证券代码和日期放到同一张表中。

## 安装

新代码使用 `from alphakitcn import AlphaKit`。旧代码的 `from alphakit import AlphaKit` 可通过兼容包继续使用。需要 Python 3.8 或以上。在本仓库根目录运行：

```console
python -m pip install -r requirements.txt
python examples/sdk/daily_history.py --help
```

## 无需 Token 的合成演示

```console
python examples/sdk/daily_history.py --demo
python examples/sdk/valuation_alignment.py --demo --csv
```

演示使用人为构造的小样本，不是真实行情，也不会发起网络请求。样本保留缺失 PE/PB、负 PE 和两张表中不同的日期，便于理解数据对齐。

第二个脚本采用一对一外合并：`both` 表示两张表都有该日期，`left_only` 表示只有行情，`right_only` 表示只有估值。不会用零填充缺失值，不会删掉负 PE，也不会补造交易日。返回重复的证券代码与日期时会明确报错。

## 使用已授权的数据服务

打开官网[查看访问权限与联系二维码](https://alphakit.cn/help/sdk/access.html#contact)，扫码联系时请注明 SDK。

获得 Token 和对应权限后，在本地环境中设置 `ALPHAKIT_TOKEN`，并将 `ALPHAKIT_BASE_URL` 设为 `https://alphakit.cn`。示例会根据调用方法拼接接口路径。

```console
python examples/sdk/daily_history.py --ts-code 000001.SZ --start-date 20250102 --end-date 20250108
python examples/sdk/valuation_alignment.py --ts-code 000001.SZ --start-date 20250102 --end-date 20250108 --csv
```

日期采用 `YYYYMMDD`，证券代码带交易所后缀。示例代码仅说明输入格式。查询范围、历史覆盖、配额和使用条件以账户权限为准。价格保留服务返回口径，示例没有计算复权价格。

默认只打印结果；`--csv` 将结果写入运行目录下的 `outputs/sdk-examples/`，可通过 `--output-dir` 更改。重复使用同一输出目录会覆盖同名结果。

可选图表需要先安装 `matplotlib`：

```console
python -m pip install matplotlib
python examples/sdk/valuation_alignment.py --demo --csv --plot
```

## 查询股票曾用名、历史在市名单和摘牌日期

回测时，直接用今天的在市名单会漏掉后来退市的股票。已开通相应权限的账号可以按日期查历史名单，再按证券代码核对当时的简称和现在的状态。

下面用元道通信（`301139.SZ`）核对摘牌前后两天。先设置环境变量 `ALPHAKIT_TOKEN`，再运行以下代码。

```python
import os
from alphakitcn import AlphaKit

api = AlphaKit(token=os.environ["ALPHAKIT_TOKEN"])
code = "301139.SZ"
names = api.query("namechange", ts_code=code)
print(names[["name", "start_date", "end_date", "ann_date", "change_reason"]])

for day in ("20261027", "20261028"):
    rows = api.query("stock_basic_history", trade_date=day, ts_code=code)
    print(day, len(rows), rows["name"].tolist() if not rows.empty else [])

current = api.stock_basic(
    ts_code=code, fields=["ts_code", "name", "list_status", "delist_date"]
)
print(current.to_string(index=False))
```

**核对结果**　简称依次为「元道通信」「*ST元道」「元道退」。10 月 27 日返回一行「元道退」，10 月 28 日返回零行。证券基础资料仍保留该代码，上市状态为 `D`，摘牌日期为 `20261028`。

| 要查什么 | 方法与日期口径 |
| --- | --- |
| 某个简称何时使用 | `namechange` 可按 `ts_code` 或精确简称 `name` 查询。用 `start_date`、`end_date` 筛选与指定区间有交集的记录，含首尾两天。按生效日判断简称，公告日可能更早。 |
| 当前上市股票 | SDK 0.2.43 起用 `api.stock_basic(list_status="L")`。旧版可用 `api.query("stock_basic", list_status="L")`。省略状态保留退市证券。 |
| 某一天哪些股票在市 | 回测按当时的名单选股，避免幸存者偏差。`stock_basic_history` 必填 `trade_date`，按自然日查询。省略 `ts_code` 可查当日名单。上市日计入，摘牌日移出。停牌和休市期间仍可能在市。 |
| 当前状态及正式摘牌日期 | `stock_basic` 的 `list_status` 中，`L` 为上市，`D` 为退市，`P` 为暂停上市。`delist_date` 为空时不能用最后成交日代替。 |

历史名单和曾用名支持 `limit`、`offset` 分页。不指定证券代码时，按个人股票参与规则过滤后再分页。北交所从 2021 年 11 月 15 日起计入，使用统一证券代码，早期交易代码可能不同。历史记录可能事后更正，回测还需核对当时能获得的信息。

## 查询单只股票的筹码分布

从 0.2.45 起，单次查询和批量清单都会在发送请求前检查 `ts_code`。每次指定一只股票，可选交易日或日期范围。仅按日期查询全市场时，SDK 会提示补充证券代码。

```python
chips = api.query("cyq_chips", ts_code="600375.SH", start_date="20261228", end_date="20261230")
```

<a id="sync"></a>

## 按股票下载日线并补充新增交易日

以两只股票为例，先在环境变量中设置自己的 Token。保存为 `sync.py`，首次指定一个空目录。保持起始日期不变，重复执行时补充至北京时间昨天。

```python
import os
from alphakitcn import AlphaKit

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    result = api.download(
        "daily",
        stocks=["600519.SH", "000001.SZ"],
        start_date="20250101",
        save_dir="data/daily",
        resume=True,
    )
    print(result.files)
    print(result.failed)
```

## 按股票代码自动下载

SDK 0.2.42 起可以自动拆分日期、翻页、续传并补下暂时失败的证券。下面的示例将两只股票的 5 分钟线各保存成一个 CSV。

```python
import os
from alphakitcn import AlphaKit

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    result = api.download(
        "cn_minute_bars", frequency="5",
        stocks=["600519.SH", "000001.SZ"],
        start_date="20261207", end_date="20261211",
        save_dir="data/minute-5",
    )
    print("本次完成", result.downloaded)
    print("已跳过", result.resumed)
    print("末尾重试", result.retried)
    print("仍未完成", result.failed)
```

请按权限选择日期。保持起始日期和下载目录不变，增大截止日期即可继续更新。使用 `stocks="all"` 需要股票名单权限，分钟线自动排除不支持的市场。要获取整个回测区间里曾经上市的股票，请先自行确定历史股票池，避免只用截止日名单造成幸存者偏差。

## 分批保存历史分钟线

SDK 0.2.41 起可以把查询清单交给 `download_batch`。例如，按证券分别保存指定时间之前的一页 5 分钟线。

```python
import os
from alphakitcn import AlphaKit

tasks = [
    {"api_name": "cn_minute_bars", "ts_code": code, "frequency": "5",
     "limit": 48, "before": "2026-12-11 15:01:00"}
    for code in ("600519.SH", "000001.SZ")
]
with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    for path in api.download_batch(tasks, "minute-batch-1211"):
        print(path)
```

首次运行使用空目录。每条查询单独保存，重跑同一清单时校验并跳过已保存的结果。需要查下一页时，请读取结果旁边的 `info.json` 中的游标，用新目录保存新一批。程序中断时未完成的查询会重新发出，可能再次计量。权限、额度和数据范围以账号授权为准。

## 取数时的错误处理

查询失败时捕获 `AlphaKitError`，记录接口、证券代码、日期范围或游标，以及 HTTP 状态（`status_code`）、业务码（`business_code`）、错误说明（`message`）和等待提示（`retry_after`）。示例通过标准错误输出这些信息和失败范围，并以非零状态退出。Token 通过环境变量配置，分享错误记录前先脱敏。

- 成功返回零行时，按需核对交易日、参数和数据覆盖范围。两张表都成功返回后再合并和导出。
- 遇到参数、Token 或权限问题，按错误说明修正后重查。遇到限频，按 `Retry-After` 等待并降低频率。当日配额用尽时，等额度恢复后再查。
- SDK 0.2.40 起，连接重置、超时、HTTP 502、504 和可恢复的 503 默认最多重试两次。0.2.41 起，批量任务遇到明确的短期限频提示也可等待后重试。自行管理重试可设置 `AlphaKit(busy_retries=0)`。关闭长时间等待提示可设置 `AlphaKit(show_wait=False)`。

## 查询 A 股盘中行情

0.2.44 起，建议使用北交所标准代码 `920438.BJ`。报价也接受 `bj920438` 和 `920438`。若将此类代码误写为沪深代码，服务确认原交易所无对应证券且北交所存在同号上市股票后才能纠正。此时可在 `metadata` 中查看 `requested_ts_code` 和 `resolved_ts_code`。历史查询继续使用原始证券代码。北交所当前支持最新可用报价，分钟线覆盖范围请单独确认。

批量报价按证券逐只计量，最多传入 200 个代码，结果按规范代码索引。不同证券的报价时间可能不同。请检查失败项及每只证券的实时标记。遇到短时频率限制时，客户端按服务提示有限重试。持续监控上限和账户额度仍然有效。

```python
import os
from alphakitcn import AlphaKit

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    result = api.cn_quotes(["920438.BJ", "600519.SH", "000001.SZ"])
    for code, data in result["quotes"].items():
        meta = data["metadata"]
        if meta.get("is_realtime") is True:
            print(code, data["quote"]["price"], meta["source_as_of"])
        else:
            print(code, "非实时", meta.get("freshness"), meta.get("source_as_of"))
    print("未取得报价", result["failed"])
```

开通分钟行情权限后，可以查询单只证券的最新可用报价、当日分钟线，或分页获取跨日已完成的分钟 K。下面读取三一重工最近三根已收完的 5 分钟线。

```python
import os
import sys
from alphakitcn import AlphaKit, AlphaKitError

api = AlphaKit(token=os.environ["ALPHAKIT_TOKEN"])
code = "600031.SH"
try:
    bars = api.cn_minute_bars(code, frequency="5", limit=3)
except AlphaKitError as exc:
    print(f"cn_minute_bars {code} 查询失败。HTTP={exc.status_code} "
          f"业务码={exc.business_code} Retry-After={exc.retry_after} 原因={exc.message}",
          file=sys.stderr)
    raise SystemExit(1) from None

if bars.empty:
    print(f"{code} 没有返回已收完的分钟 K")
else:
    print(bars)
    print(bars.attrs["metadata"].get("source_as_of"))
```

AI 客户端可调用 `get_cn_minute_bars` 并使用同样的证券代码、周期和根数。当日 5、15、30、60 分钟线用 `cn_intraday` 或 `get_cn_intraday`，最新可用报价用 `cn_quote` 或 `get_cn_quote`。

跨日分钟 K 使用不复权价格，支持沪深股票及 ETF 的 1、5、15、30、60 分钟周期，上证指数支持跨日 1 分钟。单次默认 240 根，最多 2,400 根，按实际返回行数计量。

### 获取沪深 A 股当日的一根 1 分钟线

沪深 A 股用 `cn_live_minute()` 读取当日最近已结束的 1 分钟线。**从 SDK 0.2.48 起，只需传入股票代码。数据已就绪时立即返回，否则默认等待最多 15 秒。** 例如，交易日 09:35:00 发起请求，目标是 09:35 结束的那根。即使它在 09:35:02 才发布，也无需等到 09:36 再查询。

```python
import os
from alphakitcn import AlphaKit, MinuteTimeout, MinuteUnavailable

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    try:
        bar = api.cn_live_minute("600519.SH")
        print(bar.to_string(index=False))
    except MinuteUnavailable:
        print("暂无对应分钟数据")
    except MinuteTimeout:
        print("等待分钟数据超时")
```

从 0.2.47 升级后，如需保持原来的立即查询行为，请传入 `wait=False`。未指定目标时会返回当天最新已发布的一根，可能是上一分钟，请核对 `trade_date`。等待时可用 `timeout` 调整等待秒数，范围为 0 至 15，传 0 只检查一次。

用 `target_minute` 可指定当天已结束的交易分钟，传入带时区的 datetime 或北京时间字符串，例如 `2026-12-31T09:35:00+08:00`（日期换成当天）。指定目标后只返回该分钟。等待超时抛出 `MinuteTimeout`，立即查询无数据时抛出 `MinuteUnavailable`。SDK 不会自动重试。

一行结果按 `trade_date` 分钟结束时间、`open` 开盘价、`high` 最高价（参考）、`low` 最低价（参考）、`close` 收盘价、`vol` 成交量排列。价格为不复权价，单位为元，成交量单位为股。原 `cn_intraday` 的沪深 A 股 1 分钟调用继续可用，仍返回当日分时表。迁移时请将当日整表的处理方式改为按证券和分钟结束时间逐根保存、去重。

### 如何查询超过 10 个交易日的 1 分钟线？

2,400 根约为 10 个完整交易日。下面按页读取最近两个月，逐页显示实际返回的时间范围。历史数据范围以账户授权和实际返回为准。

```python
import os
import pandas as pd
from alphakitcn import AlphaKit

api = AlphaKit(token=os.environ["ALPHAKIT_TOKEN"])
start = (pd.Timestamp.now(tz="Asia/Shanghai").normalize()
         - pd.DateOffset(months=2) + pd.Timedelta(days=1)).date().isoformat()
before = None
while True:
    page = api.cn_minute_bars("600031.SH", frequency="1", limit=2400, before=before)
    meta = page.attrs["metadata"]
    start = max(start, meta["retention_start"])
    if meta.get("coverage_limited"):
        print("覆盖受限", meta.get("coverage_message"), meta.get("missing_session_dates"))
    if page.empty:
        print("本次查询没有记录")
        break
    rows = page.loc[page["trade_date"].str[:10] >= start]
    if not rows.empty:
        print(rows["trade_date"].iloc[0], rows["trade_date"].iloc[-1], len(rows))
    cursor = meta.get("next_before")
    if not cursor or cursor <= f"{start}T09:31:00+08:00" or (before and cursor >= before):
        break
    before = cursor
```

向前翻页用 `next_before`，只查新增时将最新一页的 `next_after` 传给 `after`，遇到空页保留上次的有效游标。两个参数互斥，都排除边界记录。1 分钟线的游标日期早于 `retention_start` 时，SDK 会收到 HTTP 422。实际覆盖受上市时间、停牌及数据缺口影响，缺失不能当作零成交。遇到 429 或 503 时按服务提示等待，错开重试。

账号内前 30 只持续跟踪的证券优先刷新，另有 170 个常规名额，SDK 与 MCP 共用。单次查看、向前翻页及盘后查询不占持续监控名额。轮询请参考 `next_refresh_at`，遇到 429 按服务提示等待。[查询示例和行情字段说明](https://alphakit.cn/help/research/intraday-monitoring.html)

## 验证与反馈

```console
python -m pip install pytest
python -m pytest tests/test_sdk_examples.py -q
```

测试覆盖重复键、日期范围、缺失值、负 PE、合成演示、失败后保留原 CSV 和异常信息脱敏。离线测试只使用模拟数据。遇到问题请查看[支持说明](SUPPORT.md)，反馈前对错误记录和截图脱敏。

示例与对应离线测试的代码采用 MIT 许可，见 [示例许可证](examples/sdk/LICENSE)。数据和服务使用条件另行适用。

### 市场数据集与历史范围

使用已安装客户端的 `query` 方法。示例中的 `api` 是已初始化的 AlphaKit 客户端，账户需具备相应权限。

```python
st = api.query("stock_st", trade_date="20261211", limit=10)
rates = api.query("shibor", start_date="20261201", end_date="20261231")
print(st.head(), rates.tail())
```

按统计日查询时使用 YYYYMMDD，按月查询时使用 YYYYMM。分页传入 `limit` 和 `offset`。历史记录分批补入，起止日期之间可能有缺日。日频按交易日核对，事件按自然日核对，月度及季度数据按统计期核对。目录类数据以最近一次成功更新为准。历史回测需核对当时可得日期和修订情况。工作台「数据表目录」列出可查询字段和参数。列表查询会按账户的股票屏蔽设置筛选。指定单只股票做研究时，Python 通用查询只返回表格，如需核对当前状态，请使用 MCP 或 HTTP 响应中的 `stock_states`。

使用 MCP 时，可先调用 `list_market_datasets`，再调用 `query_market_dataset`。比如将 `dataset` 设为 `stock_st`，将 `params` 设为 `{"trade_date":"20261211"}`，在外层传入 `limit`。

| 数据集 | 内容 | 时间字段 |
|---|---|---|
| `stock_st` | ST 股票每日快照 | `trade_date` |
| `disclosure_date` | 财报披露日期表 | `end_date` |
| `shibor` | 银行间同业拆放利率 | `trade_date` |
| `eco_cal` | 全球财经事件 | `trade_date` |
| `fut_daily` | 期货日线行情 | `trade_date` |
| `fut_mapping` | 期货主力合约映射 | `trade_date` |
| `top_inst` | 龙虎榜机构交易单 | `trade_date` |
| `cyq_perf` | 筹码成本分位与获利比例 | `trade_date` |
| `broker_recommend` | 券商月度金股 | `month` |
| `etf_sz_cons` | 每日篮子组合（深市 PCF） | `trade_date` |
| `fund_adj` | ETF 复权因子 | `trade_date` |
| `cb_daily` | 可转债历史日线 | `trade_date` |
| `cb_call` | 可转债赎回信息 | `ann_date` |
| `us_tycr` | 美国国债收益率曲线利率 | `trade_date` |
| `cn_schedule` | 中国经济数据发布日程 | `month` |
| `etf_index` | ETF 跟踪指数 | 目录快照 |
| `etf_limit` | ETF每日涨跌停价格 | `trade_date` |
| `fund_factor_pro` | ETF 技术指标 | `trade_date` |
| `bond_blk` | 债券大宗交易 | `trade_date` |
| `bond_blk_detail` | 债券大宗交易明细 | `trade_date` |
| `repo_daily` | 债券回购日行情 | `trade_date` |
| `csrc_fund_new` | 新发基金申报数据 | `report_date` |
| `fund_company` | 基金管理人 | 目录快照 |
| `fund_div` | 基金分红 | `ann_date` |
| `fund_manager` | 基金经理 | `ann_date` |
| `mkt_idx_bmk` | 基金业绩基准 | 目录快照 |
| `fx_daily` | 外汇日线行情 | `trade_date` |
| `fx_obasic` | 外汇基础信息（海外） | 目录快照 |
| `fintech_award` | 金融科技发展奖获奖 | `year_end` |
| `fund_aum_type_kofia` | 韩国投资资产类型的基金AUM | `trade_date` |
| `fund_flow_kofia` | 韩国基金资金流 | `trade_date` |
| `fund_mmf_kofia` | 韩国货币市场基金MMF | `trade_date` |
| `fund_overseas_kofia` | 韩国海外投资基金规模 | `trade_date` |
| `fund_sales_kofia` | 韩国分销渠道划分的销售余额 | `trade_date` |
| `hibor` | Hibor利率 | `trade_date` |
| `shibor_quote` | Shibor报价数据 | `trade_date` |
| `stk_funding_kofia` | 韩国股票市场资金详情 | `trade_date` |
| `stk_trend_kofia` | 韩国股票市场趋势 | `trade_date` |
| `us_tbr` | 美国短期国债利率 | `trade_date` |
| `us_tltr` | 美国国债长期利率 | `trade_date` |
| `us_trltr` | 美国国债长期利率平均值 | `trade_date` |
| `us_trycr` | 美国国债实际收益率曲线利率 | `trade_date` |
| `wz_index` | 温州民间借贷利率 | `trade_date` |
| `industry_prices` | 中信行业指数日行情 | `trade_date` |
| `industry_membership` | 中信行业成分 | 目录快照 |
| `daily_info` | 沪深市场每日交易统计 | `trade_date` |
| `idx_factor_pro` | 指数技术指标 | `trade_date` |
| `sz_daily_info` | 深圳市场每日交易情况 | `trade_date` |
| `ft_limit` | 期货合约涨跌停价格 | `trade_date` |
| `fut_adjfactor` | 期货复权因子 | `trade_date` |
| `fut_basic` | 期货合约资料 | 目录快照 |
| `fut_daily_adj` | 期货复权行情 | `trade_date` |
| `fut_holding` | 每日持仓排名 | `trade_date` |
| `fut_inv_weekly` | 期货交易所库存周报 | `trade_date` |
| `fut_rcpt_mat` | 标准仓单到期数量 | `trade_date` |
| `fut_settle` | 每日结算参数 | `trade_date` |
| `fut_trade_cal` | 期货交易日历 | `cal_date` |
| `fut_trade_param` | 郑商所期货交易参数 | `trade_date` |
| `fut_trade_param_cfx` | 中金期货交易参数 | `trade_date` |
| `fut_trade_param_dce` | 大连商品交易所交易参数 | `trade_date` |
| `fut_trade_param_gfe` | 广州期货交易参数 | `trade_date` |
| `fut_weekly_monthly` | 期货周线和月线 | `trade_date` |
| `fut_wsr` | 仓单日报 | `trade_date` |
| `hk_tradecal` | 港股交易日历 | `cal_date` |
| `sge_basic` | 上海黄金基础信息 | 目录快照 |
| `sge_daily` | 上海黄金现货日行情 | `trade_date` |
| `us_etf_basic` | 美股ETF列表 | 目录快照 |
| `bse_mapping` | 北交所新旧代码对照 | 目录快照 |
| `sector_prices` | 概念板块行情 | `trade_date` |
| `sector_overview` | 概念板块分类 | `trade_date` |
| `hsgt_top10` | 沪深股通十大成交股 | `trade_date` |
| `margin_secs` | 融资融券标的（盘前） | `trade_date` |
| `concept_capital` | 概念板块资金流向 | `trade_date` |
| `stock_capital` | 个股资金流向补充口径 | `trade_date` |
| `new_share` | IPO新股上市 | `ipo_date` |
| `stk_ah_comparison` | AH股比价 | `trade_date` |
| `stk_seasoned` | 股票增发 | `ann_date` |
| `stock_company` | 上市公司扩展资料 | 目录快照 |
| `stock_hsgt` | 港股通名单（沪、深渠道） | `trade_date` |
| `ccass_hold` | 中央结算系统持股统计 | `trade_date` |
| `ggt_daily` | 港股通每日成交统计 | `trade_date` |
| `ggt_top10` | 港股通十大成交股 | `trade_date` |
| `hk_hold` | 互联互通持股明细 | `trade_date` |
| `moneyflow_hsgt` | 沪深港通资金流向 | `trade_date` |

