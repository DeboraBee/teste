Vagrant.configure("2") do |config|
    # Especifica a box base a ser utilizada
    config.vm.define "stark" do |stark|
        stark.vm.box = "bento/ubuntu-24.04"
        stark.vm.provider "virtualbox" do |v|
            v.memory = 1024
            v.cpus = 1
        end
        stark.vm.network "public_network", use_dhcp_assigned_default_route: true
        stark.vm.network "private_network", ip: "10.0.10.1", virtualbox__intnet: true
        # Define um script externo para o provisionamento
        stark.vm.provision "shell", path: "script.sh"
    end  
    # Define um script de provisionamento
    config.vm.provision "shell", inline: <<-SHELL
      apt-get update
    SHELL
end
