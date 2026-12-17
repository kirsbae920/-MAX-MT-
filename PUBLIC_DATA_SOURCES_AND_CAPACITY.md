# 聚财MAX-MT 数据源

打开公开数据源页，选择来源，核对请求参数和地址，保存设置后测试或同步。公开来源默认开启，按需发起请求。界面提供缓存期限、入库量、同步时间、失败信息及离线检索。可在本地 JuCaiV2/config.json 配置 public_data.sources，勿用示例覆盖旧配置。.env.example 列出可用系统环境变量，程序不自动加载 .env。密钥优先取环境变量。

| 来源 | 参数和范围 |
| --- | --- |
| [SEC EDGAR](https://www.sec.gov/edgar/sec-api-documentation) | 用 CIK 分别读取申报和财务事实。设置包含真实联系邮箱的 User Agent |
| [Census ACS](https://www.census.gov/programs-surveys/acs/data/summary-file/getting-started.html) | 指定年份和州。无 Key 使用汇总文件，有 Key 可访问 API |
| [Data.gov](https://resources.data.gov/catalog-api/) | v4 目录以关键词检索。常规使用配置 DATA_GOV_API_KEY，测试额度有限 |
| [BLS](https://www.bls.gov/developers/api_faqs.htm) | 填写统计序列 ID 和起止年份，按服务额度使用 |
| [BEA](https://apps.bea.gov/) | 自配 Key 调用地区统计，无 Key 通过 FRED 读取 CAPCPI 加州人均收入序列 |
| [FRED](https://fred.stlouisfed.org/) | 按序列代码读取，默认 GDP |
| [纽约州企业登记](https://data.ny.gov/d/n9v6-gdp6) | 按企业名查登记数据。其他辖区可用 Data.gov 查目录，目录结果不代表企业已注册 |
| [zipcodes 3.0.1](https://pypi.org/project/zipcodes/) | 本地同步五位邮编或 *，含城市、州和区号。来源含 USPS ZIP Locale、UnitedStatesZipCodes.org、GeoNames，遵循上游许可及 CC BY 4.0 署名要求 |
| 已确认网页 | 从结果打开可用的来源网址，检查提取内容后确认入库。比特浏览器默认连接 http://127.0.0.1:54345，需本机已启动服务和有效窗口 |

外部数据按来源与归一化标识去重，保存 source_name、source_url、entity_key、raw_payload、updated_at、ttl_days、confidence。缓存未过期优先复用。遇限流按配置等待或重试，失败后检查日志与服务配额。应用内限速不能代替供应商账户的全局额度管理。

## 可选增强查询

Whitepages Pro 与通用插件默认关闭，独立于公开同步。确认有合法依据、服务合同与配额后再开启，配置 HTTPS 地址、X-Api-Key、超时、每分钟请求数、重试次数、批量上限及 TTL。手动确认后才查询。Whitepages 预设 https://api.whitepages.com 与 /v2/person、/v2/phone、/v2/property。接口按指定约定实现，实际字段及可用路径须先与账户文档核对。示例仅展示结构，使用时换为有权查询的参数。

~~~json
{"kind":"person","params":{"name":"Example Name"}}
~~~

通用插件使用相对 path 与 params 对象。外部返回的缺失值保持为空，冲突需人工复核。不要向不受信任的自定义地址提交密钥。
