# Portfolio Website on AWS S3 + CloudFront

A responsive personal portfolio built with HTML, CSS and JavaScript, hosted on AWS.

## Live Demo
https://d26nlge7y2tq3f.cloudfront.net

## Architecture
User → CloudFront (HTTPS, global CDN) → S3 bucket (private, access via Origin Access Control)

## AWS Services Used
- **Amazon S3** – stores the website files
- **Amazon CloudFront** – delivers the site fast and securely over HTTPS
- **Origin Access Control (OAC)** – keeps the S3 bucket private
- **CloudFront error pages** – custom 404 page

## Pages
Home, About, Education, Skills, Projects, Contact

## Project Structure
├── index.html
├── about.html
├── education.html
├── skills.html
├── projects.html
├── contact.html
├── error.html
└── assets/
├── style.css
├── script.js
└── profile.jpg

## Deploy Updates
```bash
aws s3 sync . s3://padma-portfolio-2026 --delete
aws cloudfront create-invalidation --distribution-id E1SH2176UANO31 --paths "/*"
```

## Author
Vallepu Padma Sai
