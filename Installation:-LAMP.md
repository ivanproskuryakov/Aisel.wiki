This article explains how to prepare development on your machine, nowadays Ubuntu/Mac is the best choice for web-development, so the explanation will be based on Ubuntu.

1. First of all launch terminal, it is the main and most important tool for us
<img src="http://aisel.co/images/wiki/installation_lamp/lamp-installation-1.png"><br/>

2. Update your system:
```
sudo apt-get update && sudo apt-get upgrade
```
<img src="http://aisel.co/images/wiki/installation_lamp/lamp-installation-2.png"><br/>
<img src="http://aisel.co/images/wiki/installation_lamp/lamp-installation-3.png"><br/>

3. Install LAMP server using tasksell:
```
sudo apt-get install tasksel
sudo tasksel install lamp-server
```
<img src="http://aisel.co/images/wiki/installation_lamp/lamp-installation-4.png"><br/>

4. Mongodb
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu precise/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo service mongod start
```

5. Install git
```
sudo apt-get install git
```

6. Install php extensions
```
sudo apt-get install php5-curl php5-intl php5-mongo
```

7. Install composer globally
```
php -r "readfile('https://getcomposer.org/installer');" | php
sudo mv composer.phar /usr/local/bin/composer
```