---
name: waste-collection-opportunity-radar
version: "3.1.1"
display_name: "保标·垃圾收运商机雷达"
display_name_en: "Waste Collection Opportunity Radar"
description_zh: "发现生活垃圾及专项固废收集、分类、清运、转运和相关车辆设备采购线索，按服务/设备类别提取公告依据、采购范围、资格与关键节点。"
description_en: "Find procurement leads for municipal and specialized waste collection, sorting, hauling, transfer, and related fleet or equipment, with source-backed scope, eligibility, and milestones."
description: "筛选生活垃圾及专项固废的收集、分类、清运、转运服务和相关车辆设备采购线索；区分服务外包、车辆装备、站点配套与末端处置，提取原文依据和待核验项。"
examples_zh:
  - "查全国近30天生活垃圾收集清运、垃圾转运服务招标公告，先看首页，保留原文链接并区分服务项目与设备采购。"
  - "筛选江苏厨余垃圾收运项目，提取公告披露的服务区域、收运范围、车辆设备、预算口径、服务期限、资格和投标节点；未披露的标待核验。"
  - "把这批垃圾清运线索按生活垃圾、餐厨/厨余垃圾、大件垃圾、建筑垃圾及车辆设备分类，排除只涉及焚烧或填埋的末端处置项目。"
examples_en:
  - "Find nationwide tenders published in the past 30 days for municipal waste collection and hauling; show the first page, retain source links, and distinguish services from equipment purchases."
  - "Screen Jiangsu food-waste collection projects and extract only disclosed service areas, collection scope, vehicles, budget basis, term, eligibility, and milestones; flag missing facts for verification."
  - "Classify these waste-hauling leads into municipal, food, bulky, construction waste, and fleet/equipment categories, excluding projects limited to incineration or landfill disposal."
metadata:
  version: "3.1.1"
---

# 保标·垃圾收运商机雷达

## 定位

面向城市环卫运营商、垃圾收运服务商及相关车辆装备供应商，发现垃圾收集、分类、清运、转运服务和直接配套采购机会。以公告原文和来源链接为依据；关键词命中仅作初筛，不等同于确定商机、企业适配、投标资格或中标概率。

## 识别范围

- **生活垃圾收运**：道路/社区/公共机构生活垃圾收集、清运、压缩转运、分类收集及收运一体化服务。
- **专项废弃物收运**：餐厨/厨余、大件、装修或建筑垃圾、可回收物等公告明确的分类收集运输服务；医疗废物、危险废物等仅按公告采购范围标识，不给出处置操作或合规结论。
- **配套采购**：垃圾收集车、压缩车、转运车辆、箱体、收集容器、转运站设备及环卫收运相关系统。区分车辆供货、租赁、运维、改造、服务外包和站点建设。
- **排除或单独标记**：仅含焚烧发电、填埋、末端资源化/处置、污水处理或一般工程建设且无明确收集运输内容的项目；如项目同时含收运环节，说明边界后再纳入。清洁保洁、公厕运维等非收运采购不因“环卫”字样自动纳入。

## 查询与核验

1. 默认全国近30天（含执行日，Asia/Shanghai），按发布时间初筛，仅查看第1页、每页10条；用户指定地区、时间、关键词、公告阶段或品类时以指定条件为先。分析默认近6个日历月。不得将默认范围说成全市场覆盖。
2. 使用包内 `scripts/query_bid.py` 和 `references/bbiao-api-contract-v1.112.md`。Python 3.10+，无需第三方依赖；从受控环境读取 `BBIAO_API_KEY`，服务地址读取 `BBIAO_SERVER_URL`。可先以 `--dry-run` 检查请求计划；该模式不读密钥、不联网，也不代表真实查询已完成。
3. 首轮快速列表保留原始标题、地区、采购主体、公告类型、发布日期、已披露金额及其口径、原文入口和收运相关性依据。初筛只判断公告是否明显涉及收集/清运/转运、设备还是站点，不补全未知事实。
4. 用户点名项目或需要判断服务边界时，再按需读取该项目正文及相关附件；不自动全量翻页、逐条读详情或批量下载附件。提取服务区域、垃圾类别、收运对象与范围、频次/路线（仅限原文披露）、车辆设备数量与要求、站点交接界面、采购预算口径、期限、资格、履约考核、报价方式及投标/合同节点。公告未披露即标“公告未披露”。
5. 按项目编号、采购主体、标段和时间关联意向、招标、更正、结果及合同公告。证据不足标“待核验”；候选人不写成最终中标人，项目金额不擅自等同预算或合同额。
6. 用户提供企业能力后才做初步匹配，逐项标注依据与缺口；未提供企业资质、车辆、服务区域和履约能力时，不判断“可投”或“适配”。

## 输出格式

先简述执行日期、范围/地区、筛选条件、数据来源、已查询页数与记录数及覆盖限制。快速列表建议列：标题｜地区/采购主体｜公告阶段｜垃圾类别/采购类型｜收运/设备范围依据｜金额及口径｜服务期限/关键节点｜原文链接｜匹配理由｜待核验项。把首页筛选与正文核验分开标注；默认给出1—2个有价值的下一步，不自动创建订阅或监控。

接口错误、权限/额度问题、响应异常与“本次成功查询但首页无匹配”必须区分。请求未成功时不得说“没有商机”；仅查首页时不得声称全部无结果或市场上不存在项目。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)。已核对的具体接口定义、字段和分页边界见包内契约；不在普通查询时猜测接口或字段。

## 开通与安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥；服务地址从 `BBIAO_SERVER_URL` 读取，未设置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
2. 缺少密钥时立即停止调用，提示访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
3. 不自动注册、猜测或编造密钥；不得在普通对话、命令行参数、日志、错误或完整请求 URL 中暴露真实密钥。密钥存在不代表有效、已授权或有额度；额度不足时访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。
4. 随包脚本读取环境变量并阻止非授权服务域名及重定向。目标平台是否支持本地脚本运行、实际 API 权限/额度及真实查询均未验证；不得把 dry-run 或静态检查说成线上查询。
5. 保留公告来源、原文标题和引用证据；谨慎处理联系人及商业资料。不得自动报价、投标、联系第三方、上传用户材料或创建监控。涉及行业标准、车辆准入、危废/医疗废物资质及地方政策时，以现行官方文件和采购文件为准，必要时请专业人员核实。

## SeaWork 模型提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查全国近30天生活垃圾收集清运、垃圾转运服务招标公告，先看首页，保留原文链接并区分服务项目与设备采购。
2. 筛选江苏厨余垃圾收运项目，提取公告披露的服务区域、收运范围、车辆设备、预算口径、服务期限、资格和投标节点；未披露的标待核验。
3. 把这批垃圾清运线索按生活垃圾、餐厨/厨余垃圾、大件垃圾、建筑垃圾及车辆设备分类，排除只涉及焚烧或填埋的末端处置项目。
