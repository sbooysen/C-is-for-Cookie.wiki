**GitHub flow is a six-step process:**
1. Create a branch
2. Add commits
3. Pull requests
4. Review your code
5. Deploy for final testing
6. Merge your code


**BRANCH AND MERGE**

- List all branches available in the repository:  `git branch`
- Create a new branch:  `git branch [branch name]`
- Create a new branch and check it out:   `git checkout -b [branch name]`
- Delete a branch:  `git branch -d [branch name]`
- Check out a specific branch:  `git checkout [branch name]`
- Merge specified branch to current branch:  `git merge [branch name]`
- Push changes to your branch:   `git push --set-upstream origin <branch-name>`

**CREATE AND INITIALIZE**  

- Initialize the existing directory as a git repository:  `git init`
- Create or initiate a new git repository:   `git init [repository name]`
- Clone repository locally:  `git clone [url]`

**STAGING AND COMMIT**

- Add a file from the working tree to current branch:  `git add [file]`
- Add one or more files from working tree to branch:  `git add *`
- Stage all files of repository/branch:   `git add .`
- Delete file from working directory:  `git rm [file]`
- List all files that have to be committed:  `git status`
- Show changed content that isn’t staged:   `git diff`
- Show changed content staged but not committed:  `git diff - staged`
- Record permanent snapshot and comments in version history of the repository:  `git commit -m “[commit message]”`
- Commit all modified or created files to repository:  `git commit -a`
- Unstage a file without changing working directory:  `git reset [file]`
- Undo all commits after specific commit mentioned:  `git reset [commit]`
- Discard all history and go back to specific commit:  `git reset --hard [commit]`

**LOGS AND REVIEW**

- List the version history for current branch:  `git log`
- Show versions of a specific file:   `git log -follow [file]`
- Show content change and metadata status of a commit:  `git show [commit]`


