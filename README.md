# Useful AI Feeds

A curated RSS/OPML list for keeping up with **AI you can actually use**: new models and tools, real-world applications, automation (n8n and friends), and self-hosted/local AI.

It deliberately leaves out research-paper firehoses (arXiv), general tech news, price/hype coverage, and anything paywalled.

**Last checked:** 2026-11-28. Every non-YouTube feed was confirmed to have posted recently.

## New to AI? Start here

Not sure where to begin? Follow these six first. They are written for everyday users, not engineers:

- **The Rundown AI**: a 5-minute daily email-style digest with tips on applying AI
- **Ben's Bites**: friendly notes on building things with AI tools
- **One Useful Thing (Ethan Mollick)**: thoughtful, plain-language essays on using AI at work
- **The AI Advantage** (YouTube): practical tool walkthroughs
- **How I AI** (YouTube): real people showing how they use AI day to day
- **Matt Wolfe** (YouTube): weekly roundup of new AI tools

The rest of the list goes deeper (local models, agents, automation) for when you want more.

## Import

- **Everything at once:** import [`useful-ai-feeds.opml`](useful-ai-feeds.opml) into any RSS reader (FreshRSS, Feedly, Inoreader, NetNewsWire, Miniflux...).
- **By category:** use the files in [`feeds/`](feeds/).
- **Stay in sync (FreshRSS):** create a category and paste a raw link from `feeds/` into its *Dynamic OPML* URL. Feeds added here appear automatically; removed feeds are muted.

Raw links for dynamic OPML:

- AI - Official & Tools: `https://raw.githubusercontent.com/Davesnode/useful-ai-feeds/main/feeds/ai-official.opml`
- AI - Newsletters & Writers: `https://raw.githubusercontent.com/Davesnode/useful-ai-feeds/main/feeds/ai-newsletters.opml`
- AI - Releases & Community: `https://raw.githubusercontent.com/Davesnode/useful-ai-feeds/main/feeds/ai-releases.opml`
- AI - YouTube: `https://raw.githubusercontent.com/Davesnode/useful-ai-feeds/main/feeds/ai-youtube.opml`

## AI - Official & Tools

Official blogs from AI labs and the tools practitioners actually run.

| Feed | What you get |
|---|---|
| [Google AI Blog](https://blog.google/innovation-and-ai/technology/ai/) | Gemini and Google AI product launches. |
| [OpenAI News](https://openai.com/news/) | Model and product launches. High volume (many customer stories). |
| [Anthropic News](https://www.anthropic.com/news) | Model launches and company news. Generated feed (no official RSS). |
| [Claude Blog](https://claude.com/blog) | Practical Claude features, agents and guides. Generated feed. |
| [Hugging Face Blog](https://huggingface.co/blog) | Open models, local inference, agent tutorials. |
| [Ollama Blog](https://ollama.com/blog) | Running models locally. Generated feed. |
| [Google Developers Blog - AI](https://developers.googleblog.com/) | Building agents and apps on Google AI. Generated feed. |
| [Docker Blog](https://www.docker.com/blog/) | Docker Model Runner, MCP Toolkit, AI sandboxes (not all posts are AI). |
| [n8n Blog](https://blog.n8n.io/) | AI workflows and agents in production with n8n. |

## AI - Newsletters & Writers

Independent writers and digests focused on using AI.

| Feed | What you get |
|---|---|
| [Simon Willison (posts only)](https://simonwillison.net/) | Hands-on LLM experiments. Full posts only (~2/week), not the link blog. |
| [Latent Space: Articles](https://latent.space/) | AI engineering essays and interviews. |
| [One Useful Thing (Ethan Mollick)](https://www.oneusefulthing.org/) | Using AI at work. About monthly. |
| [Ben's Bites](https://bensbites.com/) | Building with AI tools, plus quick AI news. |
| [Last Week in AI](https://lastweekin.ai/) | Weekly roundup, full text. |
| [Import AI (Jack Clark)](https://importai.substack.com/) | Weekly research and policy digest. |
| [TLDR AI](https://tldr.tech/ai) | Daily digest of new models and tools. Generated feed. |
| [The Rundown AI](https://www.therundown.ai/) | Daily AI news with how to apply it. |

## AI - Releases & Community

Low-volume release feeds and community highlights.

| Feed | What you get |
|---|---|
| [openclaw releases](https://github.com/openclaw/openclaw/releases) | Releases only (not commits). |
| [MCP specification releases](https://github.com/modelcontextprotocol/specification/releases) | Model Context Protocol spec versions. |
| [r/LocalLLaMA - top of the week](https://www.reddit.com/r/LocalLLaMA/) | Weekly best of the local-LLM community. |

## AI - YouTube

Practical AI channels. Feeds carry title and description only.

| Feed | What you get |
|---|---|
| [Cole Medin](https://www.youtube.com/channel/UCMwVTLZIRRUyyVrkjDpn4pA) | Local AI, agents, MCP, n8n, with runnable code. |
| [Nick Saraev](https://www.youtube.com/channel/UCbo-KbSjJDG6JWQ_MTZ_rNA) | AI automation and n8n. |
| [The AI Advantage](https://www.youtube.com/channel/UCHhYXsLBEVVnbvsq57n1MTQ) | Practical AI tool walkthroughs. |
| [How I AI](https://www.youtube.com/channel/UCRYY7IEbkHLH_ScJCu9eWDQ) | How people use AI in real workflows. |
| [Matt Wolfe](https://www.youtube.com/channel/UChpleBmo18P08aKCIgti38g) | Weekly AI tools roundup. |
| [Andrej Karpathy](https://www.youtube.com/channel/UCXUPKJO5MZQN11PqgIvyuvQ) | Rare, in-depth LLM explainers. |

## Notes

- *Generated feed* means the publisher has no RSS of its own; the feed comes from [alan-turing-institute/ai-rss-feeds](https://github.com/alan-turing-institute/ai-rss-feeds) or [Olshansk/rss-feeds](https://github.com/Olshansk/rss-feeds). These are loaded through the jsDelivr CDN, because GitHub serves raw files as plain text, which some RSS readers (including FreshRSS) reject.
- YouTube feeds only include the video title and description, not the content.
- Suggestions welcome: open an issue with the feed URL and why it belongs.
