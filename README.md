# Job Application And CV Builder

Job applications: cover letter, CV, job matching, quality score, live editor and PDF/DOCX export.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR%20%7C%20DE-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic and German; the agent answers in your language.

## Features

- Reads the job ad and your CV, and shows which requirements you match and which are missing.
- Writes a tailored cover letter and CV, including keywords for applicant tracking systems.
- Gives each application a quality score, with a live editor to adjust it.
- Exports to PDF and DOCX with professional templates.

## Example prompts

Just ask in plain language, in any language. For example:

> Here's the job ad and my CV, write my application

> How well does my CV match this job?

> Make my cover letter shorter and stronger

> Export my application as PDF

## What you get

A matched cover letter and CV, a quality score, and PDF/DOCX files.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/job-application-and-cv-builder-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/job-application-and-cv-builder-Skill.git ~/.claude/skills/bewerbung   # Claude Code
git clone https://github.com/ahmadabushaar/job-application-and-cv-builder-Skill.git .agents/skills/bewerbung     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## License

MIT.

<div dir="rtl">

## بالعربي

بتقارن سيرتك الذاتية مع الإعلان، وبتكتبلك رسالة تقديم وCV مفصّلين عليه، مع تقييم للجودة وتصدير PDF وDOCX.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/job-application-and-cv-builder-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
