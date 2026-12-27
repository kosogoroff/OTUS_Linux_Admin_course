 # Занятие 21.12.2026 "46 - Postgres: Backup + Репликация"

Репликация postgres

## Цель:

Научиться настраивать репликацию и создавать резервные копии в СУБД PostgreSQL;

## Описание/Пошаговая инструкция выполнения домашнего задания:

Для выполнения домашнего задания используйте методичку


## Что нужно сделать?

    настроить hot_standby репликацию с использованием слотов
    настроить правильное резервное копирование

# Решение

### 1. Создание ВМ

Ниже приведён Vagrantfile для создания ВМ:

```
admin_insta11@mv334 postgresql_lab]$ cat Vagrantfile
# Описание параметров ВМ
BOX_NAME = ENV['VAGRANT_BOX'] || 'ubuntu/jammy64'

MACHINES = {
  # Имя DV "pam"
  :node1 => {
        # VM box
        :box_name => BOX_NAME,
        # Имя VM
        :vm_name => "node1",
        # Количество ядер CPU
        :cpus => 2,
        # Указываем количество ОЗУ (В Мегабайтах)
        :memory => 2048,
        # Указываем IP-адрес для ВМ
        :ip => "192.168.57.11",
  },
  :node2 => {
        :box_name => BOX_NAME,
        :vm_name => "node2",
        :cpus => 2,
        :memory => 2048,
        :ip => "192.168.57.12",

  },
  :barman => {
        :box_name => BOX_NAME,
        :vm_name => "barman",
        :cpus => 1,
        :memory => 2048,
        :ip => "192.168.57.13",

  },

}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|
    
    config.vm.define boxname do |box|
   
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      box.vm.network "private_network", ip: boxconfig[:ip]
      box.vm.provider "virtualbox" do |v|
        v.memory = boxconfig[:memory]
        v.cpus = boxconfig[:cpus]
      end

      # Запуск ansible-playbook
      if boxconfig[:vm_name] == "barman"
       box.vm.provision "ansible" do |ansible|
        ansible.playbook = "ansible/provision.yml"
        ansible.inventory_path = "ansible/hosts"
        ansible.host_key_checking = "false"
        ansible.limit = "all"
       end
      end
    end
  end
end
```

После запуска vagrant ВМ создаются:

