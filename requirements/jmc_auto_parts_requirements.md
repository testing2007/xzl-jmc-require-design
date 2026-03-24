# 江铃汽配外贸网站 (B2B/B2C) 需求与数据库结构分析

## 1. 项目背景与目标
- **业务**：面向外贸售卖江铃汽配，主营包含“拆车件 / 副厂件 / 原厂件”。
- **受众**：B2B海外经销商与B2C跨境终端用户，要求良好的移动端（Mobile）体验。
- **参考标杆**：`www.amayama.com`。
- **核心交互点**：支持通过 **VIN码**、**OE/OEM编号** 精确查询，并提供 **汽车爆炸图（零件分解图）** 供用户对照图纸直观选购。
- **底层架构**：基于开源电商引擎 **MedusaJS** 构建数据及 API 层，搭配现代前端框架（如 Next.js）构建 Storefront。

---

## 2. 数据库结构与目录设计 (基于 Medusa 原生模型映射)

MedusaJS 现有的产品分类体系 (`Type`, `Category`, `Collection`, `Tag`) 完全可以胜任汽配电商的诉求，我们需要做合理的业务映射，并重度依赖 `Metadata` (元数据) 扩展汽配专有属性。

### 2.1 产品分类映射策略（对 SEO 最优化）

| Medusa 实体 | 汽配业务映射 | 说明与示例 |
|---|---|---|
| **Type (产品属性/级别)** | **配件成色/品质** | `全新原厂 (Genuine)`、`副厂 (Aftermarket)`、`拆车件 (Used/Salvage)`。便于用户在搜索结果中按成色筛选、比价。 |
| **Collection (集合)** | **车型/车系集合** | `江铃顺达 (JMC Shunda)`、`宝典 (Baodian)`、`全顺 (Transit)`。配件通常极度依赖车型，Collection 作为“按车型馆”购物的顶级入口。 |
| **Category (分类)** | **车辆系统结构(层级)**| 采用多级嵌套结构：<br>1级: `发动机系统 (Engine)`, `底盘系统 (Chassis)`<br>2级: `气缸盖 (Cylinder Head)`, `制动器 (Brakes)`<br>完美的树状结构，生成的 URL 将极大提升 Google 收录效果。 |
| **Tag (标签)** | **灵活搜索维度** | 关键属性前缀标签：`OE:1C15-6090-AA`, `OEM:JMC-001`, `易损件`。Medusa 的 Tag 搜索极快，完美契合前端的 OE 编号精准搜索需求。 |

### 2.2 核心 Metadata (元数据) JSON 结构设计

为了实现“VIN适配”与“爆炸图功能”，必须在实体的 `metadata` 字典中注入自定义的 JSON 数据结构：

#### [Collection Metadata] - 处理 VIN 码与车型关联
当用户输入 VIN 码时，系统通过匹配 `vin_prefixes` 来确定用户是哪款车，从而锁定对应的 Collection。
```json
{
  "vin_prefixes": ["LSVNV", "LJNXXX"],
  "model_code": "JX1030",
  "year_range": "2018-2023",
  "engine_type": "2.8T_Diesel"
}
```

#### [Category Metadata] - 驱动汽车爆炸图交互
爆炸图一般以系统总成（即 Category）为单位。我们需要在 Category 中存储图纸地址和热区（Hotspot）与 Product 的映射关系。
```json
{
  "diagram_id": "diagram_jmc_shunda_engine_block",
  "diagram_image_url": "https://cdn.example.com/diagrams/engine_block.svg",
  "hotspot_mapping": {
    "hotspot_id_12": "prod_id_12345",  // 图纸上的 12 号零件对应系统中某个拆车件 ID
    "hotspot_id_15": "prod_id_67890"
  }
}
```

