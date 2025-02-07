# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * Part 01 -
* [Deliverables](#deliverables)
## Overview
## Objectives
## Completing the lab
### Part 01 - Create an S3 Bucket
To start this lab, I first launched the AWS console and navigated to "Services" and then to "S3". Here I created a new bucket and named it "isaiah-s3-encrypt". I then ensured I was using S3 Server Side Encryption as the default encryption. After creating the bucket, I uploaded a file to it, and took a screenshot for my first deliverable:

![image](https://github.com/user-attachments/assets/77ad1856-3f8b-4fa7-bf3e-9e7cc28ee265)

### Part 02 - Create a Customer Managed Key in KMS

I then went back to the main AWS console screen. I then opened up "Key Management Service", and selected "Create a key". I made sure to create a symmetrical key using the default settings. I then gave the key an alias of "isaiah-kms-key". I clicked next, and underneath the "Define key administrative permissions" screen I selected the "vocareum", "voclabs", and "vocareum-eventbridge" options. I once again selected these for the "Define key usage permissions" screen. I continued to the end and clicked "Finish" to create my key. I then took a screenshot of my key for my second deliverable:

![image](https://github.com/user-attachments/assets/12b070ff-62a4-4c88-a0f7-081429a6acad)
