## 1. Build development version from source

You can download the Tine20 source code using **git**, see example below. If you are looking for a particular release, choose `git clone --depth 1 --branch 2021.12.1 https://github.com/tine20/tine20.git`. Also you'll require dependencies: Run **composer** (from `tine20/`). To build the JavaScript files (GUI) you need the **submodules** for the icon-set (if you use git, see example below, from _base dir_) and **npm** (see [Development-Setup](https://github.com/tine20/tine20/wiki/EN%3ADevelopment-Setup)); build is done by **phing**.

```sh
git clone https://github.com/tine20/tine20.git
cd Tine-2.0-Open-Source-Groupware-and-CRM
git submodule update --init
cd tine20
composer install --prefer-source --no-interaction
./vendor/bin/phing
```

Please consider also both steps below!

## 2. Update database if necessary

If your previously installed or checked out release was below recent version, you most likely need to adjust the Database (aka update). Running update if not necessary is harmless (nothing happens).

In **tine20/** run `php setup.php --update`. 

## 3. Work with the install

After you build Tine2.0 to release code or *to work with cli only (no web-gui)* you must add the following to your *config.inc.php* file:

```php
  'buildtype' => 'RELEASE',
```

If you want to work in the webpack development environment again just change it to (for webpack see [Development-Setup](https://github.com/tine20/tine20/wiki/EN%3ADevelopment-Setup)): 

```php
  'buildtype' => 'DEVELOPMENT',
```


