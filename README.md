# hedongli-site-data

和动力报价网站的公开数据包，由私有同步流水线每小时更新（云端验证通过后启用）。

- `data/site-data.json`：网站热加载数据包（schemaVersion=1）
- `data/site-data.js`：同一批次的 JSONP 版本，回调 `window.__QUOTE_CLOUD_DATA__`

数据只包含当前展示所需的 SKU、库存、价格、变动、当日销售榜、筛选后的价格覆盖与精确商城键，不含账号、令牌、浏览器配置、原始查询记录或历史档案。
