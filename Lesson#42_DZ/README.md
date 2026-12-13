# Занятие 07.12.2026 "42 - Протоколы WEB, Nginx, Динамический веб"

 Развертывание веб приложения

### Цель:

Получить практические навыки в настройке инфраструктуры с помощью манифестов и конфигураций;
Отточить навыки использования ansible/vagrant/docker;

### Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


## Что нужно сделать?

Варианты стенда:

    nginx + php-fpm (laravel/wordpress) + python (flask/django) + js(react/angular);
    nginx + java (tomcat/jetty/netty) + go + ruby;
    можно свои комбинации.


Реализации на выбор:

    на хостовой системе через конфиги в /etc;
    деплой через docker-compose.


# Решение

Лабораторная работа выполнена двумя способами:

1. деплой контейнерами через docker-compose. Репозиторий данного варианта выложен по ссылке:

https://github.com/kosogoroff/dynamicweb_lab.git

2. на хостовой ВМ в системе отдельными пакетами через конфиги в /etc. Репозиторий данного варианта выложен по ссылке:

https://github.com/kosogoroff/dynamicweb_lab2.git


## 1. Установка Docker контейнерами по методичке

#### 1.1 Структура проекта и перечень файлов

Полная структура проекта приведена ниже:

```
[admin_insta11@mv334 dynamicweb_lab]$ tree -a
.
├── project
│   ├── docker-compose.yml
│   ├── .env
│   ├── nginx-conf
│   │   └── nginx.conf
│   ├── node
│   │   └── test.js
│   └── python
│       ├── Dockerfile
│       ├── manage.py
│       ├── mysite
│       │   ├── settings.py
│       │   ├── urls.py
│       │   └── wsgi.py
│       └── requirements.txt
├── prov.yml
└── Vagrantfile

5 directories, 11 files
```

Vagrantfile для создания ВМ:

```
admin_insta11@mv334 dynamicweb_lab]$ cat Vagrantfile 
BOX_NAME = ENV['VAGRANT_BOX'] || 'bento/ubuntu-22.04'

Vagrant.configure(2) do |config|

    config.vm.provision "ansible" do |ansible|
       ansible.playbook = "prov.yml"
     end
  
     config.vm.define "DynamicWeb" do |vmconfig| 
      vmconfig.vm.box = BOX_NAME
      vmconfig.vm.hostname = 'DynamicWeb'

      vmconfig.vm.network "forwarded_port", guest: 8083, host: 8083
      vmconfig.vm.network "forwarded_port", guest: 8081, host: 8081
      vmconfig.vm.network "forwarded_port", guest: 8082, host: 8082
      vmconfig.vm.provider "virtualbox" do |vbx|
       vbx.memory = "2048"
       vbx.cpus = "2"
       vbx.customize ["modifyvm", :id, '--audio', 'none']
      end
     end
  
  end
```

Ansible playbook.yml для провизионинга созданной ВМ:

```
[admin_insta11@mv334 dynamicweb_lab]$ cat prov.yml 
- name: Set up
  hosts: DynamicWeb
  become: yes
  gather_facts: true   # нужно для ansible_distribution_release
  tasks:
  - name: Install docker prerequisites
    apt:
      name:
        - ca-certificates
        - curl
        - gnupg
      state: present
      update_cache: yes
    tags: [docker]

  - name: Add Docker GPG key
    apt_key:
      url: https://download.docker.com/linux/ubuntu/gpg
      state: present
    tags: [docker]

  - name: Set up the Docker repository
    apt_repository:
      repo: "deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
      state: present
      update_cache: yes
    tags: [docker]

  - name: Install Docker Engine and Compose plugin
    apt:
      name:
        - docker-ce
        - docker-ce-cli
        - containerd.io
        - docker-compose-plugin
      state: latest          # принудительно ставит самую свежую версию из репо
      update_cache: yes
    tags: [docker]

  - name: Add vagrant user to docker group
    user:
      name: vagrant
      group: docker
      append: yes
    tags: [docker]

  - name: Copy project
    copy:
      src: project
      dest: /home/vagrant

  - name: reset ssh connection
    meta: reset_connection

  - name: Run containers
    shell:
      cmd: "docker compose -f docker-compose.yml up -d"
      chdir: /home/vagrant/project
```

Конфигурационный файл Docker-compose для создания и конфигурирования контейнеров:

