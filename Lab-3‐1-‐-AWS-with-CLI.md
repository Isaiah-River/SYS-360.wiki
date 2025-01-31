## Overview
## Objectives
## Completing the lab
### Part 01 - Installing AWS CLI
To start this lab I had to install AWS CLI. To do this, I booted up PowerShell and ran the command `msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi` to install the AWS MSI package. I then went through the installer, and rebooted PowerShell. I then ran the command `aws --version` to ensure that the installation was successful. I took a screenshot of this for my first deliverable:

![{3BBB9286-4C30-4784-B6C3-4F2223A92BD5}](https://github.com/user-attachments/assets/4d97b624-b993-4d36-a7c0-55cea2db04a4)

### Part 02 - Configure AWS CLI

With AWS CLI installed, I went into the AWS Academy Canvas, and booted up the Learner Lab. After it booted up, I went to AWS details, and clicked "Show" underneath AWS CLI to get my token & key information. From here I had to paste this information into my AWS folder. To do this I first had to run the command `aws configure` to create some of the necessary configuration files, just filling it out with some random credentials for now. After finishing this, I navigated to the `C:\Users\isaiah.river\.aws` folder, and pasted the key information into the "credentials" file. After this I edited the "config" file pasting the following content into it to ensure it was using the correct region:

```
[default]

region = us-east-1
``` 

With this all set up I should now be able to access the AWS CLI.

### Part 03 - Launch an AWS Instance

At this point I needed information about the access keys. I started by going into the AWS console, and creating a new keypair that I would use moving forward named "iriver-cc". I then went to my security groups and created a new group named "IRiver-DefaultCC". I then needed an AMI ID for an instance I would want to create. To find this I went through my console and went to create an instance to find the AMI ID for Ubuntu (ami-04b4f1a9cf54c11d0):

![{850B5F60-AF49-47AF-927A-442B52B1D1E9}](https://github.com/user-attachments/assets/95b7dcf2-d946-4ba0-bb53-79fae11389ce)

With all the information I needed, I then ran the command `aws ec2 run-instances --image-id ami-04b4f1a9cf54c11d0 --count 1 --instance-type t2.micro --key-name iriver-cc --security-groups IRiver-DefaultCC --region us-east-1` to create an instance using my information. This output some XML-like output information, which I ensured to screenshot the instance ID and launch time for my second deliverable:

![{83CB2916-98D4-425E-AE16-B7A75700D0D8}](https://github.com/user-attachments/assets/ce172fc8-363d-4581-883c-4313a0b106a4)

### Part 04 - Connect to the Instance

With my instance up and running I went to connect to it. To do this I first went to my console and ran the command `aws ec2 describe-instances` to list information on my running ec2 instances. Here I took note of the public IP address of `184.73.130.154` and the public DNS name of `ec2-184-73-130-154.compute-1.amazonaws.com`:

![{A7D631A5-8C71-4553-B582-DC00A96B466D}](https://github.com/user-attachments/assets/d5a46420-cc06-45b7-b887-613b9efc68e8)

I then navigated to the folder with my "iriver-cc" key. I then ran the following command to SSH into my instance with the command `ssh -i iriver-cc.pem ubuntu@ec2-184-73-130-154.compute-1.amazonaws.com`.
