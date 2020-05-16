**# Making sure CentOS is up-to-date**

sudo yum update -y

**# How to install Apache**

sudo yum install httpd httpd-tools -y
When the installation completes, start and enable the http daemon with the commands:

sudo systemctl start httpd
sudo systemctl enable httpd

**# How to alter the firewall rules**

Enable Firewalld
systemctl enable firewalld

Start Firewalld
systemctl start firewalld

Check the Status of Firewalld
systemctl status firewalld

To allow traffic in on port 80, su to the root user and issue the command:

firewall-cmd --permanent --zone=public --add-service=http

_You might want to also allow HTTPS traffic in on port 443 with the command:_

firewall-cmd --permanent --zone=public --add-service=https

Reload the firewall with the command:

systemctl reload firewalld

Let's create a sample page to make sure the server is working. To do this, issue the command:

`echo <h2>"Welcome to <a href="https://github.com/ZunchenkoD/CentOS/wiki/" target=blank>install a full LAMP stack on CentOS 8</a></h2>" > /var/www/html/index.html`

**# How to install the database**

Now it's time to install the database. I'm going to opt for MariaDB. To install this database, issue the command:

sudo yum install mariadb-server mariadb -y
After that installation completes, start and enable the database with the commands:

sudo systemctl start mariadb
sudo systemctl enable mariadb
Now we need to secure the database installation with an admin user password. To do that, issue the command:

sudo mysql_secure_installation
You will be prompted to type the current admin user password. Since there is none, just hit Enter. Next type and verify a new admin user password. After you've set the password, you'll answer Y to the following questions:

* Remove anonymous users?

* Disallow root login remotely?

* Remove test database and access to it?

* Reload privilege tables now?

**# How to install PHP**

To install PHP and a few necessary modules, issue the command:

sudo yum install php php-fpm php-mysqlnd php-opcache php-gd php-xml php-mbstring -y
When that installation completes, start and enable PHP with the commands:

sudo systemctl start php-fpm
sudo systemctl enable php-fpm
Congratulations, you now have a fully-functioning LAMP server, with CentOS 8 as its foundation. You can now start developing web sites and web applications that depend on these tools. 