```
[admin_insta11@mv334 dynamicweb_lab]$ cat project/docker-compose.yml 
version: "3"
services:
  database:
    image: mysql:8.0
    container_name: database
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - dbdata:/var/lib/mysql
    command: '--default-authentication-plugin=mysql_native_password'
    networks:
      - app-network

  wordpress:
    image: wordpress:5.1.1-fpm-alpine # официальный образ от разработчиков
    container_name: wordpress
    restart: unless-stopped
  # на странице образа в docker hub написано, какие можно задать переменные контейнеру https://hub.docker.com/_/wordpress
    environment:
      WORDPRESS_DB_HOST: database
      WORDPRESS_DB_NAME: "${DB_NAME}" # Также импортируем переменные из .env
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: "${DB_ROOT_PASSWORD}"
    volumes:
      - ./wordpress:/var/www/html # сохраняем приложение на хост машине
    networks:
      - app-network
    depends_on:
      - database # контейнер wordpress дождется запуска БД

  nginx:
    image: nginx:1.15.12-alpine
    container_name: nginx
    restart: unless-stopped
  # Т.к. все запросы к приложениям будут проходить через nginx, пробросим под каждое приложение по порту.
    ports:
      - 8083:8083
      - 8081:8081
      - 8082:8082
    volumes:
  # будет использоваться php-fpm, необходимо смонтировать статические файлы wordpress :
      - ./wordpress:/var/www/html
      - ./nginx-conf:/etc/nginx/conf.d # монтируем конфиг
    networks:
      - app-network
    depends_on: # nginx будет запускаться после всех приложений
      - wordpress
      - django
      - node
  
  django:
    build: ./python # для нашего приложения нужны зависимости, поэтому собираем свой образ
    container_name: django
    restart: always
    env_file:
      - .env # импортируем в контейнер переменные из .env
    command:
      "gunicorn --workers=2 --bind=0.0.0.0:8000 mysite.wsgi:application" # команда для запуска django проекта, приложение будет работать на 8000 порту контейнера
    networks:
      - app-network
   
  node:
    image: node:16.13.2-alpine3.15
    container_name: node
    working_dir: /opt/server # переназначим рабочую директорию для удобства
    volumes:
      - ./node:/opt/server # пробрасываем приложение в директорию контейнера
    command: node test.js # запуск приложения
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  dbdata:
[admin_insta11@mv334 dynamicweb_lab]$ cat project/.env
# Переменные которые будут использоваться для создания и подключения БД
DB_NAME=wordpress 
DB_ROOT_PASSWORD=dbpassword 
# Переменные необходимые python приложению
MYSITE_SECRET_KEY=put_your_django_app_secret_key_here
DEBUG=True
[admin_insta11@mv334 dynamicweb_lab]$ 
```

Конфигурация сервера Nginx:

```
[admin_insta11@mv334 dynamicweb_lab]$ cat project/nginx-conf/nginx.conf 
# сервер nginx для wordpress:
# Данный сервер отвечает за проксирование на wordpress через fastcgi
server {
# Wordpress будет отображаться на 8083 порту хоста
        listen 8083;
        listen [::]:8083;
        server_name localhost;
        index index.php index.html index.htm;

# Задаем корень корень проекта, куда мы смонтировали статику wordpress
        root /var/www/html;
        location ~ /.well-known/acme-challenge {
                allow all;
                root /var/www/html;
        }
        location / {
                try_files $uri $uri/ /index.php$is_args$args;
        }
# Само fastcgi проксирование в контейнер с wordpress по 9000 порту
        location ~ \.php$ {
                try_files $uri =404;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass wordpress:9000;
                fastcgi_index index.php;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                fastcgi_param PATH_INFO $fastcgi_path_info;
        }

        location = /favicon.ico {
                log_not_found off; access_log off;
        }

        location ~* \.(css|gif|ico|jpeg|jpg|js|png)$ {
                expires max;
                log_not_found off;
        }
}

# Сервер nginx для django:
upstream django {
  server django:8000;
}
server {
# Django будет отображаться на 8081 порту хоста
   listen 8081;
   listen [::]:8081;   
   server_name localhost;
  location / {
    try_files $uri @proxy_to_app;
  }
# тут используем обычное проксирование в контейнер django
  location @proxy_to_app {
    proxy_pass http://django;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_redirect off;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Host $server_name;
  }
}

# Сервер nginx для node.js:
# Node.js будет отображаться на 8082 порту хоста
server {
   listen 8082;
   listen [::]:8082;   
   server_name localhost;
  location / {
    proxy_pass http://node:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_redirect off;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Host $server_name;
  }
}
```

Конфигурация Node.js:

