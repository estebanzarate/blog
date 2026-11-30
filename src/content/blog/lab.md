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

Cambiar el hostname

```powershell
Rename-Computer -NewName "DC01" -Restart
```

Configurar IP estática

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "10.10.10.10" -PrefixLength 24
```

Configurar DNS

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.10.10.10"
```

Instalar Active Directory Domain Services

En **DC01**:
1. Abrir `Server Manager`.
2. Seleccionar `Manage` → `Add Roles and Features`.
3. Elegir `Role-based or feature-based installation`.
4. Seleccionar `DC01` como servidor de destino.
5. Marcar `Active Directory Domain Services`.
6. Cuando aparezca la ventana de dependencias, seleccionar `Add Features`.
7. Continuar hasta llegar a `Confirmation`.
8. Seleccionar `Install`.

Promover DC01 a controlador de dominio

En **Server Manager**:

1. En la parte superior, seleccionar la notificación (bandera amarilla).
2. Seleccionar `Promote this server to a domain controller`.
3. En `Deployment Configuration`, elegir `Add a new forest`.
4. En `Root domain name`, escribir `melvin.lab`.
5. En `Domain Controller Options`:
    - `Forest functional level`: dejar el valor predeterminado.
    - `Domain functional level`: dejar el valor predeterminado.
    - `DNS Server`: habilitado.
    - `Global Catalog`: habilitado.
    - `Read Only Domain Controller`: deshabilitado.
6. Establecer una contraseña segura para Directory Services Restore Mode (DSRM).
7. Continuar con las opciones restantes manteniendo los valores predeterminados.
8. En `Prerequisites Check`, revisar los resultados.
9. Si la validación termina correctamente, seleccionar `Install`.

### Crear la estructura de Active Directory

Crear la OU principal

```powershell
New-ADOrganizationalUnit -Name "Melvin" -Path "DC=melvin,DC=lab" -ProtectedFromAccidentalDeletion $true
```

Crear las OU principales

```powershell
$OUs = @(
    "Users",
    "Groups",
    "Workstations",
    "Servers",
    "Service Accounts",
    "Admins",
    "Disabled Objects"
)

foreach ($OU in $OUs) {
    New-ADOrganizationalUnit -Name $OU -Path "OU=Melvin,DC=melvin,DC=lab" -ProtectedFromAccidentalDeletion $true
}
```

Crear las OU departamentales

```powershell
$Departments = @(
    "IT",
    "HR",
    "Finance",
    "Sales",
    "Logistics",
    "Management"
)

foreach ($Department in $Departments) {
    New-ADOrganizationalUnit -Name $Department -Path "OU=Users,OU=Melvin,DC=melvin,DC=lab" -ProtectedFromAccidentalDeletion $true
}
```

Verificar estructura

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName | Sort-Object DistinguishedName | Format-Table -AutoSize
```

#### Crear grupos de seguridad

Crear grupos departamentales

```powershell
$Groups = @(
    "GG_IT",
    "GG_HR",
    "GG_Finance",
    "GG_Sales",
    "GG_Logistics",
    "GG_Management"
)

foreach ($Group in $Groups) {
    New-ADGroup `
        -Name $Group `
        -SamAccountName $Group `
        -GroupCategory Security `
        -GroupScope Global `
        -Path "OU=Groups,OU=Melvin,DC=melvin,DC=lab" `
        -Description "Melvin departmental security group: $Group"
}
```

Crear grupo de administradores de IT

```powershell
New-ADGroup -Name "GG_IT_Admins" -SamAccountName "GG_IT_Admins" -GroupCategory Security -GroupScope Global -Path "OU=Groups,OU=Melvin,DC=melvin,DC=lab" -Description "Melvin IT administrative personnel"
```

Verificar grupos

```powershell
Get-ADGroup -Filter * -SearchBase "OU=Groups,OU=Melvin,DC=melvin,DC=lab" | Select-Object Name, GroupScope, GroupCategory | Sort-Object Name | Format-Table -AutoSize
```

Crear cuentas de usuario normales

```powershell
$InitialPassword = Read-Host "Enter temporary password" -AsSecureString

