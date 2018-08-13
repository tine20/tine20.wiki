You can download the Tine20 source code using `git` and you'll require `composer` to be installed to install the dependencies:

```sh
git clone https://github.com/tine20/tine20.git
cd tine20/tine20
composer install --prefer-source --no-interaction
./vendor/bin/phing
```

After you build Tine2.0 to release code you must add the following to your *config.inc.php* file:

```php
  'buildtype' => 'RELEASE',
```

If you want to work in the webpack development environment again just change it to: 

```php
  'buildtype' => 'DEVELOPMENT',
```


