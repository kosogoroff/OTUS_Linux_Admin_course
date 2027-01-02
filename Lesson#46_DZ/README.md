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

### 4.1 Конфигурируем создание бэкапов с помощью Barman

На Node1 устанавливаем barman-cli , генерируем ключи для аутентификации по ключам при входе с Node1 на Barman под пользователем postgres, создаём пользователя barman
с правами суперпользователя, вносим строки для доступа пользователя barman в файл /etc/postgresql/14/main/pg_hba.conf и перегружаем сервер для применения изменений :

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh node1
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 27 02:26:26 PM UTC 2026

  System load:           0.0
  Usage of /:            16.8% of 30.34GB
  Memory usage:          14%
  Swap usage:            0%
  Processes:             149
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Sun Dec 27 12:30:10 2026 from 10.0.2.2
vagrant@node1:~$ 
vagrant@node1:~$ sudo -i
root@node1:~# 
root@node1:~# apt install barman-cli
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  barman-cli-cloud python3-argcomplete python3-barman python3-boto3 python3-botocore python3-dateutil python3-jmespath python3-psycopg2 python3-s3transfer
Suggested packages:
  python-psycopg2-doc
The following NEW packages will be installed:
  barman-cli barman-cli-cloud python3-argcomplete python3-barman python3-boto3 python3-botocore python3-dateutil python3-jmespath python3-psycopg2 python3-s3transfer
