# Navigation
* [Overview](#overview)
* [Objectives](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%902-%E2%80%90-AWS-Learner%E2%80%90Lab-Set%E2%80%90Up#objectives)
* [Completing the lab](https://github.com/Isaiah-River/SYS-360/wiki/Lab-1%E2%80%902-%E2%80%90-AWS-Learner%E2%80%90Lab-Set%E2%80%90Up#completing-the-lab)
    * Part 01 - Creating a key pair
    * Part 02 - Creating a security group
* Deliverables
## Overview
## Objectives
## Completing the lab
### Part 01 - Creating a key pair
To start this lab, I created a key pair within the AWS console. I did this by selecting key pairs from underneath EC2. I then gave it the name "Lab 1-2 - Isaiah". I then set the type to RSA for use with OpenSSH, and then created the key pair. This saved the private key, which I stored in a secure location. 

### Part 02 - Creating a security group

After getting my key pair, I moved on and set up a security group. I started by ensuring to select the US-East 1 (N. Virgina) Region in the top right. I then navigated to the security groups in the left hand panel. From here I then clicked "Create a security group". I gave it a name of isaiah_SG_uswest2, and ensured I had the default VPC selected. I added three inbound rules, allowing HTTP and HTTPS from anywhere, and SSH from my ip:

![{E8A13AD6-0334-4BDD-BEFC-797D920C97DC}](https://github.com/user-attachments/assets/b4960443-8da6-4e6b-a7da-e22c592b4276)

I then hit "create security group" and took a screenshot for my second deliverable:

![{A3319653-3FB9-4779-A5C1-92F2A5FE296A}](https://github.com/user-attachments/assets/2310cb0c-41ca-432e-9b09-e87ff86ac71a)

## Deliverables
#### 
#### 

