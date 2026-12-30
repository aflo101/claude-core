# Connect a machine

Pick the prompt that fits and paste it into Claude Code on that machine.

- **A:** a personal machine that already imports the shared private rules file
- **B:** a standalone machine, such as a work laptop

## A. Personal machine

```text
Connect this machine to my shared Core rules. Stop and tell me if any step fails.

1. Test access first and show me pass or fail for each:
   - Reach the public repo: GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/aflo101/claude-core
   - Reach the ~/Desktop repo's remote: git -C ~/Desktop ls-remote origin
   - Write to ~/Desktop: create a small temp file with a unique name, then remove it.
2. Get the rules into ~/Desktop/claude-core:
   - Not there: git clone https://github.com/aflo101/claude-core ~/Desktop/claude-core
   - Already a clone of that repo: git -C ~/Desktop/claude-core pull --ff-only
   - Anything else: stop. Don't move, overwrite or delete it.
3. Update the private rules: git -C ~/Desktop pull --rebase --autostash
   If there's a conflict, stop and show me.
4. Find the shared private rules file in ~/Desktop/.claude/ that ~/.claude/CLAUDE.md imports, and confirm it contains this exact line:
   @~/Desktop/claude-core/rules.md
   If it's missing, stop and tell me. Don't add it yourself.
5. Don't add a second import to ~/.claude/CLAUDE.md. Don't commit or push anything.

Finish by telling me to open a NEW session and ask "List the four Core rules". That is the real test. If Claude Code asks to allow an external import, I should approve it.
```

**Update:** `git -C ~/Desktop/claude-core pull --ff-only`

**Undo (this machine only):** `mv ~/Desktop/claude-core ~/Desktop/claude-core-off`

## B. Standalone machine

```text
Connect this machine to a small set of public Claude Code rules. Stop and tell me if any step fails.

1. Check policy before anything else. Look for signs that my company disallows outside config: managed Claude Code settings or a managed CLAUDE.md, my existing ~/.claude/CLAUDE.md and settings, and any policy notes they point to. Only read, change nothing. If anything disallows it or you're unsure, stop and ask me. Never work around a block.
2. Test access and show me pass or fail for each:
   - Reach the repo: GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/aflo101/claude-core
   - Write to ~/Desktop and to ~/.claude: create a small temp file with a unique name in each, then remove it.
3. Get the rules into ~/Desktop/claude-core:
   - Not there: git clone https://github.com/aflo101/claude-core ~/Desktop/claude-core
   - Already a clone of that repo: git -C ~/Desktop/claude-core pull --ff-only
   - Anything else: stop. Don't move, overwrite or delete it.
4. Read ~/Desktop/claude-core/rules.md, show me the full text, and wait for my OK before importing it.
5. After my OK:
   - If ~/.claude/CLAUDE.md exists, back it up next to itself with a timestamp in the name.
   - Add this exact line at the end, on its own line with no leading spaces, only if it isn't already there. Create the file if it's missing.
   @~/Desktop/claude-core/rules.md
   - Show me what changed.
6. Never push from this machine, and never put anything from it into this repo. The repo is public.

Finish by telling me to open a NEW session and ask "List the four Core rules". That is the real test. If Claude Code asks to allow an external import, I should approve it.
```

**Update:** `git -C ~/Desktop/claude-core pull --ff-only`

Updates apply to new sessions without another review, so read what changed.

**Undo:** `sed -i.undo-bak '\#^@~/Desktop/claude-core/rules.md$#d' ~/.claude/CLAUDE.md`
