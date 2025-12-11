# iran-linux-docker

## نصب داکر در سرور ایرانی لینوکس



 snap نصب پکیج منیجر  



```bash
sudo apt install snapd
```

 نصب داکر

```bash
sudo snap install docker
```

 docker compose نصب 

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

تنظیمات داکر 

```bash
sudo addgroup --system docker
sudo adduser $USER docker
sudo snap disable docker
sudo snap enable docker
newgrp docker
```

خب حالا بخش مهم تنظیمات  رفع تحریم

```bash
sudo bash -c 'cat > /var/snap/docker/current/config/daemon.json <<EOF
{
  "insecure-registries" : ["https://docker.arvancloud.ir"],
  "registry-mirrors": ["https://docker.arvancloud.ir"]
}
EOF'
```



 حتما دستور زیر را وارد کنید registery mirrors بعد از افزودن 

`````bash
sudo snap restart docker
`````

این دستور هم برای تست داکر هست

`````bash
sudo docker run hello-world
`````



اگر تنظیمات بالا برای رفع تحریم کار نکرد میتوانید اینها را هم امتحان کنید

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

بعد از وارد کردن هر کدام از دستورات بالا حتما دستورات زیر را وارد کنید

`````bash
sudo snap restart docker
sudo docker run hello-world
`````

((((:امیدوارم مشکلی نداشته باشید و کارتان انجام شود
