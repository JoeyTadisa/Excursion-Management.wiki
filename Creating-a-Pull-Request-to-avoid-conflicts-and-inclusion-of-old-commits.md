
**Problem:** If only 1 branch is being used for the entire development, making a pull request using this branch will display all commit history, even the commits that has already been merged. This leads to confusion on the reviewer and brings merge conflict possibility. 
<br/>
<br/>
**Solution:** Cherry-picking the commits for the current change and putting it to a temporary branch for pull-request
<br/>
<br/>
**Expected Result:** In your Pull Request, past commits or old commit history should not appear. What should appear are only the files and commits of your current change. 
<br/>
<br/>
**Advantages: **
1. To avoid possibility of conflicts
2. To make it easier for the reviewer to review your changes (without the presence of old commit history)
3. To make commit history clean

<br/>**1. make sure you are in web-rest-client branch** 
<br/>**2. git log**
<br/>_This is to see all the commits you did in your branch or to see the commit history of your branch_
<br/>**3. gather all the hash of the commits of the feature or changes you want to include in the pull request**
<br/>_In order to be easier, the ideal is 1 feature - 1 commit. All the files related to 1 feature should be added and at the end should be committed as one feature. Take note of the hash of that commit message (to see hash of that commit, see step 2)_
<br/>**4. git checkout main. Make sure main is in sync with remote or origin/main by "git pull"**
<br/>_We checkout main branch because we want to create a copy of it (a branch which is in sync with our origin/main)_
<br/>5. git checkout -b _**fix/some-branch-for-new-feature**_ OR git checkout -b _**feat/some-branch-for-bug-fix**_
<br/>_Creating a copy of updated main branch_
<br/>**6. git cherry-pick <hash of the commit> (one by one if multiple commits, but the ideal is only 1 commit per cherry-pick)**
<br/>7. make sure you are in the current branch you have just created, the branch which contains your current changes: _**fix/some-branch-for-new-feature OR feat/some-branch-for-bug-fix**_
<br/>**8. git push**
<br/>**9. Go to github**
<br/>**10. Go to Pull Request tab**
<br/>**11. Create a pull request**
<br/>12. main <- _**fix/some-branch-for-new-feature**_ 
<br/>_Set the compare parameters like this, to compare the branch to main, and to assure that there's no conflicts_
<br/>**13. Click button which says create pull request**
<br/>**14. re-check in commits or files changed if what you added is really there**
<br/>**15. Ask for merge**
<br/>16. Delete local branch (if you like)
<br/>- Get out of branch **fix/some-branch-for-new-feature** by "git checkout <any branch>"
<br/>- git branch --delete fix/some-branch-for-new-feature
<br/>17. The person who will merge can delete the remote or origin counterpart