```
admin_insta11@mv334 postgresql_lab]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'node1' up with 'virtualbox' provider...
Bringing machine 'node2' up with 'virtualbox' provider...
Bringing machine 'barman' up with 'virtualbox' provider...
==> node1: Importing base box 'ubuntu-22.04-virtualbox'...
==> node1: Matching MAC address for NAT networking...
==> node1: Setting the name of the VM: postgresql_lab_node1_1798362537252_57334
==> node1: Clearing any previously set network interfaces...
==> node1: Preparing network interfaces based on configuration...
    node1: Adapter 1: nat
    node1: Adapter 2: hostonly
==> node1: Forwarding ports...
    node1: 22 (guest) => 2222 (host) (adapter 1)
==> node1: Running 'pre-boot' VM customizations...
==> node1: Booting VM...
==> node1: Waiting for machine to boot. This may take a few minutes...
    node1: SSH address: 127.0.0.1:2222
    node1: SSH username: vagrant
    node1: SSH auth method: private key
    node1: 
    node1: Vagrant insecure key detected. Vagrant will automatically replace
    node1: this with a newly generated keypair for better security.
    node1: 
    node1: Inserting generated public key within guest...
    node1: Removing insecure key from the guest if it's present...
    node1: Key inserted! Disconnecting and reconnecting using new SSH key...
==> node1: Machine booted and ready!
==> node1: Checking for guest additions in VM...
    node1: The guest additions on this VM do not match the installed version of
    node1: VirtualBox! In most cases this is fine, but in rare cases it can
    node1: prevent things such as shared folders from working properly. If you see
    node1: shared folder errors, please make sure the guest additions within the
    node1: virtual machine match the version of VirtualBox you have installed on
    node1: your host and reload your VM.
    node1: 
    node1: Guest Additions Version: 7.2.4
    node1: VirtualBox Version: 7.1
==> node1: Setting hostname...
==> node1: Configuring and enabling network interfaces...
==> node1: Mounting shared folders...
    node1: /home/admin_insta11/postgresql_lab => /vagrant
==> node2: Importing base box 'ubuntu-22.04-virtualbox'...
==> node2: Matching MAC address for NAT networking...
==> node2: Setting the name of the VM: postgresql_lab_node2_1798362631147_33284
==> node2: Fixed port collision for 22 => 2222. Now on port 2200.
==> node2: Clearing any previously set network interfaces...
==> node2: Preparing network interfaces based on configuration...
    node2: Adapter 1: nat
    node2: Adapter 2: hostonly
==> node2: Forwarding ports...
    node2: 22 (guest) => 2200 (host) (adapter 1)
==> node2: Running 'pre-boot' VM customizations...
==> node2: Booting VM...
==> node2: Waiting for machine to boot. This may take a few minutes...
    node2: SSH address: 127.0.0.1:2200
    node2: SSH username: vagrant
    node2: SSH auth method: private key
    node2: 
    node2: Vagrant insecure key detected. Vagrant will automatically replace
    node2: this with a newly generated keypair for better security.
    node2: 
    node2: Inserting generated public key within guest...
    node2: Removing insecure key from the guest if it's present...
    node2: Key inserted! Disconnecting and reconnecting using new SSH key...
==> node2: Machine booted and ready!
==> node2: Checking for guest additions in VM...
    node2: The guest additions on this VM do not match the installed version of
    node2: VirtualBox! In most cases this is fine, but in rare cases it can
    node2: prevent things such as shared folders from working properly. If you see
    node2: shared folder errors, please make sure the guest additions within the
    node2: virtual machine match the version of VirtualBox you have installed on
    node2: your host and reload your VM.
    node2: 
    node2: Guest Additions Version: 7.2.4
    node2: VirtualBox Version: 7.1
==> node2: Setting hostname...
==> node2: Configuring and enabling network interfaces...
==> node2: Mounting shared folders...
    node2: /home/admin_insta11/postgresql_lab => /vagrant
==> barman: Importing base box 'ubuntu-22.04-virtualbox'...
==> barman: Matching MAC address for NAT networking...
==> barman: Setting the name of the VM: postgresql_lab_barman_1798362724014_28329
==> barman: Fixed port collision for 22 => 2222. Now on port 2201.
==> barman: Clearing any previously set network interfaces...
==> barman: Preparing network interfaces based on configuration...
    barman: Adapter 1: nat
    barman: Adapter 2: hostonly
==> barman: Forwarding ports...
    barman: 22 (guest) => 2201 (host) (adapter 1)
==> barman: Running 'pre-boot' VM customizations...
==> barman: Booting VM...
==> barman: Waiting for machine to boot. This may take a few minutes...
    barman: SSH address: 127.0.0.1:2201
    barman: SSH username: vagrant
    barman: SSH auth method: private key
    barman: Warning: Connection reset. Retrying...
    barman: Warning: Remote connection disconnect. Retrying...
    barman: 
    barman: Vagrant insecure key detected. Vagrant will automatically replace
    barman: this with a newly generated keypair for better security.
    barman: 
    barman: Inserting generated public key within guest...
    barman: Removing insecure key from the guest if it's present...
    barman: Key inserted! Disconnecting and reconnecting using new SSH key...
==> barman: Machine booted and ready!
==> barman: Checking for guest additions in VM...
    barman: The guest additions on this VM do not match the installed version of
    barman: VirtualBox! In most cases this is fine, but in rare cases it can
    barman: prevent things such as shared folders from working properly. If you see
    barman: shared folder errors, please make sure the guest additions within the
    barman: virtual machine match the version of VirtualBox you have installed on
    barman: your host and reload your VM.
    barman: 
    barman: Guest Additions Version: 7.2.4
    barman: VirtualBox Version: 7.1
==> barman: Setting hostname...
==> barman: Configuring and enabling network interfaces...
==> barman: Mounting shared folders...
    barman: /home/admin_insta11/postgresql_lab => /vagrant
==> barman: Running provisioner: ansible...
`playbook` does not exist on the host: /home/admin_insta11/postgresql_lab/ansible/provision.yml
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ vagrant status
Current machine states:

node1                     running (virtualbox)
node2                     running (virtualbox)
barman                    running (virtualbox)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
[admin_insta11@mv334 postgresql_lab]$
```

