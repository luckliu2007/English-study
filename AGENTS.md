# AGENTS.md

给 AI 编程智能体（以及人类贡献者）的项目说明：在本仓库动手之前先读这一页。格式遵循 [AGENTS.md](https://agents.md/) 约定；与 [CONTRIBUTING.md](CONTRIBUTING.md) 冲突时以 CONTRIBUTING.md 为准。

## 项目是什么

面向中文学习者的英语学习资源库：按技能和场景分类的资源页、学习路线与自适应计划、打卡模板，以及带 JSON Schema 约束的结构化学习数据。网站：<https://luckliu2007.github.io/English-study/>（GitHub Pages，首页是 `index.md`）。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `README.md` / `README.en.md` | 中文 / 英文首页，两者的分类表和数据说明要同步 |
| `index.md`、`_config.yml` | 网站首页和 Jekyll 配置 |
| `docs/` | 各技能、场景和学习方法页 |
| `templates/` | 测评、打卡、错词错句本、周复盘模板 |
| `content/*.json`、`content/schema/` | 结构化数据和对应的 JSON Schema；`manifest.json` 由脚本生成，不要手改 |
| `scripts/` | 校验和生成脚本 |

## 本地检查（提交前必须通过）

```bash
pip install -r scripts/requirements.txt
python scripts/validate_content.py
python scripts/generate_manifest.py --check   # 改了 content/*.json 就先运行 generate_manifest.py 重新生成
```

- `*.json`、`*.py`、`*.md`、`*.yml` 一律 LF 换行（见 `.gitattributes`），否则 manifest 的 SHA256 会对不上。
- 词汇的 `meaning` 必须是纯中文；测验正确答案的位置要分散（CI 会拦截单一下标占比 ≥60%）；阅读条目要标明 `type`。

## 资源条目

在对应分类页加一行：`| [资源名称](https://example.com/) | 一句话说明适合什么场景 |`，写清适合水平、解决什么问题、是否免费。新增资源同时在 [CHANGELOG.md](CHANGELOG.md) 的 `[Unreleased]` 下按日期记一行。

## 写作约定

- 正文用简体中文；专有名词首次出现可附英文原名。句子短、说人话，不写空泛的形容词。
- **一手来源优先**：官方文档、标准和法规原文、权威报告；二手解读只作补充，并注明来源性质。
- 数字、日期、版本都要能核实：写明出处和发布日期；会变化的状态写“截至 YYYY-MM-DD”或“YYYY-MM-DD 核对”。
- 只链接、不搬运：不复制第三方的课程正文、书籍内容或 README 大段文字，用自己的话写“适合谁、解决什么问题、怎么用”。
- 新增条目模仿同一张表里现有条目的写法和长度；同类已有更好的，就不再加。
- 不收录版权来源不清晰的材料（例如考试真题合集、音频和 PDF 下载站）；考试信息只链接官方网站。
- 研究结论引用原论文或元分析，写明作者和年份；考试规则以 ETS、雅思、教育部考试中心等官方公告为准。

## 自动化

- **链接检查**：push、PR 和每周一定时运行 lychee。暂时打不开的站点加入 `.lycheeignore`，上一行注释写明日期、原因，并以“恢复后删除本行”结尾；对方站点故障的，同时在 [ROADMAP.md](ROADMAP.md) 的“持续跟踪”表记一行。只拦截爬虫、浏览器能正常打开的站点只需注释。`github.com/…/blob/…` 链接在检查时会被换成 raw.githubusercontent.com 地址（GitHub 对 Actions 的匿名页面请求会间歇性返回 503）。
- **内容雷达**：每天由 [content-radar](https://github.com/luckliu2007/content-radar) 生成带 `content-radar` 标签的 Issue，列出已收录项目的健康问题和新候选。候选必须人工核实后才收录；决定不收录的，加入 `.github/radar-ignore.txt`，上一行写 `# YYYY-MM-DD：理由`。

## 提交与 Pull Request

- 一个 PR 只做一件事；标题和描述用中文，写清改了哪些文件、依据是什么，并附来源链接。
- 提交前跑完上面的本地检查；CI 失败先看日志，是对方站点问题就按“自动化”一节处理，不要为了通过检查删掉有效链接。

## 不要做

- 不要修改仓库设置（Pages、About 简介、主题标签、主页地址等由维护者处理）。
- 不要强推（force push）或改写已合并的历史。
- 不要提交任何凭据、API Key 或个人信息。
