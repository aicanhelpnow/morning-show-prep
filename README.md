# Morning Show Prep

An AI producer's workflow for fresh, funny, discussion-worthy radio talkers. It searches public sources, ranks three opening picks, and writes original copy for roughly eight stories. Each full item has a title, highlights, a ready-to-read script, and a direct source link. Listener questions and quick breaks sit outside the read.

## Quick start

- **ChatGPT:** Paste [CHATGPT-PROMPT.md](CHATGPT-PROMPT.md) into a chat or your show's project instructions. If your workspace supports Skills, import [SKILL.md](SKILL.md) as a skill using the [ChatGPT Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Claude:** Upload [morning-show-prep-claude.zip](morning-show-prep-claude.zip) using the [Claude Skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude), or paste [CLAUDE-PROMPT.md](CLAUDE-PROMPT.md) into a Claude chat or project's instructions. Enable web search for a live run.
- **Scheduled prep:** Use [SCHEDULED-TASK.md](SCHEDULED-TASK.md) as the text of the recurring task. Choose your time and time zone and test one run before relying on it. The ZIP and this repository don't schedule anything. See [Scheduled tasks in ChatGPT](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).

Try: **Run morning show prep for [market]. Give me eight talkers and three quick breaks.**

## Editorial guardrails

Check the original source, date, and important numbers. Keep original jokes and prompts distinct from reported facts. Skip weak items and repeat stories only when something meaningful changes. No paid prep account, credentials, API keys, scraping, or code execution required by this package. Nothing publishes or contacts anyone.

## Before editing

Check the latest changes and any open issues before updating the workflow. Keep SKILL.md, both paste-in prompts, the scheduled instructions, and the Claude ZIP in sync. Regenerate the ZIP after changing SKILL.md. Retest with a current survey, a fast-moving viral claim, and a run where web access is unavailable. Review the source links and read at least one story out loud.
