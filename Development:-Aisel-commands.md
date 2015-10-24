**Install all demo data** (check [http://ecommerce.aisel.co/](http://ecommerce.aisel.co/))
```
php app/console doctrine:mongodb:fixtures:load
```

**Install(Reinstall) Aisel** (installs frontend dependencies with Bower & loads demo data)
```
php app/console aisel:install
```

**Generate sitemap.xml**
```
php app/console aisel:sitemap:generate  
```

**Create needed directories and files**
```
php app/console aisel:install:files 
```

**Testing Frontend with Protractor**
```
protractor frontend/protractor/conf.js
protractor backend/protractor/conf.js
```

**PHPUnit**<br/>
```
bin/phpunit -c app src/
```

**PHPSpec**<br/>
```
bin/phpspec run
```