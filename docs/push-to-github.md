# Pushing this to GitHub

Steps to get this repo onto your GitHub (handle: Justdomi).

## 1. Create the repo on GitHub
Go to github.com → New repository → name it `nmap-enumeration-lab` (or your preference) → **do not** initialize with a README (you already have one) → Create.

## 2. From the folder on your machine
```bash
cd nmap-enumeration-lab
git init
git add .
git commit -m "Initial commit: Nmap host enumeration lab writeup"
git branch -M main
git remote add origin https://github.com/Justdomi/nmap-enumeration-lab.git
git push -u origin main
```

## 3. Add screenshots
Drop your terminal screenshots into `screenshots/`, reference them in the docs, then:
```bash
git add screenshots/
git commit -m "Add scan evidence screenshots"
git push
```

## 4. Polish (optional but high-value)
- Add a topology diagram image to the README
- Pin this repo on your GitHub profile
- Link it from your resume / LinkedIn under projects
