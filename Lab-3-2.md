## Useful Commands for filtering and querying EC2 instances.

**Filter & Query Running Instances for InstanceID**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId]"`

**Filter & Query Running Instances for InstanceID and Public IP**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId,PublicIpAddress]"`

**Filter Running Instances for Windows Instances**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows"`