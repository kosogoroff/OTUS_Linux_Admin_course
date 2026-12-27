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

После 
