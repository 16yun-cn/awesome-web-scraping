---
layout: default
title: 按类型分组的项目导览
nav_order: 3
permalink: /projects-by-type/
---

# 按类型分组的项目导览

本页采用“**类型主分组 + 语言辅助标签**”组织，适合先按能力层定位，再在同类内按语言生态筛选。

## 采集框架

这一层负责抓取流程编排、任务组织、重试、扩展点和工程化落地，适合先定骨架再往下组合请求、浏览器和解析能力。

### Python

- **`binux/pyspider`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 Python；辅助标签：crawler、scraping-framework；复杂度 中；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/binux/pyspider)
- **`scrapegraphai/scrapegraph-ai`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 Python；辅助标签：llm-assisted、scraping-framework；复杂度 中；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/scrapegraphai/scrapegraph-ai)
- **`scrapy/scrapy`**：Python 生产级抓取框架；亮点是插件生态成熟，适合构建稳定采集骨架；语言标签为 Python；辅助标签：crawler、scraping-framework；复杂度 高；适合 长期维护的多站点抓取系统、队列化任务与结构化输出。[项目链接](https://github.com/scrapy/scrapy)
- **`unclecode/crawl4ai`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 Python；辅助标签：crawler、llm-friendly；复杂度 高；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/unclecode/crawl4ai)

### JavaScript

- **`apify/crawlee`**：Node.js 生产级抓取框架；亮点是框架化程度高，适合任务编排和平台化扩展；语言标签为 JavaScript；辅助标签：crawler、scraping-framework；复杂度 高；适合 JavaScript 团队的长期采集系统、浏览器与请求混合抓取。[项目链接](https://github.com/apify/crawlee)

### Go

- **`gocolly/colly`**：Go 轻量高性能采集框架；亮点是性能好、模型直接、部署简单；语言标签为 Go；辅助标签：crawler、scraping-framework；复杂度 中；适合 Go 团队的高并发静态站抓取与管道式采集。[项目链接](https://github.com/gocolly/colly)
- **`puerkitobio/fetchbot`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 Go；辅助标签：crawler、scraping-framework；复杂度 低；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/puerkitobio/fetchbot)
- **`puerkitobio/gocrawl`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 Go；辅助标签：crawler、scraping-framework；复杂度 低；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/puerkitobio/gocrawl)

### 语言未标注

- **`alirezamika/autoscraper`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 语言未标注；辅助标签：automatic-extraction、python；复杂度 低；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/alirezamika/autoscraper)
- **`boris-code/feapder`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 语言未标注；辅助标签：crawler、python、scraping-framework；复杂度 中；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/boris-code/feapder)
- **`firecrawl/firecrawl`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 语言未标注；辅助标签：api-driven、crawler；复杂度 高；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/firecrawl/firecrawl)
- **`friendsofphp/goutte`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 语言未标注；辅助标签：php、scraping-framework；复杂度 低；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/friendsofphp/goutte)
- **`howie6879/ruia`**：用于搭建完整采集流程的抓取框架；亮点是适合把抓取从脚本提升到工程化流程，便于扩展和长期维护；语言标签为 语言未标注；辅助标签：async、python、scraping-framework；复杂度 中；适合 长期维护的多站点抓取、任务调度、数据管道和团队级采集工程。[项目链接](https://github.com/howie6879/ruia)

## 浏览器自动化

这一层解决动态页面、登录态、多步骤交互和像用户一样操作页面的问题，通常是复杂站点的执行层。

### Python

- **`browser-use/browser-use`**：Agent 化浏览器执行框架；亮点是适合 Agent 工作流和复杂交互任务；语言标签为 Python；辅助标签：browser-agent、web-automation；复杂度 高；适合 让模型驱动浏览器完成多步骤任务或探索式抓取。[项目链接](https://github.com/browser-use/browser-use)
- **`browserbase/stagehand-python`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 Python；辅助标签：browser-agent、playwright；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/browserbase/stagehand-python)
- **`g1879/drissionpage`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 Python；辅助标签：browser-control、web-automation；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/g1879/drissionpage)
- **`pyppeteer/pyppeteer`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 Python；辅助标签：headless-browser、puppeteer；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/pyppeteer/pyppeteer)
- **`seleniumbase/seleniumbase`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 Python；辅助标签：selenium、test-automation；复杂度 高；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/seleniumbase/seleniumbase)
- **`skyvern-ai/skyvern`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 Python；辅助标签：browser-agent、workflow-automation；复杂度 高；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/skyvern-ai/skyvern)

### JavaScript

