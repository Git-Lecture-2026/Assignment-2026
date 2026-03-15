# Exercises
1. master
* clone the exercise repo and then git start master and git verify
2. commit one file
   ```
      git add A.txt
     git commit -m"commiting A"`
     git verify
     ```
3. commit one file of two currently staged
* both the files are added to the staging area and we want only one to be commited. so we reset one of the files and commit the other file
  ```
  git reset A.txt
  git commit -m" committing B"
  ```
4. ignore them
  * in the .gitignore file we add *.exe , *.o , *.jar , libraries/
5. chase branch
 * goal is to move chase branch so it points to the same commit as the escaped. we check and see we are on chase branch,so we need to use git merge escaped
6. merge conflict
* there was a merge conflict so manually removed it afrom the equation.txt
  ```
  git merge another-piece-of-work
  nano equation.txt
  git commit
  git verify
  ```
7. save-your-work
* basically we temporarily saved the code using stash command and then removed the bug from the bug.txt and commited those changes. then we reovered previous from stash and made changes and commited to verify
 ```
  git stash
  nano bug.txt
  git add
  git commit
  git stash pop
  nano bug.txt
  git add
  git commit
  git verify
  ```
8. change-branch-history
 * the current branch which is 'change-branch-history' needs to be rebased on top of 'hot-bugfix' which can be done using git rebase command
     
9. remove-ignored
 * we delete the file from staging area but it is not deleted from storage but is ignored by git
   ```
   git rm --cached ignored.txt
   git verify
10. case-sensitive-filename
  * use mv
    ```
     git mv File.txt file.txt
    git commit
    git verify
    ```
11. fix-typo
* we are editing the recentmost commit using --amend
  ```
  git commit -a --amend
  git verify
  ```
12. forge-date
 * manipulating the date and time of the commit
    ```
    git commit --amend --date='1987-06-07'
    git verify
    ```
13. fix-old-typo
* we cant use amend for this as its not the last commit we want to edit so we have to use the interactive rebase. insie the interactive rebase, we will mark the commit to be edited change the 'pick' to 'edit', fix the typo from file and then commit the updated. solve the merge conflict and the rebase to continue.
    ```
    git rebase -i 
    nano file.txt
    git add file.txt
    git commit --amend
    git rebase --continue
    nano file.txt
    git add file.txt
    git commit --amend
    git rebase --continue
    ```
    
    
  

     
