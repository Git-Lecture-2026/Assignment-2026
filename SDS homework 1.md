### commit one file

just a simple git add A.txt or B.txt either one of the files



#### commit one file staged

run the function git restore --staged either A.txt ot B.txt as both are initially added



#### ignore them

echo all the file types(using asterisk) and libraries intto a .gitignore file (via >) and then add the .gitignore file 



#### chase branch

just merge both files due to no merge conflicts



#### merge conflict

merge files then maunally open file and resolve conflict then ad  file back to the system once corrected



#### save your work

use stash to store messy file, then correct the file/ fix the bug. Then add the file. Then add the line to the file then add the file back again.  Make sure both program.txt and bug.txt are added. Then finally git shash pop to get back files. 



#### change branch history

use the git rebase function and it will travel back in time so that you can fix it



#### remove ignored file

use git rm --cached filename in order to stop tracking while still keeping file in hardrive i think.



#### case sensitive filename

it was 'tricky' because im using windows thus i had to use the mv function to move the file intially to a temp file then the temp file to the renamed version



#### fix typo

open file and correct typo then use the git commit --amend -m to rewrite the previous commit in order to fix the typo.



#### forget date

this uses  git commit --amend --no-edit --date="" to change the date along with the time of yuor last commit



#### fix old typo

this basically initally uses rebase to 2 commits before. Then you have to vhange the file from pick to edit of the commit which you want to edit. Then open the file and make the change. Then save and amend it. then continue rebase to complete the process. Was facing a problem due to the commit after also changing. Thus i had to manually change it to resolve the merge conflict.



#### 
