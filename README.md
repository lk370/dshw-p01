# P01：金融数据获取、管理与初步分析

## 股票列表

| 代码 | 名称 | 行业 | 选股理由 |
|------|------|------|---------|
| 600036 | 招商银行 | 银行 | 股份制银行龙头，盈利稳健，高股息防御属性 |
| 002594 | 比亚迪 | 汽车 | 新能源车龙头，电动化与智能化技术领先 |
| 000002 | 万科A | 房地产 | 长期房地产标杆企业，历史数据完整 |
| 600519 | 贵州茅台 | 白酒 | A股消费板块市值最高标的，品牌护城河深厚 |
| 601088 | 中国神华 | 能源 | 煤炭行业龙头，一体化经营，高股息 |
| 000063 | 中兴通讯 | 通讯 | 通信设备龙头，5G与算力基建核心受益者 |
| 002352 | 顺丰控股 | 物流 | 快递物流龙头，直营模式强管控，转型综合物流 |
| 000001 | 平安银行 | 银行 | 股份制银行代表，零售转型显著 |
| 001979 | 招商蛇口 | 房地产 | 优质地产开发商，土储聚焦核心城市 |
| 000858 | 五粮液 | 白酒 | 高端白酒双巨头之一，行业调整期经营稳健 |

## 数据来源

- **个股行情**：`baostock`（免费，无需注册），后复权日度数据，字段包含日期、开盘、收盘、最高、最低、成交量、成交额。
- **市场指数**：`baostock` 获取沪深300（000300）和中证500（000905）日度收盘价。
- **宏观指标**：`akshare` 获取 CPI 同比（`macro_china_cpi`）和 M2 同比（`macro_china_money_supply`）。
- **财务数据**：`baostock` 获取 2020–2025 年净资产收益率（ROE）和销售净利率。

## 存储方式

- **基础（必做）**：所有原始数据以 CSV 格式存储于 `data/` 对应子目录；清洗后合并数据保存为 `data/clean/stock_clean.csv`。
- **进阶（选做，二选一）**：选择 **SQLite** 方式。将清洗后数据存入 `data/combined/fin_data.db`，包含三张表（`stock_price`, `macro_data`, `stock_info`），并在 `02_clean.ipynb` 中演示了三条跨表 SQL 查询。
- **选择理由**：SQLite 轻量级、无需额外驱动，适合教学演示；CSV 通用性强但缺乏类型约束，SQLite 便于执行复杂关联查询。

### GitHub 仓库
https://github.com/lk370/dshw-p01

## 如何运行

1. **创建并激活 Conda 环境**（Python 3.10 或更高）：
   ```bash
   conda create -n python313 python=3.13
   conda activate python313
2. 安装依赖：
    bash
    pip install -r requirements.txt   
    

3. 运行Notebook（按顺序执行）
01_download.ipynb：下载所有原始数据，生成 download_log.txt。
02_clean.ipynb：清洗数据、合并、存储 CSV 和 SQLite 数据库。
03_analysis.ipynb：生成描述统计、可视化图表、CAPM 回归结果。

4. 生成报告
 bash
  jupyter nbconvert --to html 03_analysis.ipynb --output report.html