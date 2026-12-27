# Skills

Custom skills for my agents. Needs to be installed to all agent harnesses.

## Local setup

Keep a checkout on `main` at a stable path, such as `~/Development/Light2Dark`.
Codex and OpenCode read skills from `~/.agents/skills` directly. Claude Code
reads skills from `~/.claude/skills`, so link each skill directory into both.
Each harness reads global instructions from its own file. Link
`~/.agents/AGENTS.md` to `~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`,
and `~/.claude/CLAUDE.md`.

```sh
repo="$HOME/Development/Light2Dark"
codex_dir="${CODEX_HOME:-$HOME/.codex}"
opencode_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode"
claude_dir="$HOME/.claude"
mkdir -p "$HOME/.agents/skills" "$claude_dir/skills" "$codex_dir" "$opencode_dir"

for skill in "$repo"/skills/*/SKILL.md; do
  skill_dir="${skill%/SKILL.md}"
  name="${skill_dir##*/}"
  for skills_dir in "$HOME/.agents/skills" "$claude_dir/skills"; do
    destination="$skills_dir/$name"
    if [ ! -e "$destination" ] && [ ! -L "$destination" ]; then
      ln -s "$skill_dir" "$destination"
    fi
  done
done

if [ ! -e "$HOME/.agents/AGENTS.md" ] && [ ! -L "$HOME/.agents/AGENTS.md" ]; then
  ln -s "$repo/AGENTS.md" "$HOME/.agents/AGENTS.md"
fi

for instructions in "$codex_dir/AGENTS.md" "$opencode_dir/AGENTS.md" "$claude_dir/CLAUDE.md"; do
  if [ ! -e "$instructions" ] && [ ! -L "$instructions" ]; then
    ln -s "$HOME/.agents/AGENTS.md" "$instructions"
  fi
done
```

For updates, edit the repo in a separate worktree on a branch and open a PR.
After merging, run `git pull --ff-only` in the linked checkout. Existing links
pick up changes automatically. Rerun the setup snippet to link newly added skill
directories.

Use `npx skills` to install or remove skills in other agent harnesses.

## External skills

Install Anthropic's [frontend-design skill](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design)
from the pinned upstream revision for Codex:

```sh
npx skills add anthropics/skills@c82f95bc9d46711013adb11f692bcd915f559ce0 --skill frontend-design --agent codex --global
```

Skills are inspired from a few places:

- AGENTS.md, Theo T3 Code guy.
- Technical writing skill from [poteto](https://github.com/poteto)'s [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)
