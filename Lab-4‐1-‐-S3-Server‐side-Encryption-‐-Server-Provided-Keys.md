# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Create an S3 Bucket](#part-01---create-an-s3-bucket)
    * [Part 02 - Create a Customer Managed Key in KMS](#part-02---create-a-customer-managed-key-in-kms)
    * [Part 03 - Use native S3 SSE (S3 Master Key) to protect a file in S3 Bucket](#part-03---use-native-s3-sse--s3-master-key-to-protect-a-file-in-s3-bucket)
    * [Part 04 - Use native AWS KMS SSE (KMS Master Key) to protect a file in S3 Bucket](#part-04---use-native-aws-kms-sse--kms-master-key-to-protect-a-file-in-s3-bucket)
* [Deliverables](#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/assets/d46779ed-5b00-43b3-9a3b-53c8b1032f84), I created an S3 bucket, and experimented with various ways of encrypting the data that is stored within that bucket.

## Objectives

## Completing the lab
### Part 01 - Create an S3 Bucket
To start this lab, I first launched the AWS console and navigated to "Services" and then to "S3". Here I created a new bucket and named it "isaiah-s3-encrypt". I then ensured I was using S3 Server Side Encryption as the default encryption. After creating the bucket, I uploaded a file to it, and took a screenshot for my first deliverable:

![image](https://github.com/user-attachments/assets/77ad1856-3f8b-4fa7-bf3e-9e7cc28ee265)

### Part 02 - Create a Customer Managed Key in KMS

I then went back to the main AWS console screen. I then opened up "Key Management Service", and selected "Create a key". I made sure to create a symmetrical key using the default settings. I then gave the key an alias of "isaiah-kms-key". I clicked next, and underneath the "Define key administrative permissions" screen I selected the "vocareum", "voclabs", and "vocareum-eventbridge" options. I once again selected these for the "Define key usage permissions" screen. I continued to the end and clicked "Finish" to create my key. I then took a screenshot of my key for my second deliverable:

![image](https://github.com/user-attachments/assets/12b070ff-62a4-4c88-a0f7-081429a6acad)

### Part 03 - Use native S3 SSE  (S3 Master Key) to protect a file in S3 Bucket

With my key created, I went back to the S3 window and uploaded a new file. I expanded properties, taking note of the various storage class options:

![image](https://github.com/user-attachments/assets/8ebea13a-9889-4547-abc2-faf4092e4615)

After this I went under "Server-side encryption", and ensured to select "Specify an encryption key", making sure "Override bucket settings for default encryption" and "Server-side encryption with Amazon S3 managed keys (SSE-S3)" were selected:

![image](https://github.com/user-attachments/assets/e6fbe0cd-109d-4538-bf59-dd02530ab15a)

After uploading the file, I went to its properties and took a screenshot for my third deliverable:

![image](https://github.com/user-attachments/assets/781b38d3-583a-401b-8092-9f46b558fbab)

### Part 04 - Use native AWS KMS SSE  (KMS Master Key) to protect a file in S3 Bucket

For this next part, I went back to upload another file, this time selecting "Server-side encryption with AWS Key Management Service keys (SSE-KMS)" from underneath the encryption type. I then selected to use one of my existing keys, selecting the one I created earlier.

![image](https://github.com/user-attachments/assets/c74402e2-f6e0-4b2e-8ef9-d36fb02e52b3)

After uploading this file, I took a screenshot of it's properties for my final deliverable:

![image](https://github.com/user-attachments/assets/f5e68a4f-395c-45e7-80a3-5fc72e123595)
