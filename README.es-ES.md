

# iran-linux-docker

## Instalación de Docker en un servidor Linux iraní

Instalación del gestor de paquetes snap

```bash
sudo apt install snapd
```

Instalación de Docker

```bash
sudo snap install docker
```

Instalación de Docker Compose

```bash
sudo curl \
  -L https://raw.githubusercontent.com/docker/compose/master/contrib/completion/bash/docker-compose \
  -o /etc/bash_completion.d/docker-compose
```

```bash
sudo curl \
  -L https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker \
  -o /etc/bash_completion.d/docker
```

Configuración de Docker

```bash
sudo addgroup --system docker
sudo adduser $USER docker
sudo snap disable docker
sudo snap enable docker
newgrp docker
```

Ahora, la sección importante de configuración: configuración para eludir restricciones

```bash
sudo bash -c 'cat > /var/snap/docker/current/config/daemon.json <<EOF
{
  "insecure-registries" : ["https://docker.arvancloud.ir"],
  "registry-mirrors": ["https://docker.arvancloud.ir"]
}
EOF'
```



 Asegúrese de ingresar el siguiente comando después de agregar los registry mirrors 

`````bash
sudo snap restart docker
`````

Este comando también es para probar Docker

`````bash
sudo docker run hello-world
`````



Si la configuración anterior para eludir las restricciones no funciona, puede probar estas alternativas

`````bash
sudo bash -c 'cat > /var/snap/docker/current/config/daemon.json <<EOF
{
  "registry-mirrors": ["https://registry.docker.ir"]
}
EOF'
`````

`````bash
sudo bash -c 'cat > /etc/docker/daemon.json <<EOF
{
  "insecure-registries" : ["https://docker.arvancloud.ir"],
  "registry-mirrors": ["https://docker.arvancloud.ir"]
}
EOF'
`````

`````bash
sudo bash -c 'cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["https://registry.docker.ir"]
}
EOF'
`````

Después de ingresar cualquiera de los comandos anteriores, asegúrese de ejecutar los siguientes

`````bash
sudo snap restart docker
sudo docker run hello-world
`````

((((: Espero que no encuentre problemas y que su trabajo se complete satisfactoriamente
