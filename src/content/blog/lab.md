---
type: post
title: Home Lab
description: Laboratorio para practicar SOC
lang: es
draft: false
featured: true
---

## DC01

- **Nombre VM**: DC01
- **RAM**: 4096 MB
- **CPU**: 2
- **EFI**: Deshabilitado
- **Storage**: 50 GB
- **Display**: VBoxSVGA
- **Conectado a**: Red interna
- **Nombre de la red**: MELVIN-CORP
- **Modo promiscuo**: Denegar
- **Cable conectado**: Habilitado
- **Shared Clipboard**: Bidirectional

```powershell
Rename-Computer -NewName "DC01" -Restart
```