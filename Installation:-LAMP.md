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

4. Install git
```
sudo apt-get install git
```

5. Install php extensions
```
sudo apt-get install php5-curl php5-intl
```

6. Install composer
```
php -r "readfile('https://getcomposer.org/installer');" | php
```

------------
5. Add hosts to hosts file
```
echo "127.0.0.1 aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 admin.aisel.dev" | sudo tee -a /etc/hosts
echo "127.0.0.1 api.aisel.dev" | sudo tee -a /etc/hosts
```
