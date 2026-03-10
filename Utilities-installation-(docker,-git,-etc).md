_Translation: Lilian Calò, 04-Mar-2024_
Update: Development team, 10-Mar-2026

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

Installation of utilities on Rocky Linux 9.3 operating system


1. Update the operating system
```console
sudo dnf update
sudo dnf install -y dnf-plugins-core
```

2. Update the certificates
```console
sudo dnf upgrade ca-certificates
```

3. Docker installation 
```console
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```
```console
sudo dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
```console
sudo systemctl start docker
```
```console
sudo systemctl enable docker
```
```console
sudo usermod -aG docker $USER
```
```console
newgrp docker
```

4. wget installation
```console
sudo dnf install wget 
```

5. make installation
```console
sudo dnf install make
```

6. Git installation 
```console
sudo dnf install git 
```

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)
