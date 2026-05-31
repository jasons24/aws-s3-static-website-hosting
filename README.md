# AWS S3 Static Website Hosting with CloudFront CDN

## Project Overview

This project demonstrates hosting a static website on Amazon S3 and delivering content globally using Amazon CloudFront.

The website is deployed using a secure and scalable serverless architecture without requiring any EC2 instances.

---

## Architecture

User Browser
↓
Amazon CloudFront
↓
Amazon S3 Static Website Hosting

---

## AWS Services Used

- Amazon S3
- Amazon CloudFront
- AWS IAM

---

## Features

- Static website hosting using Amazon S3
- Global content delivery using Amazon CloudFront
- Improved website performance through caching
- Highly available serverless architecture
- HTTPS support through CloudFront
- Cost-effective hosting solution

---

## Project Files

```text
website/
├── index.html
├── styles.css
└── script.js
```

---

## Deployment Steps

### 1. Create S3 Bucket

- Created an S3 bucket
- Disabled block public access
- Enabled static website hosting

### 2. Upload Website Files

Uploaded:

- index.html
- styles.css
- script.js

### 3. Configure Bucket Permissions

- Added bucket policy for public website access
- Verified website accessibility

### 4. Create CloudFront Distribution

- Selected S3 website endpoint as origin
- Configured CloudFront distribution
- Waited for deployment completion

### 5. Validate Website

Verified access through:

- S3 Website Endpoint
- CloudFront Distribution URL

---

## Screenshots

### S3 Static Website Hosting Enabled

![S3 Hosting](screenshots/s3-static-website-hosting-enabled.png)

### S3 Website Endpoint Working

![S3 Website](screenshots/s3-website-endpoint-working.png)

### Website Files Uploaded

![S3 Objects](screenshots/s3-objects-uploaded.png)

### CloudFront Distribution

![CloudFront Distribution](screenshots/cloudfront-distribution-created.png)

### CloudFront Origin Configuration

![CloudFront Origin](screenshots/cloudfront-origin-configuration.png)

### Website Delivered Through CloudFront

![CloudFront Website](screenshots/cloudfront-website-access.png)

---

## Key Skills

- Amazon S3 Administration
- Static Website Hosting
- Amazon CloudFront CDN
- AWS Security and Permissions
- Content Delivery Networks (CDN)
- Cloud Architecture Fundamentals
- Web Hosting on AWS

---

## Author

Jason Soundara Rajan