#### [Product Metadata] - 处理配件级兼容性与溯源
```json
{
  "oe_number": "1C15-6090-AA",             // 即使建了 Tag，这里也保留一份用于精准校验
  "replace_oe_numbers": ["1C15-6090-AB"],  // 适用替换的其他 OE 号
  "applicable_vins": ["LSVNV2182"],        // 特定仅限少量 VIN 适用的边界情况
  "part_condition": "Used - 90% New",      // 拆车件专属的工况描述
  "donor_vehicle": "2020 JMC Shunda 2.8T"  // 拆车件溯源：从哪辆车拆下来的
}
```

---

## 3. 核心前台交互与业务流设计

这是根据 Amayama 体验为您设计的用户购买全链路：

### 流程一：VIN 码精准找件 (The VIN Flow)
1. **输入**：用户在首页首屏大搜索框输入 17位 **VIN码**。
2. **解码**：前台调用自定义的 Medusa API。该 API 查库（比对 Collection 的 Metadata），解析出车型。
3. **过滤**：页面跳转进入该车型的 Collection 专属页面（“您的专属车型库”），此后用户浏览的**所有部件、分类和商品，全部默认增加了该 Collection 的筛选条件**，实现 100% 放心买，不买错。

### 流程二：通过 OE/OEM 编号直达 (The Part Number Flow)
1. **输入**：外贸B2B大客户通常直接在搜索框输入精确的 `1C15-6090-AA`。
2. **匹配**：Medusa 引擎通过 `Product Tag` 或 `Metadata` 精确检索。
3. **对比展示**：搜索结果平铺展示该配件的所有选项供用户比价：
   - 全新原厂件 ($120)
   - 品牌副厂件 ($60)
   - 优质拆车件 ($40) —— (利用 `Type` 区分)。

### 流程三：沉浸式爆炸图选购 (The Diagram Flow)
1. **导航**：用户依次进入 `江铃顺达` -> `发动机系统` -> `缸体`。
2. **图纸渲染**：前台读取当前 Category Metadata 中的 `diagram_image_url`，渲染交互式 SVG/高清图。
3. **联动点击**：图纸通常会标注序号（如 1、2、12）。用户点击/悬停图纸上的 `[12] 号活塞`（触发 hotspot）。
4. **弹窗/侧边**：界面侧栏或弹窗根据 `hotspot_mapping` 抓取对应产品，直接展示库存与价格，用户可直接一键加入购物车。

---

## 4. MedusaJS 定制开发工作量预估与盲点规避

Medusa虽然强大，但汽配行业的独特性要求我们在原生之上增加如下插件（Plugins / Service）：

1. **自定义 API 路由（VIN 解析器）**：
   - 需新增业务接口 `GET /store/vin-decode?vin=:vin_code`，返回精准车型匹配结果。
2. **后台可视化管理扩展（Admin UI Customization）**：
   - 必须开发一个“爆炸图数据绑定工具”整合进 Medusa Admin。运营人员上传 SVG 图纸后，需要一个直观的界面把图上的热区（序号）和库存库里的 Product 关联起来，手写 JSON 是非常容易出错的。
3. **搜索引擎选型（Search Engine）**：
   - Medusa 默认支持 Meilisearch 或 Algolia。考虑到汽配 SKU 动辄大几万到十几万，且含有大量破折号和字母数字组合的 OE 码（搜 `1C156090AA` 需要能匹配 `1C15-6090-AA`），需要对 Meilisearch 的分词器和断字规则做专项调优。
4. **运费模板的挑战**：
   - 汽配既有轻如垫片的物料，也有重如发动机总成的超大件。外贸跨国运费需要一套基于 Metadata (`weight`, `volume`) 深度的多维计算逻辑。

---

## 5. 下一步：UI/UX 规划

在需求和数据结构明确后，我们接下来将使用 **ui-ux-pro-max** 技能进行界面设计。重点关注如下：
- **移动端图纸体验**：如何在手机小屏幕上优雅地双指缩放查看爆炸图热区。
- **专业与信任感**：运用哪种色系（科技蓝、深灰黑？）建立外贸 B2B 买家对我们拆车件质量的信任感。
- **信息密度的平衡**：汽配数据参数极多，如何避免页面像早期 90 年代网站一样杂乱。
