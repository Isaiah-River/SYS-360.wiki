# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Creating an instance](#part-01---creating-an-instance)
    * [Part 02 - Connecting to my instance](#part-02---connecting-to-my-instance)
    * [Part 03 - Cleaning up my instance](#part-03---cleaning-up-my-instance)
* [Deliverables](#deliverables)

## Overview
In this [lab](), 

## Objectives
## Completing the lab
### Part 01 - Creating an instance
To start this lab I loaded up the AWS canvas module. From here, I loaded up the AWS Academy Learner Lab, and clicked start lab. I then waited for the terminal loaded. Once it did, I clicked the AWS icon to pull up the AWS console. Once in the dashboard I went to the EC2's and clicked "launch instance", I made sure that I was launching a Amazon Linux 2 Amazon Machine Image (AMI).

![{D5714078-D1A9-450B-9322-53A72D64406A}](https://github.com/user-attachments/assets/4b5d4b2a-7707-41e5-a729-d4a1de4284b7)

From underneath "Instance Type" I made sure I selected the t2.micro for my hardware specs:

![{D6D8E354-6FD7-43EF-A0AF-E104002948A5}](https://github.com/user-attachments/assets/43922171-d96f-45f1-90c7-8bbac59f790c)

For my key, I generated a new key .pem key. I left the rest of the settings on default and launched my instance. After the instance was up, I went to my running instances, and then clicked the instance ID to pull up the summary for the instance. Here I took a look at my security groups for the instance, and saw that the wizard created a default security group for me:

![{79A3AE8B-3309-40AE-AF15-2717913D5581}](https://github.com/user-attachments/assets/155fe30f-58d5-4d2b-90b0-87f2c8c17b57)

I changed this group to the one I created last class by going to Actions > Security > Change Security Groups. 

![{27618915-65D6-480D-A788-FFB1813B6945}](https://github.com/user-attachments/assets/1f348927-b017-4606-bb12-6bd4c7e7b5b3)

I changed from the default security group, and saved my configuration, going back to my instances. Here I took a screenshot of my instance running for my first deliverable:

![{4937F4D1-7986-4608-AA18-F4D36E28443B}](https://github.com/user-attachments/assets/5d34fdd0-0af4-46bf-a4c9-b26724aa513c)

### Part 02 - Connecting to my instance

Using my key, I ran the `ssh -i Lab2-1.pem ec2-user@http://ec2-54-235-23-21.compute-1.amazonaws.com` command from a command prompt within my downloads to remotely connect to my instance. I took a screenshot of this for my second deliverable:

![{A74FA8A2-BC50-4F9A-93BF-210246750EC7}](https://github.com/user-attachments/assets/32cf941a-cf34-43a1-92e8-5f7a75b4f7ac)

### Part 03 - Cleaning up my instance

To finish this lab I simply went to my instances, and had to terminate my instance by right clicking my instance and selecting terminate instance:

![{AC9D9BDD-5142-46DC-BD5F-007C09D467FB}](https://github.com/user-attachments/assets/61effc6f-ee5c-4581-8ba6-0888e333c2e6)

After confirming, my instance began shutting down before terminating. After it had finished terminating I took a screenshot of its status for my third deliverable:

![{44354907-889A-4B21-9AFB-01383D592D07}](https://github.com/user-attachments/assets/e2a97e74-5d2f-497b-889f-78b706877d93)


## Deliverables