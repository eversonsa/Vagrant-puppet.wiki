#dentro da pasta do projeto onde tem o arquivo vagrantfile, crie uma nova pasta com o nome "manifests" e crie o arquivo #abaixo com a extensao pp, nesse exeplo criamos o arquivo web.pp:

#script do Puppet coloque a configuração para executar um apt-get update:
exec { "apt-update":
  command => "/usr/bin/apt-get update"
}

#instalação do pacote do Java 7 e do Tomcat
package { ["openjdk-7-jre", "tomcat7"]:
    ensure => installed,
    require => Exec["apt-update"]
}