```
[admin_insta11@mv334 dynamicweb_lab]$ cat project/node/test.js 
const http = require('http');
const hostname = '0.0.0.0';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello from node js server');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

Конфигурация Python/Django:

```
admin_insta11@mv334 dynamicweb_lab]$ cat project/python/Dockerfile 
FROM python:3.8.3
ENV APP_ROOT /src
ENV CONFIG_ROOT /config
RUN mkdir ${CONFIG_ROOT}
COPY requirements.txt ${CONFIG_ROOT}/requirements.txt
RUN pip install -r ${CONFIG_ROOT}/requirements.txt
RUN mkdir ${APP_ROOT}
WORKDIR ${APP_ROOT}
ADD . ${APP_ROOT}
[admin_insta11@mv334 dynamicweb_lab]$ cat project/python/requirements.txt 
Django==3.1
gunicorn==20.0.4
pytz==2020.1
[admin_insta11@mv334 dynamicweb_lab]$
[admin_insta11@mv334 dynamicweb_lab]$ cat project/python/manage.py 
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys

def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mysite.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)

if __name__ == '__main__':
    main()
[admin_insta11@mv334 dynamicweb_lab]$
[admin_insta11@mv334 dynamicweb_lab]$ cat project/python/mysite/wsgi.py 
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mysite.settings')
application = get_wsgi_application()
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ cat project/python/mysite/urls.py 
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ cat project/python/mysite/settings.py 
import os
import ast
from pathlib import Path

BASE_DIR = Path(__file__).resolve(strict=True).parent.parent
SECRET_KEY = os.getenv('MYSITE_SECRET_KEY', '')
DEBUG = ast.literal_eval(os.getenv('DEBUG', 'True'))
ALLOWED_HOSTS = []
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'mysite.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'mysite.wsgi.application'
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_L10N = True
USE_TZ = True
STATIC_URL = '/static/'
[admin_insta11@mv334 dynamicweb_lab]$ 
```

После запуска ВМ создаётся и конфигурируется:

```
[admin_insta11@mv334 dynamicweb_lab]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'DynamicWeb' up with 'virtualbox' provider...
==> DynamicWeb: Importing base box 'ubuntu-22.04-virtualbox'...
==> DynamicWeb: Matching MAC address for NAT networking...
==> DynamicWeb: Setting the name of the VM: dynamicweb_lab_DynamicWeb_1797087414686_8889
==> DynamicWeb: Clearing any previously set network interfaces...
==> DynamicWeb: Preparing network interfaces based on configuration...
    DynamicWeb: Adapter 1: nat
==> DynamicWeb: Forwarding ports...
    DynamicWeb: 8083 (guest) => 8083 (host) (adapter 1)
    DynamicWeb: 8081 (guest) => 8081 (host) (adapter 1)
    DynamicWeb: 8082 (guest) => 8082 (host) (adapter 1)
    DynamicWeb: 22 (guest) => 2222 (host) (adapter 1)
==> DynamicWeb: Running 'pre-boot' VM customizations...
==> DynamicWeb: Booting VM...
==> DynamicWeb: Waiting for machine to boot. This may take a few minutes...
    DynamicWeb: SSH address: 127.0.0.1:2222
    DynamicWeb: SSH username: vagrant
    DynamicWeb: SSH auth method: private key
    DynamicWeb: 
    DynamicWeb: Vagrant insecure key detected. Vagrant will automatically replace
    DynamicWeb: this with a newly generated keypair for better security.
    DynamicWeb: 
    DynamicWeb: Inserting generated public key within guest...
    DynamicWeb: Removing insecure key from the guest if it's present...
    DynamicWeb: Key inserted! Disconnecting and reconnecting using new SSH key...
==> DynamicWeb: Machine booted and ready!
==> DynamicWeb: Checking for guest additions in VM...
    DynamicWeb: The guest additions on this VM do not match the installed version of
    DynamicWeb: VirtualBox! In most cases this is fine, but in rare cases it can
    DynamicWeb: prevent things such as shared folders from working properly. If you see
    DynamicWeb: shared folder errors, please make sure the guest additions within the
    DynamicWeb: virtual machine match the version of VirtualBox you have installed on
    DynamicWeb: your host and reload your VM.
    DynamicWeb: 
    DynamicWeb: Guest Additions Version: 7.2.4
    DynamicWeb: VirtualBox Version: 7.1
==> DynamicWeb: Setting hostname...
==> DynamicWeb: Mounting shared folders...
    DynamicWeb: /home/admin_insta11/dynamicweb_lab => /vagrant
==> DynamicWeb: Running provisioner: ansible...
    DynamicWeb: Running ansible-playbook...

PLAY [Set up] ******************************************************************

TASK [Gathering Facts] *********************************************************
ok: [DynamicWeb]

TASK [Install docker prerequisites] ********************************************
ok: [DynamicWeb]

TASK [Add Docker GPG key] ******************************************************
changed: [DynamicWeb]

TASK [Set up the Docker repository] ********************************************
changed: [DynamicWeb]

TASK [Install Docker Engine and Compose plugin] ********************************
changed: [DynamicWeb]

TASK [Add vagrant user to docker group] ****************************************
[WARNING]: 'append' is set, but no 'groups' are specified. Use 'groups' for
appending new groups.This will change to an error in Ansible 2.14.
changed: [DynamicWeb]

