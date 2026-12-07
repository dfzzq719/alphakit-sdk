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

首次使用可[邮箱注册长期免费固定样本账号](https://alphakit.cn/help/sdk/free-data.html)，获得 Token 后查询已开放的 2 只股票与 2 只 ETF。下列示例使用免费样本中的平安银行；如需更多标的或接口，请[查看访问权限与联系二维码](https://alphakit.cn/help/sdk/access.html#contact)。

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

## 查询 A 股盘中行情

账号已开放对应分钟行情接口时，可以查询获授权证券的最新可用报价、当日分钟线，或分页获取跨日已完成的分钟 K。下面读取固定免费样本贵州茅台的最近三根已收完的 5 分钟线；具体覆盖以实际权限与响应为准。

```python
import os
from alphakit import AlphaKit

api = AlphaKit(token=os.environ["ALPHAKIT_TOKEN"])
bars = api.cn_minute_bars("600519.SH", frequency="5", limit=3)
print(bars)
print(bars.attrs["metadata"].get("source_as_of"))
```

AI 客户端可调用 `get_cn_minute_bars` 并使用同样的证券代码、周期和根数。当日分钟线用 `cn_intraday` 或 `get_cn_intraday`，最新可用报价用 `cn_quote` 或 `get_cn_quote`。

跨日分钟 K 使用不复权价格，支持沪深股票及 ETF 的 1、5、15、30、60 分钟周期，上证指数支持跨日 1 分钟。单次默认 240 根，最多 2,400 根，按实际返回行数计量。固定免费样本账号记录使用行数，不设每日或累计取数配额。用 `next_after` 作增量游标，遇到空页保留上次的有效游标。

账号内前 30 只持续跟踪的证券优先刷新，另有 170 个常规名额，SDK 与 MCP 共用。单次查看、向前翻页及盘后查询不占持续监控名额。轮询请参考 `next_refresh_at`，遇到 429 按服务提示等待。[查询示例和行情字段说明](https://alphakit.cn/help/research/intraday-monitoring.html)

## 验证与反馈

```console
python -m pip install pytest
python -m pytest tests/test_sdk_examples.py -q
```

测试覆盖重复键、日期范围、缺失值、负 PE、合成演示和异常信息脱敏。离线测试不代表真实账户已经获得接口权限。遇到问题请查看 [支持说明](SUPPORT.md)；不要在 Issue、代码或截图中公开 Token。

示例与对应离线测试的代码采用 MIT 许可，见 [示例许可证](examples/sdk/LICENSE)。数据和服务使用条件另行适用。
