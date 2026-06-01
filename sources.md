# AI / Agent 信息源清单

定时抓取任务读取此文件,逐个抓取并生成中文摘要,输出到 `digests/YYYY-MM-DD-关键信息.md`(日期 + 本期 1-3 个主题关键词,连字符分隔)。
RSS 优先(稳定、可增量);无 RSS 的抓网页列表页。

> 维护说明:新增/删除组织时直接改本文件即可,抓取任务会自动跟随。
> 状态标记:`[RSS]` 有官方 RSS · `[RSS*]` 第三方 RSS · `[WEB]` 仅网页 · `[X]` 仅 Twitter/X

---

## 一线实验室(模型与能力)

| 组织 | 类型 | 地址 |
|---|---|---|
| OpenAI | [RSS] | https://openai.com/news/rss.xml |
| Anthropic | [WEB] | https://www.anthropic.com/news （无官方 RSS,抓网页) |
| Google DeepMind | [RSS] | https://deepmind.google/blog/ （RSS: https://deepmind.google/blog/rss.xml) |
| Meta AI (FAIR) | [WEB] | https://ai.meta.com/blog/ |
| Mistral AI | [WEB] | https://mistral.ai/news/ |
| DeepSeek | [WEB] | https://api-docs.deepseek.com/news/ · X: @deepseek_ai |
| Qwen (阿里) | [WEB] | https://qwenlm.github.io/blog/ |
| Moonshot / Kimi | [WEB] | https://github.com/MoonshotAI · X: @Kimi_Moonshot |
| Zhipu / GLM | [WEB] | https://z.ai/blog · https://github.com/zai-org |
| xAI | [WEB] | https://x.ai/news |
| Microsoft Research | [RSS] | https://www.microsoft.com/en-us/research/feed/ |
| Mistral / Codestral 等子线 | 见上 | — |

## Agent / 应用与框架

| 组织 | 类型 | 地址 |
|---|---|---|
| Nous Research | [WEB] | https://nousresearch.com/ · X: @NousResearch |
| LangChain | [RSS] | https://blog.langchain.dev/rss/ |
| LlamaIndex | [WEB] | https://www.llamaindex.ai/blog |
| Cognition (Devin) | [WEB] | https://cognition.ai/blog |
| Cursor / Anysphere | [WEB] | https://www.cursor.com/blog |

## 开源研究 / 安全 / 评测

| 组织 | 类型 | 地址 |
|---|---|---|
| Allen Institute (AI2) | [RSS] | https://allenai.org/blog （OLMo 全开源) |
| EleutherAI | [RSS] | https://blog.eleuther.ai/index.xml |
| METR | [WEB] | https://metr.org/blog/ （能力评估) |
| Apollo Research | [WEB] | https://www.apolloresearch.ai/blog |
| Epoch AI | [WEB] | https://epoch.ai/blog （趋势/算力/scaling 数据) |

## 聚合源(省时间,优先级高)

| 来源 | 类型 | 地址 |
|---|---|---|
| Hugging Face Daily Papers | [RSS*] | https://papers.takara.ai/api/feed （页面 https://huggingface.co/papers) |
| arXiv cs.AI | [RSS] | http://export.arxiv.org/rss/cs.AI |
| arXiv cs.CL | [RSS] | http://export.arxiv.org/rss/cs.CL |
| Import AI (Jack Clark) | [WEB] | https://importai.substack.com |
| The Batch (Andrew Ng) | [WEB] | https://www.deeplearning.ai/the-batch/ |
| Latent Space | [RSS] | https://www.latent.space/feed |
| AI News (smol.ai) | [WEB] | https://news.smol.ai/ |
