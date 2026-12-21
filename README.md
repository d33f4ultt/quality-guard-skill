# QualityGuard

Checks Claude's work before you get it.

It catches the mistakes you'd otherwise find later: a price quoted from memory, a link that doesn't open, code nobody ran, half a question answered. It stays out of the way on small tasks and slows down when the stakes are higher.

## What is inside

```
quality-guard-skill/
├── SKILL.md                  # frontmatter + the operating procedure
├── README.md                 # this file
└── references/
    ├── review-modes.md       # deeper review questions per type of work + worked examples
    └── failure-modes.md      # 15 recurring failure modes, each with the check that catches it
```

`SKILL.md` holds the procedure, a scaling table, the pre-delivery checklist and the rules. The two reference files go deeper: per-type review questions with worked examples, and 15 recurring failure modes each with the check that catches it. Claude only opens them when a task needs them.

## Install in Claude Code

Personal, available in every project on your machine:

```bash
mkdir -p ~/.claude/skills
cp -r quality-guard-skill ~/.claude/skills/
```

Project-scoped, so your team gets it too (commit the folder):

```bash
mkdir -p .claude/skills
cp -r quality-guard-skill .claude/skills/
```

The folder name becomes the command. Restart Claude Code, then either let it load on its own, or call it directly:

```
/quality-guard-skill review this migration before I run it
```

Confirm it loaded by typing `/` and looking for `quality-guard-skill` in the list.

## Install on claude.ai (web and desktop app)

1. Turn on the sandbox: **Settings → Capabilities → Code execution and file creation** (some accounts show this as **Create and edit files**). Skills do not appear without it.
2. Open your skills: **claude.ai/plugins**, or **Customize → Skills** in the sidebar.
3. Choose **Add → Upload skill** (older layouts: **Upload plugin**), then drop in `quality-guard-skill.zip`.
4. Turn QualityGuard on in your skills list.

Custom skills need a paid plan (Pro, Max, Ultra, Team or Enterprise). On Team and Enterprise, an owner can switch off member-created skills, which hides the upload option.

The ZIP already has the right shape: the `quality-guard-skill/` folder sits at the root, with `SKILL.md` inside it. Upload the ZIP as it is; do not unzip and re-zip it.

## Making it fire when you want

The `description` in `SKILL.md` is the trigger, not decoration. Claude reads only the name and description until it decides to load the skill.

- **Not firing when it should:** add the words you actually use to the description ("double-check", "sanity-check", "before I send", "audit").
- **Firing on small talk:** shorten the "Use before..." list so it names only the work you want reviewed.

After editing the description, reload the skill (new Claude Code session, or re-upload the ZIP on claude.ai).

## Uninstall

- Claude Code: delete `~/.claude/skills/quality-guard-skill/` (or `.claude/skills/quality-guard-skill/`).
- claude.ai: turn it off or remove it from your skills list.

## Notes

- Text only. No scripts, no network calls, no credentials, nothing collected.
- Safe to read in full before installing, which is worth doing with any skill you download.
