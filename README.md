# 中文 Awesome Web Scraping 选型综述

## 导航

- [比较明细](docs/comparison.md)
- [按类型导览](docs/projects-by-type.md)
- [项目卡片](docs/project-cards.md)

## 先看结论

- 想搭长期维护的抓取系统，优先选框架层：Python 团队优先 [`scrapy/scrapy`](https://github.com/scrapy/scrapy)，Node.js 团队优先 [`apify/crawlee`](https://github.com/apify/crawlee)，Go 团队优先 [`gocolly/colly`](https://github.com/gocolly/colly)。
- 目标站高度动态、登录流程多、页面交互复杂，执行层优先 [`microsoft/playwright`](https://github.com/microsoft/playwright)；若是 Node.js 单栈，也可直接选 [`puppeteer/puppeteer`](https://github.com/puppeteer/puppeteer)。
- 静态页面和接口采集为主，请求层优先 [`encode/httpx`](https://github.com/encode/httpx) 或 [`psf/requests`](https://github.com/psf/requests)；高并发异步链路再看 [`aio-libs/aiohttp`](https://github.com/aio-libs/aiohttp)。
- 正文抽取和结构化解析单独选提取层：正文优先 [`adbar/trafilatura`](https://github.com/adbar/trafilatura)，通用 DOM/选择器解析优先 [`cheeriojs/cheerio`](https://github.com/cheeriojs/cheerio)、[`scrapy/parsel`](https://github.com/scrapy/parsel) 或 [`lxml/lxml`](https://github.com/lxml/lxml)。
- 反爬组件不要当主框架用。它们更适合作为增强件叠加在既有链路上，例如 [`atubodad/playwright_stealth`](https://github.com/atubodad/playwright_stealth)、[`ultrafunkamsterdam/undetected-chromedriver`](https://github.com/ultrafunkamsterdam/undetected-chromedriver)、[`venomous/cloudscraper`](https://github.com/venomous/cloudscraper)。

## 选型路径

1. 先判断你缺的是“抓取骨架”还是“页面执行能力”。需要长期运行、批量调度、多站点治理，就先选框架；只是搞定 JS 页面或登录流程，就先选浏览器执行层。
2. 再判断页面获取方式。静态页面、接口和可复用请求链路，优先 HTTP 客户端；浏览器只在请求层拿不到页面、或必须操作页面时再上。
3. 最后补提取层和对抗层。解析/正文抽取负责把内容变成字段，反爬/代理负责补成功率，二者都不应该取代框架层。

## 场景建议

### 动态站点与登录流程

- 首选 [`microsoft/playwright`](https://github.com/microsoft/playwright)，因为它更适合作为现代浏览器执行基座。
- 如果你的团队已经是 Node.js 单栈，[`puppeteer/puppeteer`](https://github.com/puppeteer/puppeteer) 依然是直接方案。
- 想让模型直接驱动浏览器完成任务，可评估 [`browser-use/browser-use`](https://github.com/browser-use/browser-use)、[`browserbase/stagehand`](https://github.com/browserbase/stagehand) 和 [`browsermcp/mcp`](https://github.com/browsermcp/mcp)。

### 长期维护的采集平台

- Python 优先 [`scrapy/scrapy`](https://github.com/scrapy/scrapy)，Node.js 优先 [`apify/crawlee`](https://github.com/apify/crawlee)，Go 优先 [`gocolly/colly`](https://github.com/gocolly/colly)。
- 如果更看重“快速把采集流程跑起来”，可以看 [`alirezamika/autoscraper`](https://github.com/alirezamika/autoscraper)、[`boris-code/feapder`](https://github.com/boris-code/feapder)、[`unclecode/crawl4ai`](https://github.com/unclecode/crawl4ai)。

### 正文抽取、清洗和结构化

- 正文与内容清洗优先 [`adbar/trafilatura`](https://github.com/adbar/trafilatura)。
- HTML/DOM 选择器提取优先 [`cheeriojs/cheerio`](https://github.com/cheeriojs/cheerio)、[`scrapy/parsel`](https://github.com/scrapy/parsel)、[`rushter/selectolax`](https://github.com/rushter/selectolax)。
- XML 相关场景再看 [`lxml/lxml`](https://github.com/lxml/lxml) 和 [`martinblech/xmltodict`](https://github.com/martinblech/xmltodict)。

### 反爬增强

- 优先把反爬能力设计成增强层，而不是把希望都押在某个“神奇绕过库”上。
- Playwright/Selenium 链路可分别叠加 [`atubodad/playwright_stealth`](https://github.com/atubodad/playwright_stealth)、[`ultrafunkamsterdam/undetected-chromedriver`](https://github.com/ultrafunkamsterdam/undetected-chromedriver) 或 [`kaliiiiiiiiii-vinyzu/patchright`](https://github.com/kaliiiiiiiiii-vinyzu/patchright)。
- 对只在请求层补洞的轻量场景，可试 [`venomous/cloudscraper`](https://github.com/venomous/cloudscraper)。

## 生态地图

- 框架层：负责流程治理与长期维护。
- 浏览器层：负责动态页面和交互执行。
- 提取层：负责把页面内容稳定转成正文或字段。
- 请求层：负责轻量抓取和网络底座。
- 对抗层：负责隐匿、伪装和提升成功率。

## 使用边界

- 浏览器自动化不是默认方案。只有在请求层无法稳定获取页面，或者必须执行交互时才应该引入。
- 反爬工具的有效期通常比框架短，必须配合监控、回退路径和灰度验证。
- 复杂系统的稳态架构通常是“框架层 + 请求/浏览器层 + 提取层 + 可选对抗层”，而不是单个仓库包打天下。
