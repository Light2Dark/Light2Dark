# Skills

Custom skills for my agents. Needs to be installed to all agent harnesses.

## Local setup

Keep a checkout on `main` at a stable path, such as `~/Development/Light2Dark`.
Link each skill directory you want to use into `~/.agents/skills`.

```sh
repo="$HOME/Development/Light2Dark"
codex_dir="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$HOME/.agents/skills" "$codex_dir"

for skill in "$repo"/skills/*/SKILL.md; do
  skill_dir="${skill%/SKILL.md}"
  destination="$HOME/.agents/skills/${skill_dir##*/}"
  if [ ! -e "$destination" ] && [ ! -L "$destination" ]; then
    ln -s "$skill_dir" "$destination"
  fi
done

if [ ! -e "$HOME/.agents/AGENTS.md" ] && [ ! -L "$HOME/.agents/AGENTS.md" ]; then
  ln -s "$repo/AGENTS.md" "$HOME/.agents/AGENTS.md"
fi
if [ ! -e "$codex_dir/AGENTS.md" ] && [ ! -L "$codex_dir/AGENTS.md" ]; then
  ln -s "$HOME/.agents/AGENTS.md" "$codex_dir/AGENTS.md"
fi
```

For updates, edit the repo in a separate worktree on a branch and open a PR.
After merging, run `git pull --ff-only` in the linked checkout. Existing links
pick up changes automatically. Link newly added skill directories the same way.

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