TASK [Copy project] ************************************************************
changed: [DynamicWeb]

TASK [reset ssh connection] ****************************************************

TASK [Run containers] **********************************************************
changed: [DynamicWeb]

PLAY RECAP *********************************************************************
DynamicWeb                 : ok=8    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$
[admin_insta11@mv334 dynamicweb_lab]$ vagrant status
Current machine states:

DynamicWeb                running (virtualbox)

The VM is running. To stop this VM, you can run `vagrant halt` to
shut it down forcefully, or you can run `vagrant suspend` to simply
suspend the virtual machine. In either case, to restart it again,
simply run `vagrant up`.
[admin_insta11@mv334 dynamicweb_lab]$
[admin_insta11@mv334 dynamicweb_lab]$ vagrant ssh DynamicWeb
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Dec 12 02:59:43 PM UTC 2026

  System load:           0.86
  Usage of /:            17.5% of 30.34GB
  Memory usage:          16%
  Swap usage:            0%
  Processes:             161
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Sat Dec 12 14:59:44 2026 from 10.0.2.2
vagrant@DynamicWeb:~$
vagrant@DynamicWeb:~$ sudo -i
root@DynamicWeb:~# docker ps
CONTAINER ID   IMAGE                        COMMAND                  CREATED         STATUS         PORTS                                                                     NAMES
f26088a6c26b   nginx:1.15.12-alpine         "nginx -g 'daemon of…"   3 minutes ago   Up 3 minutes   80/tcp, 0.0.0.0:8081-8083->8081-8083/tcp, [::]:8081-8083->8081-8083/tcp   nginx
9ef63e839e2d   wordpress:5.1.1-fpm-alpine   "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes   9000/tcp                                                                  wordpress
db9c5fc0043e   project-django               "gunicorn --workers=…"   3 minutes ago   Up 3 minutes                                                                             django
a5881e407691   mysql:8.0                    "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes   3306/tcp, 33060/tcp                                                       database
924185010e8f   node:16.13.2-alpine3.15      "docker-entrypoint.s…"   3 minutes ago   Up 3 minutes                                                                             node
root@DynamicWeb:~#
root@DynamicWeb:~# docker logs --tail 30 nginx
10.0.2.2 - - [12/Dec/2026:15:10:24 +0000] "GET / HTTP/1.1" 200 16351 "-" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:10:24 +0000] "GET /static/admin/css/fonts.css HTTP/1.1" 404 2012 "http://localhost:8081/" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:10:24 +0000] "GET /favicon.ico HTTP/1.1" 404 1967 "http://localhost:8081/" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:10:56 +0000] "GET / HTTP/1.1" 200 25 "-" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:10:56 +0000] "GET /favicon.ico HTTP/1.1" 200 25 "http://localhost:8082/" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:04 +0000] "GET / HTTP/1.1" 302 5 "-" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-includes/css/buttons.min.css?ver=5.1.1 HTTP/1.1" 200 6134 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-admin/css/install.min.css?ver=5.1.1 HTTP/1.1" 200 5840 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-includes/css/dashicons.min.css?ver=5.1.1 HTTP/1.1" 200 46358 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-admin/install.php HTTP/1.1" 200 12202 "-" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-includes/js/jquery/jquery.js?ver=1.12.4 HTTP/1.1" 200 97183 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-includes/js/jquery/jquery-migrate.min.js?ver=1.4.1 HTTP/1.1" 200 10056 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-admin/js/language-chooser.min.js?ver=5.1.1 HTTP/1.1" 200 374 "http://localhost:8083/wp-admin/install.php" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-admin/images/wordpress-logo.svg?ver=20131107 HTTP/1.1" 200 1521 "http://localhost:8083/wp-admin/css/install.min.css?ver=5.1.1" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
10.0.2.2 - - [12/Dec/2026:15:11:06 +0000] "GET /wp-admin/images/spinner.gif HTTP/1.1" 200 3656 "http://localhost:8083/wp-admin/css/install.min.css?ver=5.1.1" "Mozilla/5.0 (X11; Linux x86_64; Chromium GOST) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36" "-"
root@DynamicWeb:~# 
root@DynamicWeb:~# docker logs --tail 30 database
2026-12-12T15:05:26.249977Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.46'  socket: '/var/run/mysqld/mysqld.sock'  port: 0  MySQL Community Server - GPL.
2026-12-12 15:05:26+00:00 [Note] [Entrypoint]: Temporary server started.
'/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
2026-12-12T15:05:26.656113Z 8 [Warning] [MY-013360] [Server] Plugin mysql_native_password reported: ''mysql_native_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
Warning: Unable to load '/usr/share/zoneinfo/iso3166.tab' as time zone. Skipping it.
Warning: Unable to load '/usr/share/zoneinfo/leap-seconds.list' as time zone. Skipping it.
Warning: Unable to load '/usr/share/zoneinfo/leapseconds' as time zone. Skipping it.
Warning: Unable to load '/usr/share/zoneinfo/tzdata.zi' as time zone. Skipping it.
Warning: Unable to load '/usr/share/zoneinfo/zone.tab' as time zone. Skipping it.
Warning: Unable to load '/usr/share/zoneinfo/zone1970.tab' as time zone. Skipping it.
2026-12-12 15:05:31+00:00 [Note] [Entrypoint]: Creating database wordpress

