# 115 基于大模型的自然语言数据查询与可视化系统-设计展示

> **代码有偿获取 可接受定制 微信联系方式: csbysj2020 或 ACE2487，备注(BS)**

> **完整源码与全套文档 · 在线自助获取 >>> [https://mbd.pub/o/bread/YZaXk5ZwaQ==](https://mbd.pub/o/bread/YZaXk5ZwaQ==)**

> **成品页（功能介绍 / 更多选题）>>> [https://bishe.suilang.net/products/text2sql-workbench](https://bishe.suilang.net/products/text2sql-workbench)**

> ![](./qrcode2.jpg)

> ![](./qrcode.jpg)

## 视频

> **点击查看 >>> [https://www.bilibili.com/video/BV1SikozAE6J/](https://www.bilibili.com/video/BV1SikozAE6J/)**

## 项目简介

2026 热门的「大模型 + Text2SQL + 数据分析」方向，Django 4.2 + SQLite 真系统。用户用中文提问，系统经智谱 GLM-4-Flash（OpenAI 兼容，可换任意服务）生成 SQL，通过单语句/只读 SELECT/危险关键字黑名单/表白名单/强制 LIMIT 的安全闸门后，在真实 F1 赛事数据库上执行并返回表格与服务端静态 SVG 图表；无 key 时自动降级规则模板，结果仍来自真实数据库。数据由 Jolpica/Ergast 开放 API 真实抓取，覆盖 2018—2025 共 8 赛季、173 分站、43 车手、16 车队、31 赛道、3458 条完赛成绩、3455 条排位记录，附逐条请求日志。三级角色（只读访客/分析员/管理员）视图层鉴权，越权 403 并写审计；查询历史、收藏查询、用户、示例问题与表说明均有真 CRUD，评测模块统计执行准确率与注入拦截率。127 条演示查询与 5 条收藏由脚本经真实 HTTP 接口集中提交，不直接写库、非伪造。

针对业务人员难以直接使用 SQL 查询数据库的问题，设计并实现了一套基于大语言模型的自然语言数据查询系统。

系统以 Jolpica/Ergast F1 开放 API 抓取的真实赛事数据为业务底库，采用 Django 4.2 与 SQLite 构建九张业务表，用户以中文提问，系统经智谱 GLM-4-Flash（OpenAI 兼容接口）生成 SQL，再通过单语句、只读 SELECT、表白名单、危险关键字与强制 LIMIT 组成的安全闸门，最后在真实数据库执行并返回表格与服务端静态 SVG 图表。

在无大模型 key 时系统自动降级到规则模板，结果仍来自真实数据库。

本仓库为**设计展示**：包含项目说明、技术架构、实验结果与运行截图；完整源码、任务书、开题报告、毕业论文与使用说明可通过上方链接自助获取，成品页可查看更多选题，也可联系微信咨询定制。

## 功能特性

1. 大模型 Text2SQL：中文提问 → GLM-4-Flash 生成 SQL，失败/无 key 自动降级规则模板，不编造结果

2. SQL 安全闸门：sqlparse 单语句、只读 SELECT、危险关键字黑名单、表白名单、强制 LIMIT、禁止注释

3. 真实多表业务库：F1 九张业务表，2018—2025 共 8 赛季、173 分站、3458 条成绩，逐条请求日志可回查

4. 结果可视化：服务端静态 SVG 柱图/折线，整页截图不空白

5. 三级角色：访客只读、分析员提问+收藏、管理员管用户/示例/表说明/审计/评测，越权 403 留痕

6. 真 CRUD：查询历史删除、收藏增删改与重跑、用户角色变更、示例问题与表说明维护

7. 全链路审计：登录、提问、SQL 执行、收藏、用户变更全部记录时间/IP/详情

8. 评测模块：10 条自然语言→SQL 用例执行准确率 + 5 条注入攻击拦截率

9. 真实 HTTP 播种：127 条查询与 5 条收藏经真实接口提交，集中时段产生，不直接写库

10. 自动化测试：Django TestCase 覆盖安全闸门、规则 SQL、角色权限与真实数据入库

## 技术架构

| 项目 | 说明 |
| --- | --- |
| 编程语言 | Python 3.8+ |
| 后端框架 | Django 4.2.17 + SQLite（可切 MySQL） |
| 大模型 | 智谱 GLM-4-Flash（OpenAI 兼容，可选，无 key 自动降级） |
| 数据 | Jolpica/Ergast F1 API：2018—2025，8 赛季 / 173 分站 / 3458 成绩 |
| 端口 | http://127.0.0.1:8913 |
| 演示账号 | viewer / analyst / admin，口令均为 123456 |

## 目录结构

以下为完整交付版的结构（本仓库仅作设计展示）：

```
text2sql-workbench/
├── 任务书/
│   └── 毕业设计任务书.docx
├── 开题报告/
│   └── 毕业设计开题报告.docx
├── 数据/
│   ├── raw/
│   │   ├── circuits.json
│   │   ├── collection_log.json
│   │   ├── constructor_standings.json
│   │   ├── constructors.json
│   │   ├── driver_standings.json
│   │   ├── drivers.json
│   │   ├── qualifying.json
│   │   ├── races.json
│   │   ├── results.json
│   │   ├── seasons.json
│   │   └── stats.json
│   └── seed_log.json
├── 最终论文/
│   └── 基于大模型的自然语言数据查询与可视化系统设计与实现.docx
├── 源码/
│   ├── data/
│   │   └── f1nlq.sqlite3
│   ├── f1sql/
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── nlq/
│   │   ├── management/
│   │   ├── migrations/
│   │   ├── auth.py
│   │   ├── context_processors.py
│   │   ├── engine.py
│   │   ├── models.py
│   │   └── views.py
│   ├── static/
│   │   ├── app.js
│   │   └── style.css
│   ├── templates/
│   │   ├── 403.html
│   │   └── …
│   └── …
└── …
```

## 数据与实验结论

- 系统实现访客、分析员、管理员三级视图层鉴权、全链路操作审计与 Text2SQL 评测模块。
- 实测数据集覆盖 2018—2025 赛季共 173 个分站、43 名车手、3458 条完赛成绩与 3455 条排位记录，演示查询 127 条。
- 大模型 Text2SQL：中文提问 → GLM-4-Flash 生成 SQL，失败/无 key 自动降级规则模板，不编造结果
- 真实多表业务库：F1 九张业务表，2018—2025 共 8 赛季、173 分站、3458 条成绩，逐条请求日志可回查

## 交付内容

1. 完整 Django 源码（Text2SQL 引擎、安全闸门、角色审计、评测与测试）
2. SQLite 库（8 赛季真实 F1 数据 + 应用表）
3. 任务书与开题报告（Word）
4. 毕业论文（Word 七章制 + 配图）
5. 系统使用与二次开发说明（Word + md）
6. 20 张截图 + 封面 + 演示视频

## 常见问题

**大模型 key 从哪来？**

系统优先读取环境变量 LLM_API_KEY，其次读取源码目录下的本地密钥文件（该文件不随交付包发布），默认接智谱 GLM-4-Flash（免费模型）。没有 key 时自动降级规则模板，所有演示功能仍可用，结果依然出自真实数据库。

**数据是真的吗？**

是。tools/抓取_115F1.py 通过 Jolpica/Ergast 开放 API 真实抓取 2018—2025 共 8 个赛季、173 个分站、3458 条完赛成绩、3455 条排位记录，每个请求的 URL/状态码/字节/条数写在 数据/raw/collection_log.json，统计在 stats.json。没有随机或编造数据。

**怎么防止模型乱写 SQL？**

生成后的 SQL 必须经过独立安全闸门：sqlparse 解析为单语句、首 token 为 SELECT/WITH、禁止写操作关键字与注释、FROM/JOIN 表名逐一比对白名单、无 LIMIT 强制追加。收藏查询在保存和重跑时再次校验，注入样本可在评测页一键验证。

**生成的 SQL 结果可信吗？**

结果全部来自真实 SQLite 执行，不预置答案。大模型若生成非法 SQL 会被拦截并降级规则模板，页面如实标注引擎为 llm/rule，绝不把降级冒充模型成功。

**演示数据会不会冒充真实数据？**

不会。F1 赛事数据是公开 API 真实采集；查询日志与收藏是演示数据，由脚本经真实 HTTP 接口集中提交（127 条查询、5 条收藏），不直接写库、非伪造，页面数据说明与论文均分开标注。

**能直接跑起来吗？**

可以。cd 源码 && pip install -r requirements.txt && python3 manage.py migrate && python3 manage.py ingest_f1 && python3 manage.py runserver 0.0.0.0:8913，打开 http://127.0.0.1:8913；演示账号 viewer / analyst / admin，口令均为 123456。SQLite 免装 MySQL。

## 截图

![](./01.png)
![](./02.png)
![](./03.png)
![](./04.png)
![](./05.png)
![](./06.png)
![](./07.png)
![](./08.png)
![](./09.png)
![](./10.png)
![](./11.png)
![](./12.png)
![](./13.png)
![](./14.png)
![](./15.png)
![](./16.png)
![](./17.png)
![](./18.png)
![](./19.png)
![](./20.png)