- **`berstend/puppeteer-extra`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：browser-plugin、puppeteer；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/berstend/puppeteer-extra)
- **`browserbase/mcp-server-browserbase`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：browser-mcp、remote-browser；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/browserbase/mcp-server-browserbase)
- **`browserbase/open-operator`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：browser-agent、web-automation；复杂度 低；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/browserbase/open-operator)
- **`browserbase/stagehand`**：LLM 驱动浏览器自动化层；亮点是对自然语言驱动网页操作更友好；语言标签为 JavaScript；辅助标签：browser-agent、playwright；复杂度 高；适合 自然语言控制网页操作、Agent 任务执行。[项目链接](https://github.com/browserbase/stagehand)
- **`browsermcp/mcp`**：MCP 风格浏览器控制桥接；亮点是便于把浏览器能力接入 MCP 或 Agent 工具链；语言标签为 JavaScript；辅助标签：browser-automation、browser-mcp；复杂度 低；适合 把浏览器能力暴露给 Agent 或外部编排系统。[项目链接](https://github.com/browsermcp/mcp)
- **`casperjs/casperjs`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：headless-browser、scriptable-browser；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/casperjs/casperjs)
- **`hyperbrowserai/hyperagent`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：browser-agent、web-automation；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/hyperbrowserai/hyperagent)
- **`microsoft/playwright`**：现代浏览器自动化基座；亮点是跨浏览器能力完整，适合作为现代执行层基座；语言标签为 JavaScript；辅助标签：browser-testing、playwright；复杂度 高；适合 动态页面抓取、登录流程、回放脚本、回归验证。[项目链接](https://github.com/microsoft/playwright)
- **`puppeteer/puppeteer`**：Chromium 自动化基座；亮点是Chrome 生态成熟，接入速度快；语言标签为 JavaScript；辅助标签：headless-browser、puppeteer；复杂度 高；适合 以 Chrome/Chromium 为主的抓取与页面脚本自动化。[项目链接](https://github.com/puppeteer/puppeteer)
- **`seleniumhq/selenium`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：browser-automation、selenium、webdriver；复杂度 高；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/seleniumhq/selenium)
- **`steel-dev/steel-browser`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 JavaScript；辅助标签：cloud-browser、remote-browser；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/steel-dev/steel-browser)

### 语言未标注