2026-12-12 15:05:32+00:00 [Note] [Entrypoint]: Stopping temporary server
2026-12-12T15:05:32.340541Z 11 [System] [MY-013172] [Server] Received SHUTDOWN from user root. Shutting down mysqld (Version: 8.0.46).
2026-12-12T15:05:34.605044Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.0.46)  MySQL Community Server - GPL.
2026-12-12 15:05:35+00:00 [Note] [Entrypoint]: Temporary server stopped

2026-12-12 15:05:35+00:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.

2026-12-12T15:05:35.931820Z 0 [Warning] [MY-011068] [Server] The syntax '--skip-host-cache' is deprecated and will be removed in a future release. Please use SET GLOBAL host_cache_size=0 instead.
2026-12-12T15:05:35.936825Z 0 [Warning] [MY-010918] [Server] 'default_authentication_plugin' is deprecated and will be removed in a future release. Please use authentication_policy instead.
2026-12-12T15:05:35.936903Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.0.46) starting as process 1
2026-12-12T15:05:35.959439Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2026-12-12T15:05:37.604431Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2026-12-12T15:05:37.926455Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2026-12-12T15:05:37.926517Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2026-12-12T15:05:37.933662Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
2026-12-12T15:05:37.965776Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
2026-12-12T15:05:37.965855Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.46'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
2026-12-12T15:05:40.684733Z 8 [Warning] [MY-013360] [Server] Plugin mysql_native_password reported: ''mysql_native_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
root@DynamicWeb:~# 
```

После запуска ВМ с хоста доступны все три сконфигурированных серверных страницы, проксируемые через общий сервер Nginx:

1) Django:

<img width="1283" height="771" alt="изображение" src="https://github.com/user-attachments/assets/b12db889-004d-46f8-aca5-34036fafba39" />

2) Node.js:

<img width="1281" height="771" alt="изображение" src="https://github.com/user-attachments/assets/dce0579a-2dd3-4f02-8d29-359f0b0a0e3b" />

3) Wordpress:

<img width="1283" height="915" alt="изображение" src="https://github.com/user-attachments/assets/4d162835-aeef-484c-bc2b-a7d10d76d355" />



## 2. Установка отдельными пакетами в ВМ

#### 1.1 Структура проекта и перечень файлов

Полная структура проекта приведена ниже:

```
[admin_insta11@mv334 dynamicweb_lab2]$ tree -a
.
├── project
│   ├── .env
│   ├── node
│   │   └── test.js
│   └── python
│       ├── manage.py
│       ├── mysite
│       │   ├── settings.py
│       │   ├── urls.py
│       │   └── wsgi.py
│       └── requirements.txt
├── prov.yml
└── Vagrantfile
```

Vagrantfile без изменений:

```
[admin_insta11@mv334 dynamicweb_lab2]$ cat Vagrantfile 
BOX_NAME = ENV['VAGRANT_BOX'] || 'bento/ubuntu-22.04'

Vagrant.configure(2) do |config|

    config.vm.provision "ansible" do |ansible|
       ansible.playbook = "prov.yml"
     end
  
     config.vm.define "DynamicWeb" do |vmconfig| 
      vmconfig.vm.box = BOX_NAME
      vmconfig.vm.hostname = 'DynamicWeb'

      vmconfig.vm.network "forwarded_port", guest: 8083, host: 8083
      vmconfig.vm.network "forwarded_port", guest: 8081, host: 8081
      vmconfig.vm.network "forwarded_port", guest: 8082, host: 8082
      vmconfig.vm.provider "virtualbox" do |vbx|
       vbx.memory = "2048"
       vbx.cpus = "2"
       vbx.customize ["modifyvm", :id, '--audio', 'none']
      end
     end
  
  end
