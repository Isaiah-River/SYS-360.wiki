# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Creating an instance and connecting to it](#part-01---creating-an-instance-and-connecting-to-it)
    * [Part 02 - Installing a web server](#part-02---installing-a-web-server)
    * [Part 03 - Creating a new user and allowing SSH into that account](#part-03---creating-a-new-user-and-allowing-ssh-into-that-account)
* [Deliverables](#deliverables)

## Overview
In this [lab](), 

## Objectives
## Completing the lab
### Part 01 - Creating an instance and connecting to it 
The first part of this lab was the steps seen from Lab 2-1, where I just set up an instance, once again selecting an AMI and creating a new key pair, and remoting into it:

![{91A2D11B-189E-49DE-8C04-A0C0A701F113}](https://github.com/user-attachments/assets/cba76f47-2692-4505-ae0d-052282a737eb)

![{8B69ED0C-9F35-4982-B1AB-310736760514}](https://github.com/user-attachments/assets/fdd3fd6e-0959-4297-a51f-7c740b4c900c)

### Part 02 - Installing a web server

Once I was remoted into my web server, I went to install Apache with the command `sudo yum install httpd`. After a brief install, I started the service and ensured it was running:

![{E9C43741-B8B9-4D44-9353-75B0261900D4}](https://github.com/user-attachments/assets/31de8173-392e-44e6-a5f2-e64f339e6746)

After this I went back to my AWS dashboard. I selected my instance, and went to its security group. I selected edit inbound rules, and enabled HTTP services. 

![{264D6CB8-D4D1-4A3B-AC2F-160E144B32B5}](https://github.com/user-attachments/assets/8799eefc-7077-41a7-a31f-f01998ff3b6d))

After this, I connected to the IP address provided and I was able to access my Apache home page. I took a screenshot of this for my first deliverable:

![{51D45C77-E05B-4E31-8EFD-A67026A156EF}](https://github.com/user-attachments/assets/e5743f23-e72b-48a8-bfd3-6a78eb5e85ce)

I then went into my /var/www/html/ folder and created an index.html file with my name and the date on it. I took a screenshot of this for my second deliverable:

![{0F0337BC-EEE4-4B1D-A8C8-0FDEEC1CF311}](https://github.com/user-attachments/assets/b527b533-c6da-4477-b59d-d552aa7deb65)

### Part 03 - Creating a new user and allowing SSH into that account

With my web server up, I went on to create a new user and adjusting my SSH perms to allow for remote connection into that account to do this, I first created a user by running the command `user add isaiah`, and then `sudo passwd isaiah` to set a password for my account. I then edited the SSH configs to allow for SSH into my account by running the command `sudo vi /etc/ssh/sshd_config` and changing the following line to "yes":

![{44AE0E0E-1A6C-4C2C-87B4-8DFFEFE2F8C1}](https://github.com/user-attachments/assets/40a13c13-d2b6-4fd1-a898-ec2a54eead22)

I saved out of the file, and ran the command `sudo sytemctl restart sshd` to restart the SSH service. I then exited out of my account, and used the SSH to connect into my new account. I took a screenshot of this for my third deliverable:

![{1D026629-4969-4110-93C2-136D4B651E83}](https://github.com/user-attachments/assets/5e28c1da-d39d-44da-bfe4-7277b4208292)

To end this lab, I terminated my instance, and took a screenshot for my final deliverable:

![{9F001665-B9C6-4C5D-8585-6372C06A171E}](https://github.com/user-attachments/assets/40639563-1a11-4885-befb-fc2e4ba5a9ae)


## Deliverables