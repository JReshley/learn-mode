# learn-mode

Claude Code plugin for vibe coders who still want to learn to code. Claude gives you hints and waits for you to write the core code, then helps you find and fix bugs yourself. Ship mode writes the boilerplate.

It runs a small, spec-first workflow (frame the problem → one-page spec → small slices → review every diff) with **learn mode on by default**:

- For core code and anything new to you, Claude explains the step, gives one hint, and waits for you to write the code. It gives more help one level at a time, and the full solution only after you've tried.
- When something breaks, Claude doesn't fix it right away. It helps you find the bug yourself, then asks you to explain the root cause.
- **Ship mode** is for setup and boilerplate you already understand. Say "ship mode" to switch and "learn mode" to switch back.

The full guide it's based on (11 stages, templates, sample prompts, research sources) is in [skills/learn-mode/reference.md](skills/learn-mode/reference.md).

## Install

In Claude Code, run:

```
/plugin marketplace add JReshley/learn-mode
```

```
/plugin install learn-mode@learn-mode
```

Then start a session in your project folder and say something like "let's start my chatbot project". Claude picks up the skill from that. You can also call it directly with `/learn-mode:learn-mode`.

## Update

```
/plugin marketplace update learn-mode
```

```
/plugin update learn-mode@learn-mode
```

Maintainer note: users only get changes after `version` in `.claude-plugin/plugin.json` is bumped (for example `1.0.0` → `1.1.0`).

## Customize

Edit `skills/learn-mode/SKILL.md` to change the rules, for example how many hints Claude gives before offering a fix.
