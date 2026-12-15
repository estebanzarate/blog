---
type: post
title: Home Lab
description: Laboratorio para practicar Red Team y Blue Team
lang: es
draft: false
featured: false
---

## WEB-SOC01

Instalar Ubuntu 24.04

### Configuración del instalador

|Parámetro	|Valor|
| - | - |
|Idioma|	English|
|Teclado|	Spanish o el correspondiente a tu teclado|
|Tipo de instalación|	Ubuntu Server|
|Red	NAT |mediante DHCP|
|Proxy	|Vacío|
|Mirror	|Predeterminado|
|Disco	|Usar disco completo|
|LVM|	Activado|
|OpenSSH Server|	Activado|
|Import SSH key|	Omitir|
|Featured Server Snaps	|Ninguno|

|Campo|	Valor|
| - | - |
|Your name|	SOC Admin|
|Server name|	web-soc01|
|Username|	socadmin|

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 10.20.20.10/24
```

```bash
sudo netplan generate
```

```bash
sudo netplan apply
```

```bash
sudo apt update
```

```bash
sudo apt full-upgrade -y
```

Instalar Wazuh

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

```bash
sudo bash ./wazuh-install.sh -a
```

```bash
sudo apt install auditd -y
```

## ATTACK01

```bash
sudo nano /etc/systemd/network/30-lab-web.network
```

```plaintext
[Match]
Name=enp0s8

[Network]
Address=10.20.20.20/24
```

```bash
sudo networkctl reload
```

```bash
sudo networkctl reconfigure enp0s8
```