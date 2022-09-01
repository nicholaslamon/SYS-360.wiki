# Accessing the Sandbox

Really simple, I know but the sandbox is all the way at the bottom of the modules page in the canvas course. Once there, click ``Start Lab`` and that will start booting up your connection to your AWS lab. Once open, select ``AWS`` and it will open up your AWS dashboard. From there, have fun!

![image](https://user-images.githubusercontent.com/70776282/188013781-a421d392-2ddc-4045-b4a4-ab6a67ebf2b6.png)


## Creating an EC2 Instance

Also super simple, just navigate to the Instances section of your AWS dashboard and in the top right, select ``Launch Instance``. From there, you can configure your instance however you would like. If you select the ``t2.micro`` cpu, it's free! and allows you to mess around with AWS at no cost.

![image](https://user-images.githubusercontent.com/70776282/188013833-7d2f95d7-5691-42a1-a696-487b2dd8efa0.png)


## Accessing the EC2 Instance via SSH (PuTTY)

Slightly more complex, but not hard. In the Sandbox, select the ``Details`` drop down, and then next to AWS, select ``Show``.

![image](https://user-images.githubusercontent.com/70776282/188013750-e322be2e-76f4-4219-ae3b-e5215ec69da9.png)

Once there, download the PPK for Windows. Then, in PuTTY, you have to make a few changes.

Change the ``Seconds between keepalives`` to ``30``, and then select the ``Session`` tab on the left and enter the public IPv4 address for your EC2 instance. This is found on your Instances page in the column that your instance is. Once done with that, navigate to the ``Connections`` tab, find the ``SSH`` subsection and expand it. Select ``Auth`` and click browse on the bottom. Find the PPK that you downloaded earlier and select it. Now launch the SSH connection, and when prompted for creds, type in ``ec2-user``. All set!

![image](https://user-images.githubusercontent.com/70776282/188014404-b5729a54-f17f-4c72-b301-c22d6ba2a148.png)
