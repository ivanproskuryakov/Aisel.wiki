Add needed hosts for your hosts file
```
echo "127.0.0.1 aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 admin.aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 api.aisel.dev" | sudo tee -a /etc/hosts
```
then check with 
```
cat /etc/hosts
```

Next step is to add needed virtual hosts to apache hosts file, type
```
sudo nano /etc/apache2/sites-available/000-default.conf
```
and put the following in it
```
<VirtualHost *:80>
    ServerAdmin volgodark@gmail.com
    DocumentRoot "/var/www/Aisel/frontend/web/"
      ServerName aisel.dev
      <Directory /var/www/Aisel/frontend/web/>
                Options Indexes FollowSymLinks Includes ExecCGI
                AllowOverride All
                Order allow,deny
                Allow from all
      </Directory>
    ErrorLog /var/www/Aisel/aisel.error.log
    CustomLog /var/www/Aisel/aisel.access.log combined
</VirtualHost>
<VirtualHost *:80>
    ServerAdmin volgodark@gmail.com
    DocumentRoot "/var/www/Aisel/backend/web/"
        ServerName admin.aisel.dev
        <Directory /var/www/Aisel/backend/web/>
                Options Indexes FollowSymLinks Includes ExecCGI
                AllowOverride All
                Order allow,deny
                Allow from all
        </Directory>
</VirtualHost>
<VirtualHost *:80>
    ServerAdmin volgodark@gmail.com
    DocumentRoot "/var/www/Aisel/web/"
        ServerName api.aisel.dev
        <Directory /var/www/Aisel/web/>
                Options Indexes FollowSymLinks Includes ExecCGI
                AllowOverride All
                Order allow,deny
                Allow from all
        </Directory>
</VirtualHost>
```

Give permissions to "/var/www/" with
```
chmod 777 /var/www/
```

Move to "/var/www/" with
```
cd /var/www/
```

and clone repo with git clone
```
git clone git@github.com:ivanproskuryakov/Aisel.git
```
In case if you would have problem with accessing gitgub, follow this manual it is easy:<br/>
https://help.github.com/articles/generating-ssh-keys/#platform-linux


cd to Aisel and run "composer install"
```
cd Aisel
composer install
```

Finish installation with
```
php app/console aisel:install
```

Do not forget to give permissions to following directories
```
sudo chmod -R 777 app/cache/
sudo chmod -R 777 app/var/
sudo chmod -R 777 app/logs/
sudo chmod -R 777 web/media/
```
<img src="http://aisel.co/images/wiki/installation_aisel/installation-1.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-2.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-3.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-4.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-5.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-6.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-7.png"><br/>
<img src="http://aisel.co/images/wiki/installation_aisel/installation-8.png"><br/>
