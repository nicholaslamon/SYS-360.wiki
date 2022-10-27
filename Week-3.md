# AWS CLI Tools

## Useful Commands for filtering and querying EC2 instances.

**Filter & Query Running Instances for InstanceID**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId]"`

![image](https://user-images.githubusercontent.com/70776282/191844978-21c3ae8b-3541-4161-adf0-f986f4b08c88.png)


**Filter & Query Running Instances for InstanceID and Public IP**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId,PublicIpAddress]"`

![image](https://user-images.githubusercontent.com/70776282/191845045-8d07e2f2-ab52-48f6-a403-fcf3fe83805d.png)

**Filter Running Instances for Windows Instances**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows"`

![image](https://user-images.githubusercontent.com/70776282/191845104-fa66f4c9-d79d-4336-906a-ab78ec7c9ff8.png)
