## Before you start work
- git checkout branch_name_ur_working_on
- git pull

## while you work on your feature
- git branch  (to make sure you're committing to the right branch)
- git add .
- git commit -m "commit message"

## When you finish your feature
- git checkout main
- git pull origin main
- git checkout branch_name_ur_working_on
- git merge main
- git push origin branch_name_ur_working_on
- generate a pull request on git hub from  **branch_name_ur_working_on** to **main**

