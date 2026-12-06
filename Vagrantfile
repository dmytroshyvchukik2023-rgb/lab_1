Vagrant.configure("2") do |config|
  # Конфігурація першої віртуальної машини (Ubuntu 22.04 LTS Jammy)
  config.vm.define "primary_ubuntu" do |app_server|
    app_server.vm.box = "ubuntu/jammy64"
    app_server.vm.hostname = "ubuntu-jammy-srv"
    
    # Налаштування мережі (приватна IP-адреса)
    app_server.vm.network "private_network", ip: "192.168.56.10"

    app_server.vm.provider "virtualbox" do |v|
      v.name = "VM1_Ubuntu_Jammy"
      v.memory = 2048
      v.cpus = 2
    end
  end

  # Конфігурація другої віртуальної машини (Alpine Linux)
  config.vm.define "secondary_alpine" do |light_node|
    light_node.vm.box = "generic/alpine319"
    light_node.vm.hostname = "alpine-micro-srv"
    
    # Налаштування мережі (приватна IP-адреса)
    light_node.vm.network "private_network", ip: "192.168.56.11"

    light_node.vm.provider "virtualbox" do |v|
      v.name = "VM2_Alpine_Linux"
      v.memory = 512
      v.cpus = 1
    end
  end
end
