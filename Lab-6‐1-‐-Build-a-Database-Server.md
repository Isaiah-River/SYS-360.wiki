# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
* [Deliverables](#deliverables)

## Overview
In this [lab](), I completed Lab 5 on the AWS academy. This involved setting up a Database through DynamoDB, and configuring various aspects for it.

## Objectives
## Completing the lab
### Part 01 - Create a Security Group for the RDS DB Instance
I began this lab by creating a security group for my database. To do so I went to my AWS console and navigated to VPC. Here I selected "Security groups". Here I created a new security group with the following information:

* Security group name: DB Security Group
* Description: Permit access from Web Security Group
* VPC: Lab VPC

In the "Inbound rules" pane, choose "Add rule", and then in the type select "MySQL/Aurora", ensuring to add my security group, by going to the right of the custom field, and searching "sg".

I then hit "Create security group"

### Part 02 - Create a DB Subnet Group
In this task, I created a DB subnet group that is used to tell RDS which subnets can be used for the database. To do so, I went to RDS, and navigated to "Subnet Groups" in the lefthand panel. I then chose "Create DB Subnet Group" configuring the following:

* Name: DB-Subnet-Group
* Description: DB Subnet Group
* VPC: Lab VPC

I then went underneath the  availability zones, and selected US-East a & b. I also selected the 10.0.1.0 and the 10.0.3.0 subnets, and the created the group.

### Part 03 - Create an Amazon RDS DB Instance

Next, I created a database by navigating to the "Databases" in the left navigation panel, and then selecting "Create a database". Here I selected to use MySQL from the engine, and the "Dev/Test" template, as well as the Single-AZ DB instance deployment. From here I went configured the following:

Under Settings, configure:
* DB instance identifier: lab-db
* Master username: main
* Master password: lab-password
* Confirm password: lab-password

Under DB instance class, configure:
* Select  Burstable classes (includes t classes).
* Select db.t3.micro
* Under Storage, configure:
* Storage type: General Purpose (SSD)
* Allocated storage: 20

Under Connectivity, configure:
* Virtual Private Cloud (VPC): Lab VPC

Under Existing VPC security groups, from the dropdown list:
* Choose DB Security Group.
* Deselect default.

Under Monitoring expand Additional configuration.
* Uncheck Enable Enhanced monitoring.

Under Additional configuration, configure:
* Initial database name: lab
* Uncheck Enable automatic backups.
* Uncheck Enable encryption

I then selected "Create database", and then navigated to its link. I then copied the endpoint somewhere to use later in the lab.

### Part 04 - Interacting with the Database
I then connected to the web application for the lab. To do so I went to the "AWS details" in the top of the workbench. Here I copied and used the public address. Once here I selected "RDS", and entered my credential information from earlier. This then created a basic MySQL database for me, which I then populated with my own information.

![image](https://github.com/user-attachments/assets/834d57d5-7ee5-46e9-aa0d-6cf6af2c1461)

I submitted this as my deliverable before turning in the lab.



## Deliverables