# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Setting AWS CLI access](#part-01---setting-aws-cli-access)
    * [Part 02 - Verifying OpenSSL, and generating a key](#part-02---verifying-openssl-and-generating-a-key)
    * [Part 03 - Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key](#part-03---copy-a-file-from-your-computer-to-s3-bucket-using-server-side-encryption-sse-with-a-client-key)
    * [Part 04 - Downloading files from the S3 bucket](#part-04---downloading-files-from-the-s3-bucket)
* [Deliverables](#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/assets/e8441ec3-dd73-479c-9ce1-19a950ba46b1), I continue building off of Lab 4-1, this time creating a key via CLI, and encrypting a file within my S3 bucket.

## Objectives
## Completing the lab
### Part 01 - Setting AWS CLI access

As I was on a different computer I had to reinstall AWS CLI. To do this, I booted up PowerShell and ran the command `msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi` to install the AWS MSI package. I then went through the installer, and rebooted PowerShell. I then ran the command `aws --version` to ensure that the installation was successful. With AWS CLI installed, I went into the AWS Academy Canvas, and booted up the Learner Lab. After it booted up, I went to AWS details, and clicked "Show" underneath AWS CLI to get my token & key information. From here I had to paste this information into my AWS folder. To do this I first had to run the command `aws configure` to create some of the necessary configuration files, just filling it out with some random credentials for now. After finishing this, I navigated to the C:\Users\isaiah.river\.aws folder, and pasted the key information into the "credentials" file. After this I edited the "config" file pasting the following content into it to ensure it was using the correct region:

[default]

region = us-east-1
With this all set up I should now be able to access the AWS CLI.

### Part 02 - Verifying OpenSSL, and generating a key
To start I downloaded the OpenSSL binaries, extracted the folder, navigated to the openssl-0.9.8h-1-bin\bin folder, and ran the command `.\openssl version` to verify that OpenSSL is working:

![image](https://github.com/user-attachments/assets/f3985ed8-b604-49f5-bc86-d856ddf798af)

I then ran the command `.\openssl enc -aes-128-cbc -k secret -P` to create an encryption key, making sure to save my key somewhere.

### Part 03 - Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key

With my key created, and AWS CLI all set up, I was able to copy an encrypted file to my S3 bucket. To do so, I went to my CLI, and navigated to the folder with my file I wanted to upload, and I ran the command `aws s3 cp .\isaiah-serverside.png s3://isaiah-s3-encrypt --sse-c --sse-c-key [KEY]` to upload it. I took a screenshot of my successful upload for my first deliverable:

![image](https://github.com/user-attachments/assets/b9f0fe24-9224-48d2-8f08-b096f1c80d22)

![image](https://github.com/user-attachments/assets/f74b6db8-497b-4392-9b12-78f99c60466b)

I went underneath my files properties, noting that AWS has an error underneath the file's encryption, as AWS does not have access to it.

### Part 04 - Downloading files from the S3 bucket

For this next part, I played around with downloading some of my files from my bucket. I started by downloading one of my files from last lab, I did this by running the command `aws s3 cp s3://isaiah-s3-encrypt/isaiah.png .`:

![image](https://github.com/user-attachments/assets/54869bea-a4f6-4122-93c3-6e943d5f9d87)

I then tried downloading my recently uploaded file without supplying the key, this resulted in an error:

![image](https://github.com/user-attachments/assets/e4521555-b326-4e23-b6be-2b0a1d7e4da3)

Finally, I downloaded it this time supplying my keys by running the command `aws s3 cp s3://isaiah-s3-encrypt/isaiah-serverside.png . --sse-c --sse-c-key [KEY]`. This successfully downloaded my file, I took a screenshot for my final deliverable:

![image](https://github.com/user-attachments/assets/46dae769-1f01-4706-988c-35cd9da050d4)
