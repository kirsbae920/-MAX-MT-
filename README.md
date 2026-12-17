# 聚财MAX-MT

Windows 桌面资料核对工具。任务、筛选结果、来源缓存和导出文件保存在本机。正式图标由原始 WEBP、PNG、ICO 与 SHA-256 清单锁定。

## 开始使用

1. 安装 Windows 10 或 11 与 Python 3.12 x64，完整解压源码。升级前关闭旧程序并备份整个 %USERPROFILE%\JuCaiV2，保留原目录。
2. 依次运行 install.bat 和 run.bat。启动入口为 phoenix_v2/main.py。设置页可配置外观、导入批次与比特浏览器。
3. 在任务筛选页选择文件或粘贴内容，导入新任务或追加。推荐 UTF-8 CSV，首行使用 name,phone,state,city,zipcode,age,gender,occupation,consent 等字段。只对已有依据的记录填 consent=yes。未确认的资料保留在本地，确认后才参与筛选。
4. 选择条件，空白表示不限。极速模式核对已有字段，深度模式可结合已同步的邮编库校验地区。参考数据不自动补写个人资产、年龄、职业或性别。
5. 选择导出范围与 Excel 或 CSV。默认显示结果、号码、姓名、地区、年龄、性别、职业、房产估值和总资产。勾选详细列可增加股票、现金、其他资产、邮编、来源、来源网址与备注。金额列按美元标示，导入前请自行统一币种。需要保留前导零时优先使用 Excel。

## 大文件操作

CSV、TSV、TXT、JSONL 按字节断点恢复。JSON 数组和 XLSX 等结构格式重新读取至已提交位置，大规模任务优先使用 CSV。旧 XLS 的内存开销受工作表影响。暂停后可继续，取消保留已提交批次。重启后点击断点续传，保持原文件及路径不变。跳过明细保存在 JuCaiV2/exports，弹窗最多预览 200 条。

后台按 5000 至 10000 条写入，宽记录可提前提交。SQLite 使用 WAL 与 NORMAL 同步，保留去重约束，大文件延后重建次级索引。任务监控每 500 毫秒刷新。结果以游标每页读取 200 条。Excel 大结果每百万条分表。预留数据库、原件副本、临时索引和导出空间。

## 构建与检查

~~~bat
py -3.12 -X utf8 verify_logo.py
py -3.12 -X utf8 -m unittest discover -s tests -v
py -3.12 scripts\benchmark_10m.py --rows 100000
build_windows_exe.bat
~~~

分发整个 dist\聚财MAX-MT 目录。详见 [Windows 验收](README_WINDOWS_部署.md)、[GitHub 发布](GITHUB_UPLOAD_GUIDE.md)、[实测记录](RELEASE_READINESS.md)、[数据源配置](PUBLIC_DATA_SOURCES_AND_CAPACITY.md) 和 [代码结构](REPOSITORY_STRUCTURE.md)。

## 数据保护

仅处理有权使用的资料。使用外部接口前核实查询权限、费用及保存期限。公开统计只代表相应群体。手动查询会向目标服务发送所填参数。数据库、导入副本、导出与本地配置可能含敏感内容，请限制访问并加密备份。TTL 控制缓存复用时间，不等于到期销毁。请勿将运行目录、密钥或客户资料推送至 GitHub。代码许可见 LICENSE，商标、图标及第三方数据按各自授权使用。