- **`ariya/phantomjs`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 语言未标注；辅助标签：headless-browser、page-rendering、scriptable-browser；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/ariya/phantomjs)
- **`mherrmann/selenium-python-helium`**：用于动态页面与交互流程的浏览器执行工具；亮点是能处理请求层拿不到的动态页面和交互逻辑；语言标签为 语言未标注；辅助标签：python、selenium、web-automation；复杂度 中；适合 JavaScript 渲染页面、登录态站点、复杂表单、多步骤交互和拟人化流程。[项目链接](https://github.com/mherrmann/selenium-python-helium)

## 解析与提取

这一层把已经拿到的 HTML、DOM 或正文内容稳定转成字段、正文和结构化数据，是抓取链路里的提取层。

### Python

- **`adbar/trafilatura`**：正文提取与文本清洗工具；亮点是更偏内容抽取和去噪，不只是 DOM 查询；语言标签为 Python；辅助标签：content-extraction、text-extraction；复杂度 中；适合 新闻、文章、博客正文抽取与去噪。[项目链接](https://github.com/adbar/trafilatura)
- **`d4vinci/scrapling`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：html-parsing、selectors；复杂度 中；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/d4vinci/scrapling)
- **`html5lib/html5lib-python`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：html-parsing、standards-parser；复杂度 中；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/html5lib/html5lib-python)
- **`lxml/lxml`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：html-parsing、xml-parsing；复杂度 中；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/lxml/lxml)
- **`martinblech/xmltodict`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：xml、xml-conversion；复杂度 低；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/martinblech/xmltodict)
- **`rushter/selectolax`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：css-selectors、html-parsing；复杂度 中；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/rushter/selectolax)
- **`scrapy/parsel`**：用于正文、DOM 或结构化字段提取的解析工具；亮点是专注把页面内容稳定转成正文、字段或结构化数据；语言标签为 Python；辅助标签：selectors、structured-extraction；复杂度 中；适合 已获取页面后做正文抽取、DOM 查询、XML 解析和字段结构化。[项目链接](https://github.com/scrapy/parsel)

### JavaScript

- **`cheeriojs/cheerio`**：Node.js 轻量 DOM 解析器；亮点是jQuery 风格 API，上手快，适合 Node.js 侧解析；语言标签为 JavaScript；辅助标签：dom-parsing、html-parsing、selectors；复杂度 中；适合 静态 HTML 解析、选择器提取、前端团队快速抓取。[项目链接](https://github.com/cheeriojs/cheerio)
- **`jsdom/jsdom`**：Node.js DOM/浏览器环境模拟；亮点是在解析层补足 DOM 和浏览器 API 语义；语言标签为 JavaScript；辅助标签：dom-implementation、html-parsing；复杂度 高；适合 需要 DOM API 的解析、半浏览器化脚本执行。[项目链接](https://github.com/jsdom/jsdom)

## HTTP 客户端

这一层负责请求发送、连接管理、协议细节和会话能力，适合做轻量抓取和上层框架的网络底座。

### Python

- **`aio-libs/aiohttp`**：异步 HTTP 与服务端网络基座；亮点是异步能力强，适合高并发和深度定制；语言标签为 Python；辅助标签：async、http-client；复杂度 高；适合 高并发请求抓取、异步任务系统、自建协议控制。[项目链接](https://github.com/aio-libs/aiohttp)
- **`encode/httpx`**：现代 Python HTTP 客户端；亮点是同步/异步接口统一，适合做请求底座；语言标签为 Python；辅助标签：http-client、sync-async；复杂度 中；适合 接口采集、轻量抓取、自定义请求中间层。[项目链接](https://github.com/encode/httpx)
- **`lexiforest/curl_cffi`**：用于自定义请求链路与会话管理的 HTTP 工具；亮点是控制权高，适合做请求底座或轻量采集脚本；语言标签为 Python；辅助标签：curl、http-client；复杂度 中；适合 接口采集、静态页面请求、自定义网络层和轻量数据拉取脚本。[项目链接](https://github.com/lexiforest/curl_cffi)
- **`psf/requests`**：经典 Python HTTP 客户端；亮点是心智负担低，文档和案例都很丰富；语言标签为 Python；辅助标签：http-client、sync-http；复杂度 中；适合 轻量接口采集、脚本式抓取、快速原型。[项目链接](https://github.com/psf/requests)
- **`spyoungtech/grequests`**：用于自定义请求链路与会话管理的 HTTP 工具；亮点是控制权高，适合做请求底座或轻量采集脚本；语言标签为 Python；辅助标签：async、http-client；复杂度 低；适合 接口采集、静态页面请求、自定义网络层和轻量数据拉取脚本。[项目链接](https://github.com/spyoungtech/grequests)
- **`twisted/treq`**：用于自定义请求链路与会话管理的 HTTP 工具；亮点是控制权高，适合做请求底座或轻量采集脚本；语言标签为 Python；辅助标签：http-client、twisted；复杂度 中；适合 接口采集、静态页面请求、自定义网络层和轻量数据拉取脚本。[项目链接](https://github.com/twisted/treq)
- **`urllib3/urllib3`**：用于自定义请求链路与会话管理的 HTTP 工具；亮点是控制权高，适合做请求底座或轻量采集脚本；语言标签为 Python；辅助标签：http-client、transport；复杂度 中；适合 接口采集、静态页面请求、自定义网络层和轻量数据拉取脚本。[项目链接](https://github.com/urllib3/urllib3)

## 反爬与代理

这一层不宜单独承担主流程，更适合作为浏览器层或请求层的增强件，用来补隐匿、伪装和抗检测能力。

### Python

- **`atubodad/playwright_stealth`**：Playwright 隐匿增强插件；亮点是接入直接，适合作为 Playwright 增强件；语言标签为 Python；辅助标签：fingerprint-evasion、playwright、stealth；复杂度 低；适合 给 Playwright 链路补浏览器隐匿与规避检测能力。[项目链接](https://github.com/atubodad/playwright_stealth)
- **`fake-useragent/fake-useragent`**：用于补隐匿、伪装与规避检测的增强组件；亮点是适合作为既有采集链路的增强层，而不是独立主框架；语言标签为 Python；辅助标签：anti-detection、user-agent；复杂度 中；适合 目标站存在指纹识别、频控、浏览器检测或需要更隐匿的访问链路。[项目链接](https://github.com/fake-useragent/fake-useragent)
- **`venomous/cloudscraper`**：Cloudflare 场景增强请求层；亮点是适合在请求层做轻量补洞；语言标签为 Python；辅助标签：anti-bot、cloudflare-bypass；复杂度 低；适合 Cloudflare 防护较轻的网站请求补强。[项目链接](https://github.com/venomous/cloudscraper)

### JavaScript

- **`kaliiiiiiiiii-vinyzu/patchright`**：用于补隐匿、伪装与规避检测的增强组件；亮点是适合作为既有采集链路的增强层，而不是独立主框架；语言标签为 JavaScript；辅助标签：browser-patching、stealth；复杂度 中；适合 目标站存在指纹识别、频控、浏览器检测或需要更隐匿的访问链路。[项目链接](https://github.com/kaliiiiiiiiii-vinyzu/patchright)

### 语言未标注

- **`daijro/camoufox`**：用于补隐匿、伪装与规避检测的增强组件；亮点是适合作为既有采集链路的增强层，而不是独立主框架；语言标签为 语言未标注；辅助标签：anti-detection、browser-fingerprint、stealth；复杂度 高；适合 目标站存在指纹识别、频控、浏览器检测或需要更隐匿的访问链路。[项目链接](https://github.com/daijro/camoufox)
- **`ultrafunkamsterdam/undetected-chromedriver`**：Chromedriver 隐匿增强方案；亮点是历史兼容案例多，社区认知度高；语言标签为 语言未标注；辅助标签：anti-detection、python、stealth；复杂度 低；适合 Selenium/Chromedriver 链路的反检测补强。[项目链接](https://github.com/ultrafunkamsterdam/undetected-chromedriver)
