# Navigation
## Overview
AWS Identity and Access Management (IAM) is a web service that enables Amazon Web Services (AWS) customers to manage users and user permissions in AWS. With IAM, you can centrally manage users, security credentials such as access keys, and permissions that control which AWS resources users can access.

## Objectives
* Exploring pre-created IAM Users and Groups
* Inspecting IAM policies as applied to the pre-created groups
* Following a real-world scenario, adding users to groups with specific capabilities enabled
* Locating and using the IAM sign-in URL

Experimenting with the effects of policies on service access
## Completing the lab
### Part 01 - Familiarizing myself with user groups
To start this lab, I went into the AWS Cloud Foundations canvas, and selected the Introduction to AWS IAM from underneath Modules. Here I clicked "Start Lab", and waited for the status to come online. Once it came online, I connected to the console. Once in, I went to Services > IAM. Here I noticed three user were created for me, user-1, user-2, and user-3.

![{C1433CEE-2EC1-4F75-A985-C0AC71266A7A}](https://github.com/user-attachments/assets/c1fd77cf-a96e-45eb-91f0-818e9bafb381)

I then went to user-1's summary, noting that they do not have any groups or permissions assigned, but they do have a console password:

![{4D365967-28EB-4057-8BF1-FCF40BEE9D34}](https://github.com/user-attachments/assets/71208a91-f13c-4e4b-93ae-dfc28d8b3d38)

I then selected "User Groups", where I saw three groups have been created for me, EC2-Admin, EC2-Support, and S3-Support.

![{6B88E491-17B3-47AB-97F0-2DEFDA9C6E21}](https://github.com/user-attachments/assets/5576b64b-2977-46f1-82a4-9822f0b74262)

I clicked the EC2-Support group to go to its summary. From here I went to its permissions and noted that the group has a read only policy attached to it, I clicked the plus sign to show more information about the policy: 

![{2B7E4DA1-85AB-4848-B4B9-EE6C46E4800C}](https://github.com/user-attachments/assets/7d74e00b-457a-418f-af03-2337f1b40aa3)

I then went to the summary for the S3-Support user group, once again looking at the policy:

![{0478990E-2119-468B-9DA4-C761825AA10D}](https://github.com/user-attachments/assets/fce5ec40-7060-45ff-9cab-0cc8903d7424)

Finally, I looked at the EC2-Admin user group policies. This one was a bit different as it uses an inline policy rather than a managed policy:

![{73F3ADF9-8E86-4198-A4D1-678E3591BCAB}](https://github.com/user-attachments/assets/c37a54a1-eb36-47b5-a643-c815b506c230)

### Part 02 - Adding users to groups

For the remainder of the lab, I will use the following structure to add users to groups:

| User   | In Group    | Permissions                               |
|--------|-------------|-------------------------------------------|
| user-1 | S3-Support  | Read-Only access to Amazon S3             |
| user-2 | EC2-Support | Read-Only access to Amazon EC2            |
| user-3 | EC2-Admin   | View, Start and Stop Amazon EC2 instances |

To start, I will add user-1 to the S3-Support group. To do this I went to the S3-Support group summary, and then to the Users tab. Here I selected "Add user" and added user-1.

![{D8CE9062-7C48-4279-A4F5-8F52C0DA444B}](https://github.com/user-attachments/assets/c0998175-b84d-41bf-b422-aef929a22b9f)

I repeated this for EC2-Support for user-2, and EC2-Admin for user-3. 

## Deliverables