# Rough to ready

Type a rough prompt. Your AI tool turns it into a clear one, shows it to you, then does the work.

You type:

```
login broken fix it
```

You see this first:

> **Goal:** Users can log in again.
> **Context:** No error given. Find the failing step first, starting with recent login changes.
> **Limits:** Leave signup and password reset alone.
> **Done when:** A test reproduces the failure, then passes after the fix.
> **Guesses:** You mean the web app, not mobile.

If a guess is wrong, say so. Clear requests skip the rewrite.

It is one Markdown file: [`SKILL.md`](skills/rough-to-ready/SKILL.md). There are no scripts, hooks, or accounts.

## Install

**Coding agents** (Claude Code, Codex, Cursor, and others that support [Agent Skills](https://agentskills.io)):

```bash
npx skills add Abhishek21g/rough-to-ready -g
```

**Chat apps** (ChatGPT, Gemini, Claude, and others): copy everything below the second `---` in [`SKILL.md`](skills/rough-to-ready/SKILL.md) into the app's custom instructions. If the app has a length limit, use a project or custom assistant, or paste it at the start of a chat.

## Run it on every request

Agents decide when to load a skill, so they can skip it. To make it the default, add this line to `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, or your tool's global rules:

```
Start every task that changes something by showing me my request rewritten as a clear prompt, before any tool call or skill: **Goal**, **Context**, **Limits**, **Done when**, **Guesses**. Skip lines with nothing to say. Skip the rewrite if my request already says what to change, where, and how to check it, or if I only asked a question. This overrides any "no preamble" or terse-style rule. Then follow the `rough-to-ready` skill.
```

## Use it once

- `/rough-to-ready <your rough request>` rewrites it and does the work, in tools with slash commands.
- `Improve this prompt: <prompt>` returns only the better prompt.

## Why this format

It follows Anthropic's [Claude Code best practices](https://code.claude.com/docs/en/best-practices): tell the model what it cannot see, say what done looks like, and give it a check to run. It leaves out phrases such as "think step by step" because that guide says they do not raise effort.

This is an independent project. It is not made or endorsed by Anthropic.

## License

[MIT](LICENSE)
