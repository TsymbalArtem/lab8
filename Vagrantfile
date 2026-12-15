# Версія 2 – поточний формат конфігурації Vagrant
Vagrant.configure("2") do |config|
  # Box-образ, з якого створюється ВМ (згідно з варіантом)
  config.vm.box = "generic/oracle9"
  # Мережеве ім'я гостьової машини
  config.vm.hostname = "lab8-vm"

  # Проброс порту: 80 у гостьовій ОС -> 8080 на хості
  config.vm.network "forwarded_port", guest: 80, host: 8080
  # Спільна папка: каталог проєкту хоста -> /vagrant у ВМ
  # (generic-образи не мають VirtualBox Guest Additions, тому rsync)
  config.vm.synced_folder ".", "/vagrant", type: "rsync"

  # Налаштування провайдера VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name   = "lab8-vm"   # ім'я ВМ у VirtualBox
    vb.memory = 1024        # обсяг ОЗУ, МБ
    vb.cpus   = 1           # кількість ядер CPU
  end

  # Provisioner: shell-скрипт, що виконується після створення ВМ
  config.vm.provision "shell", inline: <<-SHELL
    # Встановлення та запуск вебсервера Nginx (RHEL-сімейство: dnf)
    dnf install -y nginx
    systemctl enable --now nginx
    # Відкриття HTTP у брандмауері, якщо firewalld активний
    if systemctl is-active --quiet firewalld; then
      firewall-cmd --permanent --add-service=http
      firewall-cmd --reload
    fi
    # Встановлення Docker CE з офіційного репозиторію
    dnf install -y dnf-plugins-core
    dnf config-manager --add-repo \
      https://download.docker.com/linux/centos/docker-ce.repo
    dnf install -y docker-ce docker-ce-cli containerd.io
    systemctl enable --now docker
    usermod -aG docker vagrant   # docker без sudo для vagrant
  SHELL
end
