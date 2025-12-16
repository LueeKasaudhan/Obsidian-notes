# Steps:-

1. **make folder**
2. initialize the folder as git folder `git init`
3. connect the local repo with remote github repo `git remote add origin repo-url`
4. add the credentials `git config --global credential.helper store`
5. to check the configured credential `git config --global credential.helper`
6. make whatever changes you want to make into the folder which has .git folder
7. add the changes to stage `git add ./`
8. to commit the chagnes with message `git commit -m "message"`
9. commit the changes from state to local repository `git commit -a` -a for append
10. now push the changes from the local repository to the remote repository by doing
`git push origin branch_name --force`

**Branching:-**
	`git branch` --> to check all the branches in the repository and which branch is active.
	`git branch branch_name` --> to create a new branch.
	`git checkout branch_name` --> to switch the branches.
	`git checkout -b branch_name` --> first create a branch and switch to it, automatically.
	`git status` --> to check repository state.
	`git log` --> to show a chronological list of commits


![[Pasted image 20250202151107.png]]

![[Pasted image 20250202151128.png]]

```
# commiting changes to a different
step1. switch to different branch
	git checkout branch_name
step2. stage the changes
	git add ./3
step3. commit the changes with comments
	git commit -m "comment"
step4. push the changes to branch
	git push origin branch_name
```

**checking differences between branches.**
	`git diff branch1..branch2 -- ./path/of/file`
	Note. yaha par branch1 aur branch2 ke bich me sirf do dots rahenge with no spaces.
**checking differences between current state of the project and the checkout branch**
	`git diff`
**remove all of the commited fil GOes**
	`git rm -r --cached ./`
**remove all of the staged files**
	`git restore --staged ./`
**checkout previous commits
	`git log branch_name`
**going back to previous commits**
	**only checking out and reviewing**
		`1. git checkout branch's_whose_previous_commit_to_checkout`
		`2. git checkout HEAD~4` //goes back 4 commit.
		**undoing the operation**
		`git switch -`
	**doing hard changes and going back to previous commit permanety**
		`git  reset --hard  HEAD~2`  permanently goes back 2 commit
		`git  push --force origin branch_name`

