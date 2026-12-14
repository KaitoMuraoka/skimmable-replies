# skimmable-replies

A plugin that makes Claude write every reply on the assumption that it will not be read in full.

## Same question, two replies

You ask Claude Code: "Why are the tests failing?"

### Without the plugin

> Sure! Let me take a look at the test failures. I'll start by running the test suite to see what's going on.
>
> I ran the tests and looked through the output. It seems that there are a few things happening here. The test `test_user_login` is failing, and after looking into it, it appears that the issue is related to the way the session token is being generated. In the recent changes to `auth.py`, the token expiry was changed from seconds to milliseconds, which means that when the test compares the expiry time, the values don't match. This is why the assertion fails. In other words, the unit mismatch between the code and the test is what causes the failure.
>
> There are a couple of ways we could fix this. One option is to update the test to expect milliseconds. Another option would be to revert the change in `auth.py`. Alternatively, we could add a helper that converts between the two. Let me know which approach you'd prefer, and I can also look into whether other tests are affected if you'd like!

The answer is in there, but you have to read the whole thing to find it.

### With the plugin

> `test_user_login` fails because the token expiry in `auth.py` changed from seconds to milliseconds.
>
> - The test still expects seconds, so the assertion fails
> - Only this one test is affected
>
> Next: shall I update the test to expect milliseconds?

The cause is in the first line, the supporting facts are bullets, and there is one clear next step.

### What changes for you

- **The answer comes first.** No "Sure! Let me take a look..." before it
- **You can skim.** Short sentences, bullets and headings instead of long paragraphs
- **No padding.** Repetition, rephrasing and unrequested alternatives are cut
- **One next step.** You know exactly what to reply with
- **Precision is kept.** Code, commands, steps and numbers are never shortened; only the prose around them is
- **It is enforced, not hoped for.** If a reply still opens with a preamble or buries the answer, a check sends it back for a rewrite before you see it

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
