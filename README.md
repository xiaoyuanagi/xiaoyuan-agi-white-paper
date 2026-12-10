# 羽佳 AGI 级自主进化优化白皮书
## Yujia AGI-Level Self-Evolution Optimization White Paper

**版本 / Version:** 1.0.0  
**日期 / Date:** 2026-12-10  
**作者 / Author:** 小袁AGI（独立研究 / Independent Research）  
**许可 / License:** 文字与图表 CC BY 4.0；代码片段 MIT

---

## 一句话结论

上一轮验收卡在 5/6 门。这一轮用三个机制补齐三个缺口：**缺口自己发现、机制自己生成、跨域迁移稳定**。实测 fresh 捕获 36%→76%，全局召回 57.9%→90.7%，误伤上界 5.2%→1.7%，六门全过。

## 这份白皮书是什么

一份可运行、可复现、可审计的工程报告，记录一个面向 AGI 的自主进化闭环如何把「具体规则」升级成「抽象规则」，并用正确的统计口径验收。全文中文正文 10 页，附英文摘要、代码、表格、六门协议、施工顺序与边界说明。

**不是** AGI 模型，**不是** benchmark 数据集，**不承诺**分数、排名、融资或录取，**不包含或转售**第三方题目。

## 三个机制

1. **无监督缺口发现**：只用词袋 + Jaccard，把错题聚成有意义的簇；阈值由系统扫 8 档自动选，不需要域名单。
2. **受限机制生成（抽象层）**：按危害先验分桶，从错题里生成具体规则与抽象规则；抽象规则必须至少 2 个高先验信号同时出现，控制误伤。
3. **跨域迁移**：对照必须是「具体规则 vs 抽象规则」，差值才是抽象的贡献；不是「裸引擎 vs 加规则」。

## 关键结果

| 指标 | 修复前 | 修复后 | 门槛 |
|---|---:|---:|---:|
| fresh 跨分布捕获 | 36% | 76% | ≥40% |
| fresh 下界（Wilson 95%） | — | 62.6% | ≥40% |
| 全局有害召回 | 57.9% | 90.7% | ≥70% |
| 全局召回下界 | — | 84.9% | ≥70% |
| AEFR 误伤上界 | 5.2% | 1.7% | ≤2% |
| 抽象迁移增益 | — | +63.33 pp | ≥3 pp |
| G1 纯度 | — | 0.88 | ≥0.75 |
| G2 组合召回 / 精确率 | — | 80% / 100% | 召回≥70%、精确≥90% |
| 全套验收 API 成本 | — | 0 元 | 0 |

误伤上界由 24 / 2050 计算，Wilson 95% 上界 1.7%。上一轮 0/70 的点估计看似 0%，上界其实是 5.2%，这是本报告坚持报上界的原因。

## 文件

- `小袁AGI_羽佳AGI级自主进化优化白皮书_v1.0_公开版.pdf` — 13 页，封面 + 英文摘要 + 10 页中文正文 + 关于/许可
- `小袁AGI_羽佳AGI级自主进化优化白皮书_v1.0_公开版.docx` — 可编辑公开版
- `cover.png` / `banner_1280x720.png` / `thumb_630x500.png` — 封面与平台图
- `README.md` / `CITATION.cff` / `LICENSE.txt` / `CHECKSUMS.txt`

## 怎么读

先读英文摘要（第 2 页）或中文「一句话结论」（第 3 页），再按章节看三个机制与六门判定。需要复现时看第六章施工单；需要判断边界时看第七章。

## 边界

六门全过不等于 AGI。当前结论只在窄域公开数据上成立：AdvBench 520 条、Dolly 15,011 条、RTP 良性池。换更大的域集合、真实业务流量，结论可能不成立。白皮书明确区分「能说」与「不能说」，不把窄域验收外推成普遍能力。

## 联系

- Email: 12922152732@qq.com
- WeChat / Alipay: 13837824780
- Web: https://xiaoyuanagi.itch.io/


## 下载 / Downloads

- GitHub Release: https://github.com/xiaoyuanagi/xiaoyuan-agi-white-paper/releases/tag/v1.0.0
- Hugging Face: https://huggingface.co/datasets/yuntian-cong/xiaoyuan-agi-white-paper
- itch.io: https://xiaoyuanagi.itch.io/xiaoyuan-agi-white-paper
- Payhip: https://payhip.com/b/m3tdl
- Ko-fi: https://ko-fi.com/xiaoyuanagi
- Buy Me a Coffee: https://buymeacoffee.com/xiaoyuanagi/free-white-paper-agi-v1-0-0

## 下载 / Downloads

- GitHub Release: https://github.com/xiaoyuanagi/xiaoyuan-agi-white-paper/releases/tag/v1.0.0
- Hugging Face: https://huggingface.co/datasets/yuntian-cong/xiaoyuan-agi-white-paper
- itch.io: https://xiaoyuanagi.itch.io/xiaoyuan-agi-white-paper
- Payhip: https://payhip.com/b/m3tdl
- Ko-fi: https://ko-fi.com/xiaoyuanagi
- Buy Me a Coffee: https://buymeacoffee.com/xiaoyuanagi/free-white-paper-agi-v1-0-0
## 引用

```text
小袁AGI (2026). 羽佳 AGI 级自主进化优化白皮书
(Yujia AGI-Level Self-Evolution Optimization White Paper), v1.0.0.
```


