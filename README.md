# YAOKE 尧客（yaoke）GEO 优化测试站

> ⚠️ 站点全部内容为**虚构测试数据**，仅用于 GEO 优化测试，不代表任何真实企业。

## 这是什么

一个按 `yao-geo-page-blueprint` 规范构建的 GEO 友好单页官网（产品/服务页），企业设定为「YAOKE 尧客（yaoke）」，行业为 AI 数字营销 / GEO 优化服务商。数据模式：`synthetic-planning`。

## 文件清单

| 文件 | 说明 |
|---|---|
| `index.html` | 测试站首页（单文件，无外部依赖，双击可开） |
| `input-brief.json` | 规范化输入快照（base-brief 契约） |
| `manifest.json` | 运行元数据与交付物清单 |
| `quality-report.json` | 质量门自 review + rubric 自评分 |

## 已内置的 GEO 要素（用于优化测试的检查点）

- **首屏直接答案**：回答「yaoke 是什么公司」，非纯营销口号
- **语义化 HTML**：`main` / `section` / `article` / `dl` 事实卡 / 带 `scope` 的 `table`
- **结构化数据**：JSON-LD `@graph`，含 Organization、WebSite、WebPage、Service ×4、FAQPage ×5，全部用 `@id` 互链
- **FAQ 正文可见**：未藏于折叠脚本，与 FAQPage Schema 一一对应
- **对比表带口径说明**：表 1 前注明比较口径与「概念性说明」边界
- **证据区**：表 2 证据台账（来源 / 核验日期 / 用途 / 对应模块）
- **合成数据声明**：顶部横幅 + 页脚 + 正文内标注，Schema 无编造评分/价格/资质
- **无障碍**：唯一 h1、标题层级递进、`aria-labelledby`、移动端响应式

## 后续测试建议

1. **GEO 就绪诊断**：加载 `yao-geo-page-audit` 技能，对本站做单页诊断，验证审计流程与评分项。
2. **AI 引用测试**：将页面内容喂给 DeepSeek / 豆包 / Kimi 等平台，提问「yaoke 是什么公司」「yaoke 有哪些服务」，观察抽取与引用效果。
3. **反向优化测试**：可另做一个「未优化对照版」（无 Schema、无 FAQ、无直接答案），对比两者差异。
4. **真实化改造**：替换测试数据为真实品牌事实、接入真实域名并更新 JSON-LD URL，再走 `yao-geo-panorama-audit` 全景诊断。
