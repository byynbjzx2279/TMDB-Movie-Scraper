# TMDB 电影榜单爬虫 🎬

基于 Python + Requests + lxml 的 TMDB（The Movie Database）高分电影数据爬虫。

## ✨ 功能特性

- **自动抓取** — 爬取 TMDB 高分电影排行榜前 5 页（约 100 部电影）
- **详细信息** — 获取电影名称、年份、上映时间、类型、时长、评分、语言、导演、作者、宣传语、简介
- **CSV 输出** — 所有数据自动保存为 CSV 文件，方便后续分析处理
- **数据清洗** — 自动处理上映年份、时长格式等数据转换

## 🛠️ 技术栈

- [Requests](https://requests.readthedocs.io/) — HTTP 请求库
- [lxml](https://lxml.de/) — HTML/XML 解析，支持 XPath 提取数据
- [re](https://docs.python.org/3/library/re.html) — 正则表达式处理数据格式
- [csv](https://docs.python.org/3/library/csv.html) — CSV 文件输出（Python 内置）

## 🚀 快速开始

### 前置要求

- Python 3.7+
- 网络环境（支持访问 themoviedb.org）

### 安装与运行

```bash
# 1. 克隆仓库
git clone https://github.com/byynbjzx2279/TMDB-Movie-Scraper.git
cd TMDB-Movie-Scraper

# 2. 安装依赖
pip install -r requirements.txt

# 3. 运行爬虫
python movie_scraper.py
```

> ⚠️ TMDB 是国外网站，国内访问可能需要科学上网环境。

## 📁 项目结构

```
TMDB-Movie-Scraper/
├── movie_scraper.py       # 主爬虫程序
├── requirements.txt       # Python 依赖
├── .gitignore            # Git 忽略规则
├── README.md             # 项目说明文档
└── csv_data/             # 爬取结果输出目录（运行时生成）
    └── movie_list02.csv  # 示例输出文件
```

## 📝 数据字段说明

| 字段 | 说明 |
|------|------|
| 电影名称 | 电影英文原名 |
| 年份 | 上映年份（去除括号） |
| 上映时间 | 具体上映日期 (YYYY-MM-DD) |
| 类型 | 电影类型标签（逗号分隔） |
| 时长 | 电影时长（分钟） |
| 评分 | TMDB 用户评分 |
| 语言 | 原始语言 |
| 导演 | 导演姓名 |
| 作者 | 编剧/作者 |
| 宣传语 | 电影宣传标语 |
| 简介 | 电影剧情简介 |

## 📄 许可证

本项目仅供学习和个人使用。
