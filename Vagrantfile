Vagrant.configure("2") do |config|
  #server jenkins
  config.vm.define "jenkinsserver" do |jenkinsserver|
  
    jenkinsserver.vm.box = "bento/ubuntu-22.04"

    jenkinsserver.vm.box_check_update = false

    jenkinsserver.vm.network "forwarded_port", guest: 8080, host: 8080

    jenkinsserver.vm.network "private_network", type: "static", ip: "192.168.0.11"

    jenkinsserver.vm.synced_folder "./dockerworkspace", "/opt/docker/manifest"

    jenkinsserver.vm.provider "virtualbox" do |vb|
      vb.gui = false
      vb.name = "jenkinsserver"
      vb.memory = 2048
      vb.cpus = 2
    end

    jenkinsserver.vm.provision "shell", path: "install-docker.sh"
    jenkinsserver.vm.provision "shell", path: "install-jenkins.sh"
  end
  #server deploy
  config.vm.define "deployserver" do |deployserver|
  
    deployserver.vm.box = "bento/ubuntu-22.04"

    deployserver.vm.box_check_update = false

    deployserver.vm.network "forwarded_port", guest: 80, host: 80

    deployserver.vm.network "private_network", type: "static", ip: "192.168.0.12"

    deployserver.vm.provider "virtualbox" do |vb|
      vb.gui = false
      vb.name = "deployserver"
      vb.memory = 2048
      vb.cpus = 2
    end

    deployserver.vm.provision "shell", path: "install-docker.sh"
  end
end
