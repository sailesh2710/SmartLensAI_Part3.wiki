# S3 Website Deployment Guide

## Overview
This guide walks you through the process of deploying a static website using Amazon S3. It includes steps for building your project, uploading files, setting permissions, and enabling S3’s static website hosting.

## Table of Contents
- [Create and Set Up an S3 Bucket](#create-and-set-up-an-s3-bucket)
- [Building Your Project](#building-your-project)
- [Uploading Files to S3](#uploading-files-to-s3)
- [Configuring Access Permissions](#configuring-access-permissions)
- [Enabling Static Website Hosting](#enabling-static-website-hosting)
- [Accessing the Hosted Website](#accessing-the-hosted-website)
- [Video Tutorial](#video-tutorial)

---

## Create and Set Up an S3 Bucket
Start by navigating to the **Amazon S3 Console** and selecting **Create Bucket**. Complete the following steps:

- **Bucket Name:** Set your bucket name as `project_1_part_3`.
- **Region:** Choose your preferred AWS region for hosting.
- **Permissions:** Uncheck **Block All Public Access** to make your website publicly accessible.

After configuring, click **Create Bucket** to finish the setup.

---

## Building Your Project
Once your project is ready, use the appropriate build command to generate the final production files. These files will be saved in a `build/` directory, which you will upload to S3 for deployment.

---

## Uploading Files to S3
After the build is complete, upload your static files to S3:

- Open your S3 bucket (`project_1_part_3`) in the console.
- Click **Upload** and select the contents of the `build/` directory.
- Ensure that your folder structure is retained during the upload process.

### Upload Screenshots:
- **Root Folder:**
  ![Insert Image Here](#)
  
- **Subfolder:**
  ![Insert Image Here](#)

---

## Configuring Access Permissions
To make your website publicly accessible, you need to configure a bucket policy:

1. Go to the **Permissions** tab of your S3 bucket (`project_1_part_3`).
2. Under **Bucket Policy**, add the following policy:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::project_1_part_3/*"
       }
     ]
   }
This policy grants read-only access to everyone for the objects stored in your bucket.

### Permissions Screenshot:
![Insert Image Here](#)

---

## 5. Enabling Static Website Hosting
Next, you need to configure your S3 bucket to serve static website files:

- Navigate to the **Properties** tab of your bucket.
- Scroll down to **Static Website Hosting**.
- Enable **Static Website Hosting** and set the **Index Document** to `index.html`. You may also specify an **Error Document** such as `404.html` if needed.

Once this is set, the S3 bucket will automatically host your static files.

### Properties Screenshot:
![Insert Image Here](#)

---

## 6. Access the Hosted Website
After enabling static website hosting, AWS will provide an **Endpoint URL** under the **Static Website Hosting** section in the **Properties** tab. This URL is where your static website will be accessible.

### Hosted Website Example:
![Insert Image Here](#)

---

## 7. Video Tutorial
For a visual tutorial, watch this [YouTube video](#). (Embed the preview below)

---

This overview covers the steps required to set up and deploy a static website using Amazon S3, including file uploads, permissions configuration, and enabling static website hosting.
