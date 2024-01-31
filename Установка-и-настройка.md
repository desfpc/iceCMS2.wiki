[Home](https://github.com/desfpc/iceCMS2/wiki)

## Setup:
- Clone repository, set up your webserver to work with {repository foldder}/web
- cd to {repository foldder}
- modify ./settings/local.php for set up your server settings
- run: composer install (install composer first if needed)
- run: php cli.php migration-exec
- run: php cli.php make-symlinks
- view site in your browser (use webserver hosts settings url)

## Setup with docker:
- Clone repository
- cd to {repository foldder}
- run: docker compose up --build -d
- run project php-fpm container's terminal: docker compose exec -it php-fpm-icecms sh
- run in php-fpm container: composer install
- run in php-fpm container: php cli.php migration-exec
- run in php-fpm container: php cli.php make-symlinks
- view site in your browser http://localhost:8181

## Work with iceCMS2 client:
- cd to {repository foldder}
- run: php cli.php help

## Create `admin` user:
- Create user (http://localhost:8181/registration if you use Docker)
- Manualy edit database table `users` and set `role` to `admin`

## Tests:
- create test database, name set in ./settings/local.php
- Run in ./test folder PHPUnit tests