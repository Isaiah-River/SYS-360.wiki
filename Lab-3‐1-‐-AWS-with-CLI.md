# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Installing AWS CLI](#part-01---installing-aws-cli)
    * [Part 02 - Configure AWS CLI](#part-02---configure-aws-cli)
    * [Part 03 - Launch an AWS Instance](#part-03---launch-an-aws-instance)
    * [Part 04 - Connect to the Instance](#part-04---connect-to-the-instance)
    * [Part 05 - Terminating my instance](#part-05---terminating-my-instance)
* [Deliverables](#deliverables)
## Overview
In this ![image](https://github.com/user-attachments/assets/de2f9a2f-e0ca-4148-90e0-8e65332b67f9), I worked with AWS CLI to do some very basic tasks, such as launching and terminating instances, and pulling information on running instances.
## Objectives
* Install and configure the AWS CLI tools
* Launch an AWS EC2 Instance from the CLI
* Connect to instance
* Terminate instance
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

![{29090928-24F2-439D-B5E3-71A35CA2C865}](https://github.com/user-attachments/assets/2b70bc77-2b27-4bc1-8174-4954a903e702)

### Part 04 - Connect to the Instance

With my instance up and running I went to connect to it. To do this I first went to my console and ran the command `aws ec2 describe-instances` to list information on my running ec2 instances. Here I took note of the public IP address of `54.167.204.13"` and the public DNS name of `ec2-54-167-204-13.compute-1.amazonaws.com`:

![{3BEAA4DE-B117-4439-8A14-622440B8FE31}](https://github.com/user-attachments/assets/091d3c6d-1a4d-4548-81b5-0645107bee9c)


I then navigated to the folder with my "iriver-cc" key. I then ran the following command to SSH into my instance with the command `ssh -i iriver-cc.pem ubuntu@ec2-54-167-204-13.compute-1.amazonaws.com`. After remoting in, I ran the command `date`, and the command `uname -a` to show the date and information about the VM and took a screenshot for my third deliverable:

![{E28DC6A6-E6DE-4BD1-8213-77962C51833C}](https://github.com/user-attachments/assets/20f748f1-54bf-4097-bff8-cbd173c79991)

### Part 05 - Terminating my instance

At this point just needed to terminate my instance. To do this I first went to the EC2 window in the AWS console. Here I saw my instance up and running. I then went back into my PowerShell console, and ran the command `aws ec2 terminate-instances --instance-ids i-028ac72961cfa8014` to terminate my instance. After waiting a minute, the instance finished shutting down and was terminated. I took a screenshot of this for my final deliverable:

![{17C07610-BF7A-4680-818C-42B71CA200AA}](https://github.com/user-attachments/assets/498ba658-f327-4f28-83d2-62c66af04730)

## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18622258/Lab.3-1_.AWS.with.CLI.pdf). 

#### Deliverable 01 - Submit screenshot of aws --version output
> This screenshot shows my running the aws --version command after installing AWS CLI.
> 
> ![image](https://github.com/user-attachments/assets/395be14b-63db-4fca-a308-09066d1ef711)

#### Deliverable 02 - Submit Screenshot showing that the Instance was started (Instance ID and Launch Time included)
> This screenshot shows my instance ID and launch time after creating it through CLI.
>
> ![image](https://github.com/user-attachments/assets/b71fca5b-560a-43ed-8527-061d0d94c24e)

#### Deliverable 03 - Submit screenshot of running the "date" and "uname -a" commands on your instance
> This screenshot shows me running the date and uname -a commands after remoting into my Ubuntu instance
> 
> ![image](https://github.com/user-attachments/assets/6b6a270a-29bc-4d90-a5c7-d8b225e42335)


#### Deliverable 04 - Submit a screenshot from the AWS EC2 Console showing the terminated instance
> This screenshot shows my terminated instance after running the aws ec2 terminate-instances --instance-ids i-028ac72961cfa8014 command.
>
> ![image](https://github.com/user-attachments/assets/ddc98c1e-992f-4b26-a8c6-3172d681d971)
