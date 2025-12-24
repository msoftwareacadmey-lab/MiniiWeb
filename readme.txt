Empty folder → no files
No files → no commit
No commit → no main branch
No main branch →
error: src refspec main does not match any
-----------------------------------------------
touch index.html
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
------------------------------------------------
Хоосон директор дээр repo татах үед
git init
git remote add origin https://github.com/msoftwareacadmey-lab/MiniiWeb.git
git branch -M main
git pull origin main
-----------------------------------------------
Pull хийх үед

git init
git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin https://github.com/msoftwareacadmey-lab/MiniiWeb.git
git push -u origin main