```

Ansible playbook для провизионинга ВМ (файл конфигурации NNginx содержится внутри playbook):

```
[admin_insta11@mv334 dynamicweb_lab2]$ cat prov.yml 
- name: Bare-metal stack (nginx + mysql + wordpress + django + node)
  hosts: DynamicWeb
  become: yes
  gather_facts: true

  vars:
    wp_dir: /var/www/wordpress
    django_dir: /opt/django
    node_dir: /opt/node
    project_dir: /home/vagrant/project

  tasks:
  # ---------- Базовые пакеты ----------
  - name: Install base packages
    apt:
      name:
        - nginx
        - mysql-server
        - python3-venv
        - python3-pip
        - python3-pymysql          # для модулей community.mysql
        - software-properties-common
        - curl
        - unzip
      state: present
      update_cache: yes

  - name: Add ondrej PHP PPA (PHP 7.4 для WordPress 5.1.1)
    apt_repository:
      repo: ppa:ondrej/php
      state: present
      update_cache: yes

  - name: Install PHP 7.4 FPM and extensions
    apt:
      name:
        - php7.4-fpm
        - php7.4-mysql
        - php7.4-curl
        - php7.4-gd
        - php7.4-mbstring
        - php7.4-xml
        - php7.4-zip
      state: present

  - name: Install Node.js 16 from NodeSource
    shell: curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
    args:
      creates: /etc/apt/sources.list.d/nodesource.list

  - name: Install nodejs
    apt:
      name: nodejs
      state: present

  # ---------- MySQL ----------
  - name: Create wordpress database
    community.mysql.mysql_db:
      name: wordpress
      state: present
      login_unix_socket: /var/run/mysqld/mysqld.sock

  - name: Create wordpress db user
    community.mysql.mysql_user:
      name: wpuser
      password: dbpassword
      priv: 'wordpress.*:ALL'
      state: present
      login_unix_socket: /var/run/mysqld/mysqld.sock

  # ---------- WordPress ----------
  - name: Download WordPress 5.1.1
    get_url:
      url: https://wordpress.org/wordpress-5.1.1.tar.gz
      dest: /tmp/wordpress-5.1.1.tar.gz

  - name: Unpack WordPress
    unarchive:
      src: /tmp/wordpress-5.1.1.tar.gz
      dest: /var/www/
      remote_src: yes
      creates: "{{ wp_dir }}/wp-settings.php"

  - name: Make wp-config.php from sample
    copy:
      src: "{{ wp_dir }}/wp-config-sample.php"
      dest: "{{ wp_dir }}/wp-config.php"
      remote_src: yes
      force: no

  - name: Configure WordPress DB settings
    lineinfile:
      path: "{{ wp_dir }}/wp-config.php"
      regexp: "^define\\(\\s*'{{ item.key }}'"
      line: "define('{{ item.key }}', '{{ item.value }}');"
    loop:
      - { key: DB_NAME,     value: wordpress }
      - { key: DB_USER,     value: wpuser }
      - { key: DB_PASSWORD, value: dbpassword }
      - { key: DB_HOST,     value: localhost }

  - name: Set WordPress ownership
    file:
      path: "{{ wp_dir }}"
      owner: www-data
      group: www-data
      recurse: yes

  # ---------- Django ----------
  - name: Copy django app
    copy:
      src: project/python/
      dest: "{{ django_dir }}/"

  - name: Create venv and install requirements
    shell: |
      python3 -m venv venv
      ./venv/bin/pip install -r requirements.txt
    args:
      chdir: "{{ django_dir }}"
      creates: "{{ django_dir }}/venv"

  - name: Copy project
    copy:
      src: project
      dest: /home/vagrant

  - name: Copy .env file
    copy:
      src: project/.env
      dest: "{{ project_dir }}/.env"
      mode: 0600

  - name: Run django migrations
    shell: "set -a && . {{ project_dir }}/.env && set +a && ./venv/bin/python manage.py migrate --noinput"
    args:
      chdir: "{{ django_dir }}"

  - name: Fix django app ownership      # иначе db.sqlite3 будет принадлежать root, а gunicorn работает от vagrant
    file:
      path: "{{ django_dir }}"
      owner: vagrant
      group: vagrant
      recurse: yes

  - name: Create gunicorn systemd unit
    copy:
      dest: /etc/systemd/system/gunicorn.service
      content: |
        [Unit]
        Description=Django via gunicorn
        After=network.target mysql.service

        [Service]
        User=vagrant
        WorkingDirectory={{ django_dir }}
        EnvironmentFile={{ project_dir }}/.env
        ExecStart={{ django_dir }}/venv/bin/gunicorn --workers=2 --bind=127.0.0.1:8000 mysite.wsgi:application
        Restart=always

        [Install]
        WantedBy=multi-user.target

  # ---------- Node ----------
  - name: Copy node app
    copy:
      src: project/node/
      dest: "{{ node_dir }}/"

  - name: Create node systemd unit
    copy:
      dest: /etc/systemd/system/nodeapp.service
      content: |
        [Unit]
        Description=Node.js test server
        After=network.target

        [Service]
        User=vagrant
        WorkingDirectory={{ node_dir }}
        ExecStart=/usr/bin/node test.js
        Restart=always

        [Install]
        WantedBy=multi-user.target

  # ---------- nginx ----------
  - name: Deploy nginx config
    copy:
      dest: /etc/nginx/conf.d/apps.conf
      content: |
        server {
            listen 8083;
            listen [::]:8083;
            server_name localhost;
            index index.php index.html index.htm;
            root {{ wp_dir }};

            location / {
                try_files $uri $uri/ /index.php$is_args$args;
            }

            location ~ \.php$ {
                try_files $uri =404;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass unix:/run/php/php7.4-fpm.sock;
                fastcgi_index index.php;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                fastcgi_param PATH_INFO $fastcgi_path_info;
            }
        }

        server {
            listen 8081;
            listen [::]:8081;
            server_name localhost;
            location / {
                proxy_pass http://127.0.0.1:8000;
                proxy_http_version 1.1;
                proxy_set_header Host localhost;   # DEBUG=True и пустой ALLOWED_HOSTS: $host с IP хоста дал бы DisallowedHost
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            }
        }

        server {
            listen 8082;
            listen [::]:8082;
            server_name localhost;
            location / {
                proxy_pass http://127.0.0.1:3000;
                proxy_http_version 1.1;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            }
        }

  # ---------- Запуск ----------
  - name: Enable and start services
    systemd:
      name: "{{ item }}"
      state: restarted
      enabled: yes
      daemon_reload: yes
    loop:
      - mysql
      - php7.4-fpm
      - gunicorn
      - nodeapp
      - nginx
