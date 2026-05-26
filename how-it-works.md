# How It Works — 方法论

> 给"想看背后逻辑"的人。如果只想用，回 [README.md](README.md) 就够了。

---

## 这套 prompt 不是"AI 帮你写报告"

它是把 **3 个独立的方法论** 编织到一个 prompt 里：

### 1. 纪录片叙事（五层结构）

灵感来自把公司当**人物传记**而不是财务报表看。借鉴的 5 层模型：

| 层 | 回答的问题 | 容易塌的地方 |
|----|-----------|------------|
| 人物层 | 创始人有什么"不正常"的地方 | 写成 LinkedIn 履历 |
| 押注层 | 反共识的二阶判断在哪 | 把"看见趋势"当成押注 |
| 错误层 | 至少 1 次差点死的时刻 | **媒体倾向于把错误叙述成"传奇时刻"** |
| 飞轮层 | 不显眼的复利齿轮 | 只说"网络效应"四个字 |
| 时机层 | 借势 vs 造势 | 把运气包装成预见 |

**关键纪律**：错误层强制必填——找不到具体错误就明确标"无公开记录"。**没有错误层的成功叙事不可信**。

### 2. 投行 pitch deck 结构（去估值版）

灵感来自 [Anthropic Financial Services pitch-agent](https://github.com/anthropics/financial-services/tree/main/plugins/agent-plugins/pitch-agent) ——但去掉了 trading comps / DCF / football field 等估值章节。

**原因**：没有付费财务数据库（FactSet / Bloomberg / Capital IQ）的前提下，AI 自己算出来的估值倍数水分极大，反而误导。**留空比编数字更专业**。

保留的是：
- 公司速写（业务、产品、客户、关键运营指标）
- Bull / Bear case（结构化 + 可证伪）
- Risk matrix（隐式藏在 bear case 的 mitigant chip 里）
- Watch items（事件驱动型跟踪）

### 3. 散户友好的信息密度

每个字段都有字数上限：
- 五层 headline：≤45 字符
- 五层 facts：每条 30-60 字符
- Bull / Bear thesis 描述：≤180 字符
- Watch item 触发条件：精确数值 + 时间窗口

目标：**5 分钟扫读，就能形成一个公司的第一性认识**。

---

## 三个独有的设计锚点

### Bull / Bear 等权重视觉化

打开任何券商研究报告或散户工具，bull case 是默认呈现的，bear case 藏在小字 disclosures 里。

这套 prompt 强制 bull 5 条 + bear 5 条 + 独立强度可视化。**两边的视觉权重相等**。

强度评估口径：
- **High**：5 条 thesis 都有具体数据支撑（不是叙事）
- **Medium-High**：4 条有数据 + 1 条推断
- **Medium**：3 条有数据 + 2 条推断
- **Low**：依赖叙事多于事实

### 错误层 timeline 上的红点

传统财报披露不可视化"差点死的时刻"。这套 prompt 在时间线上用 **红色圆点 + 红色描边卡片**标出至暗时刻，让读者一眼看出公司历史的 **结构性脆弱性**。

每个错误事件强制包含：
- **代价是什么**（时间 / 资金 / 关键人物）
- **是否已偿还**（明确说"未偿还的部分"）

### "还没回答的问题"作为页面 footer

绝大多数财经媒体的潜在叙事是"我都知道"。这套 prompt 强制以 **5 个 open questions** 结尾，承认信息边界。

每个 open question 标准：
- 真问题（不是修辞性的）
- 60-120 字符
- 不暗示答案

---

## 为什么这个 prompt 写成这么长

**~17,000 tokens** 的 prompt 是有原因的：

1. **HTML 模板嵌入**——约 60% token 用于完整 HTML 模板（含 CSS 与所有 placeholder）。这保证 AI 输出的 HTML **视觉一致性 100%**——不同公司用同一套设计语言渲染
2. **内容 schema 详细**——约 25% 用于字段定义、字数限制、必填规则。AI 知道 KPI 必须 6 个、Bull 必须 5 条等
3. **调研方法显式化**——约 15% 用于信源优先级、必搜清单、调研完成标准。否则 AI 倾向于用 Wikipedia 一笔带过

**Tradeoff**：prompt 长 ↔ 输出预期质量高。这适合对最终页质量有要求的用户。

---

## 局限性

诚实清单：

1. **数据时效性**：AI 网络搜索结果可能滞后 1-3 周。最新季报刚发布时建议手工核对关键数字
2. **小众公司缺数据**：私募公司、非美/港/A 股的小公司，AI 搜出的财务数据可能很碎
3. **创始人引用准确性**：AI 可能引用错原话或误标日期。重要 quote 建议核对来源
4. **行业偏见**：AI 对科技、消费 行业更熟悉，对工业、基建、医药 等行业的分析可能更浅
5. **错误层依赖公开报道**：如果公司从未公开承认过任何错误（多数中国国企），错误层会被标"无公开记录"

---

## 演进路径

如果你对这套有想法，可以这样延伸：

- **添加多语言支持**：让 prompt 支持英文 / 日文输出
- **添加 sector-specific 调研指令**：比如生物医药要查 pipeline、银行要看 NIM
- **接入实时数据**：用 MCP / API 替代 web search 调研步骤，提升数据精度
- **多公司对比页**：让 AI 输出"Tesla vs BYD"并排对比 HTML
- **改用其他 design system**：颜色、字体、组件全部在 `<style>` 块内可改

---

## 致谢

- 五层结构方法论参考了多个长文 (Sequoia, a16z, Stratechery, 晚点 等)
- 投行 pitch 结构参考了 [Anthropic Financial Services pitch-agent](https://github.com/anthropics/financial-services/tree/main/plugins/agent-plugins/pitch-agent)
- HTML 视觉风格参考了 [motionsites.ai Jack portfolio](https://motionsites.ai/?prompt=3d-jack-portfolio-hero)
- 中文字体 [HarmonyOS Sans SC](https://developer.harmonyos.com/cn/docs/design/des-guides/font-0000001157868583)（华为开源）
- 英文字体 [Geist](https://vercel.com/font)（Vercel 开源）
