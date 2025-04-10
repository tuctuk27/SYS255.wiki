
1. MAKE SURE BLOG IS ON LAN!!!!
1. root, Ch@mpl@1n!22
1. https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-a-centos-7-server
1. nmtui works for blog01
1. 10.0.5.11/24, 10.0.5.2, 10.0.5.6, tucker.local
1. DNS Manager on ad-assessment - forward and reverse lookups zones
1. https://docs.google.com/document/d/1Yf4omb9Pmdcs3XWryZQOPSbHlOEanyYGunWBrC2tSd4/edit?tab=t.0#heading=h.ok7cnz9eve7y - disable remote sshd access
1. https://www.youtube.com/watch?v=RvYvNDCEjIw - make sure to install httpd

Perfect — since you're on CentOS (likely CentOS 7 or 8), and you already know how to join the AD domain and install the HTTP server, I’ll walk you through only the blog setup part. We’ll use WordPress, which is fast, reliable, and works great for assessments.

✅ Install WordPress on CentOS (after AD domain join & HTTP server install)
📦 1. Install PHP, MariaDB, and Dependencies
bash
Copy
Edit
sudo yum install epel-release -y
sudo yum install php php-mysqlnd php-fpm php-xml php-mbstring mariadb-server mariadb wget unzip -y
▶️ 2. Enable and Start Services
bash
Copy
Edit
sudo systemctl enable --now mariadb
sudo systemctl enable --now httpd
🛠️ 3. Secure MariaDB and Create WordPress DB
bash
Copy
Edit
sudo mysql_secure_installation
Then log in to MySQL:

bash
Copy
Edit
sudo mysql -u root -p
Create the database and user:

sql
Copy
Edit
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
🌐 4. Download and Configure WordPress
bash
Copy
Edit
cd /var/www/html
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xvzf latest.tar.gz
sudo cp -r wordpress/* .
sudo rm -rf wordpress latest.tar.gz
Set permissions:

bash
Copy
Edit
sudo chown -R apache:apache /var/www/html
sudo chmod -R 755 /var/www/html
📝 5. Configure Apache (if needed)
Edit /etc/httpd/conf/httpd.conf or create a new virtual host:

bash
Copy
Edit
sudo nano /etc/httpd/conf.d/wordpress.conf
Paste:

apache
Copy
Edit
<VirtualHost *:80>
    DocumentRoot /var/www/html
    ServerName blog01.corp.local

    <Directory /var/www/html>
        AllowOverride All
    </Directory>
</VirtualHost>
Enable .htaccess support:

bash
Copy
Edit
sudo sed -i 's/AllowOverride None/AllowOverride All/g' /etc/httpd/conf/httpd.conf
Restart Apache:

bash
Copy
Edit
sudo systemctl restart httpd
🌍 6. Finalize WordPress Setup
Go to http://blog01.corp.local in your browser.

Choose language

Enter database info:

DB name: wordpress

Username: wpuser

Password: StrongPassword123!

DB host: localhost

Set up site title, admin account (use your AD username for demonstration), etc.

🔑 Optional: Enable AD Logins (if desired)
Install the plugin “LDAP/Active Directory Login for Intranet” or “Active Directory Integration” from the WordPress dashboard.

Then:

Set domain: corp.local

Bind DN: administrator@corp.local

Use AD credentials to test login

Let me know if you want a version of this that’s fully copy-pasteable as a shell script or if you'd like to add AD login configuration with a plugin!