[admin_insta11@mv334 dynamicweb_lab2]$
```

Остальные файлы без изменений:

```
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/.env
# Переменные которые будут использоваться для создания и подключения БД
DB_NAME=wordpress 
DB_ROOT_PASSWORD=dbpassword 
# Переменные необходимые python приложению
MYSITE_SECRET_KEY=put_your_django_app_secret_key_here
DEBUG=True
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/node/test.js 
const http = require('http');
const hostname = '0.0.0.0';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello from node js server');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/python/manage.py 
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys

def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mysite.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)

if __name__ == '__main__':
    main()
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/python/requirements.txt 
Django==3.1
gunicorn==20.0.4
pytz==2020.1
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/python/mysite/wsgi.py 
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'mysite.settings')
application = get_wsgi_application()
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/python/mysite/urls.py 
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
[admin_insta11@mv334 dynamicweb_lab2]$ 
[admin_insta11@mv334 dynamicweb_lab2]$ cat project/python/mysite/settings.py 
import os
import ast
from pathlib import Path

BASE_DIR = Path(__file__).resolve(strict=True).parent.parent
SECRET_KEY = os.getenv('MYSITE_SECRET_KEY', '')
DEBUG = ast.literal_eval(os.getenv('DEBUG', 'True'))
ALLOWED_HOSTS = []
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'mysite.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'mysite.wsgi.application'
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_L10N = True
USE_TZ = True
STATIC_URL = '/static/'
[admin_insta11@mv334 dynamicweb_lab2]$ 
```

После запуска ВМ создаётся и конфигурируется:

```
[admin_insta11@mv334 dynamicweb_lab2]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'DynamicWeb' up with 'virtualbox' provider...
==> DynamicWeb: Importing base box 'ubuntu-22.04-virtualbox'...
==> DynamicWeb: Matching MAC address for NAT networking...
==> DynamicWeb: Setting the name of the VM: dynamicweb_lab2_DynamicWeb_1797171645614_84034
==> DynamicWeb: Clearing any previously set network interfaces...
==> DynamicWeb: Preparing network interfaces based on configuration...
    DynamicWeb: Adapter 1: nat
==> DynamicWeb: Forwarding ports...
    DynamicWeb: 8083 (guest) => 8083 (host) (adapter 1)
    DynamicWeb: 8081 (guest) => 8081 (host) (adapter 1)
    DynamicWeb: 8082 (guest) => 8082 (host) (adapter 1)
    DynamicWeb: 22 (guest) => 2222 (host) (adapter 1)
==> DynamicWeb: Running 'pre-boot' VM customizations...
==> DynamicWeb: Booting VM...
==> DynamicWeb: Waiting for machine to boot. This may take a few minutes...
    DynamicWeb: SSH address: 127.0.0.1:2222
    DynamicWeb: SSH username: vagrant
    DynamicWeb: SSH auth method: private key
    DynamicWeb: Warning: Connection reset. Retrying...
    DynamicWeb: 
    DynamicWeb: Vagrant insecure key detected. Vagrant will automatically replace
    DynamicWeb: this with a newly generated keypair for better security.
    DynamicWeb: 
    DynamicWeb: Inserting generated public key within guest...
    DynamicWeb: Removing insecure key from the guest if it's present...
    DynamicWeb: Key inserted! Disconnecting and reconnecting using new SSH key...
