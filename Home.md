# S3 Website Deployment Guide

## Overview
This post leads you through the process of deploying a static website using Amazon S3. It covers how to create your project, upload files, set permissions, and activate the static website hosting feature of S3.

## Video Tutorial

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/WewEdb7DFCk/0.jpg)](https://www.youtube.com/watch?v=WewEdb7DFCk)

## Table of Contents
- [Create and Set Up an S3 Bucket](#create-and-set-up-an-s3-bucket)
- [Building Your Project](#building-your-project)
- [Uploading Files to S3](#uploading-files-to-s3)
- [Configuring Access Permissions](#configuring-access-permissions)
- [Enabling Static Website Hosting](#enabling-static-website-hosting)
- [Accessing the Hosted Website](#accessing-the-hosted-website)

---

## Create and Set Up an S3 Bucket
Start by navigating to the **Amazon S3 Console** and selecting **Create Bucket**. Complete the following steps:

- **Bucket Name:** Set your bucket name as `project1pt3`.
- **Region:** Choose your preferred AWS region for hosting.
- **Permissions:** Uncheck **Block All Public Access** to make your website publicly accessible.

After configuring, click **Create Bucket** to finish the setup.
### Screenshot of S3 Bucket:
<img width="1000" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/ab408428-ba9b-4b50-8976-8ec925c79e8e">


---

## Building Your Project
Once your project is ready, use the appropriate build command to generate the final production files. These files will be saved in a `build/` directory, which you will upload to S3 for deployment.
### Screenshot of Building Application and build folder:
<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/122f3316-01d7-4ae0-af18-469e2e741531">
<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/32ad8d18-3bd5-4bb2-ad40-bf184b216eb3">





---

## Uploading Files to S3
After the build is complete, upload your static files to S3:

- Open your S3 bucket (`project1pt3`) in the console.
- Click **Upload** and select the contents of the `build/` directory.
- Ensure that your folder structure is retained during the upload process.

### Upload Screenshots:
<img width="800" alt="Screenshot 2024-10-08 at 4 12 47 AM" src="https://github.com/user-attachments/assets/c4a403a0-c357-487a-bb43-bd31a1b0a1d3">

---

## Configuring Access Permissions
To make your website publicly accessible, you need to configure a bucket policy:

1. Go to the **Permissions** tab of your S3 bucket (`project1pt3`).
2. Under **Bucket Policy**, add the following policy:

   ```json
   {
     "Id": "Policy1728386960114",
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "Stmt1728385582833",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::project1pt3/*"
       }
     ]
   }

This policy grants read-only access to everyone for the objects stored in your bucket.

### Permissions Screenshot:
<img width="816" alt="Screenshot 2024-10-08 at 4 41 36 AM" src="https://github.com/user-attachments/assets/17273cbf-4f92-46ed-9701-e7cadcb6b8a7">


---

## Enabling Static Website Hosting
Next, you need to configure your S3 bucket to serve static website files:

- Navigate to the **Properties** tab of your bucket.
- Scroll down to **Static Website Hosting**.
- Enable **Static Website Hosting** and set the **Index Document** to `index.html`. You may also specify an **Error Document** such as `404.html` if needed.

Once this is set, the S3 bucket will automatically host your static files.

### Hosting Screenshot:
<img width="885" alt="Screenshot 2024-10-08 at 4 12 28 AM" src="https://github.com/user-attachments/assets/9b47d300-576c-4618-9c35-cf684e748a37">


---

## Accessing the Hosted Website
After enabling static website hosting, AWS will provide an **Endpoint URL** under the **Static Website Hosting** section in the **Properties** tab. This URL is where your static website will be accessible.

### Hosted Website Example:
<img width="1509" alt="Screenshot 2024-10-08 at 4 12 06 AM" src="https://github.com/user-attachments/assets/6375e1c1-6a23-40ae-bc01-4446ce1d482d">



---


This overview covers the steps required to set up and deploy a static website using Amazon S3, including file uploads, permissions configuration, and enabling static website hosting.

***

***
