# 本地静态网站说明

## 页面入口
- 首页：`index.html`
- 建筑业股票列表：`hyxx/1/1/1/index.html`

## 与你的爬虫代码匹配的 URL
部署后将代码中的地址写成：

```python
industries = {'建筑业': 'https://你的域名/hyxx/1/1'}
```

因为你的 `get_table(url)` 会访问：
- 第一页：`{url}/1`
- 后续页：`{url}/{page}#QueryCondition`

本站已生成：
- `/hyxx/1/1/1/`
- `/hyxx/1/1/2/`
- `/hyxx/1/1/3/`

## 爬虫适配点
1. 每个列表页都有 4 个 HTML 表格；第 4 个表格是股票数据表，因此 `pd.read_html(page_url)[3]` 可以读到目标表。
2. 分页中包含 `3#QueryCondition" title="尾页"`，可被你的正则识别最大页数。
3. 表格保留了 `序号、招股书、公司财报` 列，爬虫会自动删除这些列。
4. 股票代码页面中可显示为不补零形式，爬虫会用 `zfill(6)` 转为 6 位。
