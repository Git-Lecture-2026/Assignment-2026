### 1. commit one file

just a simple `git add A.txt or B.txt` either one of the files



#### 2. commit one file staged

run the function `git restore --staged <filename>` either A.txt ot B.txt as both are initially added



#### 3. ignore them

echo all the file types(using asterisk) and libraries intto a .gitignore file (via >)  whcih will look like `echo "*.exe *.o *.jar libraries/" > .gitignore` this and then add the .gitignore file using `git add .gitignore`



#### 4. chase branch

just merge both files  using `git merge`due to no merge conflicts



#### 5. merge conflict

merge files then maunally open file and resolve conflict then add file back to the system once corrected.



#### 6. save your work

use `git stash` to store messy file, then correct the file/ fix the bug. Then  `git add` the file. Then add the line to the file then add the file back again.  Make sure both program.txt and bug.txt are added. Then finally `git shash pop` to get back files. 



#### 7. change branch history

use the `git rebase <filename>` function and it will travel back in time so that you can fix it



#### 8. remove ignored file

use `git rm --cached filename` in order to stop tracking while still keeping file in hardrive i think.



#### 9. case sensitive filename

it was 'tricky' because im using windows thus i had to use the mv function to move the file intially to a temp file then the temp file to the renamed version. `git mv File.txt temp.txt` and then ` git mv temp.txt file.txt`.



#### 10. fix typo

open file and correct typo then use the `git commit --amend -m` to rewrite the previous commit in order to fix the typo.



#### 11. forget date

this uses  `git commit --amend --no-edit --date="" ` to change the date along with the time of yuor last commit



#### 12. fix old typo

this basically initally uses rebase to 2 commits before with the exact code being `git rebase -i HEAD~2`. Then you have to change the file from pick to edit of the commit which you want to edit. Then open the file , i use `notepad <filename>`and make the change. Then save and amend it. then continue rebase to complete the process using `git rebase --continue`. Was facing a problem due to the commit after also changing. Thus i had to manually change it to resolve the merge conflict.



#### 


