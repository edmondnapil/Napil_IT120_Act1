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