# skimmable-replies

A plugin that makes Claude write every reply on the assumption that it will not be read in full.

## What it does

- **Passes rules on every prompt** (UserPromptSubmit hook)
  - Adds the contents of `hooks/rules.md` to the context as-is
  - Conclusion first, one message per sentence, clear structure, no redundancy, details only when asked, one next action
- **Checks the reply afterwards** (Stop hook)
  - A small model judges the reply and, on a clear violation, returns the reason and has Claude rewrite it
  - Rechecks at most once (skips judging when `stop_hook_active` is true)
  - Replies that are mainly code or steps, and short replies, are exempt
  - The check runs once per turn, so replies finish a few seconds later

## Where it works

- Claude Code in the terminal
- The Code tab of the Claude desktop app (local sessions)

Hooks do not run in the regular chat screen or in cloud sessions, so it has no effect there.

## Usage

In a Claude Code session, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add KaitoMuraoka/skimmable-replies
/plugin install skimmable-replies@skimmable-replies
```

Then run `/reload-plugins`, or start a new session.

On Claude Code 2.1.275 or later, one command does both:

```
/plugin install skimmable-replies --marketplace KaitoMuraoka/skimmable-replies
```

Update to the latest version:

```
/plugin marketplace update skimmable-replies
```

## Changing the rules

- Writing rules: edit `hooks/rules.md`. Takes effect from the next prompt
- Criteria for the post-reply check: edit the `prompt` of `Stop` in `hooks/hooks.json`
- Disable the post-reply check: delete the `Stop` block from `hooks/hooks.json`

After changing the hook settings (`hooks.json`), run `/reload-plugins` in the session.
