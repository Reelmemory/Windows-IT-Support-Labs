# Implementation

1. Provisioned Ubuntu 24.04 LTS EC2 (t3.small, 20 GiB gp3) in eu-north-1. Configured SSH key authentication, inbound TCP 22 restricted to my IP and public TCP 80.
2. Connected from Windows PowerShell using SSH. Installed Apache, PHP 8.3, MySQL client and PHP extensions (mysql, curl, gd, intl, mbstring, xml, zip, bcmath). Verified Apache default page.
3. Provisioned private RDS MySQL 8.4 (db.t4g.micro, 20 GiB) in the same availability zone. Used AWS-managed EC2/RDS security group association for TCP 3306.
4. Created the prestashop schema and a dedicated application user restricted to the EC2 private IP; granted privileges only on that schema. Rotated the application password and tested login using the MySQL client with TLS required.
5. Downloaded the official PrestaShop 9.2.1 distribution locally, transferred the ZIP using SCP, extracted to /var/www/prestashop and assigned ownership to www-data for installation.
6. Created an Apache virtual host, enabled it, disabled the default site, enabled rewrite, checked syntax and restarted Apache.
7. Used an SSH local port forward (8080 to localhost:80) to access the installer without transmitting installation credentials over public HTTP. Configured the store and RDS connection; installed demo content.
8. Confirmed the installer directory was absent after installation. Updated the shop URL table to the public AWS DNS, cleared the production cache and verified the storefront in a browser.
9. Checked AWS billing: Free plan, $0 due, $1.21 month-to-date usage and $118.29 credits remaining on November 28, 2026. Monitor usage and remove resources when no longer needed.

## Reusable command examples
```bash
ssh -i KEY.pem ubuntu@EC2_PUBLIC_DNS
scp -i KEY.pem PACKAGE.zip ubuntu@EC2_PUBLIC_DNS:/tmp/
mysql -h RDS_ENDPOINT -u prestashop_user -p --ssl-mode=REQUIRED prestashop
sudo a2ensite prestashop.conf
sudo a2dissite 000-default.conf
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo -u www-data php /var/www/prestashop/bin/console cache:clear --env=prod
```

Replace placeholders with your own values. Application-level database TLS was not independently verified.