### 2. Устанавливаем PostgreSQL на Node1 и Node2

Устанавливаем PostgreSQL на Node1 (на Node2 устанавливается аналогично - для краткости не приводится)

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh node1
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 27 09:16:04 AM UTC 2026

  System load:           0.0
  Usage of /:            15.4% of 30.34GB
  Memory usage:          11%
  Swap usage:            0%
  Processes:             141
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@node1:~$ 
vagrant@node1:~$ sudo -i
root@node1:~# 
root@node1:~# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [4,136 kB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3,855 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [537 kB]
<...>
226 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@node1:~# 
root@node1:~# apt install postgresql postgresql-contrib
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libcommon-sense-perl libjson-perl libjson-xs-perl libllvm14 libpq5 libsensors-config libsensors5 libtypes-serialiser-perl postgresql-14 postgresql-client-14 postgresql-client-common
  postgresql-common ssl-cert sysstat
Suggested packages:
  lm-sensors postgresql-doc postgresql-doc-14 isag
The following NEW packages will be installed:
  libcommon-sense-perl libjson-perl libjson-xs-perl libllvm14 libpq5 libsensors-config libsensors5 libtypes-serialiser-perl postgresql postgresql-14 postgresql-client-14
  postgresql-client-common postgresql-common postgresql-contrib ssl-cert sysstat
