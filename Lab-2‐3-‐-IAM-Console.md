# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Familiarizing myself with user groups](#part-01---familiarizing-myself-with-user-groups)
    * [Part 02 - Adding users to groups](#part-02---adding-users-to-groups)
    * [Part 03 - Testing user permissions](#part-03---testing-user-permissions)
* [Deliverables](#deliverables)

## Overview
In this [lab](), I worked with AWS Identity and Access Management (IAM), a web service that enables Amazon Web Services (AWS) customers to manage users and user permissions in AWS. With IAM, you can centrally manage users, security credentials such as access keys, and permissions that control which AWS resources users can access.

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

I repeated this for EC2-Support for user-2, and EC2-Admin for user-3. Each of the user groups now has one user:

![{EE043ABB-0052-41E0-8674-5CA2E09BF153}](https://github.com/user-attachments/assets/5e1499e5-439c-4942-b5a0-1737f187ea6f)


### Part 03 - Testing user permissions

I then went to the dashboard, and copied the sign in for IAM users link. I then opened an incognito tab and signed into user-1. I then went into S3 > Buckets, and found that I was able to access the bucket there. I took a screenshot of this for my first deliverable:

![{53147BC1-A941-4712-8223-2980BFF04B5A}](https://github.com/user-attachments/assets/d28b62e1-b5f4-40b1-bd39-14bb4a1b13c2)

I then tried to access my EC2 instances, which showed I did not have permissions to view them:

![{FF9C6D40-3005-417D-90F9-493706FB16D6}](https://github.com/user-attachments/assets/9d347dff-2f79-42fd-93ea-d5ecf6743016)

I then signed out, and logged into user-2, once again going to my EC2 instances. I took a screenshot of them for my second deliverable:

![{FA31EA57-6DA9-4DB6-92E4-A6A7750228F9}](https://github.com/user-attachments/assets/7eb8986e-54c3-47fd-bccd-951d7ab05d28)

I then tried to stop an instance, which failed as I do not have permissions to do so:

![{E1D1EC3C-89B3-4D3D-A85C-6E3FCFB1E3EC}](https://github.com/user-attachments/assets/ca626e3c-e3df-42fc-ada6-244aff41ee08)

I then checked if user-2 could access Amazon S3, which I did not have permissions to view:

![{59D70F1C-2AEA-48DE-A233-BBA6AE0FB0F3}](https://github.com/user-attachments/assets/b23ce857-a053-4229-80e6-5e47748272a9)

I then signed out and into user-3. Since this account has further permissions, I went into my EC2-instances, and stopped the LabHost instance. I took a screenshot of this stopped instance for my third deliverable:

![{159DE507-4A77-41F9-B73E-0D8FD81D8607}](https://github.com/user-attachments/assets/08720bb4-3d02-4131-bc4f-b33b97a7bc8e)

After this I submitted my lab, and clicked "end lab":

![{BD5FF797-4FF1-43D3-9714-595BAF221CF4}](https://github.com/user-attachments/assets/17d969b5-07b3-4447-ac03-80fd74d6041a)




## Deliverables