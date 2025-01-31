# Navigation
* [Overview](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#overview)
* [Objectives](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#objectives)
* [Completing the lab](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#completing-the-lab)
    * [Part 01 - Accessing AWS sandbox](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#part-01---accessing-aws-sandbox)
    * [Part 02 - Launching an EC2 instance](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#part-02---launching-an-ec2-instance)
* [Deliverables](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%901-%E2%80%90-Accessing-the-AWS-Sandbox-in-Cloud-Foundations-Course#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/assets/c43886f2-64db-499c-a8f3-223d68f7c96a), we began by setting up our AWS Academy accounts, and familiarizing ourselves with the environment by using the terminal and console, and creating and remoting into an EC2 instance.

## Objectives
* Configure your account on the AWS Canvas site
* Use the AWS Academy Terminal
* Use the AWS Academy Console
* Launch an EC2 Instance
* Use SSH to access EC2 Instance

## Completing the lab
### Part 01 - Accessing AWS sandbox
To start this lab, I had to create an AWS academy Canvas account, and accepted an invite to the provided courses. From here I went to the AWS Academy Cloud Foundations course, and opened up the sandbox. From the sandbox I ran the command `aws sts get-caller-identity` to get information about the IAM identity. I took a screenshot of this for my first deliverable:

![{A2204E75-B755-477C-9C73-F6A48D4CAC20}](https://github.com/user-attachments/assets/f159e7dd-f406-48e8-b12b-78dc651e8df7)

After this I clicked "Start Lab", and waited for it to finish creating the lab. After this I clicked the AWS from the top right, and took a screenshot of the AWS console for my second deliverable:

![{3E4B7CB7-6AB1-4F2F-ACC1-2DDAE3B7069C}](https://github.com/user-attachments/assets/bceb6008-7630-4b4c-93fd-a5dbcfda4597)

### Part 02 - Launching an EC2 instance

After getting into the AWS console, I launched an instance of EC2 Amazon Linux with my name, ensured to make sure to use the default vockey for the keypair, and created new Security group that allows Inbound SSH from anywhere. I than launched an instance, and went to my instances and took a screenshot of it running for my third deliverable:

![{9349794C-69ED-45B5-9403-504D7DA28FCF}](https://github.com/user-attachments/assets/21a48a65-0019-49da-882d-6c05e4502e35)

After this I went to remote into my instance. To do this I went back to the Workbench sandbox console. Here I went to details, and then to "show" underneath AWS. I then downloaded my PEM key. I then launched an instance of PowerShell from the downloads, and ran the command `ssh -i "labsuser.pem" ec2-user@ec2-98-81-192-11.compute-1.amazonaws.com`, to SSH into the instance. I then took a screenshot of this for my fourth deliverable
 
![{39B4CCF9-F3D6-4733-824A-4F7394121E36}](https://github.com/user-attachments/assets/c65ffdb1-f5b0-4fcd-b287-82a9a7e6b6b2)

## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18620071/Lab.1-1.-.Accessing.the.AWS.Sandbox.in.Cloud.Foundations.Course.pdf).

#### Deliverable-1: Screenshot of output from " aws sts get-caller-identity" from terminal

> This screenshot shows me running the aws sts get-caller-identity command to display  information about the IAM identity.
> 
> ![{A2204E75-B755-477C-9C73-F6A48D4CAC20}](https://github.com/user-attachments/assets/f159e7dd-f406-48e8-b12b-78dc651e8df7)

#### Deliverable-2: Screenshot of AWS Console from Sandbox
> This screenshot shows me within the AWS console from Sandbox.
> 
> ![{3E4B7CB7-6AB1-4F2F-ACC1-2DDAE3B7069C}](https://github.com/user-attachments/assets/bceb6008-7630-4b4c-93fd-a5dbcfda4597)

#### Deliverable-3: Screenshot of AWS console showing instance running

> This screenshot shows my EC2 instance running after creating the instance.
> 
> ![{9349794C-69ED-45B5-9403-504D7DA28FCF}](https://github.com/user-attachments/assets/21a48a65-0019-49da-882d-6c05e4502e35)

#### Deliverable-4: Screenshot of successful SSH access through PowerShell

> This screenshot shows me successfully using my PEM key to remote into the EC2 instance.
> 
> ![{39B4CCF9-F3D6-4733-824A-4F7394121E36}](https://github.com/user-attachments/assets/c65ffdb1-f5b0-4fcd-b287-82a9a7e6b6b2)