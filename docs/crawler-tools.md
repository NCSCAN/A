# 爬虫工具审查：EasySpider 与 Scrapling

审查日期：2026-12-30。对象为 Syskey GitHub 星标中的 NaiboWang/EasySpider 与 D4Vinci/Scrapling。已浅克隆到 `~/workspace/crawler-tools/`。抓取测试只用了本地 HTML 和公开爬虫练习页 quotes.toscrape.com（该站专为爬虫练习而建），单次请求，未绕过反爬/登录/付费墙，未高频请求。

## 对比表

| 项目 | EasySpider（易采集） | Scrapling |
|---|---|---|
| 定位 | 无代码可视化爬虫软件（图形界面点选设计任务） | Python 爬虫代码框架（写代码调用） |
| 星标 / 活跃度 | 44,872 星；2026-12-22 有提交，2026-12-29 仓库有更新；268 个 open issue | 111,008 星；2026-12-23 有提交，2026-12-30 仓库有更新；22 个 open issue |
| 许可证 | AGPL-3.0（免费含商用，但衍生/网络服务须同协议开源） | BSD-3-Clause（宽松，商用闭源均可） |
| 运行方式 | 下载 Releases 成品（Win/Mac/Linux）双击运行；或源码编译三部分（Electron 主程序+浏览器扩展+Python 执行阶段） | `pip install "scrapling[fetchers]"`，Python 里 import 使用；另有 CLI、MCP server、Agent Skill |
| 是否需要 API 密钥 | 不需要（验证码/代理等增值服务可选、付费） | 不需要（代理可选） |
| 系统要求 | 图形界面 + Chrome 浏览器 + 对应版本 chromedriver | Python ≥3.10；HTTP 抓取无需浏览器，浏览器抓取需另跑 `scrapling install` 装 Playwright 等 |
| 工作流 | 打开网页→右键选中元素→自动匹配同类→点选采集字段/翻页/循环点击→流程图→执行导出（Excel/MySQL 等） | 写几行 Python：Fetcher.get 抓页→CSS/XPath 提取；或写 Spider 类做并发爬取、导出 JSON/CSV |
| 适合 Syskey 的场景 | 自己在电脑上点一点就采集商品、房源、文章列表，不用写代码 | 给个人生活智能体当“眼睛”：MK 写代码调用，定时抓公开信息（天气、价格、公告）喂给智能体 |

## EasySpider（NaiboWang/EasySpider）

### 是什么
完全免费的可视化浏览器自动化/数据采集软件，浙江大学硕士论文成果（WWW 2023 论文）。在网页上右键选中一个商品块，软件自动检测同类块，点“选中全部→选中子元素→采集数据”即可分字段保存；支持循环点击进详情页、翻页、条件分支、定时执行、命令行执行、写入 MySQL、OCR 识别等。中文界面和 B 站教程齐全。

### 能不能在这台虚拟机跑（已实测+文档推断）
- 已实测：仓库结构完整（ElectronJS 主程序 v0.6.5、Extension 扩展、ExecuteStage 执行阶段、Examples 样例任务）；本机 Node v24、Python 3.12 版本够；但本机无图形显示（DISPLAY 为空）、无 Chrome、无 chromedriver、node_modules 未安装。
- 文档推断：源码运行需按顺序编译三部分，并自备 Chrome 及同版本 chromedriver；成品版是给有桌面的 Win/Mac/Linux 电脑用的。它的核心价值是图形界面点选，在无头虚拟机里即使装上也用不出设计任务的体验。
- 结论：**这台虚拟机上不适合跑；应该装在 Syskey 自己的电脑上用成品版**，下载即用、不花钱、不需要密钥。

### 注意
- README 里有大量代理/验证码服务赞助广告（Bright Data、CapSolver 等），是作者变现方式，软件本身免费无广告；Syskey 不需要买。
- 作者声明：仅供学习交流，严禁爬政府/军事等不允许爬取的网站，后果自负。采集公开数据也要尊重目标站规则、控制频率。

## Scrapling（D4Vinci/Scrapling）

### 是什么
Python 爬虫框架 v0.5.4，把 HTTP 请求、隐身浏览器、解析提取、并发爬取装进一个库。卖点：自适应元素追踪（页面改版后选择器不易失效）、同类元素匹配、干净 Markdown 输出、代理轮换、自动重试、断点续爬、JSON/CSV 导出；还有 MCP server 和 Agent Skill，专为 AI 智能体调用设计。有简体中文 README。

### 能不能跑（已实测）
- 已实测：在隔离虚拟环境 `~/workspace/crawler-tools/.venv` 中 `pip install "scrapling[fetchers]"` 成功；`scrapling --help` 正常，版本 0.5.4。
- 已实测解析：本地 HTML 用 CSS 选择器正确提取两条文本和作者。
- 已实测抓取：`Fetcher.get('https://quotes.toscrape.com/')` 返回 200，提取到 10 条名言（公开练习页，单次请求）。HTTP 抓取不需要装浏览器、不需要 Docker、不需要 API 密钥。
- 未实测：浏览器抓取（StealthyFetcher/DynamicFetcher）需再跑 `scrapling install` 下载 Playwright 浏览器，本次未装；其反检测/过 Cloudflare 能力为文档宣称，未验证，也不建议拿去绕网站防护。
- 结论：**现在就能跑，而且已经跑通了。**

### 注意
- 它是代码库，Syskey 自己用要写 Python；但 MK 可以替他写和运行，Syskey 只需说想抓什么。
- 隐身浏览器等功能是双刃剑：只用于抓公开、允许抓取的数据，控制频率，尊重 robots 和网站条款。

## 一句话结论与建议

两个都真能实现、都不需要 API 密钥：EasySpider 是给人点选用的成品软件，装 Syskey 自己电脑；Scrapling 是给代码/智能体用的框架，已在这台虚拟机实测跑通。

**Syskey 先用哪个**：想自己动手采集，先装 EasySpider 成品版（零代码）；想让个人生活智能体自动获取公开信息，用 Scrapling，由 MK 写代码调用——这条路现在就能走，不用等密钥、不用装 Docker。
