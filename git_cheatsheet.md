# Git command cheatsheet
---

# A. Build new repository
---

## 0. `git init`  
Create a blank repository by git in a local folder

- Call `git init` in a new folder

This create a `.git` folder in this new folder, specifying this folder is a repository. To delete the entire repository (include all history), just delete this `.git` folder.

Prefer to run `git commit` right after to create a first commit. Then later operation is smoother.

---
## 1. `git clone` 
Add repository in a non-repository folder, by copying a source. Can be a local git repository or resources from git hub

- Call `git clone (url) (wanted_proj_name)` in where to create the repository

---
---
# B. Add/Modify files in repository

---
## 2. `git add`
Create a request to the staging index (a list of change in the repository that is waiting for commit), that  
- add new files, or
- replace an existing file with a new version (i.e. renew after modification)


- `git add <filename>` = Add/Renew the specified file
- `git add .` = Add/Modified every file and nested file in the current directory

Use `git reset (no option)` to unstage a change.


---
## 3. `git rm`
Remove/Untrack files. **CAUTION: NEVER use without options**

- `git rm --cached <filename>` = Creating a request to the staging index that, turn files to untracking. Equivalent to removing the file from repository, but the actual file is still present in local machine.
- `git rm <filename>` = **DONT USE. It removes the actual file in the folder.**



---
## 4. `git restore`
Revert changes. **CAUTION: DO NOT use on unstaged files.**

- `git restore --staged <filename>` = Remove any change requests on a file from staging index. i.e. changes will not be applied in the next commit
- `git restore <filename>` =  Remove any change in the file. **ALL CHANGE WILL BE LOST**
    - Revert the file to the copy saved in the staging index. 
    - If no copy found in the staging index, revert the file to the version in last commit. 



---
## 5. `git status`
To be used inside a folder only if it is a repository (i.e. contain the `.git` folder). Show if any changes in the repository that are 
- not added to staging index, or 
- added to staging index but not yet committed

**Only shows difference for tracking files (those already added to the repository)**

---

## 6. `git diff` 
Show details of changes of all file & nested file in current directory

**Only shows difference for files already added to the repository**

- `git diff` = show any unstaged change (not submitted by `git add`), compare to the version in the staging index
- `git diff --cached` = show any staged change (already submitted by `git add`), compare to the last commit. The option `--staged` do exactly the same thing



---
## 7. `git commit`
Commit the files in staging index. i.e. write a journal about how the staged files are changed. Type the journal at the front of the editor.

- 1st line = simple message, show up in "git log --oneline"
- (2nd line = blank line)
- 3rd line and after = detail description

Common option: 
- `--amend` = Change the last commit message. 

- `git add` current file and then `git commit --amend` = update the last commit, instead of creating a new commit



---
## 8. The `.gitignore` file
Store the list of file to be ignored by git when using `git add .` Can use wild card

- `*` = 0 or more any character
- `?` = 1 any character
- `[abc]` = match any 1 of the 3 characters "a", "b", "c"
- `/**/` = any nested directory (file format is not alphabet-case specific)





---
---
# C. Recovery

---
## 9. `git log`
show every commit in the history. Using "less" as the pager.
- `j/k` = scroll 1 line
- `d/u` = scroll half page
- `f/b` = scroll 1 page
- `q` = quit

