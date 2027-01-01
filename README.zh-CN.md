# Awesome AI Telegram Bots

[English](README.md)

**基于 AI 的开源 Telegram 机器人**:GPT、Claude 和本地模型助手,远程操控 Claude Code 和 Codex,机器人框架与 MCP,工具、学习和商业机器人。共 268 个仓库,每个都由 [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top) 读过 README 并做了安全评级。

带类型筛选的在线页面:**[https://agentskillshub.top/best/telegram-bot/](https://agentskillshub.top/best/telegram-bot/)** · 每 8 小时刷新

## 到底跑哪个

我们读了其中 20 个 bot 的源码:它为谁服务,能在你机器上做什么。结论如下,[完整审计](#tested)在下面。

- 🥇 **想用手机遥控 Claude Code: [ccgram](https://github.com/alexei-led/ccgram)**  
  14 个里只有两个同时做到：不填你的 Telegram ID 就拒绝启动，并且把 Claude 的权限确认发到 Telegram 让你点，所以危险命令仍然要等你同意。另一个是它的前身 six-ddc/ccbot；ccgram 本周还有提交，ccbot 最后一次提交在 7 月。
- 🥈 **你用的是 OpenCode: [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot)**  
  只认一个 Telegram 用户 ID，不填就不启动。OpenCode 请求权限时，它在聊天里给你「允许 / 拒绝」按钮；多久问一次取决于你的 OpenCode 配置。
- 🥉 **只想要一个 AI 聊天 bot: [ChatGPT-Telegram-Workers](https://github.com/tbxark/ChatGPT-Telegram-Workers)**  
  这里唯一默认拒绝的热门聊天 bot：只回应管理员和你加进去的 ID。它跑在 Cloudflare Workers 上，没有你自己的服务器可被攻破。记得同时设 TELEGRAM_SECRET_TOKEN。

**别按默认配置直接跑:** claudecode-telegram (完全没有访问控制，Claude 跳过权限确认，webhook 还监听所有网卡); claude-telegram-relay (漏填一个变量它也照常启动，并对所有人开放); claude-code-telegram (星数最高的一个；白名单为空且没设 ENVIRONMENT=production 时放所有人进来).

不管选哪个：14 个 agent 类 bot 里有 9 个跳过权限确认，白名单就是唯一一道锁。谁控制了你的 Telegram 账号，谁就拿到那台机器的 shell。给 Telegram 开两步验证，并让 bot 跑在单独的系统用户或容器里。

*排名规则：先看没设白名单时 bot 怎么做，再看（对能指挥编码 agent 的 bot）一条消息到一条命令之间隔着什么，最后看 GitHub 星数。结论来自各证据页所标 commit 的源码，没有实际运行。*


## 这些机器人长什么样

<table>
<tr>
<td align="center" valign="top" width="33%"><b>💬 AI 聊天助手</b><br><sub>91 个仓库</sub><br><br><a href="https://github.com/shakhruz/mila-agent"><img src="assets/previews/shakhruz__mila-agent.jpg" width="260" alt="shakhruz/mila-agent"></a><br><sub>在 Telegram 里聊天的 AI 助手:GPT、Claude、Gemini、本地模型。</sub><br><a href="#type-assistant"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🛰 远程操控 Agent</b><br><sub>73 个仓库</sub><br><br><a href="https://github.com/hlibsuslov/telegram-bot-ui"><img src="assets/previews/hlibsuslov__telegram-bot-ui.gif" width="260" alt="hlibsuslov/telegram-bot-ui"></a><br><sub>用手机远程操控 Claude Code、Codex 或电脑。</sub><br><a href="#type-remote"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🧱 框架与 MCP</b><br><sub>37 个仓库</sub><br><br><a href="https://github.com/LNX-USER/telegram-mini-app-template"><img src="assets/previews/LNX-USER__telegram-mini-app-template.gif" width="260" alt="LNX-USER/telegram-mini-app-template"></a><br><sub>搭建机器人的库、模板和 MCP 服务。</sub><br><a href="#type-framework"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🧰 实用工具</b><br><sub>32 个仓库</sub><br><br><sub>下载、文件、翻译、群管理。</sub><br><a href="#type-utility"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🎲 娱乐与学习</b><br><sub>9 个仓库</sub><br><br><a href="https://github.com/turmyshevd/openclawgotchi"><img src="assets/previews/turmyshevd__openclawgotchi.gif" width="260" alt="turmyshevd/openclawgotchi"></a><br><sub>游戏、答题、语言练习和陪伴。</sub><br><a href="#type-fun"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>💼 商业与运营</b><br><sub>26 个仓库</sub><br><br><sub>客服、销售、支付、交易和监控。</sub><br><a href="#type-business"><b>查看列表 →</b></a></td>
</tr>
</table>

## 目录

- [🧪 端到端实测](#tested)
- [💬 AI 聊天助手](#type-assistant) (91)
- [🛰 远程操控 Agent](#type-remote) (73)
- [🧱 框架与 MCP](#type-framework) (37)
- [🧰 实用工具](#type-utility) (32)
- [🎲 娱乐与学习](#type-fun) (9)
- [💼 商业与运营](#type-business) (26)

## 什么样的仓库能上榜

1. 它是 Telegram 机器人,或用来搭建、运行机器人的工具;Telegram 是它的主要界面。
2. 它是能安装或运行的软件,不是链接合集或空仓库。
3. 它有 README。没有 README 就没法评级。
4. 50 星及以上只看是否切题;50 星以下还要过 README 质量线(展示效果、一条命令上手、说清产出、文档完整),并且至少 5 星。

这些问题由决策模型逐个读 README 回答,不是人工挑选。卡在线上的仓库可能判到任一边,归错了请提 issue。

<a id="tested"></a>
## 🧪 源码审计

2026-10-10 我们读了其中 20 个 bot 的源码。bot 要有 BotFather token 才能跑，所以这是读代码，不是实跑：每个 bot 在你没设白名单时为谁服务；对能指挥编码 agent 的 bot，还看一条 Telegram 消息到你机器上的一条命令之间隔着什么。每个结论都标了文件和行号；所有「任何人可用」都人工复读过。

**发现:** 14 个 agent 类 bot 里 10 个在你填 ID 之前谁都不服务，但有 9 个让 agent 跳过权限确认，于是白名单成了唯一一道锁。6 个聊天 bot 里 4 个默认对所有人开放。没有仓库提交了真实的 bot token。

### 能在你机器上指挥编码 agent 的 bot（14 个）

| # | Bot | ★ | 没设白名单时 | agent 动手之前 | 要检查的设置 |  |
|---|---|---|---|---|---|---|
| 1 | [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) | 1,234 | 谁都不服务 | agent 的确认发到 Telegram | TELEGRAM_ALLOWED_USER_ID (required) | [证据](https://agentskillshub.top/best-runs/telegram/grinev__opencode-telegram-bot.html) |
| 2 | [ccgram](https://github.com/alexei-led/ccgram) | 277 | 谁都不服务 | 权限确认发到 Telegram | ALLOWED_USERS (required) | [证据](https://agentskillshub.top/best-runs/telegram/alexei-led__ccgram.html) |
| 3 | [ccbot](https://github.com/six-ddc/ccbot) | 276 | 谁都不服务 | 权限确认发到 Telegram | ALLOWED_USERS (required) | [证据](https://agentskillshub.top/best-runs/telegram/six-ddc__ccbot.html) |
| 4 | [takopi](https://github.com/banteg/takopi) | 1,049 | 谁都不服务 | 跳过权限确认直接执行 | chat_id (required); allowed_user_ids for groups | [证据](https://agentskillshub.top/best-runs/telegram/banteg__takopi.html) |
| 5 | [flock](https://github.com/duckbugio/flock) | 502 | 谁都不服务 | 跳过权限确认直接执行 | ALLOWED_USERS | [证据](https://agentskillshub.top/best-runs/telegram/duckbugio__flock.html) |
| 6 | [ductor](https://github.com/PleasePrompto/ductor) | 457 | 谁都不服务 | 跳过权限确认直接执行 | allowed_user_ids (required) | [证据](https://agentskillshub.top/best-runs/telegram/PleasePrompto__ductor.html) |
| 7 | [claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot) | 448 | 谁都不服务 | 跳过权限确认直接执行 | TELEGRAM_ALLOWED_USERS (required) | [证据](https://agentskillshub.top/best-runs/telegram/linuz90__claude-telegram-bot.html) |
| 8 | [agent-second-brain](https://github.com/smixs/agent-second-brain) | 391 | 谁都不服务 | 跳过权限确认直接执行 | ALLOWED_USER_IDS | [证据](https://agentskillshub.top/best-runs/telegram/smixs__agent-second-brain.html) |
| 9 | [antigravity-telegram-suite](https://github.com/emreturkmencom/antigravity-telegram-suite) | 172 | 谁都不服务 | 跳过权限确认直接执行 | ALLOWED_CHAT_ID (required) | [证据](https://agentskillshub.top/best-runs/telegram/emreturkmencom__antigravity-telegram-suite.html) |
| 10 | [claudegram](https://github.com/NachoSEO/claudegram) | 153 | 谁都不服务 | 跳过权限确认直接执行 | ALLOWED_USER_IDS (required) | [证据](https://agentskillshub.top/best-runs/telegram/NachoSEO__claudegram.html) |
| 11 | [claudeclaw](https://github.com/earlyaidopters/claudeclaw) | 173 | 部分命令对所有人开放 | 跳过权限确认直接执行 | ALLOWED_CHAT_ID | [证据](https://agentskillshub.top/best-runs/telegram/earlyaidopters__claudeclaw.html) |
| 12 | [claude-code-telegram](https://github.com/overwirehq/claude-code-telegram) | 2,802 | 任何人可用 | 不确认；限制在一个目录内 | ALLOWED_USERS, and ENVIRONMENT=production | [证据](https://agentskillshub.top/best-runs/telegram/overwirehq__claude-code-telegram.html) |
| 13 | [claude-telegram-relay](https://github.com/godagoo/claude-telegram-relay) | 326 | 任何人可用 | 取决于你本机 Claude Code 的设置 | TELEGRAM_USER_ID | [证据](https://agentskillshub.top/best-runs/telegram/godagoo__claude-telegram-relay.html) |
| 14 | [claudecode-telegram](https://github.com/hanxiao/claudecode-telegram) | 608 | 任何人可用，且没有开关 | 跳过权限确认直接执行 | none exists | [证据](https://agentskillshub.top/best-runs/telegram/hanxiao__claudecode-telegram.html) |

### 纯聊天 bot（6 个）

| # | Bot | ★ | 没设白名单时 | 要检查的设置 |  |
|---|---|---|---|---|---|
| 1 | [ChatGPT-Telegram-Workers](https://github.com/tbxark/ChatGPT-Telegram-Workers) | 3,808 | 谁都不服务 | allowedUserIds (deny by default) | [证据](https://agentskillshub.top/best-runs/telegram/tbxark__ChatGPT-Telegram-Workers.html) |
| 2 | [chatGPT-telegram-bot](https://github.com/altryne/chatGPT-telegram-bot) | 1,637 | 谁都不服务 | TELEGRAM_USER_ID (required) | [证据](https://agentskillshub.top/best-runs/telegram/altryne__chatGPT-telegram-bot.html) |
| 3 | [chatgpt_telegram_bot](https://github.com/father-bot/chatgpt_telegram_bot) | 5,537 | 任何人可用 | allowed_telegram_usernames | [证据](https://agentskillshub.top/best-runs/telegram/father-bot__chatgpt_telegram_bot.html) |
| 4 | [ChatGPT-Telegram-Bot](https://github.com/yym68686/ChatGPT-Telegram-Bot) | 1,290 | 任何人可用 | whitelist, ADMIN_LIST | [证据](https://agentskillshub.top/best-runs/telegram/yym68686__ChatGPT-Telegram-Bot.html) |
| 5 | [ChatGPT-Telegram-Bot](https://github.com/V-know/ChatGPT-Telegram-Bot) | 649 | 任何人可用，且没有开关 | none exists (rate limits only) | [证据](https://agentskillshub.top/best-runs/telegram/V-know__ChatGPT-Telegram-Bot.html) |
| 6 | [gpt2bot](https://github.com/polakowo/gpt2bot) | 442 | 任何人可用，且没有开关 | none exists | [证据](https://agentskillshub.top/best-runs/telegram/polakowo__gpt2bot.html) |

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/telegram-audit/RESULTS.md) · [https://agentskillshub.top/best/telegram-bot/#test-results](https://agentskillshub.top/best/telegram-bot/#test-results)

<a id="type-assistant"></a>
## 💬 AI 聊天助手

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-assistant)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/imkofty/Hermuse"><img src="assets/previews/imkofty__Hermuse.jpg" width="260" alt="imkofty/Hermuse"></a><br><sub><a href="https://github.com/imkofty/Hermuse">imkofty/Hermuse</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [father-bot/chatgpt_telegram_bot](https://github.com/father-bot/chatgpt_telegram_bot) | 5.6k | 基于 Python、使用 OpenAI API 的 ChatGPT 和 Claude Telegram bot。 | [SAFE](https://agentskillshub.top/skill/father-bot/chatgpt_telegram_bot/) |
| [tbxark/ChatGPT-Telegram-Workers](https://github.com/tbxark/ChatGPT-Telegram-Workers) | 3.8k | 在 Cloudflare Workers（或 Vercel、Docker 等）上部署 Telegram ChatGPT 机器人。 | [SAFE](https://agentskillshub.top/skill/tbxark/ChatGPT-Telegram-Workers/) |
| [altryne/chatGPT-telegram-bot](https://github.com/altryne/chatGPT-telegram-bot) | 1.6k | 这是让 chatGPT 在 Telegram bot 中运行的早期尝试 | [SAFE](https://agentskillshub.top/skill/altryne/chatGPT-telegram-bot/) |
| [yym68686/ChatGPT-Telegram-Bot](https://github.com/yym68686/ChatGPT-Telegram-Bot) | 1.3k | TeleChat：Telegram机器人，支持Web Search、GPT-5、DALL·E、Gemini2.5Pro/Flash、Claude4.1API。 | [SAFE](https://agentskillshub.top/skill/yym68686/ChatGPT-Telegram-Bot/) |
| [V-know/ChatGPT-Telegram-Bot](https://github.com/V-know/ChatGPT-Telegram-Bot) | 645 | 提供 AI 体验并支持 UI 的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/V-know/ChatGPT-Telegram-Bot/) |
| [smixs/agent-second-brain](https://github.com/smixs/agent-second-brain) | 548 | 可随时对话的第二大脑。Telegram语音笔记转为Obsidian中的文字和关联知识，使用现有Claude订阅全天运行。 | [SAFE](https://agentskillshub.top/skill/smixs/agent-second-brain/) |
| [linuz90/claude-telegram-bot](https://github.com/linuz90/claude-telegram-bot) | 452 | 通过 Telegram 随时使用 Claude Code 作为个人助手，支持文本、语音、图片、文件等。 | [SAFE](https://agentskillshub.top/skill/linuz90/claude-telegram-bot/) |
| [polakowo/gpt2bot](https://github.com/polakowo/gpt2bot) | 443 | 由 transformers 驱动的 Telegram 新伙伴 | [SAFE](https://agentskillshub.top/skill/polakowo/gpt2bot/) |
| [F33RNI/GPT-Telegramus](https://github.com/F33RNI/GPT-Telegramus) | 350 | Telegram 机器人支持 ChatGPT、Microsoft Copilot、Microsoft Copilot Designer、Gemini、Groq… | [CAUTION](https://agentskillshub.top/skill/F33RNI/GPT-Telegramus/) |
| [nalgeon/pokitoki](https://github.com/nalgeon/pokitoki) | 342 | Humble AI Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/nalgeon/pokitoki/) |
| [smixs/iva-agent](https://github.com/smixs/iva-agent) | 333 | 能记住所有信息、帮你管理生活的 Telegram AI 助手，一条命令即可自托管。 | [SAFE](https://agentskillshub.top/skill/smixs/iva-agent/) |
| [pyfbsdk59/Flask-ChatGPT-TelegramBot-Vercel](https://github.com/pyfbsdk59/Flask-ChatGPT-TelegramBot-Vercel) | 303 | 一个基于 Flask 的 ChatGPT TelegramBot，可快速部署到 Vercel。 | [SAFE](https://agentskillshub.top/skill/pyfbsdk59/Flask-ChatGPT-TelegramBot-Vercel/) |
| [yesbhautik/Master-AI-BOT](https://github.com/yesbhautik/Master-AI-BOT) | 267 | Master AI BOT：Telegram bot，支持 GPT-4 Turbo、群聊、DALLE 2 和语音识别，可自部署。 | [SAFE](https://agentskillshub.top/skill/yesbhautik/Master-AI-BOT/) |
| [14790897/tg-voice-ai](https://github.com/14790897/tg-voice-ai) | 242 | Telegram 语音聊天 AI 机器人，支持图像生成 | [SAFE](https://agentskillshub.top/skill/14790897/tg-voice-ai/) |
| [Helixform/TeleGPT](https://github.com/Helixform/TeleGPT) | 236 | 开箱即用的 Telegram ChatGPT 机器人。 | [SAFE](https://agentskillshub.top/skill/Helixform/TeleGPT/) |
| [tpai/summary-gpt-bot](https://github.com/tpai/summary-gpt-bot) | 234 | AI 驱动的 Telegram 文本摘要机器人，可生成文本、URL、PDF 和 YouTube 视频摘要。 | [SAFE](https://agentskillshub.top/skill/tpai/summary-gpt-bot/) |
| [asukaminato0721/telegram-summary-bot](https://github.com/asukaminato0721/telegram-summary-bot) | 209 | 用 AI 总结和检索群聊，支持图片、链接元信息、回复、结果自动折叠和中文检索，可自行部署。 | [SAFE](https://agentskillshub.top/skill/asukaminato0721/telegram-summary-bot/) |
| [ciuzaak/Claude-Telegram-Bot](https://github.com/ciuzaak/Claude-Telegram-Bot) | 202 | Telegram 上的 Anthropic Claude 和 Google Bard 机器人。 | [SAFE](https://agentskillshub.top/skill/ciuzaak/Claude-Telegram-Bot/) |
| [missingus3r/friday-showcase](https://github.com/missingus3r/friday-showcase) | 196 | Friday — 基于 Claude Code 构建的 AI 助手，Tiny Moon Labs 产品 | [SAFE](https://agentskillshub.top/skill/missingus3r/friday-showcase/) |
| [sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI](https://github.com/sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI) | 191 | 通过 Google Apps Script 将 Telegram Bot 连接到 Google Sheets | [SAFE](https://agentskillshub.top/skill/sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI/) |
| [imkofty/Hermuse](https://github.com/imkofty/Hermuse) | 190 | Hermuse（Hermes + Muse）：个人 AI agent 栈，含 Hermes、9Router、Telegram gateway、Cloudfla… | [CAUTION](https://agentskillshub.top/skill/imkofty/Hermuse/) |
| [HexyeDEV/Telegram-Chatbot-Gpt4Free](https://github.com/HexyeDEV/Telegram-Chatbot-Gpt4Free) | 169 | 这是一个使用 telethon 库的 Python Telegram 机器人，使用 GPT4FREE 仓库中的 evagpt4 逆向 API 回复消息 | [SAFE](https://agentskillshub.top/skill/HexyeDEV/Telegram-Chatbot-Gpt4Free/) |
| [flynnoct/chatgpt-telegram-bot](https://github.com/flynnoct/chatgpt-telegram-bot) | 169 | Telegram 机器人基于 OpenAI ChatGPT API（gpt-3.5-turbo，2023-03-01 发布） | [SAFE](https://agentskillshub.top/skill/flynnoct/chatgpt-telegram-bot/) |
| [Kourva/AwesomeChatGPTBot](https://github.com/Kourva/AwesomeChatGPTBot) | 165 | Async pyTelegramBotAPI bot with a modular multi-provider layer, streaming, Cloudflare worker proxy, sessions, inline mode. Free, no API key. | [SAFE](https://agentskillshub.top/skill/Kourva/AwesomeChatGPTBot/) |
| [Timmy-web/Poe-Telegram-Chatbot](https://github.com/Timmy-web/Poe-Telegram-Chatbot) | 165 | 使用Poe官方API实现Telegram对话机器人，调用GPT-4和Claude-3-Opus模型。 | [SAFE](https://agentskillshub.top/skill/Timmy-web/Poe-Telegram-Chatbot/) |
| [kargarisaac/telegram_link_summarizer_agent](https://github.com/kargarisaac/telegram_link_summarizer_agent) | 155 | Telegram 机器人总结频道分享的文章、论文、推文、LinkedIn 帖子和 PDF 链接，提供简洁摘要。开源，部署于 Google Cloud Run。 | [CAUTION](https://agentskillshub.top/skill/kargarisaac/telegram_link_summarizer_agent/) |
| [innightwolfsleep/llm_telegram_bot](https://github.com/innightwolfsleep/llm_telegram_bot) | 136 | LLM Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/innightwolfsleep/llm_telegram_bot/) |
| [Hamster-Prime/Smart_Group_Bot](https://github.com/Hamster-Prime/Smart_Group_Bot) | 129 | 基于 LLM 的 Telegram 群聊管理机器人，支持决策、知识库 RAG、内容审查、贴纸学习、联网搜索和多层记忆。 | [SAFE](https://agentskillshub.top/skill/Hamster-Prime/Smart_Group_Bot/) |
| [ma2za/telegram-llm-bot](https://github.com/ma2za/telegram-llm-bot) | 114 | 本地优先的 Telegram AI 机器人，支持 Ollama 工具调用、语音转写、MinIO 存储、SearchApi 网络搜索和就绪检查 | [SAFE](https://agentskillshub.top/skill/ma2za/telegram-llm-bot/) |
| [Leask/halbot](https://github.com/Leask/halbot) | 102 | 一个 AI 驱动的 Telegram 机器人，设计简洁、易用、可扩展且有趣。 | [SAFE](https://agentskillshub.top/skill/Leask/halbot/) |
| [htlin222/mini-claw](https://github.com/htlin222/mini-claw) | 96 | 基于 Pi agent 的 Telegram 机器人，支持持久化 Claude/ChatGPT 对话、文件附件、Shell 访问和本地存储 | [SAFE](https://agentskillshub.top/skill/htlin222/mini-claw/) |
| [Lifailon/openrouter-bot](https://github.com/Lifailon/openrouter-bot) | 88 | 该项目可在几分钟内启动 Telegram 机器人，通过 OpenRouter 与免费或付费 AI 模型通信。 | [SAFE](https://agentskillshub.top/skill/Lifailon/openrouter-bot/) |
| [LexiestLeszek/scrapeGPT](https://github.com/LexiestLeszek/scrapeGPT) | 87 | ScrapeGPT 是基于 RAG 的 Telegram bot，用于抓取和分析网站并回答问题。 | [SAFE](https://agentskillshub.top/skill/LexiestLeszek/scrapeGPT/) |
| [wxc971231/TelegramChatBot](https://github.com/wxc971231/TelegramChatBot) | 82 | 基于 OpenAI GPT API 的 Telegram 聊天机器人 | [SAFE](https://agentskillshub.top/skill/wxc971231/TelegramChatBot/) |
| [Rai220/TelegramChatGPT](https://github.com/Rai220/TelegramChatGPT) | 81 | 基于 OpenAI GPT-3 微调的个人 Telegram 聊天机器人 | [SAFE](https://agentskillshub.top/skill/Rai220/TelegramChatGPT/) |
| [Magerko/TelegramHelper](https://github.com/Magerko/TelegramHelper) | 79 | Telegram 个人 AI 助手：userbot + control bot，支持语音和自由文本的 agent。SQLite FTS5、Qdrant、Whi… | [SAFE](https://agentskillshub.top/skill/Magerko/TelegramHelper/) |
| [noes14155/Telegrambot-with-GPT](https://github.com/noes14155/Telegrambot-with-GPT) | 79 | 支持 GPT 的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/noes14155/Telegrambot-with-GPT/) |
| [tusharhero/aitelegrambot](https://github.com/tusharhero/aitelegrambot) | 76 | aitelegrambot 是一个以 Ollama 为后端的 Telegram 机器人。 | [SAFE](https://agentskillshub.top/skill/tusharhero/aitelegrambot/) |
| [dudynets/Telegram-Summarize-Bot](https://github.com/dudynets/Telegram-Summarize-Bot) | 74 | 用 AI 总结聊天消息的 Telegram bot | [SAFE](https://agentskillshub.top/skill/dudynets/Telegram-Summarize-Bot/) |
| [sazonovanton/SirChatalot](https://github.com/sazonovanton/SirChatalot) | 74 | 无需身体也能拥有个性的 Telegram 机器人，支持兼容 OpenAI 的 LLM、agent 工具、MCP、文件 RAG、记忆、视觉、语音和图像生成。 | [SAFE](https://agentskillshub.top/skill/sazonovanton/SirChatalot/) |
| [harshitethic/ChatGPT-Telegram-Bot](https://github.com/harshitethic/ChatGPT-Telegram-Bot) | 72 | 部署 ChatGPT Telegram Bot：Fork 仓库并设为私有，替换 harshitethic.py 中的密钥，注册或登录 Heroku。 | [SAFE](https://agentskillshub.top/skill/harshitethic/ChatGPT-Telegram-Bot/) |
| [flows-network/telegram-llm](https://github.com/flows-network/telegram-llm) | 71 | 用 Rust 编写的 Telegram 大模型机器人 | [SAFE](https://agentskillshub.top/skill/flows-network/telegram-llm/) |
| [thaolst/tara-bot](https://github.com/thaolst/tara-bot) | 64 | Tara Bot — AI Telegram agent：搜索航班、比价并插入联盟链接 | [SAFE](https://agentskillshub.top/skill/thaolst/tara-bot/) |
| [tuuject/surowan](https://github.com/tuuject/surowan) | 62 | 基于 Agent 的 AI Telegram 机器人「塑料碗」 | [SAFE](https://agentskillshub.top/skill/tuuject/surowan/) |
| [jf3tt/chatgpt-telegram-bot](https://github.com/jf3tt/chatgpt-telegram-bot) | 61 | 使用 OpenAI API 实现 GPT-4 和语音转文字的 Python Telegram bot，支持文本和语音输入并生成回复 | [SAFE](https://agentskillshub.top/skill/jf3tt/chatgpt-telegram-bot/) |
| [vladislav-bordiug/ChatGPT_DALL_E_StableDiffusion_Telegram_Bot](https://github.com/vladislav-bordiug/ChatGPT_DALL_E_StableDiffusion_Telegram_Bot) | 56 | 支持加密货币支付的 ChatGPT、DALL·E、Stable Diffusion python-telegram-bot，可生成图像并与 ChatGPT 对… | [CAUTION](https://agentskillshub.top/skill/vladislav-bordiug/ChatGPT_DALL_E_StableDiffusion_Telegram_Bot/) |
| [emingenc/telegramGPT](https://github.com/emingenc/telegramGPT) | 55 | 使用 Python、Telegram 和 OpenAI GPT 模型创建 AI 机器人的分步指南 | [SAFE](https://agentskillshub.top/skill/emingenc/telegramGPT/) |
| [s-nagaev/chibi](https://github.com/s-nagaev/chibi) | 55 | 自托管 Telegram bot，连接 OpenAI 等多个 AI 提供商，支持自主 agent、MCP 和异步任务。 | [SAFE](https://agentskillshub.top/skill/s-nagaev/chibi/) |
| [AlexTs10/ai-girlfriend-with-voice-telegram-bot](https://github.com/AlexTs10/ai-girlfriend-with-voice-telegram-bot) | 54 | GPT Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/AlexTs10/ai-girlfriend-with-voice-telegram-bot/) |
| [KonstantinVanov/Article-Assistant--RAG-Telegram-Bot](https://github.com/KonstantinVanov/Article-Assistant--RAG-Telegram-Bot) | 53 | RAG（检索增强生成）Telegram 机器人，将文章和文档转换为交互式知识库。上传 PDF/URL，获取带来源引用的 AI 回答。 | [SAFE](https://agentskillshub.top/skill/KonstantinVanov/Article-Assistant--RAG-Telegram-Bot/) |
| [Mostafa-Abbasi/HyperTAG](https://github.com/Mostafa-Abbasi/HyperTAG) | 53 | HyperTAG Bot - 为 Telegram 消息生成 AI 标签和摘要 | [SAFE](https://agentskillshub.top/skill/Mostafa-Abbasi/HyperTAG/) |
| [ahkarimi/chapar](https://github.com/ahkarimi/chapar) | 41 | 自托管 Telegram 机器人，用于 AI 驱动的图表分析和市场情报。基于 FastAPI、Celery、Redis、PostgreSQL。 | [SAFE](https://agentskillshub.top/skill/ahkarimi/chapar/) |
| [AbuZar-Ansarii/Openclaw-phone-control](https://github.com/AbuZar-Ansarii/Openclaw-phone-control) | 39 | OpenClaw 通过 Telegram bot 使用本地 AI（Ollama）管理手机，无需 root，适用于大多数现代 Android 设备 | [CAUTION](https://agentskillshub.top/skill/AbuZar-Ansarii/Openclaw-phone-control/) |
| [zhuchangyi/Gemini2tg](https://github.com/zhuchangyi/Gemini2tg) | 31 | Gemini2tg：将 Google Gemini API 部署到 Telegram bot，提供 Gemini AI bot | [CAUTION](https://agentskillshub.top/skill/zhuchangyi/Gemini2tg/) |
| [xingty/CatGPT](https://github.com/xingty/CatGPT) | 30 | OpenAI API 的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/xingty/CatGPT/) |
| [maddness/vkusvill-mcp-bot](https://github.com/maddness/vkusvill-mcp-bot) | 29 | 通过 MCP 收集ВкусВилл购物车的 Telegram 机器人 | [CAUTION](https://agentskillshub.top/skill/maddness/vkusvill-mcp-bot/) |
| [aneeshjoy/llama-telegram-bot](https://github.com/aneeshjoy/llama-telegram-bot) | 28 | 基于 llama.cpp、支持 LLM 的简易 Telegram 聊天机器人 | [CAUTION](https://agentskillshub.top/skill/aneeshjoy/llama-telegram-bot/) |
| [shanzi/Telegram-ChatGPT](https://github.com/shanzi/Telegram-ChatGPT) | 27 | 可自定义的 Telegram 机器人，使用 ChatGPT（或 GPT4，自备 API 密钥）作为后端，可在模板设置中配置上下文和提示词。 | [SAFE](https://agentskillshub.top/skill/shanzi/Telegram-ChatGPT/) |
| [AbhiTheModder/gemini-ai-telegram](https://github.com/AbhiTheModder/gemini-ai-telegram) | 26 | 基于 Pyrogram(Pyrofork) 的 Telegram 用户机器人和机器人 Python 脚本 | [SAFE](https://agentskillshub.top/skill/AbhiTheModder/gemini-ai-telegram/) |
| [anxkhn/OpynGPT-Chat](https://github.com/anxkhn/OpynGPT-Chat) | 23 | 由 OpynGPT 驱动的 Telegram 聊天机器人，无需 API 密钥即可自然语言回复，易于设置使用。 | [SAFE](https://agentskillshub.top/skill/anxkhn/OpynGPT-Chat/) |
| [LuKresXD/claw-skeleton](https://github.com/LuKresXD/claw-skeleton) | 22 | Telegram中的个人AI助手，每个主题都是独立的Claude Code agent，具备分层持久记忆和主动cron心跳；开放的运行中系统骨架。 | [CAUTION](https://agentskillshub.top/skill/LuKresXD/claw-skeleton/) |
| [muthupriyan-dev/telegram-ai-bot](https://github.com/muthupriyan-dev/telegram-ai-bot) | 22 | Muthu离线时自动回复的Telegram AI助手，支持记忆、实时搜索和多供应商回退。 | [SAFE](https://agentskillshub.top/skill/muthupriyan-dev/telegram-ai-bot/) |
| [JackBekket/Hellper](https://github.com/JackBekket/Hellper) | 20 | Telegram bot 支持 OpenAI/LocalAI，运行 UncensoredGPT（如 Wizard-Uncensored），无需专用 AI GPU | [SAFE](https://agentskillshub.top/skill/JackBekket/Hellper/) |
| [EzeSandes/ChatGPT-OpenAI-TelegramBot](https://github.com/EzeSandes/ChatGPT-OpenAI-TelegramBot) | 15 | 非官方 OpenAI Telegram 机器人，用于与 ChatGPT 交互 | [SAFE](https://agentskillshub.top/skill/EzeSandes/ChatGPT-OpenAI-TelegramBot/) |
| [Tobiaspk/gpt3_telebot](https://github.com/Tobiaspk/gpt3_telebot) | 15 | 使用 GPT3 和增强功能的 Telegram Bot | [SAFE](https://agentskillshub.top/skill/Tobiaspk/gpt3_telebot/) |
| [pyfbsdk59/Flask-ChatGPT-TelegramBot-Render](https://github.com/pyfbsdk59/Flask-ChatGPT-TelegramBot-Render) | 15 | 基于 Flask 的 ChatGPT Telegram Bot，可在 Render 平台快速部署。 | [SAFE](https://agentskillshub.top/skill/pyfbsdk59/Flask-ChatGPT-TelegramBot-Render/) |
| [andykras/gptbot](https://github.com/andykras/gptbot) | 14 | 使用 Assistant AsyncOpenAI API client 和 aiogram 的 Telegram bot | [CAUTION](https://agentskillshub.top/skill/andykras/gptbot/) |
| [Exdenta/OinkAIJobSearch](https://github.com/Exdenta/OinkAIJobSearch) | 10 | Telegram 求职 agent：抓取 25+ 求职网站，用 Claude 按简历评估职位，将匹配职位推送到聊天。可自托管或使用托管 bot。 | [CAUTION](https://agentskillshub.top/skill/Exdenta/OinkAIJobSearch/) |
| [alifgardika/CatatAja](https://github.com/alifgardika/CatatAja) | 9 | 无服务器 Telegram 支出记录机器人。用日常用语输入交易，借助 Gemini AI 理解并保存到 Google Sheets。 | [SAFE](https://agentskillshub.top/skill/alifgardika/CatatAja/) |
| [deseven/telegram-actual-llm-helper](https://github.com/deseven/telegram-actual-llm-helper) | 9 | 利用 ChatGPT 或其他 LLM 协助在 Actual Budget 中记录交易的机器人 | [SAFE](https://agentskillshub.top/skill/deseven/telegram-actual-llm-helper/) |
| [dhir4j/chatgpt-bot-telegram](https://github.com/dhir4j/chatgpt-bot-telegram) | 9 | 使用 OpenAI GPT-3 API 实现基础聊天机器人的 Python 脚本。 | [SAFE](https://agentskillshub.top/skill/dhir4j/chatgpt-bot-telegram/) |
| [irfan-yulianto/Telegram-Finance-Bot](https://github.com/irfan-yulianto/Telegram-Finance-Bot) | 9 | 基于 AI 的 Telegram 个人财务追踪机器人，支持扫描收据、自然语言输入和自动同步 Google Sheets。使用 Python 和 Google… | [CAUTION](https://agentskillshub.top/skill/irfan-yulianto/Telegram-Finance-Bot/) |
| [Aman262626/DarkGPT-Telegram-Bot](https://github.com/Aman262626/DarkGPT-Telegram-Bot) | 8 | DarkGPT：由 Claude Opus AI 驱动的 Telegram 机器人，支持对话记忆和多语言 | [SAFE](https://agentskillshub.top/skill/Aman262626/DarkGPT-Telegram-Bot/) |
| [YevgeniyKapustin/VanessaAI](https://github.com/YevgeniyKapustin/VanessaAI) | 7 | Telegram AI 机器人 | [SAFE](https://agentskillshub.top/skill/YevgeniyKapustin/VanessaAI/) |
| [aleksbuss/termux-voice-bot](https://github.com/aleksbuss/termux-voice-bot) | 7 | 运行在 Android 手机上的便携式 AI 服务器，将手机变成全自动 Telegram bot，处理语音和文本，全部在设备 CPU 本地运行。 | [SAFE](https://agentskillshub.top/skill/aleksbuss/termux-voice-bot/) |
| [backmeupplz/telegram-ai-searcher](https://github.com/backmeupplz/telegram-ai-searcher) | 7 | 搜索网页并实时输出 AI 答案的 Telegram bot：https://t.me/frdy_bot；基于 grammY、Fireworks AI、自托管… | [SAFE](https://agentskillshub.top/skill/backmeupplz/telegram-ai-searcher/) |
| [hschickdevs/Telegram-AI-Software-Architect](https://github.com/hschickdevs/Telegram-AI-Software-Architect) | 7 | 通过 AI 根据用户提示生成完整代码库的 Telegram 机器人，提供结构化、可部署的软件项目和完整架构方案。 | [SAFE](https://agentskillshub.top/skill/hschickdevs/Telegram-AI-Software-Architect/) |
| [DoctorSB/GPT_Telegram_Bot](https://github.com/DoctorSB/GPT_Telegram_Bot) | 6 | 用于 OpenAI API 的代码 | [SAFE](https://agentskillshub.top/skill/DoctorSB/GPT_Telegram_Bot/) |
| [c17hawke/chatGPT-Telegram-bot](https://github.com/c17hawke/chatGPT-Telegram-bot) | 6 | ChatGPT Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/c17hawke/chatGPT-Telegram-bot/) |
| [ibidathoillah/gemini-cli-telegram](https://github.com/ibidathoillah/gemini-cli-telegram) | 6 | 在 Telegram 中运行 Google Gemini CLI，支持项目管理、定时任务和自动驾驶模式 | [CAUTION](https://agentskillshub.top/skill/ibidathoillah/gemini-cli-telegram/) |
| [rokoss21/OpenBot-2.0](https://github.com/rokoss21/OpenBot-2.0) | 6 | 通过 OpenRouter 对接 AI 模型的 Telegram bot，支持 API key 认证、模型选择、消息处理与发送及活动记录。 | [CAUTION](https://agentskillshub.top/skill/rokoss21/OpenBot-2.0/) |
| [shakhruz/mila-agent](https://github.com/shakhruz/mila-agent) | 6 | 开源的 Telegram 个人 AI 员工，她能回复客户、记录你的任务，并在处理重要事项前向你确认。 | [SAFE](https://agentskillshub.top/skill/shakhruz/mila-agent/) |
| [Cloudveerge/Gemini-1.5-flash-AI-Telegram-Bot](https://github.com/Cloudveerge/Gemini-1.5-flash-AI-Telegram-Bot) | 5 | 基于 Node.js 的智能对话式 Telegram 机器人，使用 gemini-1.5-flash 生成式 AI 模型。 | [SAFE](https://agentskillshub.top/skill/Cloudveerge/Gemini-1.5-flash-AI-Telegram-Bot/) |
| [binnwkwk/SylvieAi-Telegram-Bot](https://github.com/binnwkwk/SylvieAi-Telegram-Bot) | 5 | Sylvie AI Telegram 机器人的源代码 | [SAFE](https://agentskillshub.top/skill/binnwkwk/SylvieAi-Telegram-Bot/) |
| [bisbeebucky/ai-bot](https://github.com/bisbeebucky/ai-bot) | 5 | AI Telegram个人财务机器人，支持现金流预测和透支预测 | [SAFE](https://agentskillshub.top/skill/bisbeebucky/ai-bot/) |
| [divanshusingh-ds/TELREGRAM-BOT](https://github.com/divanshusingh-ds/TELREGRAM-BOT) | 5 | 用 Python、Google Gemini、LangChain 和 LangGraph 构建的 Telegram 助手，支持 agent 工具调用、对话记忆… | [SAFE](https://agentskillshub.top/skill/divanshusingh-ds/TELREGRAM-BOT/) |
| [djblack1209-coder/OpenClaw-Bot](https://github.com/djblack1209-coder/OpenClaw-Bot) | 5 | OpenEverything——通过 Telegram、Tauri 控制台和可追踪的模型预算实现个人 AI 自动化。Python/FastAPI + Reac… | [SAFE](https://agentskillshub.top/skill/djblack1209-coder/OpenClaw-Bot/) |
| [flows-network/telegram-claude](https://github.com/flows-network/telegram-claude) | 5 | 由 Claude 驱动的 Telegram 机器人，回复私聊、频道或群组中的问题。 | [SAFE](https://agentskillshub.top/skill/flows-network/telegram-claude/) |
| [palaklohade/pdf_Sumarizer_telegram_bot](https://github.com/palaklohade/pdf_Sumarizer_telegram_bot) | 5 | 用 Python 构建的 Telegram bot，使用 LLM 总结 PDF，并在聊天中回答问题。 | [SAFE](https://agentskillshub.top/skill/palaklohade/pdf_Sumarizer_telegram_bot/) |
| [tanishra/Telegram-Smart-Agent-Bot](https://github.com/tanishra/Telegram-Smart-Agent-Bot) | 5 | SmartAgent Bot 基于 n8n 和 Google Gemini，处理 Telegram 文本/语音消息并路由至专用 agent，记录 Google… | [SAFE](https://agentskillshub.top/skill/tanishra/Telegram-Smart-Agent-Bot/) |
| [zkrige/zoidberg](https://github.com/zkrige/zoidberg) | 5 | 在自己的硬件上运行 Claude，使用 Claude 订阅而非按量 API 额度。通过 Telegram 对话并运行计划任务。 | [SAFE](https://agentskillshub.top/skill/zkrige/zoidberg/) |

<a id="type-remote"></a>
## 🛰 远程操控 Agent

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-remote)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/SouravBeraAkaSpeed/xiryn"><img src="assets/previews/SouravBeraAkaSpeed__xiryn.jpg" width="260" alt="SouravBeraAkaSpeed/xiryn"></a><br><sub><a href="https://github.com/SouravBeraAkaSpeed/xiryn">SouravBeraAkaSpeed/xiryn</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/smixs/pi-durable-telegram"><img src="assets/previews/smixs__pi-durable-telegram.jpg" width="260" alt="smixs/pi-durable-telegram"></a><br><sub><a href="https://github.com/smixs/pi-durable-telegram">smixs/pi-durable-telegram</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/Fractera/web4-node-starter-kit"><img src="assets/previews/Fractera__web4-node-starter-kit.gif" width="260" alt="Fractera/web4-node-starter-kit"></a><br><sub><a href="https://github.com/Fractera/web4-node-starter-kit">Fractera/web4-node-starter-kit</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [overwirehq/claude-code-telegram](https://github.com/overwirehq/claude-code-telegram) | 2.9k | Telegram 机器人，可远程访问 Claude Code，随时与项目交互，保留 AI 辅助和会话状态。 | [SAFE](https://agentskillshub.top/skill/overwirehq/claude-code-telegram/) |
| [grinev/opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) | 1.4k | 通过 Telegram 使用 OpenCode 移动客户端，在手机运行和监控本机上的 AI 编程任务。支持 OpenCode V2。 | [SAFE](https://agentskillshub.top/skill/grinev/opencode-telegram-bot/) |
| [banteg/takopi](https://github.com/banteg/takopi) | 1.1k | 他只是想帮忙——Pi！ | [SAFE](https://agentskillshub.top/skill/banteg/takopi/) |
| [hanxiao/claudecode-telegram](https://github.com/hanxiao/claudecode-telegram) | 613 | Claude Code 的 Telegram 桥接工具 | [SAFE](https://agentskillshub.top/skill/hanxiao/claudecode-telegram/) |
| [PleasePrompto/ductor](https://github.com/PleasePrompto/ductor) | 467 | 通过 Telegram 控制 Claude Code、Codex CLI 和 Gemini CLI，支持实时流、持久记忆、cron 任务、webhook 和… | [SAFE](https://agentskillshub.top/skill/PleasePrompto/ductor/) |
| [duckbugio/flock](https://github.com/duckbugio/flock) | 454 | 自主 AI 开发团队机器人 | [SAFE](https://agentskillshub.top/skill/duckbugio/flock/) |
| [SouravBeraAkaSpeed/xiryn](https://github.com/SouravBeraAkaSpeed/xiryn) | 451 | Xiryn：开源个人 agent，在本地运行；每个 agent 在 Docker 中拥有独立 Linux 桌面，可用你的密钥调用模型，使用加密 vault，并… | [SAFE](https://agentskillshub.top/skill/SouravBeraAkaSpeed/xiryn/) |
| [godagoo/claude-telegram-relay](https://github.com/godagoo/claude-telegram-relay) | 333 | 持续运行 Claude Code Telegram 机器人的简易方案，包含跨平台守护进程配置。 | [SAFE](https://agentskillshub.top/skill/godagoo/claude-telegram-relay/) |
| [alexei-led/ccgram](https://github.com/alexei-led/ccgram) | 295 | Telegram ↔ tmux/herdr/agterm 桥接工具，支持 Claude Code、Codex CLI 和 Pi Agent。监控输出、响应提示… | [SAFE](https://agentskillshub.top/skill/alexei-led/ccgram/) |
| [six-ddc/ccbot](https://github.com/six-ddc/ccbot) | 279 | Claude Code 的 Telegram ↔ tmux 桥接：1 个主题 = 1 个窗口 = 1 个会话 | [SAFE](https://agentskillshub.top/skill/six-ddc/ccbot/) |
| [emreturkmencom/antigravity-telegram-suite](https://github.com/emreturkmencom/antigravity-telegram-suite) | 204 | Antigravity Telegram bot——通过 Telegram 远程控制 AI agent，聊天、切换模型、编排多 agent 工作流并管理工作区。 | [SAFE](https://agentskillshub.top/skill/emreturkmencom/antigravity-telegram-suite/) |
| [earlyaidopters/claudeclaw](https://github.com/earlyaidopters/claudeclaw) | 177 | Claude Code CLI 作为个人 Telegram bot，支持语音、记忆、定时任务和全部 skill。 | [SAFE](https://agentskillshub.top/skill/earlyaidopters/claudeclaw/) |
| [NachoSEO/claudegram](https://github.com/NachoSEO/claudegram) | 155 | 将消息桥接至 Claude Code 的 Telegram bot | [SAFE](https://agentskillshub.top/skill/NachoSEO/claudegram/) |
| [k1p1l0/claude-telegram-supercharged](https://github.com/k1p1l0/claude-telegram-supercharged) | 148 | 通过 Telegram 运行 Claude Code，兼容官方插件，支持双向语音、自修复 daemon、跨重启记忆和 Agentic Mode。支持一行安装。 | [SAFE](https://agentskillshub.top/skill/k1p1l0/claude-telegram-supercharged/) |
| [terranc/claude-telegram-bot-bridge](https://github.com/terranc/claude-telegram-bot-bridge) | 137 | 轻量 Telegram 机器人，将 Claude Code 连接到任意本地文件夹，支持自动启动和移动端远程开发。 | [CAUTION](https://agentskillshub.top/skill/terranc/claude-telegram-bot-bridge/) |
| [kaida-palooza/ccpoke](https://github.com/kaida-palooza/ccpoke) | 102 | 连接 AI 编程代理与手机：通知、双向聊天和权限管理 | [SAFE](https://agentskillshub.top/skill/kaida-palooza/ccpoke/) |
| [permgps/herdr-telegram-agents](https://github.com/permgps/herdr-telegram-agents) | 101 | 在 Telegram 中像使用终端一样操控 coding agent：每个 agent 一个主题，图标显示实时状态，支持双向聊天和内联按钮选择。 | [SAFE](https://agentskillshub.top/skill/permgps/herdr-telegram-agents/) |
| [pavel-molyanov/telegram-ai-agent](https://github.com/pavel-molyanov/telegram-ai-agent) | 96 | 通用 Claude/Codex Telegram 机器人运行时 | [SAFE](https://agentskillshub.top/skill/pavel-molyanov/telegram-ai-agent/) |
| [seedprod/openclaw-prompts-and-skills](https://github.com/seedprod/openclaw-prompts-and-skills) | 95 | 与无头 Claude Code 对话的 Telegram bot——概念验证 | [UNSAFE](https://agentskillshub.top/skill/seedprod/openclaw-prompts-and-skills/) |
| [0xtbug/telbot](https://github.com/0xtbug/telbot) | 93 | 基于 Go 的工具，通过 Telegram Bot、Terminal CLI 或 MCP Server 管理 Telkomsel 账户。 | [CAUTION](https://agentskillshub.top/skill/0xtbug/telbot/) |
| [MaxMiksa/Tele-Bot](https://github.com/MaxMiksa/Tele-Bot) | 90 | 在电脑上运行的简洁 Bot，通过 Claude 或 Codex 在 Telegram 上与你互动。 | [SAFE](https://agentskillshub.top/skill/MaxMiksa/Tele-Bot/) |
| [areweai/tsgram-mcp](https://github.com/areweai/tsgram-mcp) | 88 | TSGram - 用于本地 Claude Code 集成的 Telegram MCP Server，可进行调试和编程。 | [CAUTION](https://agentskillshub.top/skill/areweai/tsgram-mcp/) |
| [littlebearapps/untether](https://github.com/littlebearapps/untether) | 85 | 从任意位置编码：连接 Claude Code、Codex、OpenCode、Pi、Gemini CLI 和 Amp 的 Telegram 桥接工具，可查看进度… | [SAFE](https://agentskillshub.top/skill/littlebearapps/untether/) |
| [smixs/pi-durable-telegram](https://github.com/smixs/pi-durable-telegram) | 75 | 服务器上常驻的 pi agent，通过 Telegram 对话；崩溃和重启后可恢复，历史记录存于 SQLite。pi-durable Telegram 网关。 | [SAFE](https://agentskillshub.top/skill/smixs/pi-durable-telegram/) |
| [Fractera/web4-node-starter-kit](https://github.com/Fractera/web4-node-starter-kit) | 70 | 自托管开源AI agent工作区，含编排器、自带Claude Code agent的微服务、深度记忆、知识图谱与角色，本地或VPS运行，Telegram管理。 | [SAFE](https://agentskillshub.top/skill/Fractera/web4-node-starter-kit/) |
| [Jeffrey0117/ClaudeBot](https://github.com/Jeffrey0117/ClaudeBot) | 65 | 手机上的 Claude Code CLI Telegram 机器人，支持插件、多机器人、队列、流式传输和热重载。 | [SAFE](https://agentskillshub.top/skill/Jeffrey0117/ClaudeBot/) |
| [b1rdmania/ghostclaw](https://github.com/b1rdmania/ghostclaw) | 65 | 驻留在电脑上并帮你做事的 AI，公测版。 | [SAFE](https://agentskillshub.top/skill/b1rdmania/ghostclaw/) |
| [suzuke/AgEnD](https://github.com/suzuke/AgEnD) | 65 | 多智能体集群守护进程：通过 Telegram 运行 Claude Code、Gemini CLI、Codex 和 OpenCode，支持跨实例协作 | [SAFE](https://agentskillshub.top/skill/suzuke/AgEnD/) |
| [bluzir/claude-telegram](https://github.com/bluzir/claude-telegram) | 43 | 基于 Claude Code CLI 的简单、模块化 Telegram 编排器 | [SAFE](https://agentskillshub.top/skill/bluzir/claude-telegram/) |
| [Imolatte/claude-cli-telegram](https://github.com/Imolatte/claude-cli-telegram) | 37 | 通过 Telegram 将 Mac/Linux 变为远程 Claude Code 终端，运行真实 CLI，支持会话、流式输出、审批、语音、Git 面板及 30… | [SAFE](https://agentskillshub.top/skill/Imolatte/claude-cli-telegram/) |
| [Tommertom/coderBOT](https://github.com/Tommertom/coderBOT) | 37 | CoderBOT - 用 Telegram 控制你常用的 AI 编程 CLI | [SAFE](https://agentskillshub.top/skill/Tommertom/coderBOT/) |
| [alhinawi/telegram-notifier](https://github.com/alhinawi/telegram-notifier) | 35 | Telegram 通知插件和 skill，适用于 AI agent（Antigravity、Claude Code、Codex、Cursor、Windsurf… | [SAFE](https://agentskillshub.top/skill/alhinawi/telegram-notifier/) |
| [soulknight666/telegram-account-orchestrator](https://github.com/soulknight666/telegram-account-orchestrator) | 34 | 自托管 Telegram 多账号管理，支持 Web UI、CLI、Bot、MCP、Telethon 和 Telegram Desktop tdata 导入。 | [SAFE](https://agentskillshub.top/skill/soulknight666/telegram-account-orchestrator/) |
| [hlibsuslov/telegram-bot-ui](https://github.com/hlibsuslov/telegram-bot-ui) | 31 | UI/UX skill for the whole interface of a Telegram bot, for Claude Code, Codex, Cursor, Gemini CLI and Copilot: screens, texts, keyboards, navigation,… | [SAFE](https://agentskillshub.top/skill/hlibsuslov/telegram-bot-ui/) |
| [archetyx/telegram-mcp-server](https://github.com/archetyx/telegram-mcp-server) | 30 | 通过 Telegram 远程控制 AI 编程助手（Claude Code/Codex） | [SAFE](https://agentskillshub.top/skill/archetyx/telegram-mcp-server/) |
| [mmr710/nightmux](https://github.com/mmr710/nightmux) | 28 | Telegram 运行 Claude Code、Codex、终端 agent；每主题一 tmux 会话，监控上下文和限额，锁定时暂存。Python 标准库，无… | [SAFE](https://agentskillshub.top/skill/mmr710/nightmux/) |
| [AvivK5498/Golem](https://github.com/AvivK5498/Golem) | 27 | 自托管的个人 AI agent 创建与管理平台。每个 agent 拥有独立 Telegram bot、persona、工具、记忆和 skills。基于 Mas… | [SAFE](https://agentskillshub.top/skill/AvivK5498/Golem/) |
| [Zulut30/premium-telegram-emoji](https://github.com/Zulut30/premium-telegram-emoji) | 27 | 275+个Telegram emoji目录，含ID和预览；Claude Code Skill、目录更新机器人、GitHub Pages自动部署 | [SAFE](https://agentskillshub.top/skill/Zulut30/premium-telegram-emoji/) |
| [jsayubi/ccgram](https://github.com/jsayubi/ccgram) | 27 | 通过 Telegram 控制 Claude Code：远程通知、权限审批和按键注入 | [CAUTION](https://agentskillshub.top/skill/jsayubi/ccgram/) |
| [petrludwig-collab/Agent2Telegram](https://github.com/petrludwig-collab/Agent2Telegram) | 25 | 将编码 agent（Claude Code、Codex、Antigravity）连接到 Telegram。无依赖、安全。 | [SAFE](https://agentskillshub.top/skill/petrludwig-collab/Agent2Telegram/) |
| [WireCatLabs/tg-cli](https://github.com/WireCatLabs/tg-cli) | 23 | 面向 AI agents 的 Telegram CLI：终端管理整个账户、本地优先搜索、MCP server 和完整 Bot API。 | [SAFE](https://agentskillshub.top/skill/WireCatLabs/tg-cli/) |
| [yschaub/codex-telegram](https://github.com/yschaub/codex-telegram) | 21 | Telegram 机器人，提供 Codex CLI 远程访问，支持与项目交互并保留会话。 | [SAFE](https://agentskillshub.top/skill/yschaub/codex-telegram/) |
| [kcisoul/remotecode](https://github.com/kcisoul/remotecode) | 19 | 通过 Telegram 远程控制 Claude Code。 | [SAFE](https://agentskillshub.top/skill/kcisoul/remotecode/) |
| [mgaitan/telegram-acp-bot](https://github.com/mgaitan/telegram-acp-bot) | 18 | 实现 Agent Client Protocol、用于与 AI agents 交互的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/mgaitan/telegram-acp-bot/) |
| [TheStack-ai/mrstack](https://github.com/TheStack-ai/mrstack) | 16 | 通过 Telegram 运行 Claude Code，终端关闭时也能工作。pip install mrstack | [CAUTION](https://agentskillshub.top/skill/TheStack-ai/mrstack/) |
| [guzus/tg-claude](https://github.com/guzus/tg-claude) | 14 | Claude Code 的 Telegram/Discord 客户端 | [SAFE](https://agentskillshub.top/skill/guzus/tg-claude/) |
| [hada0127/cc-telegram](https://github.com/hada0127/cc-telegram) | 14 | Claude Code 的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/hada0127/cc-telegram/) |
| [dewil/claude-control](https://github.com/dewil/claude-control) | 12 | Manage Claude Code and Codex agents across projects: remote sessions, background tasks, Telegram control, and a web panel for answering questions and… | [UNSAFE](https://agentskillshub.top/skill/dewil/claude-control/) |
| [sleeyax/claude-code-session-bot](https://github.com/sleeyax/claude-code-session-bot) | 12 | Telegram 机器人，离开电脑时预热 Claude Code 会话 | [SAFE](https://agentskillshub.top/skill/sleeyax/claude-code-session-bot/) |
| [kawaiipantsu/telegramdigger](https://github.com/kawaiipantsu/telegramdigger) | 10 | 用于 Linux 终端的 Telegram Bot API 实现，支持 OSINT、信息整理及消息撤回、删除和获取；由网页工具经 Claude 转为 C++。 | [CAUTION](https://agentskillshub.top/skill/kawaiipantsu/telegramdigger/) |
| [lucashcaraujo/claude-telegram](https://github.com/lucashcaraujo/claude-telegram) | 9 | tgcc：通过 Telegram 控制 Claude Code，编辑文件、运行命令和管理项目。 | [SAFE](https://agentskillshub.top/skill/lucashcaraujo/claude-telegram/) |
| [NotMmd/tgharness](https://github.com/NotMmd/tgharness) | 8 | 面向AI agent的Telegram CLI与本地MCP服务器，经MTProto或HTTP Bot API管理用户账号与机器人，搜索聊天并在发送前检查消息。 | [SAFE](https://agentskillshub.top/skill/NotMmd/tgharness/) |
| [edwardjones7/keepos](https://github.com/edwardjones7/keepos) | 8 | 常驻 Obsidian 库的个人 agent：无头 Claude Code、Telegram、专项 agent、定时任务、实时浏览器接管与 3D 脑图。 | [UNSAFE](https://agentskillshub.top/skill/edwardjones7/keepos/) |
| [moeacgx/cc-switch-bot](https://github.com/moeacgx/cc-switch-bot) | 8 | 用于管理 Claude Code / Codex / Gemini provider 切换的 Telegram Bot，部署于 Cloudflare Work… | [CAUTION](https://agentskillshub.top/skill/moeacgx/cc-switch-bot/) |
| [nguyencaotai1969/telegram-bot-router](https://github.com/nguyencaotai1969/telegram-bot-router) | 8 | 通过 Telegram 控制 Claude Code：一个机器人、一个群组，每个话题对应独立项目文件夹，支持双向传输照片和文件。 | [SAFE](https://agentskillshub.top/skill/nguyencaotai1969/telegram-bot-router/) |
| [qwwiwi/codex-cli-telegram-plugin](https://github.com/qwwiwi/codex-cli-telegram-plugin) | 8 | OpenAI Codex CLI 的 Telegram 个人 agent，基于 Codex app-server，支持自主工作、并行会话、状态卡、小组件与自检 | [CAUTION](https://agentskillshub.top/skill/qwwiwi/codex-cli-telegram-plugin/) |
| [0xkaz/codex-gemini-telegram-bridge](https://github.com/0xkaz/codex-gemini-telegram-bridge) | 7 | 通过单个授权聊天运行 Codex CLI 和 Gemini CLI 的 Telegram 桥接器 | [SAFE](https://agentskillshub.top/skill/0xkaz/codex-gemini-telegram-bridge/) |
| [choiyounggi/cliclaw](https://github.com/choiyounggi/cliclaw) | 7 | Telegram手机控制Mac上的Claude Code、Codex、Pi、Gemini：发任务、看进度、批危险命令；支持独立会话、确认和launchd自启。 | [SAFE](https://agentskillshub.top/skill/choiyounggi/cliclaw/) |
| [kky42/anyagent](https://github.com/kky42/anyagent) | 7 | 通过 Telegram 运行 Codex、Claude 或 Pi。 | [SAFE](https://agentskillshub.top/skill/kky42/anyagent/) |
| [azalio/claude-telegram-skill](https://github.com/azalio/claude-telegram-skill) | 6 | Claude Code 的 Telegram bridge skill：完成通知、非阻塞双向聊天、多会话、无需守护进程 | [SAFE](https://agentskillshub.top/skill/azalio/claude-telegram-skill/) |
| [ortegarod/openclaw-vps-deploy](https://github.com/ortegarod/openclaw-vps-deploy) | 6 | 用一条命令从电脑将个人 OpenClaw agent 部署到全新 Ubuntu VPS，连接 Claude 和 Telegram 机器人，加固服务器并全天候运… | [SAFE](https://agentskillshub.top/skill/ortegarod/openclaw-vps-deploy/) |
| [probelabs/afk](https://github.com/probelabs/afk) | 6 | 通过 Telegram 远程控制和审批 Claude Code。零依赖，仅使用 Node.js 18+ 内置功能。 | [SAFE](https://agentskillshub.top/skill/probelabs/afk/) |
| [simontt88/thronglets](https://github.com/simontt88/thronglets) | 6 | 从 Telegram 启动 AI 编程 agents，每个都有名称、像素画头像和工作区，统一管理 Cursor、Claude Code 和 Codex。 | [SAFE](https://agentskillshub.top/skill/simontt88/thronglets/) |
| [stebou/claude-code-telegram-gcp](https://github.com/stebou/claude-code-telegram-gcp) | 6 | 通过 Telegram Bot 控制 Claude Code CLI，支持读写代码、执行命令、网页搜索和实时交互。 | [CAUTION](https://agentskillshub.top/skill/stebou/claude-code-telegram-gcp/) |
| [HNF-FRN/Reel-watcher-telegram-Agent](https://github.com/HNF-FRN/Reel-watcher-telegram-Agent) | 5 | Telegram bot 识别短视频，Claude Code 在 Windows PC 规划构建，逐令手机确认；关机后 Cloudflare Worker 回复 | [SAFE](https://agentskillshub.top/skill/HNF-FRN/Reel-watcher-telegram-Agent/) |
| [Hormold/cursor-telegram-bot](https://github.com/Hormold/cursor-telegram-bot) | 5 | 用于管理 Cursor AI Background Composers 的 Telegram 机器人，支持智能任务管理和实时监控。 | [SAFE](https://agentskillshub.top/skill/Hormold/cursor-telegram-bot/) |
| [KhanbalaRashidov/telepath](https://github.com/KhanbalaRashidov/telepath) | 5 | Telegram 向本机 agent 发任务，查看并审批风险，生成 Git 分支。支持 Claude Code/Gemini/Codex/Aider，跨平台… | [SAFE](https://agentskillshub.top/skill/KhanbalaRashidov/telepath/) |
| [asianviking/pochi](https://github.com/asianviking/pochi) | 5 | 支持多文件夹工作区的多模型 AI agent Telegram 机器人。 | [SAFE](https://agentskillshub.top/skill/asianviking/pochi/) |
| [danimoya/Claude-B](https://github.com/danimoya/Claude-B) | 5 | 支持后台运行的 Claude Code 封装，异步工作流、会话管理、多主机编排；集成 Telegram、TTS-STT 和多 LLM 转录结构化提示词流程 | [CAUTION](https://agentskillshub.top/skill/danimoya/Claude-B/) |
| [helderpgoncalves/feedbot](https://github.com/helderpgoncalves/feedbot) | 5 | 将社区聊天转化为结构化的产品待办列表，包含 Telegram、仪表盘以及适用于 Claude Code 的 MCP。 | [SAFE](https://agentskillshub.top/skill/helderpgoncalves/feedbot/) |
| [junecv/vibeIDE](https://github.com/junecv/vibeIDE) | 5 | 手机编程。提供 Claude Code 的 Telegram 机器人。从电脑开始，在手机继续。 | [SAFE](https://agentskillshub.top/skill/junecv/vibeIDE/) |
| [zertac/TeleClaude](https://github.com/zertac/TeleClaude) | 5 | Windows 上的 Telegram 机器人，用于 Claude CLI，支持远程控制、对话持久化、工作目录管理、文件传输和自动重启服务。 | [SAFE](https://agentskillshub.top/skill/zertac/TeleClaude/) |
| [switchroom/switchroom](https://github.com/switchroom/switchroom) | 0 | 通过 Telegram 全天候运行 Claude Code，使用 Claude Pro/Max 订阅。 | [CAUTION](https://agentskillshub.top/skill/switchroom/switchroom/) |

<a id="type-framework"></a>
## 🧱 框架与 MCP

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-framework)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/EvilFreelancer/tgfake"><img src="assets/previews/EvilFreelancer__tgfake.jpg" width="260" alt="EvilFreelancer/tgfake"></a><br><sub><a href="https://github.com/EvilFreelancer/tgfake">EvilFreelancer/tgfake</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/metawka/tg-bot-ultra-skill"><img src="assets/previews/metawka__tg-bot-ultra-skill.jpg" width="260" alt="metawka/tg-bot-ultra-skill"></a><br><sub><a href="https://github.com/metawka/tg-bot-ultra-skill">metawka/tg-bot-ultra-skill</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [aiogram/aiogram](https://github.com/aiogram/aiogram) | 6.0k | 基于 asyncio 的现代全异步 Python Telegram Bot API 框架 | [SAFE](https://agentskillshub.top/skill/aiogram/aiogram/) |
| [chigwell/telegram-mcp](https://github.com/chigwell/telegram-mcp) | 2.3k | 由 Telethon 驱动的 Telegram MCP server，支持 MCP 客户端管理聊天、群组、消息、媒体、联系人和设置。 | [SAFE](https://agentskillshub.top/skill/chigwell/telegram-mcp/) |
| [szastupov/aiotg](https://github.com/szastupov/aiotg) | 376 | 用于构建 Telegram 机器人的异步 Python 库 | [SAFE](https://agentskillshub.top/skill/szastupov/aiotg/) |
| [dryeab/mcp-telegram](https://github.com/dryeab/mcp-telegram) | 257 | Telegram 的 MCP Server | [SAFE](https://agentskillshub.top/skill/dryeab/mcp-telegram/) |
| [noXplode/aiogram_calendar](https://github.com/noXplode/aiogram_calendar) | 190 | Aiogram Telegram 机器人的日期选择工具和内联日历 | [SAFE](https://agentskillshub.top/skill/noXplode/aiogram_calendar/) |
| [jossalgon/StableDiffusionTelegram](https://github.com/jossalgon/StableDiffusionTelegram) | 131 | StableDiffusionTelegram 是一个通过 Telegram 机器人使用 stable diffusion 生成图像的工具。 | [SAFE](https://agentskillshub.top/skill/jossalgon/StableDiffusionTelegram/) |
| [arturboyun/AiogramBotTemplate](https://github.com/arturboyun/AiogramBotTemplate) | 128 | Telegram 机器人开发的快速入门模板 | [SAFE](https://agentskillshub.top/skill/arturboyun/AiogramBotTemplate/) |
| [BaggerFast/AiogramTemplate](https://github.com/BaggerFast/AiogramTemplate) | 114 | 这是一个使用 aiogram 的 Telegram 机器人模板 | [SAFE](https://agentskillshub.top/skill/BaggerFast/AiogramTemplate/) |
| [netbriler/aiogram-peewee-template](https://github.com/netbriler/aiogram-peewee-template) | 95 | Telegram Bot API 模板，使用 aiogram、peewee 和 Docker | [SAFE](https://agentskillshub.top/skill/netbriler/aiogram-peewee-template/) |
| [andrew000/aiogram-template](https://github.com/andrew000/aiogram-template) | 94 | Telegram 机器人模板：aiogram、i18n、SQLAlchemy+Alembic、PostgreSQL、Redis、Caddy Server、Do… | [SAFE](https://agentskillshub.top/skill/andrew000/aiogram-template/) |
| [serejaris/telegram-skills](https://github.com/serejaris/telegram-skills) | 66 | Telegram Bot API 10.2 的 Agent Skills：结构化文章、媒体上传、摘要和流式 AI 回复 | [SAFE](https://agentskillshub.top/skill/serejaris/telegram-skills/) |
| [TamilBots/TamiliniMusic](https://github.com/TamilBots/TamiliniMusic) | 59 | Telegram 群组音乐语音聊天机器人，免费开源。 | [SAFE](https://agentskillshub.top/skill/TamilBots/TamiliniMusic/) |
| [realkarych/aioplate](https://github.com/realkarych/aioplate) | 55 | Python Aiogram Telegram 机器人创建模板 | [SAFE](https://agentskillshub.top/skill/realkarych/aioplate/) |
| [leshchenko1979/fast-mcp-telegram](https://github.com/leshchenko1979/fast-mcp-telegram) | 51 | 面向 AI agents 的 Telegram MCP 网关：8 个工具，支持多租户 HTTP/stdio 和 MTProto | [SAFE](https://agentskillshub.top/skill/leshchenko1979/fast-mcp-telegram/) |
| [mamashin/tg-bot-fastapi-aiogram](https://github.com/mamashin/tg-bot-fastapi-aiogram) | 50 | FastAPI 与 Aiogram Telegram 机器人模板 | [SAFE](https://agentskillshub.top/skill/mamashin/tg-bot-fastapi-aiogram/) |
| [nessshon/aiogram-tonconnect](https://github.com/nessshon/aiogram-tonconnect) | 49 | aiogram-tonconnect：用于将 TON Connect UI 集成到 aiogram Telegram 机器人中。 | [SAFE](https://agentskillshub.top/skill/nessshon/aiogram-tonconnect/) |
| [ifokeev/telegram-ai-agent](https://github.com/ifokeev/telegram-ai-agent) | 47 | Telegram AI Agent：用于创建 AI Telegram 机器人的 Python 库 | [SAFE](https://agentskillshub.top/skill/ifokeev/telegram-ai-agent/) |
| [qpd-v/mcp-communicator-telegram](https://github.com/qpd-v/mcp-communicator-telegram) | 46 | 通过 Telegram 与用户通信的 MCP 服务器，可通过 Telegram 机器人提问并接收回复。 | [SAFE](https://agentskillshub.top/skill/qpd-v/mcp-communicator-telegram/) |
| [timoncool/telegram-api-mcp](https://github.com/timoncool/telegram-api-mcp) | 41 | Telegram Bot API MCP 服务器，覆盖 v9.6，支持元模式、限流和熔断器。TypeScript | [SAFE](https://agentskillshub.top/skill/timoncool/telegram-api-mcp/) |
| [coderroleggg/telegram-bot-mcp](https://github.com/coderroleggg/telegram-bot-mcp) | 37 | Telegram Bot 的 MCP | [SAFE](https://agentskillshub.top/skill/coderroleggg/telegram-bot-mcp/) |
| [EvilFreelancer/tgfake](https://github.com/EvilFreelancer/tgfake) | 23 | 离线 Telegram Bot API，用于测试机器人、Mini Apps 和 LLM 集成。 | [SAFE](https://agentskillshub.top/skill/EvilFreelancer/tgfake/) |
| [keyvanarasteh/workers-lab](https://github.com/keyvanarasteh/workers-lab) | 20 | 用于在 Cloudflare Workers 和 Telegram Serverless 上构建安全 Telegram 机器人的开源实验室 | [SAFE](https://agentskillshub.top/skill/keyvanarasteh/workers-lab/) |
| [LNX-USER/telegram-mini-app-template](https://github.com/LNX-USER/telegram-mini-app-template) | 19 | Telegram Mini App:Django/React/aiogram/Docker,卡/Stars/TON,免token,适配Claude/Cursor | [SAFE](https://agentskillshub.top/skill/LNX-USER/telegram-mini-app-template/) |
| [ProKaiiddo/BotAlto](https://github.com/ProKaiiddo/BotAlto) | 18 | BotAlto 是开源的 Telegram bots 托管管理平台，支持创建、部署多个 bots、自定义命令和实时控制。 | [SAFE](https://agentskillshub.top/skill/ProKaiiddo/BotAlto/) |
| [mcieric/telegram-ai-bot-template](https://github.com/mcieric/telegram-ai-bot-template) | 15 | 基于 OpenAI 的极简 AI Telegram 机器人模板 | [SAFE](https://agentskillshub.top/skill/mcieric/telegram-ai-bot-template/) |
| [Vicious-Cycle/shirdal](https://github.com/Vicious-Cycle/shirdal) | 12 | 异步Python框架支持Telegram Bot API 10.5及MTProto 2.0，含HybridAdapter、Rust加密、FSM与llms.txt | [CAUTION](https://agentskillshub.top/skill/Vicious-Cycle/shirdal/) |
| [TheOpenPrimary/giskard](https://github.com/TheOpenPrimary/giskard) | 11 | Telegram 和 Facebook Messenger 机器人开源引擎 | [SAFE](https://agentskillshub.top/skill/TheOpenPrimary/giskard/) |
| [maratx86/aiogram-timepicker](https://github.com/maratx86/aiogram-timepicker) | 11 | 适用于 Python 编写的 aiogram Telegram 机器人的简单内联时间选择工具。 | [SAFE](https://agentskillshub.top/skill/maratx86/aiogram-timepicker/) |
| [BrainDAO/mcp-telegram](https://github.com/BrainDAO/mcp-telegram) | 9 | 用于与 Telegram 频道交互的 Model Context Protocol 服务器 | [SAFE](https://agentskillshub.top/skill/BrainDAO/mcp-telegram/) |
| [habitual69/cutimagebg_bot](https://github.com/habitual69/cutimagebg_bot) | 7 | 背景移除机器人：使用 AI 图像处理移除图片背景的 Telegram bot。 | [SAFE](https://agentskillshub.top/skill/habitual69/cutimagebg_bot/) |
| [pengming273/TelegramAirdropBountyBot](https://github.com/pengming273/TelegramAirdropBountyBot) | 7 | TelegramAirdropBountyBot | [SAFE](https://agentskillshub.top/skill/pengming273/TelegramAirdropBountyBot/) |
| [abbosahmad/telegram-premium-emojis](https://github.com/abbosahmad/telegram-premium-emojis) | 6 | Telegram Bot Premium Custom Emojis、Aiogram 3 卡片界面、内联按钮自定义表情图标和表情包扫描工具包与 AI Agen… | [SAFE](https://agentskillshub.top/skill/abbosahmad/telegram-premium-emojis/) |
| [azdaev/tgmock](https://github.com/azdaev/tgmock) | 6 | 用于测试机器人的 Fake Telegram API server，支持 pytest 插件和 Claude Code MCP server | [SAFE](https://agentskillshub.top/skill/azdaev/tgmock/) |
| [TgCaller/TgCaller](https://github.com/TgCaller/TgCaller) | 5 | 用于在 Telegram 机器人中处理高质量群组通话的开源库。 | [SAFE](https://agentskillshub.top/skill/TgCaller/TgCaller/) |
| [metawka/tg-bot-ultra-skill](https://github.com/metawka/tg-bot-ultra-skill) | 5 | 用于基于 Bot API 10.x 富消息构建 Telegram 机器人的 Claude Code skill，附带 BotFather MCP 服务器。 | [SAFE](https://agentskillshub.top/skill/metawka/tg-bot-ultra-skill/) |
| [skrashevich/telegram-mock-ai](https://github.com/skrashevich/telegram-mock-ai) | 5 | 模拟 Telegram Bot API 服务器，使用 LLM 生成响应 | [SAFE](https://agentskillshub.top/skill/skrashevich/telegram-mock-ai/) |
| [andrebuilds/hermes](https://github.com/andrebuilds/hermes) | 2 | 通过共享的 TypeScript 核心发送 AI agents、CLI 和 MCP 工具消息 | [SAFE](https://agentskillshub.top/skill/andrebuilds/hermes/) |

<a id="type-utility"></a>
## 🧰 实用工具

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-utility)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [groupultra/telegram-search](https://github.com/groupultra/telegram-search) | 4.2k | 导出并模糊搜索 Telegram 聊天记录 | [SAFE](https://agentskillshub.top/skill/groupultra/telegram-search/) |
| [SpEcHiDe/AnyDLBot](https://github.com/SpEcHiDe/AnyDLBot) | 395 | 开源 GPLv3 一体化 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/SpEcHiDe/AnyDLBot/) |
| [patheticGeek/torrent-aio-bot](https://github.com/patheticGeek/torrent-aio-bot) | 328 | 用于通过网站和 Telegram bot 搜索和下载种子的工具 | [SAFE](https://agentskillshub.top/skill/patheticGeek/torrent-aio-bot/) |
| [Priler/samurai](https://github.com/Priler/samurai) | 313 | Telegram 自动审核机器人，支持举报、日志、脏话过滤、反垃圾 AI、NSFW 检测 AI 等。 | [SAFE](https://agentskillshub.top/skill/Priler/samurai/) |
| [fabston/Telegram-Airdrop-Bot](https://github.com/fabston/Telegram-Airdrop-Bot) | 215 | 管理你的 Telegram 空投，支持 ERC-20、BEP-20 等代币。 | [SAFE](https://agentskillshub.top/skill/fabston/Telegram-Airdrop-Bot/) |
| [akynazh/tg-search-bot](https://github.com/akynazh/tg-search-bot) | 202 | 用于搜索和自动保存的智能 AI Telegram 机器人。 | [SAFE](https://agentskillshub.top/skill/akynazh/tg-search-bot/) |
| [TheCaduceus/FileStreamBot](https://github.com/TheCaduceus/FileStreamBot) | 134 | 开源 Python Telegram 机器人，通过 HTTP 传输 Telegram 文件。 | [CAUTION](https://agentskillshub.top/skill/TheCaduceus/FileStreamBot/) |
| [Derrors/reelay](https://github.com/Derrors/reelay) | 129 | 自托管的 Telegram → 115 网盘自动转存：AI 识别分享链接，审批后转存并按 Jellyfin/Emby 规范整理入库 | [SAFE](https://agentskillshub.top/skill/Derrors/reelay/) |
| [callsmusic/vcpb](https://github.com/callsmusic/vcpb) | 121 | 未维护的 Telegram 语音聊天机器人，使用 MPV，支持队列、串流和 YouTube。 | [SAFE](https://agentskillshub.top/skill/callsmusic/vcpb/) |
| [noob-mukesh/MukeshRobot](https://github.com/noob-mukesh/MukeshRobot) | 117 | python编写telegram群管与AI机器人python-telegram-bot/telethon/pyrogram/sqlalchemy/mongodb | [SAFE](https://agentskillshub.top/skill/noob-mukesh/MukeshRobot/) |
| [assimon/ai-anti-bot](https://github.com/assimon/ai-anti-bot) | 111 | 基于 AI 的 Telegram 反广告机器人 | [SAFE](https://agentskillshub.top/skill/assimon/ai-anti-bot/) |
| [joeseesun/AIGC_Telegram_Bot](https://github.com/joeseesun/AIGC_Telegram_Bot) | 102 | 用 GPT4 辅助开发的 Telegram 机器人：抓取指定 Twitter ID 的推文，翻译成中文并发送到 Telegram。 | [SAFE](https://agentskillshub.top/skill/joeseesun/AIGC_Telegram_Bot/) |
| [ruitunion-org/feedback-bot](https://github.com/ruitunion-org/feedback-bot) | 66 | 开源免费的 Telegram Bot，让多个用户在同一聊天中匿名交流。 | [SAFE](https://agentskillshub.top/skill/ruitunion-org/feedback-bot/) |
| [gth-ai/reclip-telegram-bot](https://github.com/gth-ai/reclip-telegram-bot) | 58 | 自托管 Telegram 机器人，可从 YouTube、TikTok、Instagram 等网站下载媒体，基于 reclip + yt-dlp。 | [SAFE](https://agentskillshub.top/skill/gth-ai/reclip-telegram-bot/) |
| [vibe-with-me-tools/agent-reachout](https://github.com/vibe-with-me-tools/agent-reachout) | 58 | 让 Claude Code 在完成工作或需要决策时通过 Telegram 联系你 | [SAFE](https://agentskillshub.top/skill/vibe-with-me-tools/agent-reachout/) |
| [sliday/telegram-ai-digest](https://github.com/sliday/telegram-ai-digest) | 57 | 使用 Claude AI 总结、Replicate API 生成图片，自动整理 Telegram 消息并发送至已保存消息。 | [SAFE](https://agentskillshub.top/skill/sliday/telegram-ai-digest/) |
| [matterai/DataKitsune](https://github.com/matterai/DataKitsune) | 55 | DataKitsune：开源 Telegram 机器人，自动索引个人或群聊中的链接内容，便于按内容搜索和访问共享资源。 | [SAFE](https://agentskillshub.top/skill/matterai/DataKitsune/) |
| [LearningBotsOfficial/NomadeHelpBot](https://github.com/LearningBotsOfficial/NomadeHelpBot) | 54 | Nomad — 基于 Pyrogram 的 Telegram 群组管理机器人，含反垃圾、锁定、内联界面和审核功能。开源，须保留署名，不得转售或改名。 | [CAUTION](https://agentskillshub.top/skill/LearningBotsOfficial/NomadeHelpBot/) |
| [AI-XMLY/nodeseek-rss-telegram-bot](https://github.com/AI-XMLY/nodeseek-rss-telegram-bot) | 29 | 将 RSS 推送到 Telegram 的机器人，支持关键词过滤、多用户订阅、SQLite 和 Docker | [SAFE](https://agentskillshub.top/skill/AI-XMLY/nodeseek-rss-telegram-bot/) |
| [belaytzev/Telebrief](https://github.com/belaytzev/Telebrief) | 29 | Telegram频道和聊天的个人摘要：总结讨论串，提取要点，提供带链接和背景的每日或每周简报。 | [SAFE](https://agentskillshub.top/skill/belaytzev/Telebrief/) |
| [kstonekuan/telegram-notification-mcp](https://github.com/kstonekuan/telegram-notification-mcp) | 22 | 用于发送 Telegram 通知的简单 MCP 服务器 | [SAFE](https://agentskillshub.top/skill/kstonekuan/telegram-notification-mcp/) |
| [bbharathbala/actual-budget-telegram-bot](https://github.com/bbharathbala/actual-budget-telegram-bot) | 18 | 基于 Actual Budget 的家庭开支追踪 Telegram 机器人。无 LLM、无 AI 成本。支持小票扫描、分类自动学习、标签、转账和每日提醒。 | [SAFE](https://agentskillshub.top/skill/bbharathbala/actual-budget-telegram-bot/) |
| [abirxdhack/Chat-ID-Bot-Aio](https://github.com/abirxdhack/Chat-ID-Bot-Aio) | 13 | Chat ID Bot Aiogram 是使用 Python 和 @aiogram 构建的 Telegram 机器人，可通过键盘界面获取用户、群组、频道和机器… | [SAFE](https://agentskillshub.top/skill/abirxdhack/Chat-ID-Bot-Aio/) |
| [sean-nicholas/parrot](https://github.com/sean-nicholas/parrot) | 13 | 使用 wit.ai 转写语音消息的 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/sean-nicholas/parrot/) |
| [AIOPrivacy/AIOPrivacyBot](https://github.com/AIOPrivacy/AIOPrivacyBot) | 12 | 注重用户隐私、提供多种功能的类命令行 Telegram 机器人。 | [SAFE](https://agentskillshub.top/skill/AIOPrivacy/AIOPrivacyBot/) |
| [1995parham/ELBoT](https://github.com/1995parham/ELBoT) | 10 | 面向人和 AI agents 的个人 Telegram 秘书：用户态 MTProto 客户端，支持 MCP server、多账号、草稿、提醒、标签和规则监视器 | [SAFE](https://agentskillshub.top/skill/1995parham/ELBoT/) |
| [kyujin-cho/claude-code-remote](https://github.com/kyujin-cho/claude-code-remote) | 10 | Claude Code hook 与 Telegram Bot：通知权限请求并接收决定。 | [CAUTION](https://agentskillshub.top/skill/kyujin-cho/claude-code-remote/) |
| [pabletos/Hubot-Warframe](https://github.com/pabletos/Hubot-Warframe) | 8 | 一个用于 Telegram 的开源 Warframe 机器人 | [SAFE](https://agentskillshub.top/skill/pabletos/Hubot-Warframe/) |
| [Kiryoko/claude-code-changelog-telegram-bot](https://github.com/Kiryoko/claude-code-changelog-telegram-bot) | 6 | 监控 Claude Code 更新并将版本通知发布到 Telegram 频道，支持去重与重试。 | [SAFE](https://agentskillshub.top/skill/Kiryoko/claude-code-changelog-telegram-bot/) |
| [xx0x0/video-transcript-bot](https://github.com/xx0x0/video-transcript-bot) | 6 | Telegram Bot 提取抖音、X/Twitter、YouTube、Bilibili视频文案并用本地 AI 总结，完全在 Mac 本地运行 | [SAFE](https://agentskillshub.top/skill/xx0x0/video-transcript-bot/) |
| [jielosc/EigenDigest_bot](https://github.com/jielosc/EigenDigest_bot) | 5 | Telegram 信息聚合机器人：定时抓取 RSS、新闻网站和微信公众号内容，经 LLM 摘要后每日推送。 | [SAFE](https://agentskillshub.top/skill/jielosc/EigenDigest_bot/) |
| [smurftyy/Whispr](https://github.com/smurftyy/Whispr) | 5 | AI Telegram 提醒机器人：使用 chrono-node 解析日程，Bull/Redis 队列与通知管理。在线运行。 | [CAUTION](https://agentskillshub.top/skill/smurftyy/Whispr/) |

<a id="type-fun"></a>
## 🎲 娱乐与学习

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-fun)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [lmcsu/qq-neural-anime-tg](https://github.com/lmcsu/qq-neural-anime-tg) | 143 | 通过QQ新AI将照片转换为2D动漫画的Telegram机器人 | [SAFE](https://agentskillshub.top/skill/lmcsu/qq-neural-anime-tg/) |
| [PythonHubStudio/aiogram-3-course-telegram-bot](https://github.com/PythonHubStudio/aiogram-3-course-telegram-bot) | 126 | 每个播放列表视频代码分别位于lesson_1等文件夹；Python Hub Studio的Python+aiogram 3 Telegram bot课程代码；… | [SAFE](https://agentskillshub.top/skill/PythonHubStudio/aiogram-3-course-telegram-bot/) |
| [LlmKira/Alice](https://github.com/LlmKira/Alice) | 101 | 自主数字伴侣——压力场引擎 + Telegram userbot / Infinite Axis Utility Systems | [SAFE](https://agentskillshub.top/skill/LlmKira/Alice/) |
| [y9san9/prizebot](https://github.com/y9san9/prizebot) | 84 | 开源 Telegram 机器人，使用 random.org 随机抽取奖品，用 Kotlin 编写 | [SAFE](https://agentskillshub.top/skill/y9san9/prizebot/) |
| [turmyshevd/openclawgotchi](https://github.com/turmyshevd/openclawgotchi) | 55 | Raspberry Pi 上的 AI Tamagotchi，带 E-Ink 面孔的智能生命体 | [SAFE](https://agentskillshub.top/skill/turmyshevd/openclawgotchi/) |
| [SWel1a/QuizBot](https://github.com/SWel1a/QuizBot) | 11 | Blossom languagemaid 是你在 Telegram 上的个人语言学习助手。 | [SAFE](https://agentskillshub.top/skill/SWel1a/QuizBot/) |
| [Moorgan21/bluechat](https://github.com/Moorgan21/bluechat) | 5 | 开源匿名 Telegram 聊天机器人，支持随机匹配、用户资料、安全消息、匿名交流、定向发现和 AI 内容审核。 | [SAFE](https://agentskillshub.top/skill/Moorgan21/bluechat/) |
| [RSaied/telegram-bot-serverless](https://github.com/RSaied/telegram-bot-serverless) | 5 | 开源全功能 Telegram 机器人，完全运行在 Telegram Serverless 上 | [SAFE](https://agentskillshub.top/skill/RSaied/telegram-bot-serverless/) |
| [radyakaze/teleduckai](https://github.com/radyakaze/teleduckai) | 5 | 使用 Deno 构建的 Telegram 机器人，由 Duck.ai 提供支持 | [SAFE](https://agentskillshub.top/skill/radyakaze/teleduckai/) |

<a id="type-business"></a>
## 💼 商业与运营

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/telegram-bot/#type-business)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [KEV0143/Telegram-MedicalBot](https://github.com/KEV0143/Telegram-MedicalBot) | 2.1k | Telegram 用户支持系统：通过工单系统处理问题，并基于知识库和 AI 为客服生成回复 | [SAFE](https://agentskillshub.top/skill/KEV0143/Telegram-MedicalBot/) |
| [MiHaKun/Telegram-interactive-bot](https://github.com/MiHaKun/Telegram-interactive-bot) | 367 | Telegram开源双向机器人，避免垃圾信息，让受限客户顺利联系你，支持后台分组和简易CRM。 | [SAFE](https://agentskillshub.top/skill/MiHaKun/Telegram-interactive-bot/) |
| [ilyarolf/AiogramShopBot](https://github.com/ilyarolf/AiogramShopBot) | 260 | 基于 Aiogram 3 的开源 Telegram 电商机器人，支持数字和实体商品销售、加密货币支付及推荐系统。 | [SAFE](https://agentskillshub.top/skill/ilyarolf/AiogramShopBot/) |
| [uerax/all-in-one-bot](https://github.com/uerax/all-in-one-bot) | 190 | Telegram机器人：DeFi实时链上数据分析、聪明地址追踪和交易监控。 | [CAUTION](https://agentskillshub.top/skill/uerax/all-in-one-bot/) |
| [trizin/Telegram-Airdrop-Bot](https://github.com/trizin/Telegram-Airdrop-Bot) | 132 | 简单的 Telegram 空投机器人 | [SAFE](https://agentskillshub.top/skill/trizin/Telegram-Airdrop-Bot/) |
| [ButaiKirin/MaiMaiBot](https://github.com/ButaiKirin/MaiMaiBot) | 130 | 通过 Streamable HTTP 调用 McDonald's MCP 工具的 Telegram 机器人。 | [CAUTION](https://agentskillshub.top/skill/ButaiKirin/MaiMaiBot/) |
| [bxdoan/airdrop-tools](https://github.com/bxdoan/airdrop-tools) | 108 | 适用于所有 Telegram 机器人的空投工具 | [SAFE](https://agentskillshub.top/skill/bxdoan/airdrop-tools/) |
| [kaiserern/Kaiser.charon](https://github.com/kaiserern/Kaiser.charon) | 84 | Solana pump.fun 交易机器人：Telegram 筛选、策略门控、LLM 入场选择、Jupiter 执行。yunus-0x/charon 的分支。 | [CAUTION](https://agentskillshub.top/skill/kaiserern/Kaiser.charon/) |
| [guccidgi/AI-Stock-Technical-Analysis-n8n-x-FlowiseAI](https://github.com/guccidgi/AI-Stock-Technical-Analysis-n8n-x-FlowiseAI) | 79 | AI股票分析系统：Telegram机器人触发n8n工作流，通过FlowiseAI生成技术分析报告，将交易机会及财报、研究数据存入Airtable，并自动推送至… | [SAFE](https://agentskillshub.top/skill/guccidgi/AI-Stock-Technical-Analysis-n8n-x-FlowiseAI/) |
| [FlipZ3ro/robinhood-lp-bot](https://github.com/FlipZ3ro/robinhood-lp-bot) | 69 | 🐷Telegram控制Robinhood Chain LP bot：KyberSwap管理Uniswap v2/v3/v4流动性，含USDG、Nitro、ho… | [SAFE](https://agentskillshub.top/skill/FlipZ3ro/robinhood-lp-bot/) |
| [Opselon/ForexTradingBot](https://github.com/Opselon/ForexTradingBot) | 69 | ForexSignalBot是Forex市场Telegram机器人，提供实时交易信号、新闻聚合和自动转发，基于.NET 9、Clean Architectur… | [CAUTION](https://agentskillshub.top/skill/Opselon/ForexTradingBot/) |
| [Kingler16/Velora](https://github.com/Kingler16/Velora) | 53 | AI个人财富顾问：通过 Telegram 自动监控投资组合、分析市场并发送简报，基于 Claude Code，无 API 费用 | [CAUTION](https://agentskillshub.top/skill/Kingler16/Velora/) |
| [SergiySW/NanoWalletBot](https://github.com/SergiySW/NanoWalletBot) | 52 | [已停止维护] 用于 Nano 货币的开源 Telegram 机器人 | [SAFE](https://agentskillshub.top/skill/SergiySW/NanoWalletBot/) |
| [JumpCodeFrog/telegram-shop-bot](https://github.com/JumpCodeFrog/telegram-shop-bot) | 28 | Go 开源 Telegram 商店机器人：目录、Stars 和 USDT 支付、订阅、Mini App、管理后台 | [SAFE](https://agentskillshub.top/skill/JumpCodeFrog/telegram-shop-bot/) |
| [Awaisali36/stock-analysis-telegram-bot](https://github.com/Awaisali36/stock-analysis-telegram-bot) | 15 | 📈 Telegram 机器人提供美股技术数据、AI 新闻情绪和基本面分析，支持日内交易与长期投资建议 | [SAFE](https://agentskillshub.top/skill/Awaisali36/stock-analysis-telegram-bot/) |
| [UzStack/paycue](https://github.com/UzStack/paycue) | 13 | 通过 Telegram 和 Humo 机器人自动化支付的开源服务，无需法人实体即可收款。 | [CAUTION](https://agentskillshub.top/skill/UzStack/paycue/) |
| [TegroTON/ai-telegram-pay-miniapp](https://github.com/TegroTON/ai-telegram-pay-miniapp) | 11 | Tegro.Money Telegram 机器人法币入金工具：createOrder、webhook 验证器，MIT 许可，含 grammY 示例。 | [SAFE](https://agentskillshub.top/skill/TegroTON/ai-telegram-pay-miniapp/) |
| [omniores3/phpSearch](https://github.com/omniores3/phpSearch) | 10 | Telegram搜索、TG机器人、群组索引、Bot开发、Elasticsearch PHP、广告投放、AI审核、Swoole、Redis、社群工具、运营系统搭… | [SAFE](https://agentskillshub.top/skill/omniores3/phpSearch/) |
| [BlackFoxGroup/smart-support-bot](https://github.com/BlackFoxGroup/smart-support-bot) | 9 | 开源多语言 Telegram AI 客服机器人 | [SAFE](https://agentskillshub.top/skill/BlackFoxGroup/smart-support-bot/) |
| [Theraf1u/vps-multitest-bot](https://github.com/Theraf1u/vps-multitest-bot) | 8 | 通过 SSH 诊断 VPS 的 Telegram 机器人：25 项测试、PDF 报告及 OpenRouter AI 分析；服务器数据不保存、不外传，仅在测试期… | [CAUTION](https://agentskillshub.top/skill/Theraf1u/vps-multitest-bot/) |
| [mmchougule/stealth-trader](https://github.com/mmchougule/stealth-trader) | 8 | 让 AI agent 拥有自己的 Solana 钱包——替你交易，且无法追溯到它。MCP server + Telegram bot，开源。 | [CAUTION](https://agentskillshub.top/skill/mmchougule/stealth-trader/) |
| [Emadhabibnia1385/KasbBook](https://github.com/Emadhabibnia1385/KasbBook) | 7 | KasbBook 是用于管理小型企业收入、支出和财务报告的开源项目及 Telegram 机器人。 | [CAUTION](https://agentskillshub.top/skill/Emadhabibnia1385/KasbBook/) |
| [zooddd/tg-proxy-shop](https://github.com/zooddd/tg-proxy-shop) | 7 | YunHai Proxy Admin：开源 Telegram 代理售卖与多节点管理平台，支持机器人自助购买、SSH/Agent 部署 MTProto/SOCK… | [SAFE](https://agentskillshub.top/skill/zooddd/tg-proxy-shop/) |
| [Arash-Mansourpour/ultimate-crypto-trading-bot](https://github.com/Arash-Mansourpour/ultimate-crypto-trading-bot) | 6 | 用于加密货币交易分析的 Telegram 机器人，支持多源数据、Heiken Ashi、Ichimoku、Fibonacci、链上指标、社交情绪、AI 信号和… | [SAFE](https://agentskillshub.top/skill/Arash-Mansourpour/ultimate-crypto-trading-bot/) |
| [sideshift/saier](https://github.com/sideshift/saier) | 6 | 由 SideShift.ai 驱动的 Telegram 加密货币打赏机器人 | [SAFE](https://agentskillshub.top/skill/sideshift/saier/) |
| [Kpavan63/telegram-bot-dash](https://github.com/Kpavan63/telegram-bot-dash) | 5 | AI Products Bot：搜索并订购 Amazon、Flipkart、Meesho 上的 AI 产品。 | [SAFE](https://agentskillshub.top/skill/Kpavan63/telegram-bot-dash/) |

**安全评级**是 AgentSkillsHub 对仓库 README 和安装步骤的评级。*待评级*表示目录还没评到它。

预览图是各项目 README 里图片的缩小副本,只收录采用宽松许可证的项目,版权归原作者所有。来源和许可证见 [assets/previews/NOTICE.md](assets/previews/NOTICE.md)。如需移除请提 issue。

## 相关合集

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) —— 同样做法的合集。

## 推荐仓库

提一个 issue 附上 GitHub 链接。它会走和每个条目一样的评审;决定上不上榜的是上面的规则,不是星数。

---

机器可读版本:[`data/skills.json`](data/skills.json)。生成于 2027-01-01。