0 upgraded, 10 newly installed, 0 to remove and 226 not upgraded.
Need to get 5,098 kB of archives.
After this operation, 67.7 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-argcomplete all 1.8.1-1.5 [27.2 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-dateutil all 2.8.1-6 [78.4 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-psycopg2 amd64 2.9.2-1build2 [136 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-barman all 2.18-1 [180 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-jmespath all 0.10.0-1 [21.7 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-botocore all 1.23.34+repack-1 [4,508 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-s3transfer all 0.5.0-1 [51.5 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-boto3 all 1.20.34+dfsg-1 [68.0 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 barman-cli-cloud all 2.18-1 [20.8 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 barman-cli all 2.18-1 [5,480 B]
Fetched 5,098 kB in 4s (1,433 kB/s)   
<...>

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@node1:~# 
root@node1:~# su postgres
postgres@node1:/root$ cd
postgres@node1:~$ 
postgres@node1:~$ ssh-keygen -t rsa -b 4096
Generating public/private rsa key pair.
Enter file in which to save the key (/var/lib/postgresql/.ssh/id_rsa): 
Created directory '/var/lib/postgresql/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /var/lib/postgresql/.ssh/id_rsa
Your public key has been saved in /var/lib/postgresql/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:Qu8o3AH9V0oOEC2iF/ZyFS5pT5FIYMGxx6PoriXrI0A postgres@node1
The key's randomart image is:
+---[RSA 4096]----+
|   .==++oo       |
|   .=+o++.       |
|   oo+Xo+ . .    |
| E..o*oB + o     |
|. ...oo S +      |
|.. . . = .       |
|o o o o .        |
|.*   .           |
|=oo              |
+----[SHA256]-----+
postgres@node1:~$ 
postgres@node1:~$ cat ~/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC1FhZo7finU72h/B3N8jiVAcvdbYONnpYHqCDUsyCIlL/ObDTzCm1ibgAHU4UTtiBXUV0ipGhqkyCPpUaCtfMi2MCmgyfdXYzx/72K2s4LG3tX8LK7qEMQLRS8rCR6XNeOIaHtUBtqHe/DO5+q/tWYY1J/RP4dup1kcaHOaLk8Uzts8W/Z6GYzTALqjDg05ICNSVWuYMGLX5TT0gaGxTG3h0J+ybInVwvnIr6q0npNKOp65JQ0L1G+5tlVJsVqULtHjBGJJktmf51iSG1H4Epr14MIZspgKo65eMdxg68NpTjjjVDybNUIWtoI1JGgTX0dUCZRzqbroS4waCrC426DSlbAxWQx49djP/bq3TcFf+fpYt5gtfDX5j/EFIc4ynjFMZvUZH3ibNPiPS9m/FdQPk6WX5lDQS1kVsFV9wXvBH5d3rmXzIsAHZ1G/Moi269F2oywk9LdJL4+Vf0nug3QqqqqDII8C90d5k2rD6KbzjPdQEIqBG8U5oA1+W9fOCKH97tVQc6rt/bhBrSLRMlvDBeQfzouQ5NFoTusBtmeFtGTKv//nzQJuF9vAsXYdMS48hnWvvpKotyeqLP1gDNI64dUh/6gu+Zzxyr4+NBIDFuG90KtfBawj37HP8HUjyXWmVklbRvsTrkWz1vo2bePlUdxVhEjsO+qn4QpqwYheQ== postgres@node1
postgres@node1:~$
postgres@node1:~$ psql -u postgres
/usr/lib/postgresql/14/bin/psql: invalid option -- 'u'
Try "psql --help" for more information.
postgres@node1:~$ psql -U postgres
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# CREATE USER barman WITH REPLICATION,SUPERUSER Encrypted PASSWORD 'Otus2022!';
CREATE ROLE
postgres=# 
postgres=# \du
                                    List of roles
 Role name  |                         Attributes                         | Member of 
------------+------------------------------------------------------------+-----------
 barman     | Superuser, Replication                                     | {}
 postgres   | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 replicator | Replication                                                | {}

postgres=#
postgres=# \q
postgres@node1:~$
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
host    all             barman          192.168.57.13/32        scram-sha-256
host    replication     barman          192.168.57.13/32        scram-sha-256

root@node1:~#  
root@node1:~# systemctl restart postgresql
root@node1:~#

# Копируем публичный ключ на Barman:

barman@barman:~$ vi /var/lib/barman/.ssh/authorized_keys
barman@barman:~$ 
barman@barman:~$ cat /var/lib/barman/.ssh/authorized_keys
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC1FhZo7finU72h/B3N8jiVAcvdbYONnpYHqCDUsyCIlL/ObDTzCm1ibgAHU4UTtiBXUV0ipGhqkyCPpUaCtfMi2MCmgyfdXYzx/72K2s4LG3tX8LK7qEMQLRS8rCR6XNeOIaHtUBtqHe/DO5+q/tWYY1J/RP4dup1kcaHOaLk8Uzts8W/Z6GYzTALqjDg05ICNSVWuYMGLX5TT0gaGxTG3h0J+ybInVwvnIr6q0npNKOp65JQ0L1G+5tlVJsVqULtHjBGJJktmf51iSG1H4Epr14MIZspgKo65eMdxg68NpTjjjVDybNUIWtoI1JGgTX0dUCZRzqbroS4waCrC426DSlbAxWQx49djP/bq3TcFf+fpYt5gtfDX5j/EFIc4ynjFMZvUZH3ibNPiPS9m/FdQPk6WX5lDQS1kVsFV9wXvBH5d3rmXzIsAHZ1G/Moi269F2oywk9LdJL4+Vf0nug3QqqqqDII8C90d5k2rD6KbzjPdQEIqBG8U5oA1+W9fOCKH97tVQc6rt/bhBrSLRMlvDBeQfzouQ5NFoTusBtmeFtGTKv//nzQJuF9vAsXYdMS48hnWvvpKotyeqLP1gDNI64dUh/6gu+Zzxyr4+NBIDFuG90KtfBawj37HP8HUjyXWmVklbRvsTrkWz1vo2bePlUdxVhEjsO+qn4QpqwYheQ== postgres@node1
barman@barman:~$
```

На ВМ Barman устанавливаем Barman и PostgreSQL client , генерируем ключи для аутентификации по ключам при входе с Node1 на Barman под пользователем barman:

```
root@barman:~# apt install barman-cli barman postgresql
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  barman-cli-cloud libcommon-sense-perl libjson-perl libjson-xs-perl libllvm14 libpq5 libsensors-config libsensors5
  libtypes-serialiser-perl postgresql-14 postgresql-client-14 postgresql-client-common postgresql-common python3-argcomplete
  python3-barman python3-boto3 python3-botocore python3-dateutil python3-jmespath python3-psycopg2 python3-s3transfer ssl-cert
  sysstat
Suggested packages:
  repmgr lm-sensors postgresql-doc postgresql-doc-14 python-psycopg2-doc isag
The following NEW packages will be installed:
  barman barman-cli barman-cli-cloud libcommon-sense-perl libjson-perl libjson-xs-perl libllvm14 libpq5 libsensors-config
  libsensors5 libtypes-serialiser-perl postgresql postgresql-14 postgresql-client-14 postgresql-client-common postgresql-common
  python3-argcomplete python3-barman python3-boto3 python3-botocore python3-dateutil python3-jmespath python3-psycopg2
  python3-s3transfer ssl-cert sysstat
0 upgraded, 26 newly installed, 0 to remove and 226 not upgraded.
Need to get 47.8 MB of archives.
After this operation, 230 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-argcomplete all 1.8.1-1.5 [27.2 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-dateutil all 2.8.1-6 [78.4 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 libpq5 amd64 14.25-0ubuntu0.22.04.2 [160 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-psycopg2 amd64 2.9.2-1build2 [136 kB]
<...>
root@barman:~# 
root@barman:~# su barman
barman@barman:/root$ cd
barman@barman:~$ ssh-keygen -t rsa -b 4096
Generating public/private rsa key pair.
Enter file in which to save the key (/var/lib/barman/.ssh/id_rsa): 
Created directory '/var/lib/barman/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /var/lib/barman/.ssh/id_rsa
Your public key has been saved in /var/lib/barman/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:thIoxcL0qJGUdh+ucEZhgXeAi2VMjwMqugaAlFMG4RA barman@barman
The key's randomart image is:
+---[RSA 4096]----+
|EO@B+            |
|B%*X o           |
|X+% O .          |
|== * +           |
|+ = o . S        |
|.. o   o .       |
|..    . .        |
|.      .         |
|                 |
+----[SHA256]-----+
barman@barman:~$
barman@barman:~$ cat ~/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC1XIQ86cjRN+E0DTmrvWqkWTsLjzGzcrhYhwhvttMbLqjOlwPGG60BAYJEEiSDTyJP59vqXIPHBRW+9NSQ6Ns+wg63Rh+xhH5/hvgAzHJfLNhm1sXi/hDWeKJT0zEPWLm97MTesiyONm48+77z3C76nMxNz9a1Vp42AyZtdepu17FDyoPtuoenUIeoVqLz/bVyWU6QaDerTNO1WQrTO3Oxeqy6GXn5xI2tQHTZzF1SuFOv87if5yNFXMZ7lXjLecNSYYhW0n8ZfJpTdIZAHw8gAWI31vzfzu2mmjsNmnwAOFjCh1afq4z3vXcIbtXZx1uUkFMuum+pqbjjfv9gzNBH3ru5Lnaac44cjDJUYDUZY/tZ5rD4RR8fUTQCcQ5wyQmVBFzx7x6QRM//Mk3gFILAwvPLdMnFWK2k9mgakcvWphCf/2odIrFv8RFjUDTUVWjVdBaaJBdVrOy+NfPddDy1zY3iUqk6c7FE6SEGzdXhoL0L1VUOsAGqDiM3ybhw7TG4fpAkb9o9jWd/UUhZ7QCZqF+dXPwuMgEmxlWpnOpEorHV1Bi85cGBt0DZ9v/f0bdidQ+eiGjrAPdEfkn5SO2pkn791fVbL5CX2SHpv1l317Gt1HDs2W9oh9HdFTtEYyX+AnGIfO9VAlolrHxXDs/mcgRFPiwHy404SlEe3+4sAw== barman@barman
barman@barman:~$
barman@barman:~$ vi ~/.pgpass
barman@barman:~$ 
barman@barman:~$ chmod 600 ~/.pgpass
barman@barman:~$ ls -al ~/.pgpass
-rw------- 1 barman barman 38 Dec 27 14:54 /var/lib/barman/.pgpass
barman@barman:~$ 
barman@barman:/root$ cat ~/.pgpass
192.168.57.11:5432:*:barman:Otus2022!
barman@barman:/root$


# Копируем публичный ключ на Node1:

postgres@node1:~$ vi /var/lib/postgresql/.ssh/authorized_keys
postgres@node1:~$
postgres@node1:~$ cat /var/lib/postgresql/.ssh/authorized_keys
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC1XIQ86cjRN+E0DTmrvWqkWTsLjzGzcrhYhwhvttMbLqjOlwPGG60BAYJEEiSDTyJP59vqXIPHBRW+9NSQ6Ns+wg63Rh+xhH5/hvgAzHJfLNhm1sXi/hDWeKJT0zEPWLm97MTesiyONm48+77z3C76nMxNz9a1Vp42AyZtdepu17FDyoPtuoenUIeoVqLz/bVyWU6QaDerTNO1WQrTO3Oxeqy6GXn5xI2tQHTZzF1SuFOv87if5yNFXMZ7lXjLecNSYYhW0n8ZfJpTdIZAHw8gAWI31vzfzu2mmjsNmnwAOFjCh1afq4z3vXcIbtXZx1uUkFMuum+pqbjjfv9gzNBH3ru5Lnaac44cjDJUYDUZY/tZ5rD4RR8fUTQCcQ5wyQmVBFzx7x6QRM//Mk3gFILAwvPLdMnFWK2k9mgakcvWphCf/2odIrFv8RFjUDTUVWjVdBaaJBdVrOy+NfPddDy1zY3iUqk6c7FE6SEGzdXhoL0L1VUOsAGqDiM3ybhw7TG4fpAkb9o9jWd/UUhZ7QCZqF+dXPwuMgEmxlWpnOpEorHV1Bi85cGBt0DZ9v/f0bdidQ+eiGjrAPdEfkn5SO2pkn791fVbL5CX2SHpv1l317Gt1HDs2W9oh9HdFTtEYyX+AnGIfO9VAlolrHxXDs/mcgRFPiwHy404SlEe3+4sAw== barman@barman
postgres@node1:~$ 


# После этого проверяем доступ с Barman к PostgreSQL серверу под пользователем barman без ввода пароля :

barman@barman:~$ psql -h 192.168.57.11 -U barman -d postgres
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=> \q
barman@barman:~$ 
barman@barman:~$ psql -h 192.168.57.11 -U barman -c "IDENTIFY_SYSTEM" replication=1
      systemid       | timeline |  xlogpos  | dbname 
---------------------+----------+-----------+--------
 7723911270297575254 |        1 | 0/303D550 | 
(1 row)

barman@barman:~$

```

На хосте Barman создаём файлы конфигураций (владельцем конфигураций является пользователь barman):

```
barman@barman:/root$ cat /etc/barman.conf
 [barman]
#Указываем каталог, в котором будут храниться бекапы
barman_home = /var/lib/barman
#Указываем каталог, в котором будут храниться файлы конфигурации бекапов
configuration_files_directory = /etc/barman.d
#пользователь, от которого будет запускаться barman
barman_user = barman
#расположение файла с логами
log_file = /var/log/barman/barman.log
#Используемый тип сжатия
compression = gzip
#Используемый метод бекапа
backup_method = rsync
archiver = on
retention_policy = REDUNDANCY 3
immediate_checkpoint = true
#Глубина архива
last_backup_maximum_age = 4 DAYS
minimum_redundancy = 1
barman@barman:/root$ 
barman@barman:/root$ ls -al /etc/barman.conf
-rw-r--r-- 1 barman barman 816 Dec 27 14:59 /etc/barman.conf
barman@barman:/root$
barman@barman:/root$
barman@barman:/root$ cat /etc/barman.d/node1.conf
[node1]
#Описание задания
description = "backup node1"
#Команда подключения к хосту node1
ssh_command = ssh postgres@192.168.57.11 
#Команда для подключения к postgres-серверу
conninfo = host=192.168.57.11 user=barman port=5432 dbname=postgres
retention_policy_mode = auto
retention_policy = RECOVERY WINDOW OF 7 days
wal_retention_policy = main
streaming_archiver=on
#Указание префикса, который будет использоваться как $PATH на хосте node1
path_prefix = /usr/pgsql-14/bin/
#настройки слота
create_slot = auto
slot_name = node1
#Команда для потоковой передачи от postgres-сервера
streaming_conninfo = host=192.168.57.11 user=barman 
#Тип выполняемого бекапа
backup_method = postgres
archiver = off
barman@barman:/root$ 
barman@barman:/root$ ls -al /etc/barman.d/node1.conf
-rw-r--r-- 1 barman barman 890 Dec 27 15:34 /etc/barman.d/node1.conf
barman@barman:/root$ 

```

### 4.2 Проверяем создание бэкапов и восстановление из них с помощью Barman

#### 4.2.1 Запуск процесса приёма логов

Переключаем и запускаем процесс приёма логов, проверяем состояние :

```
root@barman:~# barman switch-wal node1
The WAL file 000000010000000000000003 has been closed on server 'node1'
root@barman:~# 
root@barman:~# barman check node1
Server node1:
	PostgreSQL: OK
	superuser or standard user with backup privileges: OK
	PostgreSQL streaming: OK
	wal_level: OK
	replication slot: OK
	directories: OK
	retention policy settings: OK
	backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)
	backup minimum size: OK (0 B)
	wal maximum age: OK (no last_wal_maximum_age provided)
	wal size: OK (0 B)
	compression settings: OK
	failed backups: OK (there are 0 failed backups)
	minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)
	pg_basebackup: OK
	pg_basebackup compatible: OK
	pg_basebackup supports tablespaces mapping: OK
	systemid coherence: OK (no system Id stored on disk)
	pg_receivexlog: OK
	pg_receivexlog compatible: OK
	receive-wal running: OK
	archiver errors: OK
root@barman:~# 
root@barman:~# barman cron
Starting WAL archiving for server node1
root@barman:~#
```

#### 4.2.2 Создание тестовой базы данных в PostgreSQL на Node1

На Node1 PostgreSQL создаём дополнительную базу данных и в ней создаём таблицу с записью:

```
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# CREATE DATABASE otus;
CREATE DATABASE
postgres=# 
postgres=# \c otus
You are now connected to database "otus" as user "postgres".
otus=# 
otus=# CREATE TABLE test (id int, name varchar(30));
CREATE TABLE
otus=# 
otus=# INSERT INTO test VALUES (1, 'alex'); 
INSERT 0 1
otus=# 
otus=# select * from test;
 id | name 
----+------
  1 | alex
(1 row)

otus=# \q
root@node1:~# 
postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus      | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(5 rows)

postgres=#
```

#### 4.2.3 Создание бэкапа кластера Node1 с помощью Barman

После этого на хосте Barman создаём бэкап кластера PosgreSQL хоста Node1:

```
root@barman:~# barman backup node1
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20261227T150909
Backup start at LSN: 0/4000148 (000000010000000000000004, 00000148)
Starting backup copy via pg_basebackup for 20261227T150909
WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:
	/etc/postgresql/14/main/postgresql.conf
	/etc/postgresql/14/main/pg_hba.conf
	/etc/postgresql/14/main/pg_ident.conf

Copy done (time: 3 seconds)
Finalising the backup.
This is the first backup for server node1
WAL segments preceding the current backup have been found:
	000000010000000000000003 from server node1 has been removed
Backup size: 42.1 MiB
Backup end at LSN: 0/6000000 (000000010000000000000005, 00000000)
Backup completed (start time: 2026-12-27 15:09:09.836562, elapsed time: 4 seconds)
Processing xlog segments from streaming for node1
	000000010000000000000004
	000000010000000000000005
root@barman:~#
root@barman:~# barman list-backup node1
node1 20261227T150909 - Sun Dec 27 12:09:13 2026 - Size: 42.2 MiB - WAL Size: 0 B
root@barman:~# 
```

#### 4.2.4 Удаление тестовых баз данных в PostgreSQL на Node1

Затем на хосте Node1 в PostgreSQL server удаляем ранее созданные базы данных otus и otus_test:

```
postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus      | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(5 rows)

postgres=# 
postgres=# DROP DATABASE otus;
DROP DATABASE
postgres=# 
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

postgres=# DROP DATABASE otus_test;
DROP DATABASE
postgres=# 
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

postgres=# 
```

В выводе выше видно, что обе созданные базы данных otus и otus_test удалены.


#### 4.2.5 Восстановление тестовой базы данных в PostgreSQL на Node1

После удаления баз данных восстанавливаем кластер на Node1 из ранее сделанного в пункте 4.2.3 бэкапа на хосте Barman:

```
root@barman:~# barman list-backup node1
node1 20261227T150909 - Sun Dec 27 12:09:13 2026 - Size: 42.2 MiB - WAL Size: 0 B
root@barman:~# 
root@barman:~# barman recover node1 20261227T150909 /var/lib/postgresql/14/main/ --remote-ssh-comman "ssh postgres@192.168.57.11"
The authenticity of host '192.168.57.11 (192.168.57.11)' can't be established.
ED25519 key fingerprint is SHA256:CifvuKnCFUxaTaHjJPvXJRQcfQVeROGRu5rhIY1FQYs.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Starting remote restore for server node1 using backup 20261227T150909
Destination directory: /var/lib/postgresql/14/main/
Remote command: ssh postgres@192.168.57.11
Copying the base backup.
Copying required WAL segments.
Generating archive status files
Identify dangerous settings in destination directory.

WARNING
The following configuration files have not been saved during backup, hence they have not been restored.
You need to manually restore them in order to start the recovered PostgreSQL instance:

    postgresql.conf
    pg_hba.conf
    pg_ident.conf

Recovery completed (start time: 2026-12-27 15:14:55.332437, elapsed time: 11 seconds)

Your PostgreSQL server has been successfully prepared for recovery!
root@barman:~#
```

#### 4.2.6 Проверяем восстановленные из бэкапа базы данных на Node1

Наконец, после восстановления кластера баз данных на Node1 перезагружаем PostgreSQL server, после этого
проверяем успешное восстановление ранее удалённых баз данных и таблиц:

```
root@node1:~# systemctl restart postgresql
root@node1:~# 
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus      | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(5 rows)

postgres=# 
postgres=# \c otus
You are now connected to database "otus" as user "postgres".
otus=# 
otus=# select * from test;
 id | name 
----+------
  1 | alex
(1 row)

otus=# \q
root@node1:~#
postgres=# \q
root@node1:~#
```

В выводе выше видно, что после восстановления БД на Node1 из бэкапа и перезагрузки сервера PostgreSQL ранее
удалённые базы данных otus и otus_test успешно восстановлены.

**Вывод:** бэкап кластера PosgreSQL Node1 с помощью утилиты Barman успешно создан на ВМ Barman, 
кластер баз данных PosgreSQL Node1 успешно восстановлен из бэкапа.


## 5. Конфигурирование репликации и бэкапа с помощью провизионинга ansible

Готовый репозиторий для развёртывания стенда с выполненным домашним заданием выложен по ссылке:

https://github.com/kosogoroff/postgresql_lab.git


### 5.1 Файлы проекта 

Ниже представлены файлы для создания ВМ средствами vagrant и конфигурирования всех вышепересисленных действия с помощью ansible

Общая структура проекта представлена ниже (стандартными командами ansible 'ansible-galaxy init <имя_роли>' созданы 3 роли
install_postgres , postgres_replication , install_barman):

```
[admin_insta11@mv334 postgresql_lab]$ tree
.
├── ansible
│   ├── hosts
│   ├── install_barman
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── templates
│   │   │   ├── barman.conf.j2
│   │   │   └── node1.conf.j2
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   ├── install_postgres
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   ├── postgres_replication
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── templates
│   │   │   ├── pg_hba.conf.j2
│   │   │   └── postgresql.conf.j2
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   └── provision.yml
└── Vagrantfile

24 directories, 31 files
```

### 5.1.1 Основные файлы vagrant и ansible

Ниже приведены:

- Vagrantfile - для создания трёх ВМ и запуска провизионинга ansible;

- provision.yml - основной плейбук для запуска трёх ролей;

- hosts - файл инвентаря 

```
[admin_insta11@mv334 postgresql_lab]$ cat Vagrantfile 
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
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/provision.yml 
- name: Postgres
  hosts: all
  become: yes
  tasks:
  #Устанавливаем vim и telnet (для более удобной работы с хостами)
  - name: install base tools
    apt:
      name:
        - vim
        - telnet
      state: present
      update_cache: true

#Запуск ролей install_postgres и postgres_replication на хостах node1 и node2
- name: install postgres 14 and set up replication
  hosts: node1,node2
  become: yes
  roles:
   - install_postgres
   - postgres_replication

#Запуск роли install_barman на всех хостах
- name: set up backup
  hosts: all
  become: yes
  roles:
   - install_barman
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/hosts
[servers]
node1 ansible_host=192.168.57.11 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/node1/virtualbox/private_key 
node2 ansible_host=192.168.57.12 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/node2/virtualbox/private_key 
barman ansible_host=192.168.57.13 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/barman/virtualbox/private_key
[admin_insta11@mv334 postgresql_lab]$ 

```


### 5.1.2 Файлы роли install_postgres

Ниже приведены файлы для роли install_postgres:

```
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_postgres/tasks/main.yml 
---  
  # Устанавливаем postgresql14-server
  - name: install postgresql-server 14
    apt: 
      name: 
          - postgresql 
          - postgresql-contrib
      state: present
      update_cache: true
  
  # Запускаем postgresql-14
  - name: enable and start service
    service:
      name: postgresql
      state: started
      enabled: true
```


### 5.1.3 Файлы роли postgres_replication

Ниже приведены файлы для роли postgres_replication:

```
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_postgres/tasks/main.yml 
---  
  # Устанавливаем postgresql14-server
  - name: install postgresql-server 14
    apt: 
      name: 
          - postgresql 
          - postgresql-contrib
      state: present
      update_cache: true
  
  # Запускаем postgresql-14
  - name: enable and start service
    service:
      name: postgresql
      state: started
      enabled: true
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/postgres_replication/defaults/main.yml 
---
# defaults file for postgres_replicationz
replicator_password: 'Otus2022!'
master_ip: '192.168.57.11'
slave_ip: '192.168.57.12'
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/postgres_replication/templates/postgresql.conf.j2 
#Указываем ip-адреса, на которых postgres будет слушать трафик на порту 5432 (параметр port)
listen_addresses = 'localhost, {{ ansible_host }}'
#Указываем порт порт postgres
port = 5432 
#Устанавливаем максимально 100 одновременных подключений
max_connections = 100
data_directory = '/var/lib/postgresql/14/main'
hba_file = '/etc/postgresql/14/main/pg_hba.conf'
ident_file = '/etc/postgresql/14/main/pg_ident.conf'
external_pid_file = '/var/run/postgresql/14-main.pid'
log_directory = 'log' 
log_filename = 'postgresql-%a.log' 
log_rotation_age = 1d 
log_rotation_size = 0 
log_truncate_on_rotation = on 
max_wal_size = 1GB
min_wal_size = 80MB
log_line_prefix = '%m [%p] ' 
#Указываем часовой пояс для Москвы
log_timezone = 'UTC+3'
timezone = 'UTC+3'
datestyle = 'iso, mdy'
lc_messages = 'en_US.UTF-8'
lc_monetary = 'en_US.UTF-8' 
lc_numeric = 'en_US.UTF-8' 
lc_time = 'en_US.UTF-8' 
default_text_search_config = 'pg_catalog.english'
#можно или нет подключаться к postgresql для выполнения запросов в процессе восстановления; 
hot_standby = on
#Включаем репликацию
wal_level = replica
#Количество планируемых слейвов
max_wal_senders = 3
#Максимальное количество слотов репликации
max_replication_slots = 3
#будет ли сервер slave сообщать мастеру о запросах, которые он выполняет.
hot_standby_feedback = on
#Включаем использование зашифрованных паролей
password_encryption = scram-sha-256
[admin_insta11@mv334 postgresql_lab]$
[admin_insta11@mv334 postgresql_lab]$
[admin_insta11@mv334 postgresql_lab]$ cat ansible/postgres_replication/templates/pg_hba.conf.j2 
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# "local" is for Unix domain socket connections only
local   all                  all                                                peer
# IPv4 local connections:
host    all                  all             127.0.0.1/32              scram-sha-256
# IPv6 local connections:
host    all                  all             ::1/128                       scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication      all                                                peer
host    replication     all             127.0.0.1/32               scram-sha-256
host    replication     all             ::1/128                        scram-sha-256
host    replication     replication     {{ master_ip }}/32        scram-sha-256
host    replication     replication     {{ slave_ip }}/32        scram-sha-256
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$
[admin_insta11@mv334 postgresql_lab]$ cat ansible/postgres_replication/tasks/main.yml 
---
# Установка python-пакетов для модулей psql
  - name: install base tools
    apt:
      name:
        - python3-pexpect
        - python3-psycopg2
      state: present
      update_cache: true

# Установка пакета acl с setfacl, иначе следующая задача завершается с ошибкой
  - name: install acl for become_user
    apt:
      name: acl
      state: present

  - name: ensure postgresql is running on node1
    service:
      name: postgresql
      state: started
    when: (ansible_hostname == "node1")

#CREATE USER replicator WITH REPLICATION Encrypted PASSWORD 'Otus2022!';
  - name: Create replicator user
    become_user: postgres
    postgresql_user:
      name: replication
      password: '{{ replicator_password }}'
      role_attr_flags: REPLICATION 
    ignore_errors: true
    when: (ansible_hostname == "node1")

  #Останавливаем postgresql-14 на хосте node2
  - name: stop postgresql-server on node2
    service: 
      name: postgresql
      state: stopped
    when: (ansible_hostname == "node2")

  #Копируем конфигурационный файл postgresql.conf
  - name: copy postgresql.conf
    template:
      src: postgresql.conf.j2
      dest: /etc/postgresql/14/main/postgresql.conf
      owner: postgres
      group: postgres
      mode: '0600'
    when: (ansible_hostname == "node1")
  
  #Копируем конфигурационный файл pg_hba.conf
  - name: copy pg_hba.conf
    template:
      src: pg_hba.conf.j2
      dest: /etc/postgresql/14/main/pg_hba.conf
      owner: postgres
      group: postgres
      mode: '0600'
    when: (ansible_hostname == "node1")
   #Перезапускаем службу  postgresql-14
  - name: restart postgresql-server on node1
    service: 
      name: postgresql
      state: restarted
    when: (ansible_hostname == "node1")

  #Удаляем содержимое каталога /var/lib/postgresql/14/main/
  - name: Remove files from data catalog
    file:
      path: /var/lib/postgresql/14/main/
      state: absent
    when: (ansible_hostname == "node2")

  #Копируем данные с node1 на node2
  - name: copy files from master to slave
    become_user: postgres
    expect:
      command: 'pg_basebackup -h {{ master_ip }} -U  replication -p 5432 -D /var/lib/postgresql/14/main/ -R -P'
      responses: 
        '.*Password*': "{{ replicator_password }}"
    when: (ansible_hostname == "node2")

  #Копируем конфигурационный файл postgresql.conf
  - name: copy postgresql.conf
    template:
      src: postgresql.conf.j2
      dest:  /etc/postgresql/14/main/postgresql.conf
      owner: postgres
      group: postgres
      mode: '0600'
    when: (ansible_hostname == "node2")

  #Копируем конфигурационный файл pg_hba.conf
  - name: copy pg_hba.conf
    template:
      src: pg_hba.conf.j2
      dest:  /etc/postgresql/14/main/pg_hba.conf
      owner: postgres
      group: postgres
      mode: '0600'
    when: (ansible_hostname == "node2")
   
  #Запускаем службу postgresql-14 на хосте node2
  - name: start postgresql-server on node2
    service: 
      name: postgresql
      state: started
    when: (ansible_hostname == "node2")
[admin_insta11@mv334 postgresql_lab]$ 
```


### 5.1.4 Файлы роли install_barman

Ниже приведены файлы для роли install_barman:

```
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_barman/templates/.pgpass.j2 
{{ master_ip }}:5432:*:{{ barman_user }}:{{ barman_user_password }}
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_barman/templates/barman.conf.j2 
 [barman]
#Указываем каталог, в котором будут храниться бекапы
barman_home = /var/lib/barman
#Указываем каталог, в котором будут храниться файлы конфигурации бекапов
configuration_files_directory = /etc/barman.d
#пользователь, от которого будет запускаться barman
barman_user = {{ barman_user }}
#расположение файла с логами
log_file = /var/log/barman/barman.log
#Используемый тип сжатия
compression = gzip
#Используемый метод бекапа
backup_method = rsync
archiver = on
retention_policy = REDUNDANCY 3
immediate_checkpoint = true
#Глубина архива
last_backup_maximum_age = 4 DAYS
minimum_redundancy = 1
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_barman/templates/node1.conf.j2 
[node1]
#Описание задания
description = "backup node1"
#Команда подключения к хосту node1
ssh_command = ssh {{ master_user }}@{{ master_ip }} 
#Команда для подключения к postgres-серверу
conninfo = host={{ master_ip }} user={{ barman_user }} port=5432 dbname=postgres
retention_policy_mode = auto
retention_policy = RECOVERY WINDOW OF 7 days
wal_retention_policy = main
streaming_archiver=on
#Указание префикса, который будет использоваться как $PATH на хосте node1
path_prefix = /usr/pgsql-14/bin/
#настройки слота
create_slot = auto
slot_name = node1
#Команда для потоковой передачи от postgres-сервера
streaming_conninfo = host={{ master_ip }} user={{ barman_user }}
#Тип выполняемого бекапа
backup_method = postgres
archiver = off
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ 
[admin_insta11@mv334 postgresql_lab]$ cat ansible/install_barman/tasks/main.yml 
---
# Установка необходимых пакетов для работы с postgres и пользователями
  - name: install base tools
    apt:
      name:
        - python3-pexpect
        - python3-psycopg2
        - bash-completion 
        - wget 
      state: present
      update_cache: true

  - name: install acl for become_user
    apt:
      name: acl
      state: present

  #  Установка пакетов barman и postgresql-client на сервер barman 
  - name: install barman and postgresql packages on barman
    apt:
      name:
        - barman
        - barman-cli
        - postgresql
      state: present
      update_cache: true
    when: (ansible_hostname == "barman")

 #  Установка пакетов barman-cli на серверах node1 и node2 
  - name: install barman-cli and postgresql packages on nodes
    apt:
      name:
        - barman-cli
      state: present
      update_cache: true
    when: (ansible_hostname != "barman")

#  Генерируем SSH-ключ для пользователя postgres на хосте node1
  - name: generate SSH key for postgres
    user:
      name: postgres
      generate_ssh_key: yes
      ssh_key_type: rsa
      ssh_key_bits: 4096
      force: no
    when: (ansible_hostname == "node1")
 
#  Генерируем SSH-ключ для пользователя barman на хосте barman
  - name: generate SSH key for barman
    user:
      name: barman
      uid: 994
      shell: /bin/bash
      generate_ssh_key: yes
      ssh_key_type: rsa
      ssh_key_bits: 4096
      force: no
    when: (ansible_hostname == "barman")

  #  Забираем содержимое открытого ключа postgres c хоста node1
  - name: fetch all public ssh keys node1
    shell: cat /var/lib/postgresql/.ssh/id_rsa.pub
    register: ssh_keys
    when: (ansible_hostname == "node1")

  #  Копируем ключ с barman на node1
  - name: transfer public key to barman
    delegate_to: barman
    authorized_key:
      key: "{{ ssh_keys.stdout }}"
      comment: "{{ansible_hostname}}"
      user: barman
    when: (ansible_hostname == "node1")

  #  Забираем содержимое открытого ключа barman c хоста barman 
  - name: fetch all public ssh keys barman
    shell: cat /var/lib/barman/.ssh/id_rsa.pub
    register: ssh_keys
    when: (ansible_hostname == "barman")

 #  Копируем ключ с node1 на barman
  - name: transfer public key to barman
    delegate_to: node1
    authorized_key:
      key: "{{ ssh_keys.stdout }}"
      comment: "{{ansible_hostname}}"
      user: postgres
    when: (ansible_hostname == "barman")

  #CREATE USER barman SUPERUSER;
  - name: Create barman user
    become_user: postgres
    postgresql_user:
      name: barman
      password: '{{ barman_user_password }}'
      role_attr_flags: SUPERUSER 
    ignore_errors: true
    when: (ansible_hostname == "node1")

   # Добавляем разрешения для подключения с хоста barman
  - name: Add permission for barman
    lineinfile:
      path: /etc/postgresql/14/main/pg_hba.conf
      line: 'host    all   {{ barman_user }}    {{ barman_ip }}/32    scram-sha-256'
    when: (ansible_hostname == "node1") or
          (ansible_hostname == "node2") 

  # Добавляем разрешения для подключения с хоста barman
  - name: Add permission for barman
    lineinfile:
      path: /etc/postgresql/14/main/pg_hba.conf
      line: 'host    replication   {{ barman_user }}    {{ barman_ip }}/32    scram-sha-256'
    when: (ansible_hostname == "node1") or
          (ansible_hostname == "node2") 

  # Перезагружаем службу postgresql-server
  - name: restart postgresql-server on node1
    service: 
      name: postgresql
      state: restarted
    when: (ansible_hostname == "node1")

  # Создаём БД otus;
  - name: Create DB for backup
    become_user: postgres
    postgresql_db:
      name: otus
      encoding: UTF-8
      template: template0
      state: present
    when: (ansible_hostname == "node1")

  # Создаем таблицу test1 в БД otus;
  - name: Add tables to otus_backup
    become_user: postgres
    postgresql_table:
      db: otus
      name: test1
      state: present
    when: (ansible_hostname == "node1")

  # Копируем файл .pgpass
  - name: copy .pgpass
    template:
      src: .pgpass.j2
      dest: /var/lib/barman/.pgpass
      owner: barman
      group: barman
      mode: '0600'
    when: (ansible_hostname == "barman")

  # Копируем файл barman.conf
  - name: copy barman.conf
    template:
      src: barman.conf.j2
      dest: /etc/barman.conf 
      owner: barman
      group: barman
      mode: '0755'
    when: (ansible_hostname == "barman")

 # Копируем файл node1.conf
  - name: copy node1.conf
    template:
      src: node1.conf.j2
      dest: /etc/barman.d/node1.conf
      owner: barman
      group: barman
      mode: '0755'
    when: (ansible_hostname == "barman")

  - name: barman cron
    become_user: barman
    command: barman cron
    when: (ansible_hostname == "barman")

  - name: barman switch-wal node1
    become_user: barman
    shell: barman switch-wal node1 --force --archive
    when: (ansible_hostname == "barman")

  - name: barman cron after switch
    become_user: barman
    shell: barman cron
    when: (ansible_hostname == "barman")
[admin_insta11@mv334 postgresql_lab]$ 
```

Поле запуска ВМ успешно создаются и конфигурируются:

```
[admin_insta11@mv334 postgresql_lab]$ VAGRANT_BOX=ubuntu-22.04-virtualbox vagrant up
Bringing machine 'node1' up with 'virtualbox' provider...
Bringing machine 'node2' up with 'virtualbox' provider...
Bringing machine 'barman' up with 'virtualbox' provider...
==> node1: Importing base box 'ubuntu-22.04-virtualbox'...
==> node1: Matching MAC address for NAT networking...
==> node1: Setting the name of the VM: postgresql_lab_node1_1798439035772_84590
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
    node1: Warning: Connection reset. Retrying...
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
==> node2: Setting the name of the VM: postgresql_lab_node2_1798439134206_75651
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
==> barman: Setting the name of the VM: postgresql_lab_barman_1798439227340_46902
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
    barman: Running ansible-playbook...

PLAY [Postgres] ****************************************************************

TASK [Gathering Facts] *********************************************************
ok: [barman]
ok: [node2]
ok: [node1]

TASK [install base tools] ******************************************************
ok: [node1]
ok: [barman]
ok: [node2]

PLAY [install postgres 14 and set up replication] ******************************

TASK [Gathering Facts] *********************************************************
ok: [node1]
ok: [node2]

TASK [install_postgres : install postgresql-server 14] *************************
changed: [node2]
changed: [node1]

TASK [install_postgres : enable and start service] *****************************
ok: [node2]
ok: [node1]

TASK [postgres_replication : install base tools] *******************************
changed: [node2]
changed: [node1]

TASK [postgres_replication : install acl for become_user] **********************
changed: [node1]
changed: [node2]

TASK [postgres_replication : ensure postgresql is running on node1] ************
skipping: [node2]
ok: [node1]

TASK [postgres_replication : Create replicator user] ***************************
skipping: [node2]
[WARNING]: Module remote_tmp /var/lib/postgresql/.ansible/tmp did not exist and
was created with a mode of 0700, this may cause issues when running as another
user. To avoid this, create the remote_tmp dir with the correct permissions
manually
changed: [node1]

TASK [postgres_replication : stop postgresql-server on node2] ******************
skipping: [node1]
changed: [node2]

TASK [postgres_replication : copy postgresql.conf] *****************************
skipping: [node2]
changed: [node1]

TASK [postgres_replication : copy pg_hba.conf] *********************************
skipping: [node2]
changed: [node1]

TASK [postgres_replication : restart postgresql-server on node1] ***************
skipping: [node2]
changed: [node1]

TASK [postgres_replication : Remove files from data catalog] *******************
skipping: [node1]
changed: [node2]

TASK [postgres_replication : copy files from master to slave] ******************
skipping: [node1]
changed: [node2]

TASK [postgres_replication : copy postgresql.conf] *****************************
skipping: [node1]
changed: [node2]

TASK [postgres_replication : copy pg_hba.conf] *********************************
skipping: [node1]
changed: [node2]

TASK [postgres_replication : start postgresql-server on node2] *****************
skipping: [node1]
changed: [node2]

PLAY [set up backup] ***********************************************************

TASK [Gathering Facts] *********************************************************
ok: [node1]
ok: [node2]
ok: [barman]

TASK [install_barman : install base tools] *************************************
changed: [node2]
changed: [node1]
changed: [barman]

TASK [install_barman : install acl for become_user] ****************************
ok: [node1]
ok: [node2]
changed: [barman]

TASK [install_barman : install barman and postgresql packages on barman] *******
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : install barman-cli and postgresql packages on nodes] ****
skipping: [barman]
changed: [node1]
changed: [node2]

TASK [install_barman : generate SSH key for postgres] **************************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : generate SSH key for barman] ****************************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : fetch all public ssh keys node1] ************************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : transfer public key to barman] **************************
skipping: [node2]
skipping: [barman]
changed: [node1 -> barman(192.168.57.13)]

TASK [install_barman : fetch all public ssh keys barman] ***********************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : transfer public key to barman] **************************
skipping: [node1]
skipping: [node2]
changed: [barman -> node1(192.168.57.11)]

TASK [install_barman : Create barman user] *************************************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : Add permission for barman] ******************************
skipping: [barman]
changed: [node1]
changed: [node2]

TASK [install_barman : Add permission for barman] ******************************
skipping: [barman]
changed: [node1]
changed: [node2]

TASK [install_barman : restart postgresql-server on node1] *********************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : Create DB for backup] ***********************************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : Add tables to otus_backup] ******************************
skipping: [node2]
skipping: [barman]
changed: [node1]

TASK [install_barman : copy .pgpass] *******************************************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : copy barman.conf] ***************************************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : copy node1.conf] ****************************************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : barman cron] ********************************************
skipping: [node1]
skipping: [node2]
[WARNING]: Module remote_tmp /var/lib/barman/.ansible/tmp did not exist and was
created with a mode of 0700, this may cause issues when running as another
user. To avoid this, create the remote_tmp dir with the correct permissions
manually
changed: [barman]

