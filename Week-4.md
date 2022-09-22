## Copying/Downloading Objects from S3

`aws s3 cp [source] [destination]`

![image](https://user-images.githubusercontent.com/70776282/191844869-cb1caa6d-09a5-4c70-9ab2-ee12bb919494.png)


If the object is encrypted with a client key, use the following options:

`--sse-c --sse-c-key [key]`

## EBS Volume Creation and Usage

Elastic Block Storage (EBS) is a way to attach persistent storage to an EC2 instance. Doing so allows you to terminate instances and then relaunch them at a later date with the same configuration. In the lab this week, I created a volume, attached it to an instance, and then created and used a snapshot of that volume.

### Some Useful Commands for EBS on the EC2 Instance

* `df -h` <- Displays available storage on the instance.
* `sudo mkfs -t ext3 /dev/sdf/` <- Create an ext3 file system on the new volume.
* `sudo mkdir /mnt/data-store` <- Create a directory for mounting the new storage volume.
* `sudo mount /dev/sdf /mnt/data-store`  <- Mount the new volume.
* `echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab` <- To configure the Linux instance to mount this volume whenever the instance is started, you will need to add a line to /etc/fstab.

![image](https://user-images.githubusercontent.com/70776282/191848548-c38784d4-9b9c-4674-a7f7-989e16d09323.png)
