## Docker Compose PHP

![](https://github.com/rhamdeew/docker-compose-php/workflows/Docker%20Image%20CI/badge.svg)

[EN](README.md)

### Поддерживаемые версии PHP

- PHP-FPM 8.6.0
- PHP-FPM 8.5.12
- PHP-FPM 8.4.27
- PHP-FPM 8.3.36
- PHP-FPM 8.2.35
- PHP-FPM 8.1.34
- PHP-FPM 8.0.30
- PHP-FPM 7.4.33
- Apache 2 + PHP 8.4.27
- Apache 2 + PHP 8.1.34
- Apache 2 + PHP 7.4.33

Контейнеры с PHP 7.1 и PHP 5.6 больше не поддерживаются.

### ⚠️ Уязвимости CVE-2026-109618 и CVE-2026-109619 (21 октября 2026)

21 октября 2026 года PHP [исправил две критические уязвимости](https://www.php.net/archive/2026.php#2026-10-21-5) (CVSS v4.0 9.2). Они позволяют **удалённо выполнить код без аутентификации**. Уязвимы все установки PHP, которые обслуживают веб-запросы: PHP-FPM, Apache mod_php, php-cgi и другие. Наибольший риск у mod_php.

- [CVE-2026-109618](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w): RCE через повреждение памяти при нехватке памяти (OOM)
- [CVE-2026-109619](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp): RCE через устаревшее глобальное состояние между запросами

**Исправлено** в этом репозитории (пересоберите контейнеры командой `make upb`):

- PHP-FPM 8.5.12, 8.4.27, 8.3.36, 8.2.35
- Apache 2 + PHP 8.4.27

**Исправлено официальными бэкпортами.** Эти ветки больше не поддерживаются, исправленных релизов для них нет. Их образы пересобраны из исходников с минимальными бэкпортами, которые команда безопасности PHP выпустила для 7.4, 8.0 и 8.1 (пересоберите контейнеры командой `make upb`):

- PHP-FPM 8.1.34, 8.0.30, 7.4.33
- Apache 2 + PHP 8.1.34, 7.4.33

Бэкпорты исправляют только эти две уязвимости. Другие уязвимости, найденные после окончания поддержки этих веток, не исправлены, поэтому запланируйте переход на PHP 8.3 или новее.

**Удалено.** Для Apache 2 + PHP 5.6.40 нет ни исправления, ни бэкпорта, поэтому эта версия больше не поддерживается. Если она у вас ещё работает, обновитесь или хотя бы примените меры из [официального бюллетеня](https://www.php.net/archive/2026.php#2026-10-21-5). Они снижают риск, но не устраняют его.

Для использования старых версий PHP вы можете ознакомиться с [docker-compose-php v. 0.1.9](https://github.com/rhamdeew/docker-compose-php/tree/v0.1.9)

### Скринкаст на YouTube

Разворачиваем Wordpress

[![](http://img.youtube.com/vi/_1DKwP7YuTY/0.jpg)](http://www.youtube.com/watch?v=_1DKwP7YuTY "")

### Первый локальный запуск:

#### Рекомендуемый подход: Использование manage.py (автоматическая настройка)

Проект теперь включает управляющий скрипт (`manage.py`), который автоматизирует весь процесс настройки:

```
# Инициализация конфигурации по умолчанию
python manage.py init

# Генерация всех конфигураций (docker-compose.yml, nginx конфиги, директории проектов, SSL сертификаты)
python manage.py generate

# Запуск контейнеров
make up
```

Скрипт `manage.py` выполнит:
- Создание `config.yml` с конфигурацией ваших хостов
- Генерацию `docker-compose.yml` с необходимыми версиями PHP
- Создание файлов конфигурации Nginx для каждого хоста
- Настройку SSL сертификатов для HTTPS хостов
- Создание директорий проектов с тестовыми файлами `index.php`
- Автоматическую обработку всех конфигураций

#### Опционально: Ручная настройка

Если вы предпочитаете ручную конфигурацию, вы можете использовать традиционный подход:

##### 1. Отредактируйте /etc/hosts

```
sudo vim /etc/hosts
```

и добавьте

```
127.0.0.1    site.test
```

##### 2. Скопируйте конфиги и запустите контейнеры

```
cp mysql.env.example mysql.env
cp docker/nginx/config/templates/site.test.conf-php-86 docker/nginx/config/site.test.conf
mkdir -p projects/site.test
echo '<?php echo phpversion();' > projects/site.test/index.php
make up
```

<details>
  <summary>Пример использования других версий PHP</summary>


  ```
cp mysql.env.example mysql.env
#отредактируйте mysql.env

#вы можете выбрать шаблон с конкретной версией php
cp templates/docker-compose-php-81.yml docker-compose.yml


#и скопировать конкретный конфиг для Nginx + PHP-FPM
cp docker/nginx/config/templates/site.test.conf-php-81 docker/nginx/config/site.test.conf

#или скопировать конфиги для Nginx + Apache PHP
cp templates/docker-compose-apache-php-84.yml docker-compose.yml
cp docker/nginx/config/templates/site.test.conf-apache-php-84 docker/nginx/config/site.test.conf
cp docker/apache-php-84/config/templates/site.test.conf docker/apache-php-84/config/sites-enabled/site.test.conf


mkdir -p projects/site.test
echo '<?php echo phpversion();' > projects/site.test/index.php

make up
  ```

</details>

##### 3. Проверьте запущенные сервисы

http://localhost:8025 - mailpit (super:demo)

http://localhost:8080 - adminer (super:demo)

http://site.test - тестовый сайт

#### Возможности управляющего скрипта

Скрипт `manage.py` предоставляет дополнительную функциональность для управления вашей средой разработки:

```
# Просмотр доступных команд
python manage.py help

# Инициализация файла конфигурации
python manage.py init

# Генерация/обновление всех конфигураций
python manage.py generate
```

Основные возможности:
- **Поддержка нескольких хостов**: Конфигурация нескольких доменов с разными версиями PHP
- **Генерация SSL сертификатов**: Автоматическое создание самоподписанных сертификатов
- **Настройка директорий проектов**: Создание директорий и тестовых файлов автоматически
- **Поддержка Apache/Nginx**: Обработка конфигураций как PHP-FPM, так и Apache mod_php
- **Поддержка HTTPS/HTTP**: Конфигурация как HTTP, так и HTTPS виртуальных хостов
- **Алиасы и редиректы**: Поддержка доменных алиасов и www редиректов
- **Режим сокетов**: Опциональное взаимодействие Nginx и PHP-FPM через Unix-сокеты для снижения задержки

Конфигурация обрабатывается через файл `config.yml`, который определяет хосты, версии PHP, настройки SSL и доменные алиасы.

#### Режим сокетов (оптимизация для production)

По умолчанию Nginx общается с PHP-FPM через TCP (`php-84:9000`). Для production-окружений на одном хосте можно переключиться на Unix-сокеты, чтобы снизить задержку:

```yaml
settings:
  socket_mode: true

site.test:
  main_host: site.test
  php_version: php-84
  https: false
```

При `socket_mode: true` команда `python manage.py generate` выполнит:
- Обновление `www.conf` каждого PHP-FPM — `listen = /var/run/php-fpm/php-84.sock` (и т.д.)
- Добавление общего Docker-тома `sockets` в `docker-compose.yml`, примонтированного как в Nginx, так и в PHP-FPM контейнеры
- Генерацию конфигов Nginx с `fastcgi_pass unix:/var/run/php-fpm/php-84.sock`

Для возврата к TCP-режиму установите `socket_mode: false` и снова запустите `python manage.py generate`.

При ручной настройке без `manage.py` шаблоны Nginx для socket-режима доступны в `docker/nginx/config/templates/` с суффиксом `-socket` (например, `site.test.conf-php-84-socket`).

------

### Управление

Для удобства управления все основные команды внесены в Makefile. Для просмотра доступных команд выполните cat Makefile.

#### Запуск:

```
#вызывает docker-compose up -d
make up
```


#### Остановка

```
#вызывает docker-compose stop
make stop
```


#### Просмотр статуса запущеных контейнеров

```
#вызывает docker-compose ps
make ps
```


#### Просмотр логов контейнера

```
#вызывает docker-compose logs -tail=100 -f (php-82|db|mailpit|nginx)
make logs name=php-82
```

*Хост базы данных - db*

### Тонкая настройка


#### Смена логина/пароля super:demo

Открываем `docker/nginx/.htpasswd` и заменяем его содержимое


#### Права на файлы как у хостового юзера

В терминале командой id получаем цифровой идентификатор своего юзера и группы.
Затем раскомменчиваем строчку

```
#RUN usermod -u 1050 www-data && groupmod -g 1050 www-data
```

В `docker/php-82/build/Dockerfile` и заменяем там 1050 на свои идентификаторы.
Запускаем все с ребилдом

```
#вызывает docker-compose up -d --build
make upb
```


#### Настройки php.ini

Открываем `docker/php-82/config/php.ini`
Или же редактируем настройки php-fpm - www.conf


#### Переключение версии php

Раскомменчиваем в `docker-compose.yml` блок с контейнером необходимой версии php.

В конфиге Nginx для сайта закомменчиваем старый апстрим и раскомменчиваем новый.

```
#вызывает docker-compose stop && docker-compose up -d --build
make st upb
```

В случае с Apache в конфиге Nginx необходимо закомментировать весь блок для PHP-FPM и раскомментировать тот что ниже для Apache.
Также не забыть подправить конфиги Apache.


#### Добавление нового хоста

Достаточно скопировать шаблон конфига `docker/nginx/config/templates/site.test.conf` и немного его подправить.

В случае с использованием контейнера с apache необходимо также поправить конфиг `docker/apache-php-<version>/config/sites-enabled/site.test.conf`

Есть примеры конфигов Nginx в `docker/nginx/config/disabled/`

#### Подключение к базе данных из консоли

```
make php
mysql -uroot -hdb -pMYSQL_ROOT_PASSWORD
```

Пример с импортом SQL-дампа:

```
make php
mysql -uroot -hdb -pMYSQL_ROOT_PASSWORD
> create database test;

mysql -uroot -hdb -pMYSQL_ROOT_PASSWORD test < dump.sql
```

#### Подключение к базе данных через MyCLI

```
#вызывает docker-compose -f docker-compose.mycli.yml run --rm mycli /bin/ash -c "mycli -uroot -hdb -p\$$MYSQL_ROOT_PASSWORD" || true
make mycli
```


#### Запускать php-скрипты из консоли

```
#вызывает docker-compose exec $(name) /bin/sh || true
make exec name=php-82
```


#### Рутовый доступ к БД

Пароль прописан в параметре MYSQL_ROOT_PASSWORD в mysql.env


#### Смена реквизитов доступа к БД

Меняется в файле mysql.env


#### Пример запуска фоновых задач по Cron

```
* * * * *    /usr/local/bin/docker-compose -f /srv/www/docker-compose-php/docker-compose.yml exec php-82 /srv/projects/site.test/yii api/send
```

#### Acme.sh

```
#docker-compose -f docker-compose.acme.yml run --rm acme acme.sh --issue -d `echo $(d) | sed 's/,/ \-d /g'` -w /acme-challenge
make ssl d="site.ru,www.site.ru"
```

SSL-сертификаты сохраняются в директорию `docker/nginx/ssl`. Чтобы все заработало нужно раскомментировать
строчки в конфиге `docker-compose.yml`

```
      # - ./docker/nginx/ssl:/etc/nginx/ssl:ro
```

А также раскомментировать строчку

```
      # -"443:443"
```

*crontab*

```
00 3 * * * /usr/local/bin/docker-compose -f /srv/www/docker-compose-php/docker-compose.acme.yml run --rm acme acme.sh --cron
02 3 * * * /usr/local/bin/docker-compose -f /srv/www/docker-compose-php/docker-compose.yml exec -T nginx nginx -t -q && /usr/local/bin/docker-compose -f /srv/www/docker-compose-php/docker-compose.yml restart nginx
```

Если нужно запустить `acme.sh` для каких-то других целей это можно сделать данной командой:

```
make acme
```

#### Node.js

```
#docker-compose -f docker-compose.node.yml run --rm node /bin/ash || true
make node
```

#### MySQL Tuner

```
#docker-compose -f docker-compose.mysqltuner.yml run --rm mysqltuner /bin/ash -c "/opt/mysqltuner --user root --host db --pass \$$MYSQL_ROOT_PASSWORD --forcemem $(mem)" || true
make mysqltuner mem=4096
```
