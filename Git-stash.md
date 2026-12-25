# Git stash

A temporary drawer for unfinished work. It puts your uncommitted changes away so you have a clean working directory, and you can bring them back later.

## Example: urgent bug fix

```bash
git stash          # put your uncommitted changes away
git switch main    # go and do something else
git switch -       # come back to your branch
git stash pop      # get your changes back
```

## Useful commands

| Command | What it does |
| --- | --- |
| `git stash` | Stash changes to tracked files |
| `git stash -u` | Also stash new, untracked files |
| `git stash list` | Show all stashes, newest first |
| `git stash pop` | Restore the latest stash and remove it |
| `git stash apply` | Restore the latest stash and keep it |

## Tips

- If `git stash pop` hits a conflict, the stash is kept.
- For longer breaks, a "work in progress" commit on your branch is harder to forget or lose.



- git status =                    what branch am I on, and what's unfinished?
- git stash list =                did I put anything away?
- git stash show -p stash@{0}  =  what's in the latest stash?

