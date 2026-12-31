# 从第一张数据表开始

这两个示例帮助你完成实际的数据整理：查询一只股票的历史日线，以及把价格、PE、PB 按证券代码和日期放到同一张表中。

## 安装

需要 Python 3.8 或以上。在本仓库根目录运行：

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
from alphakit import AlphaKit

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

## 按股票代码自动下载

SDK 0.2.42 起可以自动拆分日期、翻页、续传并补下暂时失败的证券。下面的示例将两只股票的 5 分钟线各保存成一个 CSV。

```python
import os
from alphakit import AlphaKit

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
from alphakit import AlphaKit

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
from alphakit import AlphaKit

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
from alphakit import AlphaKit, AlphaKitError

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

同步方法 `cn_live_minute` 默认立即返回该股当日最新一根已发布的分钟线。传 `wait=True` 时，未指定目标就锁定请求到达时最近已结束的交易分钟。后续跨到下一分钟也不会更换目标。

```python
import os
from alphakit import AlphaKit, MinuteTimeout, MinuteUnavailable

with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
    try:
        bar = api.cn_live_minute("600519.SH", wait=True, timeout=10)
        print(bar.to_string(index=False))
    except MinuteUnavailable:
        print("暂无对应分钟数据")
    except MinuteTimeout:
        print("等待分钟数据超时")
```

异步方法 `acn_live_minute` 默认等待。下面分别请求两只股票今天 09:35 结束的一根分钟线，请在交易日北京时间 09:35 之后运行。复用同一个客户端，退出 `async with` 时会关闭连接池。手动创建客户端时，在同一事件循环内执行 `await api.aclose()`。

```python
import asyncio
import os
from datetime import datetime, timedelta, timezone
from alphakit import AlphaKit, AlphaKitError

async def main():
    now = datetime.now(timezone(timedelta(hours=8)))
    target = now.replace(hour=9, minute=35, second=0, microsecond=0)
    codes = ["000001.SZ", "600519.SH"]
    async with AlphaKit(token=os.environ["ALPHAKIT_TOKEN"]) as api:
        results = await asyncio.gather(*(
            api.acn_live_minute(code, target_minute=target, timeout=10)
            for code in codes
        ), return_exceptions=True)
        for code, result in zip(codes, results):
            if isinstance(result, AlphaKitError):
                print(code, result.status_code, result.message)
            elif isinstance(result, BaseException):
                raise result
            else:
                print(code, result.to_string(index=False))

asyncio.run(main())
```

两种方法都只接受沪深 A 股，按北京时间查询当日已结束的交易分钟。指定目标时只返回该分钟。`wait=False` 时没有记录会抛出 `MinuteUnavailable`。等待到期会抛出 `MinuteTimeout`，网络错误另由 `AlphaKitError` 表示。仅在 `wait=True` 时可传 `timeout`，默认 15 秒，范围为 0 至 15 秒。传 0 只检查一次。取消异步任务会终止本次 HTTP 请求。两个方法均不会自动重试。

一行结果按 `trade_date` 分钟结束时间、`open` 开盘价、`high` 最高价（参考）、`low` 最低价（参考）、`close` 收盘价、`vol` 成交量排列。价格为不复权价，单位为元，成交量单位为股。原 `cn_intraday` 的沪深 A 股 1 分钟调用继续可用，仍返回当日分时表。迁移时请将当日整表的处理方式改为按证券和分钟结束时间逐根保存、去重。

### 如何查询超过 10 个交易日的 1 分钟线？

2,400 根约为 10 个完整交易日。下面按页读取最近两个月，逐页显示实际返回的时间范围。历史数据范围以账户授权和实际返回为准。

```python
import os
import pandas as pd
from alphakit import AlphaKit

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
