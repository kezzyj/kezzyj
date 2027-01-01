# COMMAND CHEATSHEET

My Cloud Engineering command reference.

## 1. Git Commands

| Command | What it does |
|---|---|
| `git status` | Shows the current state of the working directory |
| `git add .` | Stages changes for commit |
| `git commit -m "message"` | Saves staged changes in Git history |
| `git push` | Sends local commits to the remote repository |
| `git pull` | Retrieves and integrates remote changes |

## 2. AWS CLI Commands

| Command | What it does |
|---|---|
| `aws --version` | Checks the installed AWS CLI version |
| `aws login --profile practice` | Authenticates using browser sign-in |
| `aws sts get-caller-identity --profile practice` | Shows the current AWS identity |
| `aws s3 ls --profile practice` | Lists S3 buckets |
| `aws s3api list-buckets --profile practice` --region eu-north-1 | Lists S3 buckets |

## 3. Security Commands

| Command | What it does |
|---|---|
| `git check-ignore -v .env` | Shows which ignore rule applies to `.env` |
| `git ls-files .env` | Checks whether `.env` is tracked by Git |
| `git diff -- .gitignore` | Shows changes made to `.gitignore` |

## 4. Personal Learning Notes

Add new commands here as I learn them.

Remember: understand the command, practise it, and document it.