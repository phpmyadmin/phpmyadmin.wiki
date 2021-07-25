# How to use xhprof to send samples to the phpMyAdmin team

## Install the `xhprof` extension using pecl

```sh
pecl update-channels
pecl install xhprof
```

## Install the `xhprof` extension using apt

(You may need to add the DEB sury repo: https://gist.github.com/janus57/37b079a383dd0507149bd94fd35053d1)

```sh
apt install php-xhprof
# More specific
apt install php8.0-xhprof
```

## Detect where ini files are loaded

Run `php --ini` and it will say `Scan for additional .ini files in`

Example:
```sh
php --ini
Configuration File (php.ini) Path: /etc/php/7.4/cli
Loaded Configuration File:         /etc/php/7.4/cli/php.ini
Scan for additional .ini files in: /etc/php/7.4/cli/conf.d
```

## Activate the extension

Run `echo 'extension=xhprof.so' > /etc/php/7.4/cli/conf.d/docker-php-ext-xhprof.ini` to activate the extension.
Note: `/etc/php/7.4/cli/conf.d` is the path given by `php --ini`

## Restart your web-server

No phpMyAdmin is not an app that "runs".
That said you need to restart your php-fpm worker pool or your apache2 webserver.
It will read the new extension file config and load it.

Examples:
- `service apache2 restart`
- `docker restart phpfpm74` (where `phpfpm74` is the container name)
- `service php7.2-fpm restart`
- `/etc/init.d/php7.2-fpm restart`


## Patch your `index.php` file

### Add this to the start of the file after `declare(strict_types=1);`

```php
xhprof_enable(XHPROF_FLAGS_CPU | XHPROF_FLAGS_MEMORY);
```

### Add this at the file end

```php

$xhprofData = xhprof_disable();
$buildXhprofs = __DIR__ . '/build/profiles/';
if (! is_dir($buildXhprofs)) {
    mkdir($buildXhprofs, 0777, true);
}

$xhprofData = serialize($xhprofData);
// Set this to another value if you profile only one host
$serverHost = str_replace('.', '_', $_SERVER['HTTP_HOST']);

$url = str_replace('/', '|', rawurldecode($route));
file_put_contents(
    $buildXhprofs . uniqid() . '.pma_--' . $serverHost . '-' . $url . '--_capture.xhprof',
    $xhprofData
);
```

### Send us the profiles

*They normally contain no private data* (only the queries could be in the files)

They are in `{phpMyAdmin}/build/profiles/`