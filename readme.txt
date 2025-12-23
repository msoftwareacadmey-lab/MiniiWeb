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