$Users = @(
    @{ Username = "j.smith"; FirstName = "John"; LastName = "Smith"; Department = "IT"; Title = "IT Support Analyst" },
    @{ Username = "m.garcia"; FirstName = "Maria"; LastName = "Garcia"; Department = "IT"; Title = "Systems Administrator" },
    @{ Username = "l.fernandez"; FirstName = "Laura"; LastName = "Fernandez"; Department = "HR"; Title = "HR Analyst" },
    @{ Username = "c.perez"; FirstName = "Carlos"; LastName = "Perez"; Department = "HR"; Title = "HR Manager" },
    @{ Username = "a.rodriguez"; FirstName = "Ana"; LastName = "Rodriguez"; Department = "Finance"; Title = "Accountant" },
    @{ Username = "m.lopez"; FirstName = "Martin"; LastName = "Lopez"; Department = "Finance"; Title = "Finance Manager" },
    @{ Username = "s.martinez"; FirstName = "Sofia"; LastName = "Martinez"; Department = "Sales"; Title = "Sales Representative" },
    @{ Username = "d.gomez"; FirstName = "Diego"; LastName = "Gomez"; Department = "Sales"; Title = "Sales Supervisor" },
    @{ Username = "p.diaz"; FirstName = "Pablo"; LastName = "Diaz"; Department = "Logistics"; Title = "Logistics Analyst" },
    @{ Username = "f.torres"; FirstName = "Florencia"; LastName = "Torres"; Department = "Logistics"; Title = "Logistics Coordinator" },
    @{ Username = "r.alvarez"; FirstName = "Ricardo"; LastName = "Alvarez"; Department = "Management"; Title = "General Manager" }
)

foreach ($User in $Users) {
    $OUPath = "OU=$($User.Department),OU=Users,OU=Melvin,DC=melvin,DC=lab"

    New-ADUser -Name "$($User.FirstName) $($User.LastName)" -GivenName $User.FirstName -Surname $User.LastName -SamAccountName $User.Username -UserPrincipalName "$($User.Username)@melvin.lab" -Department $User.Department -Title $User.Title -Path $OUPath -AccountPassword $InitialPassword -Enabled $true -ChangePasswordAtLogon $false

    Add-ADGroupMember -Identity "GG_$($User.Department)" -Members $User.Username
}

Remove-Variable InitialPassword
```

Crear cuentas privilegiadas

```powershell
$AdminPassword = Read-Host "Enter temporary administrative password" -AsSecureString

$AdminAccounts = @(
    @{ Username = "adm.m.garcia"; FirstName = "Maria"; LastName = "Garcia"; Description = "Privileged account for Maria Garcia" },
    @{ Username = "adm.j.smith"; FirstName = "John"; LastName = "Smith"; Description = "Privileged account for John Smith" }
)

foreach ($Account in $AdminAccounts) {
    New-ADUser -Name "$($Account.FirstName) $($Account.LastName) (Admin)" -GivenName $Account.FirstName -Surname $Account.LastName -SamAccountName $Account.Username -UserPrincipalName "$($Account.Username)@melvin.lab" -Description $Account.Description -Path "OU=Admins,OU=Melvin,DC=melvin,DC=lab" -AccountPassword $AdminPassword -Enabled $true -ChangePasswordAtLogon $true

    Add-ADGroupMember -Identity "GG_IT_Admins" -Members $Account.Username
}

Remove-Variable AdminPassword
```

Crear Workstation

```powershell
New-ADComputer -Name "WS01" -SamAccountName "WS01$" -Path "OU=Workstations,OU=Melvin,DC=melvin,DC=lab" -Description "Melvin corporate workstation - Windows 11"
```

## WS01

- **Nombre VM**: WS01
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
- **Nombre de usuario**: `localadmin`

Configurar IP estática

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "10.10.10.101" -PrefixLength 24
```

Configurar DNS

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.10.10.10"
```

Comprobar conectividad con `DC01`

```powershell
ping 10.10.10.10
```

Unir `WS01` al dominio

```powershell
Add-Computer -DomainName "melvin.lab" -Credential (Get-Credential) -Restart
```

Cuando aparezca la ventana de credenciales, ingresar:
- Usuario: `MELVIN\Administrator`
- Contraseña: la contraseña actual de Administrator en DC01.

Renombrar `WS01`

```powershell
Rename-Computer -NewName "WS01" -Restart
```

Mover `WS01` a la OU `Workstations`

```powershell
Get-ADComputer WS01 | Move-ADObject -TargetPath "OU=Workstations,OU=Melvin,DC=melvin,DC=lab"
```