TASK [install_barman : barman switch-wal node1] ********************************
skipping: [node1]
skipping: [node2]
changed: [barman]

TASK [install_barman : barman cron after switch] *******************************
skipping: [node1]
skipping: [node2]
changed: [barman]

PLAY RECAP *********************************************************************
barman                     : ok=15   changed=12   unreachable=0    failed=0    skipped=10   rescued=0    ignored=0   
node1                      : ok=25   changed=18   unreachable=0    failed=0    skipped=16   rescued=0    ignored=0   
node2                      : ok=19   changed=13   unreachable=0    failed=0    skipped=22   rescued=0    ignored=0   

[admin_insta11@mv334 postgresql_lab]$ 
```

Поле провизионинга ansible проверяем состояние бэкапирования и создаём бэкап - всё успешно работает, как в пункте 4 выше:

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh barman
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Dec 28 06:34:07 AM UTC 2026

  System load:           0.37
  Usage of /:            17.1% of 30.34GB
  Memory usage:          16%
  Swap usage:            0%
  Processes:             143
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Mon Dec 28 06:33:39 2026 from 192.168.57.1
vagrant@barman:~$ 
vagrant@barman:~$ sudo -i
root@barman:~# 
root@barman:~# barman check node1
Server node1:
	PostgreSQL: OK
	superuser or standard user with backup privileges: OK
	PostgreSQL streaming: OK
	wal_level: OK
	replication slot: OK
	directories: OK
	retention policy settings: OK
	backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)
	backup minimum size: OK (0 B)
	wal maximum age: OK (no last_wal_maximum_age provided)
	wal size: OK (0 B)
	compression settings: OK
	failed backups: OK (there are 0 failed backups)
	minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)
	pg_basebackup: OK
	pg_basebackup compatible: OK
	pg_basebackup supports tablespaces mapping: OK
	systemid coherence: OK (no system Id stored on disk)
	pg_receivexlog: OK
	pg_receivexlog compatible: OK
	receive-wal running: OK
	archiver errors: OK
root@barman:~# 
root@barman:~# barman backup node1
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20261228T063642
Backup start at LSN: 0/4000060 (000000010000000000000004, 00000060)
Starting backup copy via pg_basebackup for 20261228T063642
WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:
	/etc/postgresql/14/main/postgresql.conf
	/etc/postgresql/14/main/pg_hba.conf
	/etc/postgresql/14/main/pg_ident.conf

Copy done (time: 3 seconds)
Finalising the backup.
This is the first backup for server node1
WAL segments preceding the current backup have been found:
	000000010000000000000003 from server node1 has been removed
Backup size: 33.8 MiB
Backup end at LSN: 0/6000000 (000000010000000000000005, 00000000)
Backup completed (start time: 2026-12-28 06:36:42.423234, elapsed time: 4 seconds)
Processing xlog segments from streaming for node1
	000000010000000000000004
	000000010000000000000005
root@barman:~# 
root@barman:~# barman list-backup node1
node1 20261228T063642 - Mon Dec 28 03:36:46 2026 - Size: 33.8 MiB - WAL Size: 0 B
root@barman:~# 
```

