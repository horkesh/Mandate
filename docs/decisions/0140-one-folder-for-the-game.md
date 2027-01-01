# 0140: The project folder is `By Order Of The President`, and everything for the game lives inside it

Status: accepted (2027-01-01). The owner's instruction, 2026-12-30: everything for the game belongs under the game's own folder, and the folder is renamed. Amends 0036 (the folder's name).

## Context

- `C:\Pyrrhic` holds several projects. By 2026-12-30 it also held 66 folders from this one, about 39 GB: 62 lane worktrees, research sources, reviews and two old copies. Another 36 worktrees were in `.claude/worktrees/`. No record said where a lane's worktree goes.
- 0036 named the folder `ByOrderOfThePresident`.

## Decision

- **The name.** The project folder is `C:\Pyrrhic\By Order Of The President`. The repository, its packages and the engine keep their names (0036).
- **Worktrees** go in `.claude/worktrees/<name>` inside the project folder, for Claude's lanes and Codex's alike. A lane's worktree is removed when its branch is merged or finished, pushed and clean, and its ignored outputs have been checked.
- **Uncommitted working material** (fetched sources, review notes, run outputs kept from removed worktrees) goes in `.local/`, which Git ignores. Art masters stay in `art-masters/`.
- **The path has spaces.** Scripts and commands quote it.

Rejected: a sibling `C:\Pyrrhic\worktrees` folder, which still spreads the game over two places; and a visible folder in place of `.local/`, because the licence check walks every folder that does not start with a dot.

## Consequences

- After a worktree is moved, its workspace links still name the old path. `npm install` in it restores them.
- Earlier records, notes, `CODEX.md` and the one-off desk scripts of R29 to R41 name the old paths. They stay as history. Fix the path in a desk script before running it again, because it would write to the old folder.
