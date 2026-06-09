# 🚀 CI/CD Pipeline with GitHub Actions and AWS S3

## 📖 Project Overview

This project demonstrates the implementation of a Continuous Integration and Continuous Deployment (CI/CD) pipeline that automatically deploys website updates from GitHub to Amazon S3 using GitHub Actions.

The solution eliminates manual deployments by automatically syncing website files to an AWS S3 bucket whenever changes are pushed to the main branch of the GitHub repository.

---

## 🎯 Project Objectives

- Automate website deployments
- Implement CI/CD best practices
- Integrate GitHub with AWS
- Improve deployment speed and reliability
- Gain hands-on experience with DevOps tools and cloud services

---

## 🏗️ Architecture

Developer → GitHub → GitHub Actions → AWS IAM → Amazon S3 → Static Website Hosting

---

## ⚙️ Technologies Used

- GitHub
- GitHub Actions
- Amazon S3 Bucket
- AWS IAM
- YAML
- Git
- Linux CLI

---

## 🔄 CI/CD Workflow

1. Push code to GitHub
2. GitHub Actions triggers workflow
3. AWS authentication via secrets
4. Deploy files to S3
5. Website updates automatically

---

## 🔐 Security

AWS credentials stored in GitHub Secrets:
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_REGION

---

## 🚀 Deployment

git add .
git commit -m "Update website"
git push origin main

---

## 👨‍💻 Author

Yasir Abdul-Rahaman

## Thanks to CloudWithShad Learning 
