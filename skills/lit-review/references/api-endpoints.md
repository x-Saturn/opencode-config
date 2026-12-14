# 文献检索 API 速查

调用以下 API 时,用 webfetch 的 **text 格式**获取原始 JSON/XML(不要用 markdown 格式,避免字段被渲染破坏)。

## 通用约定

- URL 参数必须 URL 编码:空格 → `+` 或 `%20`,引号 → `%22`,冒号 → `%3A`。
- `<email>` 替换为用户邮箱;没有邮箱可省略 `mailto` 参数,但会进入低优先级池。
- 遇到 429/限速时退避 5–30 秒后重试,不要硬刷。
- 所有返回的 DOI 一律再用 Crossref 单篇端点核验后才可引用。

## Crossref(DOI 元数据、检索、核验)

- 关键词检索:
  `GET https://api.crossref.org/works?query=<terms>&rows=20&select=DOI,title,author,container-title,published,volume,page,type,is-referenced-by-count&mailto=<email>`
  - 标题精确匹配:`query.bibliographic=<title>`
  - 年份过滤:`&filter=from-pub-date:2020-01-01,until-pub-date:2025-12-31`
- 单篇核验(引用前必做):
  `GET https://api.crossref.org/works/<DOI>`
  - 200 = DOI 存在;404 = 不存在,不得引用。
  - 响应中的 `reference` 字段含参考文献列表(部分出版商提供,可用于后向追踪)。
- 速率:加 `mailto` 后礼貌池 1–2 req/s 足够,不必更高。

## OpenAlex(全学科检索 + 摘要 + 引文)

- 检索:
  `GET https://api.openalex.org/works?search=<terms>&per-page=25&sort=relevance_score:desc&mailto=<email>`
  - 年份过滤:`&filter=from_publication_date:2020-01-01`
  - 摘要以倒排索引返回:`abstract_inverted_index`(按位置重建为文本)。
  - 作者机构:`authorships[].institutions`,可用于判断"大组/大实验室"。
  - 前向引用:`cited_by_api_url`;或按 ID 反查:`filter=cites:<OpenAlex_ID>`
- 速率:10 req/s,日上限 10 万;建议加 `mailto`。

## Semantic Scholar Graph API(引文追踪首选)

- 检索:
  `GET https://api.semanticscholar.org/graph/v1/paper/search?query=<terms>&fields=title,abstract,year,venue,authors,externalIds,citationCount,openAccessPdf&limit=20`
- 单篇:
  `GET https://api.semanticscholar.org/graph/v1/paper/DOI:<doi>?fields=title,abstract,year,venue,externalIds,citationCount,openAccessPdf`
- 前向引用(谁引了它):
  `GET https://api.semanticscholar.org/graph/v1/paper/DOI:<doi>/citations?fields=title,year,venue,externalIds,citationCount&limit=100`
- 后向引用(它引了谁):
  `GET https://api.semanticscholar.org/graph/v1/paper/DOI:<doi>/references?fields=title,year,venue,externalIds,citationCount&limit=100`
- 批量查询(最多 500 条):
  `POST https://api.semanticscholar.org/graph/v1/paper/batch?fields=title,year,venue,externalIds,citationCount` body:`{"ids": ["DOI:10.1103/...", "arXiv:2401.01234"]}`
- 速率:未认证 1 req/s、每 5 分钟 100 次;超限返回 429,必须退避。

## arXiv(预印本)

- 检索 API(Atom XML):
  `GET http://export.arxiv.org/api/query?search_query=all:<terms>&start=0&max_results=20`
  - 分类过滤:`search_query=cat:quant-ph`
  - 作者检索:`search_query=au:<name>`
- 全文 HTML(核实原文位置首选):
  `GET https://ar5iv.labs.arxiv.org/html/<arXivID>`(如 `https://ar5iv.labs.arxiv.org/html/2401.01234`)
- 摘要页:`https://arxiv.org/abs/<arXivID>`
- 速率:每 3 秒 1 次请求。

## Unpaywall(DOI → 开放获取全文)

- `GET https://api.unpaywall.org/v2/<DOI>?email=<email>`
- 取 `best_oa_location.url_for_pdf` 或 `best_oa_location.url`。
- 速率:1 req/s,日上限 10 万。

## 出版商页面(全文核实,可能被反爬/付费墙拦截)

- APS:`journals.aps.org/prl/abstract/10.1103/...`
- Nature 系列:`nature.com/articles/<id>`(Nat Commun 为 `nature.com/articles/s41467-...`)
- Optica:`opg.optica.org/oe/fulltext.cfm?uri=oe-...`
- AIP:`pubs.aip.org/aip/pop/...`
- 被 Cloudflare/登录墙挡住 → 用 Unpaywall 找 OA 版本 → 仍不可得则证据降为 T3,并在报告"局限"节如实说明。

## DOI 常见前缀速查(仅供参考,引用前一律 Crossref 核验)

- Physical Review 系列:`10.1103/...`
- Nature 系列:`10.1038/...`(Nat Commun `10.1038/s41467-...`,Nat Phys `10.1038/s41567-...`,Nat Photon `10.1038/s41566-...`)
- AIP(POP 等):`10.1063/...`
- Optica(OE、Optica 等):`10.1364/...`

引用链接统一写成 `https://doi.org/<DOI>`。
