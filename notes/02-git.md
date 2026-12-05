# Git Practice Notes

## Repository Setup

| Command | Explanation |
|---|---|
| mkdir -p ~/git-practice/notes | Creates repository and notes folders |
| cd ~/git-practice | Enters the repository |
| git init | Initializes a Git repository |
| git status | Checks repository status |
| git branch -M main | Renames the branch to main |
| git remote add origin URL | Adds a GitHub remote |
| git remote set-url origin URL | Changes the remote URL |
| git remote -v | Displays remote connections |
| ls -la | Lists files, including hidden files |

## Creating Commits

| Command | Explanation |
|---|---|
| git add README.md | Adds README to staging area |
| git add . | Stages all changes in current directory |
| git diff | Displays unstaged changes |
| git commit -m "message" | Saves staged changes as a commit |
| git log --oneline --graph | Displays commit history graphically |
