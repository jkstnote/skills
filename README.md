# olympic-skills

Agent skills for [JKST Note](https://jkstnote.app), the quick-capture notes app for iPhone and
Mac by Astraen Labs LLC.

A skill is one instruction file that teaches an AI agent how to use a tool. The skills in this
repo hold no token, no user data and no code that runs. Each skill is one folder.

| Skill | What it teaches |
|---|---|
| [`jkst-note`](jkst-note/SKILL.md) | How to read, search, create and change the user's JKST Note notes through the JKST Note Connector (MCP server `jkst mcp`, or the CLI `jkst`) on a Mac. |

## Before you start

The skill does not give an agent access to notes. The user gives that access in JKST Note for
Mac:

1. Turn on agent access in **Settings › Agent Access**.
2. Add the agent on the **Set up an agent** screen, and choose read only or read and write.
3. Put the token that the app shows into the agent's MCP settings, as the app tells you. The
   app shows the setup for Claude Desktop, Claude Code, Cursor and Codex.

Each session of agent access starts with one Touch ID or Mac password approval on the Mac.

## Install in Claude Code

Get the repo, then copy the skill folder into your user skills folder:

```sh
git clone https://github.com/tmatow4/olympic-skills && cd olympic-skills
mkdir -p ~/.claude/skills
cp -R jkst-note ~/.claude/skills/
```

Claude Code loads the skill when a task matches its description (a task about JKST Note). You
can also call it with `/jkst-note`. To use the skill in one project only, copy the folder to `.claude/skills/` in that
project.

## Use in other agents

`jkst-note/SKILL.md` is plain Markdown with a short front matter (`name`, `description`). An
agent that does not read Agent Skills can take the file as an instruction file or a system
prompt: for example, add it to the agent's rules or project instructions.

## Privacy

The skill sends nothing anywhere. Your agent sends the notes that it reads to its AI provider;
JKST Note does not control that. Read the agent access part of the JKST Note privacy policy:
<https://jkstnote.app/privacy/#agent-access>.

## License

MIT. See [LICENSE](LICENSE).
