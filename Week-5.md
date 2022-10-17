# LAMP Server

In this lab, we setup a LAMP stack to run a WP server via an EC2 instance. LAMP stands for Linux, Apache, MySQL, and PHP, which all contribute to running a web-based application.

The begin, it was just downloading the necessary packages via `yum` to run the services we want:

1. `sudo yum update -y`
1. `sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2`
1. `sudo yum install -y httpd mariadb-server`

Once done with those, start up the `httpd` daemon and enable it so it can run even on restart via `systemctl`.