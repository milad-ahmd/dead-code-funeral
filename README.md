> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/dead-code-funeral)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/dead-code-funeral/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🪦 dead-code-funeral

**Finds unused files, functions and exports, writes obituaries from git history, deletes only what you approve. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/dead-code-funeral)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/dead-code-funeral?style=social)](https://github.com/milad-ahmd/dead-code-funeral)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/dead-code-funeral/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- dead-code-funeral
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/dead-code-funeral /tmp/dead-code-funeral
mkdir -p ~/.claude/skills && cp -r /tmp/dead-code-funeral/skills/dead-code-funeral ~/.claude/skills/
```

**Per project:** copy `skills/dead-code-funeral` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/dead-code-funeral/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Find dead code in this repo
What can I safely delete from this project?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/dead-code-funeral/SKILL.md).

## 🔎 Sample output

`find_dead.py` is plain Python 3 with no dependencies and only reads the repo. Real output on a small demo shop with a few things nobody uses anymore:

```text
$ python3 find_dead.py

Dead code funeral: 5 items, 40 lines that could go
  2 high, 3 medium, 0 low confidence; 8 source files scanned, 3 entry points kept

  #  confidence  kind             lines  born        last touched  item
  1  high        file                14  2019-05-20  2019-05-20    shop/legacy_parser.py
  2  high        file                 6  2021-09-30  2021-09-30    web/oldChart.js
  3  medium      class                8  2020-02-11  2020-02-11    shop/utils.py::LegacyExporter
  4  medium      function             7  2019-03-04  2019-03-04    shop/billing.py::refund_v1
  5  medium      export function      5  2021-09-30  2023-11-02    web/api.js::fetchUserV1

Obituaries
  shop/legacy_parser.py, 2019-05-20 to 2019-05-20, 14 lines, outlived by 0 callers, untouched for 2,748 days
  web/oldChart.js, 2021-09-30 to 2021-09-30, 6 lines, outlived by 0 callers, untouched for 1,884 days
  shop/utils.py::LegacyExporter, 2020-02-11 to 2020-02-11, 8 lines, outlived by 0 callers, untouched for 2,481 days
  shop/billing.py::refund_v1, 2019-03-04 to 2019-03-04, 7 lines, outlived by 0 callers, untouched for 2,825 days
  web/api.js::fetchUserV1, 2021-09-30 to 2023-11-02, 5 lines, outlived by 0 callers, untouched for 1,121 days

Not checked: dynamic imports with computed paths, path aliases other than @/ and ~/, framework
conventions beyond the built-in list, reflection, and callers outside this repository.
```

The agent checks each suspect for dynamic imports, reflection and framework wiring before the funeral, then deletes only the items you approve, one tested commit at a time. `--svg funeral.svg` draws a gravestone card with the totals and no file paths.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
