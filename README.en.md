# English Study

[简体中文](README.md) · **English**

[![Content Check](https://github.com/luckliu2007/English-study/actions/workflows/content-check.yml/badge.svg)](https://github.com/luckliu2007/English-study/actions/workflows/content-check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Pages](https://img.shields.io/badge/GitHub-Pages-blue.svg)](https://luckliu2007.github.io/English-study/)
[![Last Commit](https://img.shields.io/github/last-commit/luckliu2007/English-study)](https://github.com/luckliu2007/English-study/commits/main)

A curated, actively maintained **English-learning hub for Chinese speakers**. Instead of piling up links, it sorts long-lasting, high-quality resources by skill and scenario, and pairs them with a learning path, an adaptive daily plan and check-in templates.

> The guides are written in Chinese for Chinese-speaking learners. This page is for teachers, contributors and developers who want to reuse the resource lists or the structured data. Website: <https://luckliu2007.github.io/English-study/>

## What's inside

### By skill and scenario

| Page | What it covers |
| --- | --- |
| [Listening](docs/listening.md) | Podcasts, slow English, authentic input |
| [Adaptive learning plan](docs/adaptive-plan.md) | Diagnose your level, generate daily tasks, review weak spots |
| [Learning English with AI](docs/ai-english.md) | AI speaking partners, writing feedback, a prompt library |
| [Speaking](docs/speaking.md) | Repeating after audio, pronunciation, shadowing, conversation practice |
| [Reading](docs/reading.md) | Graded readers, news, extensive reading |
| [Writing](docs/writing.md) | Grammar checkers, writing practice, academic and workplace expressions |
| [Vocabulary and grammar](docs/vocabulary-grammar.md) | Word lists, Anki, systematic grammar |
| [GitHub projects](docs/github-projects.md) | Open-source English-learning projects, word lists, pronunciation for programmers |
| [Awesome lists](docs/awesome-lists.md) | English-learning collections on GitHub worth bookmarking |
| [China-friendly resources](docs/china-friendly.md) | Resources that work reliably in mainland China, offline or on the commute |
| [Exams](docs/exams.md) | IELTS, TOEFL, CET-4/6, general tests |
| [Workplace English](docs/workplace-english.md) | Emails, meetings, presentations, negotiation, AI role-play |
| [English for developers](docs/developer-english.md) | Technical docs, open-source collaboration, engineering workplace English |
| [Tools](docs/tools.md) | Dictionaries, subtitles, browser extensions, AI tools |

### Learning methods

Start with the [learning-methods overview](docs/learning-science.md) (which methods have research evidence, such as practice testing and spaced repetition, and which only feel effective, such as rereading and highlighting) and the [second-language acquisition evidence](docs/sla-evidence.md) (how many words you need to read and listen comfortably, and what research says about extensive reading, spaced review, corrective feedback, pronunciation training, video and AI conversation). Short guides cover [active recall](docs/active-recall.md), [Cornell notes](docs/cornell-notes.md), [exam anxiety](docs/exam-anxiety.md), [the Feynman technique](docs/feynman.md), [interleaving](docs/interleaving.md), [metacognition](docs/metacognition.md), [Pomodoro](docs/pomodoro.md) and [study groups](docs/study-group.md).

## The adaptive learning loop

```mermaid
flowchart LR
    A["Placement test<br/>find your level"] --> B["Adaptive plan<br/>20–35 minutes a day"]
    B --> C["Daily check-in<br/>log what you did and your mistakes"]
    C --> D["Error log<br/>spaced review"]
    D --> E["Weekly review<br/>adjust next week"]
    E -->|"next week"| B
```

1. Find your starting point with the [placement test](templates/placement-test.md).
2. Generate a 20–35 minute daily plan with the [adaptive plan](docs/adaptive-plan.md).
3. Log completion and mistakes with the [daily check-in](templates/daily-check-in.md).
4. Move the day's mistakes into the [error log](templates/error-log.md) and review them until they stick.
5. Adjust next week's tasks with the [weekly review](templates/weekly-review.md).

On a busy day, three things still count: 5 minutes of listening, 10 flashcards, and repeating 3 sentences aloud. The [30-day path](docs/learning-path.md) shows how to build up from there.

## Structured content data

`content/` holds machine-readable learning data, constrained by JSON Schema:

| File | Contents | Schema |
| --- | --- | --- |
| [`content/vocabulary.json`](content/vocabulary.json) | 322 graded words (CEFR A1–C2) with IPA, part of speech, example sentences and Chinese meanings | [schema](content/schema/vocabulary.schema.json) |
| [`content/reading.json`](content/reading.json) | 58 graded reading items: 34 original English articles with glossaries and comprehension questions (`article`), and 24 guides into the repo's docs (`guide`) | [schema](content/schema/reading.schema.json) |
| [`content/quizzes.json`](content/quizzes.json) | 15 quizzes by skill and level; option order shuffled, answer positions balanced | [schema](content/schema/quizzes.schema.json) |
| [`content/prompts.json`](content/prompts.json) | 31 English prompt templates for practising with AI, by skill, exam, persona and error review | [schema](content/schema/prompts.schema.json) |
| [`content/manifest.json`](content/manifest.json) | Sync contract: SHA-256 and item count for each file, generated by script | — |

Validate and regenerate locally:

```bash
pip install -r scripts/requirements.txt
python scripts/validate_content.py      # schema validation, answer-position balance, meaning checks
python scripts/generate_manifest.py     # regenerate the manifest after changing content
```

CI ([`content-check.yml`](.github/workflows/content-check.yml)) runs schema validation, the manifest consistency check and a Markdown link check on every push and pull request, and weekly.

## Selection criteria

- Free, or with a usable free tier
- Stable content that keeps being updated
- Usable for actual practice, not just methodology
- Suitable for long-term, repeated self-study
- Open-source, official and well-regarded community projects first
- For learners in China: offline-capable, with text and subtitles, or with an alternative way in

## Contributing

Suggestions, link fixes and improvements to the plans or the structured data are welcome, in English too. The issue forms are in Chinese, but answers in English are fine: [suggest a resource](https://github.com/luckliu2007/English-study/issues/new?template=resource-suggestion.yml), [report a broken link](https://github.com/luckliu2007/English-study/issues/new?template=broken-link.yml), [report a factual error](https://github.com/luckliu2007/English-study/issues/new?template=content-error.yml). Entry format and the rules for `content/*.json` are in [CONTRIBUTING.md](CONTRIBUTING.md); AI coding agents should read [AGENTS.md](AGENTS.md) first. Version history is in [CHANGELOG.md](CHANGELOG.md) and next steps in [ROADMAP.md](ROADMAP.md).

## License

[MIT](LICENSE). Linked third-party resources keep their own copyright and are listed for learning purposes only; some include paid features.
