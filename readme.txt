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
------------------------------------------
git log
git log --oneline
git log -p
git blame app.py
git log --graph --oneline --all
git log --stat
------------------------------------------Repetetive
git status---->modification exists--->proceed pull
git add .
git commit -m "WIP: save local changes"
git pull
-----------------------------------------
Жишээ
1️⃣ Файл заслаа
index.html  (өөрчлөгдсөн)

2️⃣ Status шалгана
git status

modified: index.html

3️⃣ Add хийнэ
git add .

4️⃣ Дахин шалгана
git status

Changes to be committed:
  modified: index.html

➡️ Одоо commit хийхэд бэлэн

----------------------------------
Зөвхөн нэг файл------->git add app.py

Зөвхөн одоо directory------>git add .

Бүх project (хаанаас ч)------->git add -A

Зөвхөн tracked файлын өөрчлөлт------>git add -u