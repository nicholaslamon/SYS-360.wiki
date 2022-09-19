## Useful Commands

**Filter & Query Running Instances for InstanceID**

`aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId]"`