 mkdir Napil_IT120_Act1
     cd Napil_IT120_Act1
     touch Profile.txt
     touch Education.txt
     touch Background.txt
     touch Readme.txt
     touch Test.py
     git init
     git add .
     git commit -m "First commit"
     git branch Napil_B1
     git branch Napil_B2
     git branch Napil_B3
     git branch Napil_B4
     git status


branch 1
ER@DESKTOP-43TH6U1 MINGW64 ~/Desktop/Napil_IT120_Act1 (master)
$ git checkout Napil_B1
Switched to branch 'Napil_B1'

USER@DESKTOP-43TH6U1 MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B1)
$ git merge master
Updating f1d1d01..d6ab789
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 15 +++++++++++++++
 Test.py        |  2 ++
 5 files changed, 29 insertions(+)
git add Profile.txt
git add Readme.txt
git commit -m "Added a new file in branch 1"

branch 2
git checkout Napil_B2
Switched to branch 'Napil_B2'

USER@DESKTOP-43TH6U1 MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B2)
$ git merge master
Updating f1d1d01..d6ab789
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 15 +++++++++++++++
 Test.py        |  2 ++
 5 files changed, 29 insertions(+)

USER@DESKTOP-43TH6U1 MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B2)
$ git checkout Napil_B1 -- Readme.txt

USER@DESKTOP-43TH6U1 MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B2)
$  git add Education.txt
git add Readme.txt
git commit -m "added a new file in branch 2"



Branch 3
 git checkout Napil_B3
Switched to branch 'Napil_B3'

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B3)
$ git merge master
Updating f1d1d01..d6ab789
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 15 +++++++++++++++
 Test.py        |  2 ++
 5 files changed, 29 insertions(+)

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B3)
$ git checkout Napil_B2 -- Readme.txt
git add background.txt
git add Readme.txt
git commit -m "Added a new file in branch 3"


Branch 4


git checkout Napil_B4
Switched to branch 'Napil_B4'

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B4)
$ git merge master
Updating f1d1d01..d6ab789
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 15 +++++++++++++++
 Test.py        |  2 ++
 5 files changed, 29 insertions(+)

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B4)
$ git rm Test.py
rm 'Test.py'

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B4)
$ git commit -m "delete"
[Napil_B4 d0dd601] delete
 1 file changed, 2 deletions(-)
 delete mode 100644 Test.py

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B4)
$ git status
On branch Napil_B4
nothing to commit, working tree clean

user@DESKTOP-2JE9PER MINGW64 ~/Desktop/Napil_IT120_Act1 (Napil_B4)
$ git checkout Napil_B3 -- Readme.txt

git add Readme.txt
git commit -m "Well done"