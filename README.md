# Repository Mirroring from Local Machine to GitHub and GitLab


## Introduction

In this project, repository mirroring means that code written on a local machine is pushed to both GitHub and GitLab, keeping both repositories in sync. Any change made locally is reflected on both platforms. This behaves like a manual mirroring setup using multiple Git remotes.
###### This approach is commonly used for:
* Backup repositories
* Multi-platform availability
* Professional Git workflows
### Architecture Diagram 

![alt text](<WhatsApp Image 2026-01-29 at 00.28.37.jpeg>)

## Tools and Platforms Used

* Local Machine (Windows)
* Git Bash
* VS Code
* GitHub
* GitLab

---

## Step-by-Step Mirroring Workflow

### Step 1 : Create Repository on GitHub

1. Login to GitHub
2. Click New Repository
3. Enter repository name
4. Create repository

![alt text](<Screenshot 2026-01-28 221709.png>)
![alt text](<Screenshot 2026-01-28 221842.png>)

---

### Step 2 : Create Repository on GitLab

1. Login to GitLab
2. Click New Project / Repository
3. Enter repository name
4. Create repository

![alt text](<Screenshot 2026-01-28 221157.png>)
![alt text](<Screenshot 2026-01-28 221332.png>)
![alt text](<Screenshot 2026-01-28 221449.png>)

---
### Step 3 : Configure Repository Mirroring in GitLab (HTTPS URL)

1. Open your GitLab repository

2. Go to Settings → Repository

3. Scoll to Mirroring repositories

4. Select add new

5. Paste the GitHub repository HTTPS URL
6. Save the mirror configuration
![alt text](<Screenshot 2026-01-28 222142.png>)
![alt text](<Screenshot 2026-01-28 222241.png>)
![alt text](<Screenshot 2026-01-28 222319.png>)
### Step 4 : Create GitHub Personal Access Token
1. Login to GitHub
2. Go to Settings → Developer settings
3. Open Personal access tokens
4. Select Generate new token (Classic)
5. Give a token name
6. Set token expiration (limit days as required)
7. Set token visibility as private
8. Select all required permissions (check all boxes)
9. Generate the token, copy it, and paste this token into the GitLab repository mirroring authentication section

![alt text](<Screenshot 2026-01-28 222618.png>)
![alt text](<Screenshot 2026-01-28 222957.png>)
![alt text](<Screenshot 2026-01-28 223102.png>)
![alt text](<Screenshot 2026-01-28 223142.png>)



### Step 5 : Clone One Repository to Local Machine

You can clone either GitHub or GitLab repository

```bash
git clone https://gitlab.com/username/repo-name.git
cd repo-name
```

![alt text](<Screenshot 2026-01-28 223317.png>)
* Right-click inside the folder, click Show more options, then select Open Git Bash here to open Git Bash in this directory

![alt text](<Screenshot 2026-01-28 223719.png>)
![alt text](<Screenshot 2026-01-28 224009.png>)


---

### Step 6 : Open Project in VS Code

```bash
code . ; exit
```

![alt text](<Screenshot 2026-01-28 224126.png>)

---

### Step 7 : Create or Modify Files Locally
Examples:
* index.html
* README.md

##### Stage and Commit Changes
git status
git add .
git commit -m "Commit for mirroring to GitHub and GitLab"

### Step 8 : Push File into Gitlab and Github 

```bash
git push -u origin main

```
![alt text](<Screenshot 2026-01-28 224445.png>)

![alt text](<Screenshot 2026-01-28 224607.png>)
![alt text](<Screenshot 2026-01-28 224629.png>)


---
## Summary
This project demonstrates repository mirroring by pushing code from a local machine to both GitHub and GitLab. A single project is maintained locally using Git and VS Code, while both remote repositories stay synchronized through GitLab mirroring and multiple Git remotes.

The workflow includes creating repositories on GitHub and GitLab, configuring GitLab repository mirroring using the GitHub HTTPS URL, generating a GitHub personal access token for authentication, and pushing committed code from the local machine to both platforms.

This setup ensures code consistency across platforms, provides repository backup, and reflects a real-world Git and DevOps workflow used in professional environments.
