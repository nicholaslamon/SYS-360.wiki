# TLS and Encryption
This week, we learned about using TLS and various methods of encrypted data on a LAMP stack, which we developed a few weeks prior.

## TLS with LAMP
This first lab we did this week was setting up TLS on our LAMP stack using a self-signed cert.

To get started, download the TLS Support module with yum by using `sudo yum install -y mod_ssl`. This also creates a file at `/etc/httpd/conf.d` called `ssl.conf`. This is a file that contains _directives_ that tell your Apache server where to look for encryption keys and certs, what TLS protocols it allows, and the encryption ciphers to accept.

It also loads a script that allows you to quickly create a self-signed X.509 cert and private key. This script is helpful because it allows you to test your configuration and insure that Apache is correctly setup to utilize TLS.

To run said script, navigate to `/etc/pki/tls/certs` and run `sudo ./make-dummy-cert localhost.crt`. This runs the script and generates the `localhost.crt` cert file. This filename is the default set in the `ssl.conf` file mentioned earlier, under the `SSLCertificateFile` directive.

Go in to `/etc/httpd/conf.d/ssl.conf` and comment out the following directive: `SSLCertificateKeyFile /etc/pki/tls/private/localhost.key`. If you don't do that, Apache will fail to start because the cert we created with the script contains the private key as well. Restart the `httpd` daemon, and once restarted, the Stack should now support HTTPS.