The full history will display the following:
- Full SHA of a commit (hash # used by git)
- Author
- Time & Date
- Full comment of that commit 

Common option:

- `--oneline` = display the short SHA (first 7 digits of full SHA) & the first line of comment only for each commit. **The most useful.**

- `--stat` = display changelog of each file, e.g. no. of lines added/removed in each modified file

- `--patch / -p  <SHA_short>` = display full changelog. If SHA no. is provided, all commit after that SHA will be shown

- `-w` = ignore change in whitespace

- `--decorate` = display tag name

- `--oneline --graph --all` = display the all branches in form of a tree. If no `--all`, only the history of current branch is shown

**Shortcut:** 
- `HEAD` = latest commit
- `HEAD^` = the previous commit of the latest commit. Add more ^ = for previous of previous
- `HEAD~0` = latest commit 
- `HEAD~1` = the previous commit of the latest commit. Increase number = for previous of previous

---
## 10. `git show <short SHA>`

Show details of only one commit. Show the last commit if not providing the SHA. Can combine with options of `git log`


## 11. `git reflog` 
Show all commit history in oneline mode (`git log --oneline`) AND also how the HEAD change 

---
## 12. `git revert`
create a new commit that revert all content in the repository to a previous commit, by the provided SHA. Must input the SHA.

- `git revert <SHA_short>` = content are reverted to the specified commit, but will be added as a new commit to the history of the repository

Revert will fail if the staging index is not empty.


---
## 13. `git reset`
Equivalent to placing the HEAD to the commit of the given short SHA. Any option of `git reset` will not remove any commit node, although they will not be shown in `git log` anymore. 
- A later commit can be restored by `git reset <SHA_short>` if the SHA of that commit is known (use `git reflog`)
- If a new commit is made after reset, those commits originally afterwards will become "orphan". They are still accessible by SHA but not belonging the branch anymore

Can be applied to only specified files. 
- `git reset (option) <SHA_short> <filename> `

The options: 

- `--mixed` (default option) = **File content will not be restored to the older version.** Any difference of current files from the version of that commit will be passed to unstaged state i.e. as a modification that is not yet added by `git add`. Need to use `git restore <filename>` if want to revert the content as well.

    **If a "backup" branch is created before calling `git reset`, the reset can be restored by**

    1. `git checkout -- <filename>` = remove uncommited change in the file
    2. `git merge (backup)` = fast forward to where the "back up" is 


- `--soft` = Similar to `--mixed`, the difference but of current files from the version of that commit will be passed to staged state (i.e. after `git add`). Rarely used. One of the usage = merging serveral previous commit into 1. E.g. `git reset --soft HEAD~3; git commit` = return to the 3 earlier commit and combine their changes into 1 commit.

- `--hard` = **File content will be restored to the older version.** Any difference of current files from the version of that commit will not be kept.






---
---
# D. Version Control



---
## 14. `git tag`
Tag = permanent label to a commit. Usually write a version label as a tag
- `git tag <tag_name>` = create a tag for the current commit
- `git tag <tag_name> <SHA_short>` = add tag to old commit (default = newest commit)
- `git tag` = view current tag 

**Should always use option `-a` (annotated)**
so that details about the tag can be added

Common option: 
- `--delete / -d <tag_name>` = delete tag 

---
## 15. `git branch`
Add branch to the repository. Main branch name = "master"
- `git branch` = show all branches' name. A `*` is displayed next to the current working branch
- `git branch <branch_name>` = create a branch at the current commit
- `git branch <branch_name> <SHA_short>` = create a branch from old commit (default = newest commit)

Common option: 

- `--delete / -d <branch_name>` = delete branch. The branch cannot be deleted if it (1) is the current branch, or (2) has unmerged commit

- `-D <branch_name>` = force deletion even if there are unmerged commit

---
## 16. `git checkout`
Switch branch. i.e. pack all content of current branch to repository, then pull all content of new branch out, doing like replacement but without losing content
- Call `git checkout (branch_name_to_switch)`

Common option: 
- `-b (branch_name) (SHA_of_start_point_of_old_branch)`  = create a new branch and switch into it directly. Create a new branch at current repository if start point is not specified.



---
## 17. `git merge`
Merge other branch with the current branch. The other branch is not deleted, i.e. can still branch again

- Call `git merge (branch_name_to_be_merged)`

**Two kinds of merge exists:**

1. Fast forward merge = merge if one branch is only a past commit of the other branch -> fast forward one branch to the same commit as the other

2. Regular merge = merge two divergent branches. Create a merge commit to the current branch only

**To do list when merge conflict occur:**
1. Git enter MERGING mode afte calling `git merge`
2. location of conflict will appear in the code file, indicate the location that needs manual fix
3. Edit the conflict message. Only leave the wanted content. Structure of the merge conflict message:

```bash
<<<<<<< HEAD
(conflict_content_from_current_branch)
||||||| (SHA_7_no.)
(conflict_content_in_common_ancestor)
======== 
(conflict_content_from_the_branch_to_be_merged)
>>>>>>> (branch_name_of_the_branch_to_be_merged)
```

4. After manual fix, do "git add" and "git commit"

**All indicators (`<`, `|`, `>`) need to be deleted during manual fix**






---
## 18. Relative commit reference
Not always need to type SHA 7 no.. Can use indicator relative to HEAD indicator

- `^` = parent commit of HEAD (E.g. ^^^ = 3rd parent commit)
- `~n` = nth parent commit of HEAD

At junction of branch merging:

- `^` = first parent - the branch to be merged into
- `^2` = second parent - the branch that is called in `git merge`






# E. Remote operations

Synchronize work data with github/gitlab. Need first create a repository on the platform and obtain a URL of the repository.

Do `git clone` if want to use someone's repo

---
## 19. `git remote`

For giving nickname to the remote repo. Nickname is for refering the remote repo in the local machine CLI. Otherwise need to call the remote repo with its URL

- `git remote add (repo nickname) (URL)` = link the local repo to the remote repo. 
- `git remote` = check the nickname of current repo
- `git remote rename (old nickname) (new nickname)` = rename the nickname
- `git remote set-url (repo nickname) (URL)` = change repo's linked url

---
## 20. `git pull`

Load and merge the remote repo to local repo. Need to manually resolve any conflict.

- `git pull (repo nickname) (branch name)` = load the status of the remote repo's branch to local, with all its files and commit history
- `git pull (repo nickname) (branch name) --allow-unrelated-histories` = need this option for the first time because remote and local repo are created separately and do not have related history. Branch name = `main` if the remote repo is also newly created.



---
## 21. `git push`

Load and merge the local repo to remote repo. Need to manually resolve any conflict.

In old pattern, local repo main branch is called `master`. Use `git branch -m master main` to rename to `main` before push.

- `git push (repo nickname) (branch name)` = load the status of the local repo's branch to remote, with all its files and commit history.
- `git push -f (repo nickname) (branch name)` = force upload, do not create pull request