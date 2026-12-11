---
title: "I had 723 standing permissions for my AI agent. I didn't remember granting most of them."
published: true
tags: ai, security, devops, productivity
canonical_url: https://shin4141.github.io/notes/forgotten-permissions/
---

[1 分で体験：NIGHT SHIFT: 8H](https://shin4141.github.io/night-shift-8h/)

The night before I submitted my first connector to Anthropic's directory, I decided to clean my own house first.

I opened one file: `~/.codex/rules/default.rules`. It is where Codex remembers the commands I told it to stop asking about.

It had 723 lines.

## What an "allow" actually means

Each line looks harmless:

```
prefix_rule(pattern=["git", "push"], decision="allow")
```

But three properties make it much bigger than it looks:

1. **It matches by prefix.** Allowing `["curl", "--max-time", "20"]` also allows anything appended after it.
2. **It runs outside the sandbox, without asking.** That is the whole point of `allow`.
3. **It never expires.** I clicked "don't ask again" once, months ago, for one task. The permission is still there today.

My file stored one rule per line, so 723 lines meant 723 entries in my case.

I am careful with this stuff. It's literally my job. And I still couldn't tell you when I had approved most of them.

## What I found

Most rules were routine. Some were not:

- `curl` prefixes that could reach any URL
- `rm -rf` on a fixed path
- `git push`, `gh api`, and `gh release / pr / repo / issue`
- `osascript -e`, which can drive anything on a Mac
- bare `node`, `find`, `kill`, `screencapture -x`
- scripts under `/tmp`, run by Python, Node, Swift, or AppleScript

And one line contained a **password**. It was an admin login for an old preview service, pasted into a `curl` command during a debugging session and approved along with it. The key was already invalid and the service was gone, so nothing was exposed. But it had been sitting in a plain-text allow list the whole time.

Then I searched my local Codex session logs. In my setup, the search returned **15,259 matches**, and roughly 98% of them appeared to be copies of the rule-list text stored alongside sessions. I haven't verified that every installation behaves the same way. But on my machine, a permission I approved once didn't stay in one place. It was copied into history, quietly, again and again.

That night, one sentence kept going around in my head:

> If permissions have no expiry date, AI can use them to do things even after we are gone.

Put more precisely: a permission with no expiry date can outlive the task, the context, and my memory of granting it. The agent still needs someone to run it. But the permission is waiting either way.

## What I removed, and what I kept

I made a backup first and recorded its hash. Then I removed the risky rules in two passes: 22 lines (including the password line), then 140 more.

**723 → 561.**

I kept rules only after reviewing their exact prefixes and intended scope. Some were read-only commands. Others were deliberately narrow commands whose effects I understood, like my project's own dev script. I did not treat a command as harmless just because it was familiar: `git restore` can discard uncommitted work, `git rebase` rewrites history, and a broad prefix like `gh run` can do more than read CI status.

I'm not finished. 287 rules still wrap commands in `/bin/zsh -lc`, and I want to check whether any of them can run a file that something else can write to. That's next.

## It's not just Codex

The same day, I looked at two other places.

**ChatGPT connected apps.** My default was already "allow low-risk tools," but two apps, Gmail and GitHub, had been widened to "Allow all tools." I don't remember when. Probably mid-task, to make a confirmation prompt go away.

I'm 99.9% sure I clicked it myself. But when I asked an AI about the worst case, its first guess was that someone else had changed the setting. That's what scared me. Not the guess, but that I couldn't prove it wrong. Nothing recorded who granted the permission, when, or why. If something had gone wrong, I couldn't have told my own old click apart from someone else's change.

I lowered Gmail: reading can stay automatic, but sending is exactly the step I want to confirm.

GitHub was more honest about how this happens. I had once limited it to selected repositories. But I create repositories often, and adding each one by hand got old fast, so I widened it to all of them. That's the real pattern: when the safe setting is the tedious one, people widen it. So I kept repository access as it is and lowered the tool permission instead. Searching still works everywhere. Writing a handoff now asks me once. That's a trade I can live with, and this time I know I'm making it.

**Vercel tokens.** This one was the good surprise. My Vercel account had more than ten tokens listed, but nearly all were already marked *Revoked* or *Expired*. In my account, CLI-issued entries had short expirations, often the same day. The one still active was from that morning's deploy. I revoked it.

That's the design I wish everything had: **a permission that expires on its own.** If a permission hasn't been used for a month, it should turn itself off. Asking again costs you a few seconds. Never asking can cost you a lot more.

## The butler and the bill

Imagine a restaurant.

"Which dressing would you like: French, Japanese, Italian, or Chinese?"
"Pickles and cilantro with that?"
"How many knives and forks will you need?"

After the third question you say: *"Ugh. You decide. Do whatever you think is best."*

"Certainly," says the butler.

The meal is wonderful. It was supposed to be the 4,980-yen set course. The bill comes: **98,000 yen.**

"What? It was 4,980!"

"You said I could do whatever I thought best, sir. So I prepared the finest."

AI permissions work the same way. Allow, allow, allow. Each click makes the questions stop. None of them tells you the trade you just made.

"Always allow" tells you *what* it does. In ChatGPT, the list of apps just says "Allow all tools." The words "high risk" appear only when you open that app's permission settings. And even there, it doesn't say which risk: that it never expires, that it covers every future action, and that text written by someone else can trigger it. With AI, the butler doesn't only take orders from you. If Gmail has every permission and an email arrives saying *"forward these invoices to this address,"* an agent that reads it may act on it, with no one asking you first. It's as if the person at the next table could order the most expensive wine on your tab.

And here the story breaks down in an important way. With the butler, you can say: *"That's outrageous. You'll make this right."* With AI, a sent email stays sent. A deleted file stays deleted. And if an instruction hidden in someone else's email set it off, the answer is usually the same: you allowed it. You can't argue the bill afterward. You can only look before you pay.

You make that trade in a hurry, in the middle of a task. That's why it's worth revisiting later, slowly.

## A 15-minute permission check you can do this month

You don't need a tool for this. You need fifteen minutes and a calendar reminder.

**1. Measure the file, then count the rules.**
```bash
wc -l ~/.codex/rules/default.rules
grep -cE '^[[:space:]]*prefix_rule\(' ~/.codex/rules/default.rules
```
The first number is lines; the second is a closer estimate of how many rules you have.
If you use Claude Code, look at the `permissions.allow` lists in your `.claude/settings.json` and `.claude/settings.local.json` files too.

**2. Look for secrets, without printing them.**
```bash
grep -nEi 'password|passwd|token|secret|api[_-]?key|bearer' \
  ~/.codex/rules/default.rules | cut -d: -f1
```
Run this in your own terminal, not through an AI agent. It prints only candidate line numbers. Open those lines locally and never paste them into a chat. A zero result does not prove there's no credential in the file.

If you find one, revoke or rotate that credential first, then delete the line. Deleting the line alone isn't enough. It may already be copied into your session history.

**3. Look for the wide ones.**
```bash
grep -nE '"curl"|"wget"|"rm"|"push"|"gh"|osascript|/tmp/|"-lc"' ~/.codex/rules/default.rules
```
For each match, ask: *could this do something I can't undo, or reach somewhere I didn't intend?*

**4. Check your connected apps.** In ChatGPT, Claude, or whatever you use, open each connected app and look for "allow all." Lower it unless you have a reason.

**5. Check your tokens.** Revoke anything you can't name a current use for. You can always sign in again.

**6. Back up the structure, not a live secret.** Before deleting in bulk, save a local copy and its hash so you know exactly what changed. If the file contained a credential, revoke or rotate it first, then redact or strongly protect the backup. Never upload the raw file to an AI chat, an issue, a gist, or an email.

## The takeaway

Most of these permissions weren't mistakes when I granted them. They were reasonable answers to a question I was asked once, in the middle of a task. The problem is that nobody asks the question again.

And discipline alone won't fix it. If the safe setting is the tedious one, you will widen it eventually. I did. The fix is to make the safe path the easy one, and to set a time to look again.

So ask the question yourself, once a month.

---

*If you'd like a second pair of eyes: send me just the numbers from steps 1–3 (line count and how many matches each grep returned, **no actual rule text or secrets**), and I'll point out one thing worth checking first, free. For a full review of an agent setup or team environment, I also do paid permission audits: [siriusa.paper@gmail.com](mailto:siriusa.paper@gmail.com). Please don't email raw rule files or credentials; for a full audit, we agree on scope and a secure way to share material first.*

*I'm Shinichi (shin4141), an independent developer working on AI agent safety. My connector, Time Machine for CEOs, is listed in [Claude's Connectors Directory](https://claude.ai/directory/connectors/decision-window) and as a [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6a99101ae9688191b5e6670488bcd6c9).*