Также проверяем состояние репликации - 

На мастере Node1:

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh node1
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Dec 28 07:33:19 AM UTC 2026

  System load:           0.0
  Usage of /:            17.2% of 30.34GB
  Memory usage:          14%
  Swap usage:            0%
  Processes:             149
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Mon Dec 28 06:33:28 2026 from 192.168.57.1
vagrant@node1:~$ sudo -i
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# select * from pg_stat_replication\gx
-[ RECORD 1 ]----+------------------------------
pid              | 6533
usesysid         | 16385
usename          | barman
application_name | barman_receive_wal
client_addr      | 192.168.57.13
client_hostname  | 
client_port      | 39362
backend_start    | 2026-12-28 03:33:35.028239-03
backend_xmin     | 
state            | streaming
sent_lsn         | 0/60001E8
write_lsn        | 0/60001E8
flush_lsn        | 0/6000000
replay_lsn       | 
write_lag        | 00:00:04.393708
flush_lag        | 01:00:38.427092
replay_lag       | 01:03:49.872969
sync_priority    | 0
sync_state       | async
reply_time       | 2026-12-28 04:37:24.097082-03
-[ RECORD 2 ]----+------------------------------
pid              | 6526
usesysid         | 16384
usename          | replication
application_name | walreceiver
client_addr      | 192.168.57.12
client_hostname  | 
client_port      | 48816
backend_start    | 2026-12-28 03:33:28.788372-03
backend_xmin     | 737
state            | streaming
sent_lsn         | 0/60001E8
write_lsn        | 0/60001E8
flush_lsn        | 0/60001E8
replay_lsn       | 0/60001E8
write_lag        | 
flush_lag        | 
replay_lag       | 
sync_priority    | 0
sync_state       | async
reply_time       | 2026-12-28 04:37:27.183649-03
postgres=# \q
root@node1:~# 
```

На реплике Node2:

```
[admin_insta11@mv334 postgresql_lab]$ vagrant ssh node2
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Dec 28 07:39:56 AM UTC 2026

  System load:           0.0
  Usage of /:            17.2% of 30.34GB
  Memory usage:          15%
  Swap usage:            0%
  Processes:             148
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
Last login: Mon Dec 28 06:33:21 2026 from 192.168.57.1
vagrant@node2:~$ 
vagrant@node2:~$ sudo -i
root@node2:~# 
root@node2:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# select * from pg_stat_wal_receiver\gx
-[ RECORD 1 ]---------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
pid                   | 6356
status                | streaming
receive_start_lsn     | 0/3000000
receive_start_tli     | 1
written_lsn           | 0/60001E8
flushed_lsn           | 0/60001E8
received_tli          | 1
last_msg_send_time    | 2026-12-28 04:42:59.047374-03
last_msg_receipt_time | 2026-12-28 04:42:57.809871-03
latest_end_lsn        | 0/60001E8
latest_end_time       | 2026-12-28 03:41:53.124412-03
slot_name             | 
sender_host           | 192.168.57.11
sender_port           | 5432
conninfo              | user=replication password=******** channel_binding=prefer dbname=replication host=192.168.57.11 port=5432 fallback_application_name=walreceiver sslmode=prefer sslcompression=0 sslsni=1 ssl_min_protocol_version=TLSv1.2 gssencmode=prefer krbsrvname=postgres target_session_attrs=any

postgres=# 
```

**Вывод:** настроенная репликация между Node1 и Node2 работает.
