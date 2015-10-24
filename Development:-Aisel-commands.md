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

**Testing Frontend with Protractor** - http://angular.github.io/protractor/#/
```
protractor frontend/protractor/conf.js
protractor backend/protractor/conf.js
```

**PHPUnit**<br/> - https://phpunit.de/
```
bin/phpunit -c app src/
```

**PHPSpec**<br/> - http://phpspec.net/
```
bin/phpspec run
```