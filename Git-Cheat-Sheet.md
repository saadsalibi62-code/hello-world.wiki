# Git Cheat Sheet

The commands I used most during the internship.

## Setup
```bash
git config --global user.name "Saad Salibi"
git config --global user.email "saadsalibi62@gmail.com"
```

## Daily work
| Command | Use |
|---|---|
| `git status` | See which files changed |
| `git add <file>` | Stage a change |
| `git commit -m "msg"` | Record a snapshot |
| `git log --oneline --graph` | Show history |

## Branches
```bash
git switch -c my-feature   # create + switch
git merge my-feature       # join into current branch
git branch -d my-feature   # delete when merged
```

## Remotes and forks
```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git fetch upstream
git push -u origin my-feature
```

Back to [[Home]].