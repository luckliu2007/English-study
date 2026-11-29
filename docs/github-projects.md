# GitHub 项目精选

这一页只收录更适合长期使用的 GitHub 英语学习项目。选择标准：有明确学习场景、能直接练习、对中文学习者友好、项目仍有可用价值。

## 首选项目

| 项目 | 适合场景 | 推荐理由 |
| --- | --- | --- |
| [byoungd/up](https://github.com/byoungd/up)（原 English-level-up-tips） | 建立学习方法 | 中文语境下的进阶英语学习指南，适合先读路线和方法 |
| [ZuodaoTech/everyone-can-use-english](https://github.com/ZuodaoTech/everyone-can-use-english) | 口语、朗读、精读 | 内容体系完整，适合中文学习者建立长期训练框架 |
| [zyronon/TypeWords](https://github.com/zyronon/TypeWords) | 词汇、打字、复习 | 开源词汇和文章练习工具，内置四六级、雅思、托福、GRE 等词库 |
| [cuixueshe/earthworm](https://github.com/cuixueshe/earthworm) | 句子结构、输出 | 通过连词成句练英语，比单纯背单词更接近真实表达 |
| [protogenesis/New-Concept-English](https://github.com/protogenesis/New-Concept-English) | 基础语法、阅读、背诵 | 新概念英语 1-4 册笔记，适合从基础到四级/六级水平过渡 |
| [iChochy/NCE](https://github.com/iChochy/NCE) | 课文精听、单句跟读 | 新概念英语全四册在线点读（[nce.ichochy.com](https://nce.ichochy.com)），美音课文朗读、点击任意句子跟读、中英逐句对照；中文翻译由 AI 生成，可能有少量错误 |
| [shimohq/chinese-programmer-wrong-pronunciation](https://github.com/shimohq/chinese-programmer-wrong-pronunciation) | 程序员发音 | 收录大量技术词汇的正确发音和常见错误读法 |

## AI 听说与沉浸式输入（2026 新增）

2025–2026 年最活跃的一批开源英语学习项目都内置了 AI：自动转写字幕、逐句讲解、跟读打分。下面五个均已核实 2026-09 以后仍在更新。

| 项目 | 适合场景 | 推荐理由 |
| --- | --- | --- |
| [echo-loop/Echo-Loop](https://github.com/echo-loop/Echo-Loop) | 精听、跟读、复述 | 中文团队开发的 AI 听说训练 App（iOS / Android），把精听→跟读→盲听→复述→间隔复习串成闭环，带 AI 字幕转写、句子解析和跟读打分，有国内服务区和国内镜像 |
| [mengxi-ream/read-frog](https://github.com/mengxi-ream/read-frog) | 网页阅读、生词积累 | 开源浏览器扩展（“陪读蛙”），读英文网页、YouTube/Netflix 字幕时 AI 翻译并按你的水平讲解，生词直接做成闪卡按 FSRS 间隔复习 |
| [umlx5h/LLPlayer](https://github.com/umlx5h/LLPlayer) | 看剧、看视频学英语 | 面向语言学习的 Windows 播放器：双字幕、AI 生成字幕（本地 Whisper）、实时翻译、点词查词 |
| [Talljack/echo-type](https://github.com/Talljack/echo-type) | 同一材料练听说读写 | 开源听说读写一体练习工具（网页版 [echo-type.app](https://echo-type.app) 和 macOS / Windows / Linux 桌面版），导入文章、YouTube 或自建词表后，用同一份材料做听读、跟读打分、对照中文阅读和逐句打字；带 CEFR 定级和 FSRS 复习，AI 功能需自备 API Key，不登录也能本地使用 |
| [joeseesun/subcast](https://github.com/joeseesun/subcast) | 听播客、看 YouTube 学英语 | 桌面 App（“声渡”，macOS / Windows / Linux）：订阅 YouTube 频道、Apple Podcasts、小宇宙或 RSS，自动生成双语字幕（优先用官方字幕，没有就用本机语音识别，音频不出本机），可切换双语 / 中文 / 原文显示，带精读和 AI 问答；AI 功能用自己的模型服务（DeepSeek 等国内服务或 Ollama 本机模型）。2026-11 新发布，Windows 安装包暂未签名 |

## 词汇和语料数据

| 项目 | 适合场景 | 推荐理由 |
| --- | --- | --- |
| [5mdld/anki-english-mwld-decks](https://github.com/5mdld/anki-english-mwld-decks)（原 anki-english-60k-decks） | Anki 背词 | 大型英语词汇牌组，适合有 Anki 习惯的人 |
| [first20hours/google-10000-english](https://github.com/first20hours/google-10000-english) | 高频词、打字练习 | 常见英文词频列表，可用来做自己的词表或练习材料 |
| [globalwordnet/english-wordnet](https://github.com/globalwordnet/english-wordnet) | 词义网络、进阶词汇 | 开放英文 WordNet，适合查同义、反义、上下位词关系 |
| [rspeer/wordfreq](https://github.com/rspeer/wordfreq) | 词频判断 | Python 词频库，适合判断一个词是否常用（作者已宣布停止更新，词频数据停在 2021 年前后，但做常用度判断仍然可靠，见 [SUNSET.md](https://github.com/rspeer/wordfreq/blob/master/SUNSET.md)） |

## 使用优先级

1. 想先知道怎么学：读 `byoungd/up`（原 English-level-up-tips）和 `everyone-can-use-english`。
2. 想马上练：用 `TypeWords` 或 `earthworm`；想练听说用 `Echo-Loop`。
3. 想背词：用 `Anki`，再参考 `google-10000-english` 或 `anki-english-mwld-decks`。
4. 是程序员：每天看 5 个 `chinese-programmer-wrong-pronunciation` 里的技术词。

## 放进自适应计划

| 项目 | 对应能力点 | 用法 |
| --- | --- | --- |
| TypeWords | V 词汇短语 | 到期复习和新词输入 |
| earthworm | G 语法句型 / F 口语流利 | 句型补偿和输出前热身 |
| everyone-can-use-english | P 发音准确 / F 口语流利 | 朗读、复述、语音训练框架 |
| New-Concept-English | L 听力理解 / G 语法句型 | 基础精听、背诵、句型替换 |
| NCE 点读 | L 听力理解 / P 发音准确 | 新概念课文单句循环精听、跟读 |
| chinese-programmer-wrong-pronunciation | P 发音准确 | 技术词错音复习 |
| Echo-Loop | L 听力理解 / P 发音准确 / F 口语流利 | 每日精听 + 跟读打分 + 复述，自带间隔复习 |
| read-frog | R 阅读理解 / V 词汇短语 | 泛读时收集生词，导出闪卡进入复习 |
| EchoType | L 听力理解 / P 发音准确 / V 词汇短语 | 一篇材料按听→读→写顺序练透，生词进 FSRS 复习 |

## 中国环境使用建议

- GitHub 项目适合做“学习路线和素材库”，日常高频训练可以放到每日英语听力、可可英语、欧路词典、Anki 等工具里。
- 如果 GitHub 打开不稳定，优先保留项目名称和 README 链接，等网络稳定时再下载或收藏。
- 对长期项目，建议把常用词表、模板和笔记同步到本地 Markdown，避免只依赖网页收藏。

## 不再优先推荐的类型

- 只堆链接、没有学习路径的合集。
- 主要依赖付费订阅才能使用的站点。
- 需要很强自制力、但没有反馈机制的纯文章站。
- 太泛的新闻站，除非你已经有中高级阅读习惯。
