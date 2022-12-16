## VPC Setup
Spin up a new VPC with the following settings:
* Select `VPc and more`.
* Create a name, and pick a private IP range with a CIDR.
* Select 1 Availability Zone.
* Select 1 public and 1 private subnet.
* Click Create.

![image](https://user-images.githubusercontent.com/70776282/207925628-72602cf3-9985-490d-aedd-1c7fb130ce7d.png)

Once created, go to `NAT Gateways` on the left-hand menu, and click `Create NAT Gateway`.

* Name your NAT Gateway
* Attach it to your public subnet.
* Allocate an Elastic IP
* (Optional) Give it a Name tag with the name of the NG.

![image](https://user-images.githubusercontent.com/70776282/207926014-7f46c674-9f2d-4c44-b621-27916c76a968.png)

After the NG is made, go to `Route Tables` and select the private subnet's routing table.

Once there, select `Edit Routes` and add a new route that emulates the following, only instead of my NG ID, use your own:

![image](https://user-images.githubusercontent.com/70776282/207926905-baf50bcb-7971-48cd-b32d-d70ad05e7cab.png)


## EC2 Setup

**Security Group Setup:**

Create three new SG's, one for the private subnet, one for the apache server and one for the jumpbox.

See all of the rules created below:

![image](https://user-images.githubusercontent.com/70776282/207955603-46b53b08-29c5-4ffc-bd9d-2b21ed2fbb9a.png)


**Instance Setup:**

* Spin up three EC2 instances, all of which are AWS Linux with T2.Micros.
* Go into the Network settings and change them from the default VPC to a new VPC.
* Set two of the instances to the public subnet on the VPC, and one on the private subnet.
* Attach each instance to the associated security group.


Now, I'd name the machines to keep better track of which box is which:

![image](https://user-images.githubusercontent.com/70776282/207927112-81da2ff7-9ac6-49d0-8847-8e3b3766eb73.png)

`SSH` or use PutTY to get into the jumpbox, and then move the .pem key onto the jumpbox. Now, you should be able to access each box from the jumpbox but nowhere else. 

From here, log on to the Apache machine and install the following packages:

* `httpd`
* `mysql-server`
* `php php-mysql`

Make sure to start all of these and enable them after they install.

## SQL Installation

For the MySQL installation, follow this guide:

https://www.redhat.com/sysadmin/lamp-server

The essence of it is running `sudo mysql_secure_installation` and going through the menu.

Checking to see that the connection is working:

![image](https://user-images.githubusercontent.com/70776282/207955271-ab692405-deba-4958-b2cb-01d6c5a0d970.png)

## CloudWatch

Super easy to configure.

* Go to each instance and go to the `Actions` menu.
* Navigate to `Monitor and troubleshoot`
* Select `Manage detailed monitoring`


From there, go back to CloudWatch and create some alarms and a dashboard.

### CloudWatch Dashboard and Alarms

![image](https://user-images.githubusercontent.com/70776282/208173823-d4147ce7-0de8-4f09-b68b-d5710a73c7db.png)

![image](https://user-images.githubusercontent.com/70776282/208173880-219538e0-ac50-40b3-a4e0-ad72cd72a980.png)

![image](https://user-images.githubusercontent.com/70776282/208173917-967135d1-afec-4ef1-b8c1-76fc13d920a1.png)

![image](https://user-images.githubusercontent.com/70776282/208173950-3f0b3aec-8c88-4181-9b9f-a6c8c11c460b.png)


## CloudTrail

Monitoring and auditing for our AWS instance.

Create a new trail that monitors management and insight events. This will monitor things that get uploaded and moved around in the S3 bucket, as well as create .JSON files for event parsing. Here's an example of one that is from me uploading two files while also using KMS encryption:

![image](https://user-images.githubusercontent.com/70776282/208176044-d8c0cde8-8b3e-4cec-a54e-ee4724df0e61.png)


![image](https://user-images.githubusercontent.com/70776282/208176013-4c495547-1222-4400-accd-5f51f1683d52.png)
