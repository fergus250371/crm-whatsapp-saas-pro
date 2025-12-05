# Quick commands to create GitHub repo and push (local machine)
git init
git add .
git commit -m "Initial commit - CRM PRO SaaS"
# create repo on GitHub first (or use gh cli)
git remote add origin git@github.com:YOUR_USER/YOUR_REPO.git
git branch -M main
git push -u origin main
# then connect to Render and set env vars
