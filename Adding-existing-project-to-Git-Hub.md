**Git Command Line:**
cd to project folder
`git init .`

`git config --global user.name <yourGitHubAccount>`

`git config --global user.email <yourGitHubEmailAccount>`

`git add .`

`git status`
 edit .gitignore to ignore folder you don't want

`git commit -m "first commit"`

`git remote add origin https://github.com/<yourGitHubAccount>/<yourRepo.git>`

`git push -u origin master`

Note: Make sure your GitHub repo was actually empty (no README.md)
The last command should add our project files to Github online repo.

1. If "fatal: refusing to merge unrelated histories" error comes
Ans: 
The default behavior has changed since Git 2.9:

"git merge" used to allow merging two branches that have no common base by default, which led to a brand new history of an existing project created and then get pulled by an unsuspecting maintainer, which allowed an unnecessary parallel history merged into the existing project. The command has been taught not to allow this by default, with an escape hatch --allow-unrelated-histories option to be used in a rare event that merges histories of two projects that started their lives independently.

We can use --allow-unrelated-histories to force the merge to happen.

`git pull origin branchname --allow-unrelated-histories`

`git push origin master`

then our projects files added to Github online Repo.

**References:**
https://stackoverflow.com/questions/45891052/vs-code-how-to-use-github-with-existing-local-project

https://stackoverflow.com/questions/37937984/git-refusing-to-merge-unrelated-histories-on-rebase