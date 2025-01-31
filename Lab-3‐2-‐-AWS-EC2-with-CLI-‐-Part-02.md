# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Launch Instances from CLI

To start this lab I first had to ensure I had my session token updated as [noted in last lab](https://github.com/Isaiah-River/SYS-360/wiki/Lab-3%E2%80%901-%E2%80%90-AWS-with-CLI#part-02---configure-aws-cli). With this done I went into the web console to get the AMI ID for both Windows(ami-04f77c9cd94746b09) and Linux (ami-0c614dee691cbbf37) instances. I then ran the following commands to launch these two instances

```
# Launch a Windows instance
aws ec2 run-instances --image-id ami-04f77c9cd94746b09 --count 1 --instance-type t3.micro --key-name iriver-cc --security-groups IRiver-DefaultCC --region us-east-1

# Launch a Linux instance
aws ec2 run-instances --image-id ami-0c614dee691cbbf37 --count 1 --instance-type t2.micro --key-name iriver-cc --security-groups IRiver-DefaultCC --region us-east-1


# Show running instances information
aws ec2 describe-instances
```

### Part 02 - Query specific information on Instances from CLI

In this next part we worked with some options for the `aws ec2 describe-instances` command to start to familiarize ourselves with parsing for various information. To do this I ran the following commands:

```
# Pull only the instance ID of running instances
aws ec2 describe-instances --query 'instance-id' --filters "Name=instance-state-name,Values=running" --query 'Reservations[*].Instances[*].InstanceId'

# Only pull the Public IP address of running instances
aws ec2 describe-instances --query 'instance-id' --filters "Name=instance-state-name,Values=running" --query 'Reservations[*].Instances[*].PublicIpAddress'

# Only pull the public IP address of instances running Windows.
aws ec2 describe-instances --query 'instance-id' --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows" --query 'Reservations[*].Instances[*].PublicIpAddress'
```
