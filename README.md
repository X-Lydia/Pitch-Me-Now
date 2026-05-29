# Pitch Me Now

> 一个 prompt，让 AI 帮你为任何上市公司生成一份**有 bull case、有 bear case、有错误层、有可证伪条件**的投资分析页面。

### 🔗 Live Demo · [pitch-me-now.vercel.app](https://pitch-me-now.vercel.app)

**每个公司输出两个互链的 HTML 页面**——点 Live 链接直接在浏览器渲染，点文件名查看源码：

| 公司 | Quick View（扫读型） | Full Memo（长文型）|
|------|----------------------|----------------------|
| Tesla | 🔗 [Live](https://pitch-me-now.vercel.app/examples/tesla.html) · [tesla.html](examples/tesla.html) | 🔗 [Live](https://pitch-me-now.vercel.app/examples/tesla-full.html) · [tesla-full.html](examples/tesla-full.html) |
| NVIDIA | 🔗 [Live](https://pitch-me-now.vercel.app/examples/nvidia.html) · [nvidia.html](examples/nvidia.html) | 🔗 [Live](https://pitch-me-now.vercel.app/examples/nvidia-full.html) · [nvidia-full.html](examples/nvidia-full.html) |
| 禾赛科技 | 🔗 [Live](https://pitch-me-now.vercel.app/examples/hesai.html) · [hesai.html](examples/hesai.html) | 🔗 [Live](https://pitch-me-now.vercel.app/examples/hesai-full.html) · [hesai-full.html](examples/hesai-full.html) |

或者下载 `.html` 文件**放在同一文件夹**，在浏览器里打开 Quick View，里面有"查看完整投资备忘录"按钮跳转到 Full Memo。

---

## 三步使用

1. **复制** [`pitch-me-now-prompt.md`](pitch-me-now-prompt.md) 全部内容
2. **粘贴**到 [Claude.ai](https://claude.ai) / [ChatGPT.com](https://chatgpt.com) / [Perplexity](https://perplexity.ai) —— 任何带网络搜索的 AI 都行
3. **追加一句**："请分析 [公司名]"，例如：
   - `请分析 Stripe`
   - `请分析 Databricks`
   - `请分析 BYD`
   - `请分析 商汤科技`

AI 会用 5-10 分钟调研 + 生成，输出 **两段** ```html``` 代码（每段前会标"文件 1/2"和"文件 2/2"）。**分别保存为 `{公司名}.html` 和 `{公司名}-full.html`**（例如 `anthropic.html` 和 `anthropic-full.html`），**放在同一文件夹**，双击 Quick View 打开。

**如果 AI 一次只输出了 Quick View**（被截断），追加一句 `继续 full memo`，AI 会给你第 2 个文件。

---

## 它会给你什么

每个公司的分析包含 **3 个 tab**：

### 公司故事（Story）
- **巨型时间线**：里程碑 / 至暗时刻 / 转向 三种事件类型，左右交替的纵向时间线
- **五层结构**（可滚动叠卡设计）：
  - **人物层** — 创始人的"不正常"在哪里
  - **押注层** — 反共识赌注的二阶判断
  - **错误层**（红色高亮）— 至少 5 次差点死的时刻
  - **飞轮层** — 不显眼的复利齿轮
  - **时机层** — 借势 vs 造势
- **Open Questions** — 5 个目前没答案的问题（不假装全知）

### 投资观点（Thesis）
- **公司速写** + **创始人 mental model 卡**（最近 12 个月的标志性原话）
- **5 条 Bull case**（结构化卡片：催化剂 vs 结构性 + 证据 chip + 可证伪条件）
- **5 条 Bear case**（带"缓释强度"chip：⚠ 部分缓释 / ⊗ 无缓释 / ✓ 有效缓释）
- **适合 / 不适合**对照表

### 关注事项（Watch）
- **6 个 watch item**，每个都有 Bull / Bear 双方向触发条件 + 下次检查时间

### Full Memo（长文版）独有
- **完整 3 年财务对照表**（Revenue / GM / NI / FCF / 关键 KPI）
- **公司速写 8 个子模块**（业务 / 产品 / 商业模式 / 客户 / 资本结构 / 时间线 / 创始人 mental model）
- **同业 Peer Set 表**（4-8 家可比公司财务对照）
- **Risk Matrix**（12 类风险 + Probability/Impact + Mitigant 缓释强度）
- **Recommendation 完整 prose**（含信息缺口 + 未解矛盾 + 下一步研究建议）

---

## 设计原则

不像市面上的 AI 分析报告，这套 prompt 的输出有 4 个独特锚点：

1. **Bull / Bear 等权重**——大多数 AI 分析只写 Bull，Bear 藏在小字里。这里两边等权重 + 可视化强度对比
2. **错误层强制存在**——找不到具体错误就明确标"无公开记录"，不允许美化
3. **每条 thesis 必须可证伪**——禁止"伟大的公司"这种空话，必须有具体的 X 阈值 + Y 时间窗口
4. **不做估值定价**——不给目标价、不算 EV/Revenue 倍数（无 MCP / 财务数据库前提下，倍数注水误导）

详细方法论：[how-it-works.md](how-it-works.md)

---

## FAQ

**Q：需要付费 AI 账号吗？**
A：建议 Claude.ai Pro 或 ChatGPT Plus（带网络搜索 + 长 context）。免费版可能因 token 限制截断输出。Perplexity Pro 也行。

**Q：能分析非上市公司吗？**
A：可以试，但数据缺口会很多——AI 会用 `[unverified]` 标注。私募公司适合用 Crunchbase / The Information 等信源做补充。

**Q：能用英文输出吗？**
A：可以，告诉 AI："Generate the output in English"。但模板里的中文标签（如"五层结构"）需要手动改。

**Q：HTML 里的字体加载需要联网吗？**
A：是的。打开 HTML 时浏览器会从 Google Fonts + chinese-fonts-cdn 加载字体。无网时会落回系统字体（仍可读）。

**Q：可以二次编辑生成的 HTML 吗？**
A：可以。HTML 内容直接改（搜中文文本），样式都在 `<style>` 块里，颜色变量在 `:root` 里定义。

---

## 范例

| 公司 | 行业 | Live Demo |
|------|------|-----------|
| Tesla | EV / AI / Robotics | [Quick](https://pitch-me-now.vercel.app/examples/tesla.html) · [Full Memo](https://pitch-me-now.vercel.app/examples/tesla-full.html) |
| NVIDIA | AI / GPU / Accelerated Computing | [Quick](https://pitch-me-now.vercel.app/examples/nvidia.html) · [Full Memo](https://pitch-me-now.vercel.app/examples/nvidia-full.html) |
| 禾赛科技 | 自动驾驶 LiDAR | [Quick](https://pitch-me-now.vercel.app/examples/hesai.html) · [Full Memo](https://pitch-me-now.vercel.app/examples/hesai-full.html) |

---

## License & Disclaimer

MIT License. 本项目仅供学习与研究，不构成投资建议。AI 生成的分析有事实错误风险，决策前请独立核实。