==> DynamicWeb: Machine booted and ready!
==> DynamicWeb: Checking for guest additions in VM...
    DynamicWeb: The guest additions on this VM do not match the installed version of
    DynamicWeb: VirtualBox! In most cases this is fine, but in rare cases it can
    DynamicWeb: prevent things such as shared folders from working properly. If you see
    DynamicWeb: shared folder errors, please make sure the guest additions within the
    DynamicWeb: virtual machine match the version of VirtualBox you have installed on
    DynamicWeb: your host and reload your VM.
    DynamicWeb: 
    DynamicWeb: Guest Additions Version: 7.2.4
    DynamicWeb: VirtualBox Version: 7.1
==> DynamicWeb: Setting hostname...
==> DynamicWeb: Mounting shared folders...
    DynamicWeb: /home/admin_insta11/dynamicweb_lab2 => /vagrant
==> DynamicWeb: Running provisioner: ansible...
    DynamicWeb: Running ansible-playbook...

PLAY [Bare-metal stack (nginx + mysql + wordpress + django + node)] ************

TASK [Gathering Facts] *********************************************************
ok: [DynamicWeb]

TASK [Install base packages] ***************************************************
changed: [DynamicWeb]

TASK [Add ondrej PHP PPA (PHP 7.4 для WordPress 5.1.1)] ************************
changed: [DynamicWeb]

TASK [Install PHP 7.4 FPM and extensions] **************************************
changed: [DynamicWeb]

TASK [Install Node.js 16 from NodeSource] **************************************
changed: [DynamicWeb]

TASK [Install nodejs] **********************************************************
changed: [DynamicWeb]

TASK [Create wordpress database] ***********************************************
changed: [DynamicWeb]

TASK [Create wordpress db user] ************************************************
changed: [DynamicWeb]

TASK [Download WordPress 5.1.1] ************************************************
changed: [DynamicWeb]

TASK [Unpack WordPress] ********************************************************
changed: [DynamicWeb]

TASK [Make wp-config.php from sample] ******************************************
changed: [DynamicWeb]

TASK [Configure WordPress DB settings] *****************************************
changed: [DynamicWeb] => (item={'key': 'DB_NAME', 'value': 'wordpress'})
changed: [DynamicWeb] => (item={'key': 'DB_USER', 'value': 'wpuser'})
changed: [DynamicWeb] => (item={'key': 'DB_PASSWORD', 'value': 'dbpassword'})
changed: [DynamicWeb] => (item={'key': 'DB_HOST', 'value': 'localhost'})

TASK [Set WordPress ownership] *************************************************
changed: [DynamicWeb]

TASK [Copy django app] *********************************************************
changed: [DynamicWeb]

TASK [Create venv and install requirements] ************************************
changed: [DynamicWeb]

TASK [Copy project] ************************************************************
changed: [DynamicWeb]

TASK [Copy .env file] **********************************************************
changed: [DynamicWeb]

TASK [Run django migrations] ***************************************************
changed: [DynamicWeb]

TASK [Fix django app ownership] ************************************************
changed: [DynamicWeb]

TASK [Create gunicorn systemd unit] ********************************************
changed: [DynamicWeb]

TASK [Copy node app] ***********************************************************
changed: [DynamicWeb]

TASK [Create node systemd unit] ************************************************
changed: [DynamicWeb]

TASK [Deploy nginx config] *****************************************************
changed: [DynamicWeb]

TASK [Enable and start services] ***********************************************
changed: [DynamicWeb] => (item=mysql)
changed: [DynamicWeb] => (item=php7.4-fpm)
changed: [DynamicWeb] => (item=gunicorn)
changed: [DynamicWeb] => (item=nodeapp)
changed: [DynamicWeb] => (item=nginx)

PLAY RECAP *********************************************************************
DynamicWeb                 : ok=24   changed=23   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

[admin_insta11@mv334 dynamicweb_lab2]$

```

После запуска ВМ с хоста также доступны все три сконфигурированных серверных страницы, проксируемые через общий сервер Nginx:

1) Django:

<img width="1283" height="911" alt="изображение" src="https://github.com/user-attachments/assets/e71ac3f8-011d-4265-b927-860cbda7058d" />

2) Node.js:

<img width="1281" height="915" alt="изображение" src="https://github.com/user-attachments/assets/5a79402e-e098-4841-9fb2-6ec474ee1092" />

3) Wordpress:

<img width="1279" height="919" alt="изображение" src="https://github.com/user-attachments/assets/cf0416ae-6987-46e8-822b-aad6585aac18" />


