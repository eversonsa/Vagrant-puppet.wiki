Welcome to the Vagrant-puppet wiki!

Criando uma VM com Vagrant e Puppet
 Step: 1 
 instalar Vagrant segue a documentação https://www.vagrantup.com/docs/installation/

 Step: 2
 nesse exemplo iremos utilizar o Oracle vm segue Link de como efetuar o download e instalar,
 https://www.virtualbox.org/wiki/Downloads

 Step: 3
 Feito criar uma pasta com o projeto, criar um arquivo com Vagrantfile sem extensao
 
 step: 4
 Colocar dentro desse arquivo o seguinte conteudo:
 
 Vagrant.configure("2") do |config|

    config.vm.box = "hashicorp/precise32"
    config.vm.define :web do | web_config |
        web_config.vm.network "private_network", ip: "192.168.100.10"
        web_config.vm.provision "shell", inline: "sudo apt-get update && sudo apt-get install -y puppet"
    end    
end

step: 5
 navega ate a pasta com power shell e depois executa o comando 
 vagrant up, 
