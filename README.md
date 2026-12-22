# AWS S3 Static Website Hosting

## Project Overview

This project demonstrates the deployment of a personal portfolio website using **Amazon S3 Static Website Hosting**.

The website is developed using HTML, CSS and JavaScript and showcases my technical skills, AWS projects, DevOps experience and certifications.

## Architecture

```text
             Website Visitor
                    |
                    v
              Web Browser
                    |
                    v
       Amazon S3 Static Website
                    |
          ---------------------
          |         |         |
       HTML5      CSS3    JavaScript
```

## AWS Services Used

- Amazon S3
- AWS IAM / S3 Bucket Policy
- Amazon CloudFront (planned)

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Git
- GitHub
- Visual Studio Code

## AWS Configuration

| Configuration | Details |
|---|---|
| Cloud Provider | Amazon Web Services |
| Service | Amazon S3 |
| Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| Bucket Name | amazon-s3-sanjay-bucket-2 |
| Hosting Type | Static Website Hosting |
| Index Document | index.html |
| Access | Public read-only website access |
| CloudFront | Pending account verification |

## Project Structure

```text
aws-s3-static-website-hosting/
│
├── index.html
├── README.md
├── .gitignore
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── screenshots/
    └── AWS deployment evidence
```

## Deployment Steps

### Step 1: Create S3 Bucket

- Open the Amazon S3 Console.
- Create a general-purpose S3 bucket.
- Select Mumbai region (ap-south-1).

### Step 2: Upload Website Files

Upload the following files and folders:

- index.html
- css/
- js/
- images/ (if applicable)

### Step 3: Enable Static Website Hosting

- Open S3 bucket Properties.
- Find Static Website Hosting.
- Enable hosting.
- Set index.html as the index document.

### Step 4: Configure Public Access

- Configure bucket-level Block Public Access settings to permit the public website policy.
- Add a bucket policy granting `s3:GetObject` on website objects.

### Step 5: Test Website

- Open the S3 website endpoint.
- Verify that the portfolio homepage loads.
- Check CSS styling, JavaScript and images.

## Security Considerations

- The S3 website endpoint uses HTTP, not HTTPS.
- Public website files are readable by internet visitors.
- The bucket policy grants only `s3:GetObject`.
- Never upload AWS access keys, passwords or confidential files.
- CloudFront with Origin Access Control (OAC) is planned as a future improvement.

## Testing and Verification

- [x] S3 bucket created.
- [x] Website files uploaded.
- [x] Static Website Hosting enabled.
- [x] Public read bucket policy configured.
- [x] S3 website endpoint opened successfully.
- [ ] CloudFront distribution created.
- [ ] HTTPS delivery configured.

## AWS Cost Considerations

This project uses Amazon S3 for static website hosting.

- Monitor S3 storage usage.
- Monitor GET requests and data transfer.
- Check AWS Billing and Cost Management regularly.
- Free-tier eligibility and promotional credits depend on account terms and usage.
- Avoid assuming that all S3 hosting usage is free.

## Future Improvements

- Configure Amazon CloudFront.
- Enable HTTPS delivery.
- Configure CloudFront Origin Access Control.
- Restore S3 Block Public Access after migrating to private CloudFront access.
- Configure a custom domain using Amazon Route 53.
- Improve website design and responsiveness.

## Learning Outcomes

Through this hands-on project, I practised:

- Amazon S3 bucket creation and configuration.
- Static website hosting.
- S3 bucket policies.
- Public access management.
- Website deployment and testing.
- Git and GitHub version control.

## Author

**Sanjay Kushwaha**

GitHub: https://github.com/SanjayWebIT

Project: AWS S3 Static Website Hosting