0 upgraded, 16 newly installed, 0 to remove and 226 not upgraded.
Need to get 17.8 MB/42.7 MB of archives.
After this operation, 162 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 libpq5 amd64 14.25-0ubuntu0.22.04.2 [160 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 postgresql-client-14 amd64 14.25-0ubuntu0.22.04.2 [1,252 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 postgresql-14 amd64 14.25-0ubuntu0.22.04.2 [16.4 MB]
Fetched 17.8 MB in 40s (446 kB/s)                                                                                                                                                            
Preconfiguring packages ...
Selecting previously unselected package libcommon-sense-perl:amd64.
(Reading database ... 45823 files and directories currently installed.)
Preparing to unpack .../00-libcommon-sense-perl_3.75-2build1_amd64.deb ...
<...>
No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@node1:~# 
root@node1:~# systemctl start postgresql
root@node1:~# 
root@node1:~# systemctl enable postgresql
Synchronizing state of postgresql.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable postgresql
root@node1:~#
```

### 3. Конфигурирование репликации с Node1 (PostgreSQL master server) на Node2 (PostgreSQL replica)

### 3.1 Конфигурирование Node1 , PostgreSQL master server

Создаём на Node1 роль для репликации, устанавливаем необходимые параметры для репликации в файлах
/etc/postgresql/14/main/postgresql.conf и /etc/postgresql/14/main/pg_hba.conf , перезагружаем сервер
с новыми параметрами:

```
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# CREATE USER replicator WITH REPLICATION Encrypted PASSWORD 'Otus2022!';
CREATE ROLE
postgres=# 
postgres-# \q
root@node1:~# 
root@node1:~# vi /etc/postgresql/14/main/postgresql.conf
root@node1:~#
root@node1:~# cat /etc/postgresql/14/main/postgresql.conf | grep -v "^#\|^[[:blank:]]*#\|^[[:blank:]]*$"
data_directory = '/var/lib/postgresql/14/main'		# use data in another directory
hba_file = '/etc/postgresql/14/main/pg_hba.conf'	# host-based authentication file
ident_file = '/etc/postgresql/14/main/pg_ident.conf'	# ident configuration file
external_pid_file = '/var/run/postgresql/14-main.pid'			# write an extra PID file
listen_addresses = 'localhost, 192.168.57.11'		# what IP address(es) to listen on;
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
unix_socket_directories = '/var/run/postgresql'	# comma-separated list of directories
password_encryption = scram-sha-256	# scram-sha-256 or md5
ssl = off
ssl_cert_file = '/etc/ssl/certs/ssl-cert-snakeoil.pem'
ssl_key_file = '/etc/ssl/private/ssl-cert-snakeoil.key'
shared_buffers = 128MB			# min 128kB
dynamic_shared_memory_type = posix	# the default is the first option
wal_level = replica			# minimal, replica, or logical
max_wal_size = 1GB
min_wal_size = 80MB
max_wal_senders = 3		# max number of walsender processes
max_replication_slots = 3	# max number of replication slots
hot_standby = on			# "off" disallows queries during recovery
hot_standby_feedback = on		# send info from standby to prevent
log_directory = 'log'			# directory where log files are written,
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'	# log file name pattern,
log_rotation_age = 1d			# Automatic rotation of logfiles will
log_rotation_size = 0   		# Automatic rotation of logfiles will
log_truncate_on_rotation = on		# If on, an existing log file with the
log_line_prefix = '%m [%p] '		# special values:
log_timezone = 'UTC+3'
cluster_name = '14/main'			# added to process titles if nonempty
stats_temp_directory = '/var/run/postgresql/14-main.pg_stat_tmp'
datestyle = 'iso, mdy'
timezone = 'UTC+3'
lc_messages = 'en_US.UTF-8'			# locale for system error message
lc_monetary = 'en_US.UTF-8'			# locale for monetary formatting
lc_numeric = 'en_US.UTF-8'			# locale for number formatting
lc_time = 'en_US.UTF-8'				# locale for time formatting
default_text_search_config = 'pg_catalog.english'
include_dir = 'conf.d'			# include files ending in '.conf' from
root@node1:~#
root@node1:~#
root@node1:~#
root@node1:~# vi /etc/postgresql/14/main/pg_hba.conf
root@node1:~# 
root@node1:~# cat /etc/postgresql/14/main/pg_hba.conf
# PostgreSQL Client Authentication Configuration File
# ===================================================
#
<...>
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             ::1/128                 scram-sha-256
host    replication     replicator      192.168.57.11/32        scram-sha-256
host    replication     replicator      192.168.57.12/32        scram-sha-256

root@node1:~# 
root@node1:~# systemctl restart postgresql
root@node1:~# 
```

### 3.2 Конфигурирование Node2 , PostgreSQL replica

На Node2 останавливаем сервер, на всякий случай очищаем директорию с базой данных, копируем базу данных с мастера Node1 с включением репликации,
исправляем права файлов и директорий с БД и запускаем сервер:

```
root@node2:~# ll /var/lib/postgresql/14/main/
total 88
drwx------ 19 postgres postgres 4096 Dec 27 09:27 ./
drwxr-xr-x  3 postgres postgres 4096 Dec 27 09:26 ../
drwx------  5 postgres postgres 4096 Dec 27 09:26 base/
drwx------  2 postgres postgres 4096 Dec 27 09:26 global/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_commit_ts/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_dynshmem/
drwx------  4 postgres postgres 4096 Dec 27 09:27 pg_logical/
drwx------  4 postgres postgres 4096 Dec 27 09:26 pg_multixact/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_notify/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_replslot/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_serial/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_snapshots/
drwx------  2 postgres postgres 4096 Dec 27 09:27 pg_stat/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_stat_tmp/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_subtrans/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_tblspc/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_twophase/
-rw-------  1 postgres postgres    3 Dec 27 09:26 PG_VERSION
drwx------  3 postgres postgres 4096 Dec 27 09:26 pg_wal/
drwx------  2 postgres postgres 4096 Dec 27 09:26 pg_xact/
-rw-------  1 postgres postgres   88 Dec 27 09:26 postgresql.auto.conf
-rw-------  1 postgres postgres  130 Dec 27 09:26 postmaster.opts
root@node2:~# 
root@node2:~# systemctl stop postgresql
root@node2:~# 
root@node2:~# rm -rf /var/lib/postgresql/14/main/*
root@node2:~# 
root@node2:~# pg_basebackup -h 192.168.57.11 -U replicator  -D /var/lib/postgresql/14/main/ -R -P
Password: 
26443/26443 kB (100%), 1/1 tablespace
root@node2:~# 
root@node2:~# ll /var/lib/postgresql/14/main/
total 224
drwx------ 19 postgres postgres   4096 Dec 27 10:17 ./
drwxr-xr-x  3 postgres postgres   4096 Dec 27 09:26 ../
-rw-------  1 root     root        225 Dec 27 10:17 backup_label
-rw-------  1 root     root     136920 Dec 27 10:17 backup_manifest
drwx------  5 root     root       4096 Dec 27 10:17 base/
drwx------  2 root     root       4096 Dec 27 10:17 global/
drwx------  2 root     root       4096 Dec 27 10:17 pg_commit_ts/
drwx------  2 root     root       4096 Dec 27 10:17 pg_dynshmem/
drwx------  4 root     root       4096 Dec 27 10:17 pg_logical/
drwx------  4 root     root       4096 Dec 27 10:17 pg_multixact/
drwx------  2 root     root       4096 Dec 27 10:17 pg_notify/
drwx------  2 root     root       4096 Dec 27 10:17 pg_replslot/
drwx------  2 root     root       4096 Dec 27 10:17 pg_serial/
drwx------  2 root     root       4096 Dec 27 10:17 pg_snapshots/
drwx------  2 root     root       4096 Dec 27 10:17 pg_stat/
drwx------  2 root     root       4096 Dec 27 10:17 pg_stat_tmp/
drwx------  2 root     root       4096 Dec 27 10:17 pg_subtrans/
drwx------  2 root     root       4096 Dec 27 10:17 pg_tblspc/
drwx------  2 root     root       4096 Dec 27 10:17 pg_twophase/
-rw-------  1 root     root          3 Dec 27 10:17 PG_VERSION
drwx------  3 root     root       4096 Dec 27 10:17 pg_wal/
drwx------  2 root     root       4096 Dec 27 10:17 pg_xact/
-rw-------  1 root     root        337 Dec 27 10:17 postgresql.auto.conf
-rw-------  1 root     root          0 Dec 27 10:17 standby.signal
root@node2:~# 
root@node2:~# chown -R postgres:postgres /var/lib/postgresql/14/main
root@node2:~# 
root@node2:~# chmod 700 /var/lib/postgresql/14/main
root@node2:~# 
root@node2:~# systemctl start postgresql
root@node2:~# 
```

**Примечание:** При копировании командой pg_basebackup выше:

- Конфиги не теряются. В Debian/Ubuntu основные настройки лежат в /etc/postgresql/14/main/, а не в каталоге данных, так что rm внутри main их не тронет. Но если вы создавали свои файлы именно в каталоге данных (например, редактировали postgresql.conf в main), сохраните их перед удалением — с флагом -R от primary приедут только standby.signal и postgresql.auto.conf с настройками репликации.

- Не удаляйте сам каталог main, только его содержимое. pg_basebackup в Debian ругается ещё и на права (владелец должен быть postgres), поэтому команды chown и chmod 700 обязательны, если делаете это под root.

- Флаг -X stream — не обязателен, но полезен: WAL-файлы, сгенерированные во время копирования, сразу пишутся в бэкап, а не ждут архивации. Если на primary не настроен wal_keep_size/архив, без него реплика может не подняться.

- флаг -R уже делает всё нужное: создаёт файл standby.signal и прописывает primary_conninfo в postgresql.auto.conf. Пароль в primary_conninfo из -R не попадает, если вы не передали его в --conninfo — удобнее положить его в .pgpass или добавить passfile в postgresql.auto.conf, иначе реплика не подключится при автостарте.

- В случае выхода из строя master-хоста (node1), на slave-сервере (node2) в psql необхоимо выполнить команду select pg_promote();
Также можно создать триггер-файл. Если в дальнейшем хост node1 заработает корректно, то для восстановления его работы (как master-сервера) необходимо: 
Настроить сервер node1 как slave-сервер
Также с помощью команды select pg_promote(); перевести режим его работы в master



### 3.3. Проверка работы репликации

Для проверки работы репликации на Node1 создаём базу данных и в ней создаём таблицу с записью. Проверяем появление БД и таблицы с записью на реплике Node 2:

Также проверяем работу репликации командами: 
На хосте node1 в psql вводим команду: select * from pg_stat_replication;
На хосте node2 в psql вводим команду: select * from pg_stat_wal_receiver;
Вывод обеих команд должен быть не пустым. 

На Node1:

```
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(3 rows)

postgres=# CREATE DATABASE otus_test;
CREATE DATABASE
postgres=# 
postgres=# use otus_test;
ERROR:  syntax error at or near "use"
LINE 1: use otus_test;
        ^
postgres=# \c otus_test
You are now connected to database "otus_test" as user "postgres".
otus_test=# 
otus_test=# create table test (id bigint primary key);
CREATE TABLE
otus_test=# insert into test(id) values(1);
INSERT 0 1
otus_test=# select * from test;
 id 
----
  1
(1 row)

otus_test=# 
otus_test=# select * from pg_stat_replication;
otus_test=# 
otus_test=# select * from pg_stat_replication\G
invalid command \G
Try \? for help.
otus_test-# 
otus_test-# select * from pg_stat_replication;
ERROR:  syntax error at or near "select"
LINE 2: select * from pg_stat_replication;
        ^
otus_test=# 
otus_test=# select * from pg_stat_replication;
otus_test=# 
otus_test=# \x on
Expanded display is on.
otus_test=# select * from pg_stat_replication;
-[ RECORD 1 ]----+------------------------------
pid              | 4552
usesysid         | 16384
usename          | replicator
application_name | 14/main
client_addr      | 192.168.57.12
client_hostname  | 
client_port      | 44886
backend_start    | 2026-12-27 07:18:49.36009-03
backend_xmin     | 
state            | streaming
sent_lsn         | 0/3023488
write_lsn        | 0/3023488
flush_lsn        | 0/3023488
replay_lsn       | 0/3023488
write_lag        | 
flush_lag        | 
replay_lag       | 
sync_priority    | 0
sync_state       | async
reply_time       | 2026-12-27 07:39:09.322681-03

otus_test=# \x off
Expanded display is off.
otus_test=# 
otus_test=# \q
root@node1:~# 
root@node1:~#
```

На Node2:

```
root@node2:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(4 rows)

postgres=# \c otus_test
You are now connected to database "otus_test" as user "postgres".
otus_test=# 
otus_test=# \dt
        List of relations
 Schema | Name | Type  |  Owner   
--------+------+-------+----------
 public | test | table | postgres
(1 row)

otus_test=# select * from test;
 id 
----
  1
(1 row)

otus_test=# 
otus_test=#  select * from pg_stat_wal_receiver\gx
-[ RECORD 1 ]---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
pid                   | 4546
status                | streaming
receive_start_lsn     | 0/3000000
receive_start_tli     | 1
written_lsn           | 0/3023488
flushed_lsn           | 0/3023488
received_tli          | 1
last_msg_send_time    | 2026-12-27 10:39:49.256629+00
last_msg_receipt_time | 2026-12-27 10:39:49.307243+00
latest_end_lsn        | 0/3023488
latest_end_time       | 2026-12-27 10:31:48.507925+00
slot_name             | 
sender_host           | 192.168.57.11
sender_port           | 5432
conninfo              | user=replicator password=******** channel_binding=prefer dbname=replication host=192.168.57.11 port=5432 fallback_application_name=14/main sslmode=prefer sslcompression=0 sslsni=1 ssl_min_protocol_version=TLSv1.2 gssencmode=prefer krbsrvname=postgres target_session_attrs=any

otus_test=# 
```



## 4. Настраиваем резервное копирование с помощью Barman
