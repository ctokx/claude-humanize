# Humanize

AI is good at getting words on the page. It's bad at making those words sound like yours.

`/humanize` is a Claude Code command that rewrites AI-assisted drafts into prose that reads like a specific person wrote it, not a language model. It doesn't just strip AI patterns — it replaces them with clearer, more direct writing.

## Why this exists

If you write with AI, you've seen the voice. The hedging. The "it's worth noting." The filler transitions that move the reader nowhere. Words like "crucial" and "leverage" that nobody says out loud. Every paragraph ending on a punchy one-liner.

Some of that is fine in a first draft. But publishing it as-is means your blog post reads like everyone else's blog post, your docs sound like a chatbot wrote them, and your readers check out because they can feel the template.

You could fix this by hand. But editing AI prose into human prose takes longer than most people have. This command does that edit for you — and you approve every change before it saves.

## Install

You need [Claude Code](https://claude.ai/code) installed. Then:

```bash
git clone https://github.com/ctokx/claude-humanize.git
cp claude-humanize/.claude/commands/humanize.md ~/.claude/commands/humanize.md
```

That's it. `/humanize` is now available in any folder you open Claude Code in.

## Use it

One file:
```
/humanize draft.md
```

Multiple files:
```
/humanize post.md about.md changelog.md
```

A folder:
```
/humanize blog/*.md
```

Claude reads the file, rewrites it, and shows you a diff. Nothing changes without your sign-off.

## What it actually does

It makes AI-assisted writing sound like you sat down and wrote it yourself.

That means cutting filler, but it also means improving rhythm, tightening vague claims into specific ones, making sure sentences have real subjects doing real things, and matching the vocabulary to how your audience talks — not how a model thinks they talk.

It keeps your argument, your examples, your technical detail, and your tone. If a sentence already sounds natural, it doesn't touch it. The goal isn't "anti-AI" writing. The goal is writing that sounds like it came from someone with a point of view.

## What it won't do

It won't fix a weak argument or add information you didn't provide. It won't rewrite your piece into a different piece. It's an editor, not a ghostwriter.

## Reference

The `rules/` folder has common AI patterns if you want to browse them:

- `rules/phrases.md` — words and phrases AI overuses
- `rules/structures.md` — structural habits worth knowing
- `rules/examples.md` — before/after rewrites

The command uses Claude's judgment, not a checklist. These files are context, not a rulebook.

## License

MIT
