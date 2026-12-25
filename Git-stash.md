# Git stash

A temporary drawer for unfinished work. It puts your uncommitted changes away so you have a clean working directory, and you can bring them back later.

## Example: urgent bug fix

```bash
git stash          # put your uncommitted changes away
git switch main    # go and do something else
git switch -       # come back to your branch
git stash pop      # get your changes back
```

```bash
git stash          # I put my uncommitted changes away
git switch main    # I go and do something else
git switch -       # I come back to my branch
git stash apply    # I bring my changes back
git stash drop     # I remove it from the stash list
```

## Tips

- If `git stash pop` hits a conflict, the stash is kept.
- For longer breaks, a "work in progress" commit on your branch is harder to forget or lose.




