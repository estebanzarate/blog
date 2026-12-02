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

Una vez creada la estructura de directorio en `SRV01`

Crear grupos de permisos

```powershell
$base = "OU=Groups,OU=Melvin,DC=melvin,DC=lab"

$groups = @(
    "DL_FS_Finance_Modify",
    "DL_FS_HR_Modify",
    "DL_FS_IT_Modify",
    "DL_FS_Logistics_Modify",
    "DL_FS_Sales_Modify",
    "DL_FS_Management_Modify"
)

foreach ($group in $groups) {
    New-ADGroup `
        -Name $group `
        -SamAccountName $group `
        -GroupCategory Security `
        -GroupScope DomainLocal `
        -Path $base
}

Get-ADGroup -Filter 'Name -like "DL_FS_*"' | Select-Object Name, GroupScope, GroupCategory
```

Vincular cada grupo global departamental con su correspondiente grupo local

```powershell
$memberships = @{
    "DL_FS_Finance_Modify"    = "GG_Finance"
    "DL_FS_HR_Modify"         = "GG_HR"
    "DL_FS_IT_Modify"         = "GG_IT"
    "DL_FS_Logistics_Modify"  = "GG_Logistics"
    "DL_FS_Sales_Modify"      = "GG_Sales"
    "DL_FS_Management_Modify" = "GG_Management"
}

foreach ($entry in $memberships.GetEnumerator()) {
    Add-ADGroupMember -Identity $entry.Key -Members $entry.Value
}

foreach ($group in $memberships.Keys) {
    Get-ADGroupMember -Identity $group |
        Select-Object @{Name="DomainLocalGroup"; Expression={$group}}, Name, ObjectClass
}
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

## SRV01

- **Nombre VM**: SRV01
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

Renombrar hostname

```powershell
Rename-Computer -NewName "SRV01" -Restart
```

Configurar IP estática

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "10.10.10.20" -PrefixLength 24
```

Configurar DNS

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.10.10.10"
```

Unir al dominio

```powershell
Add-Computer -DomainName "melvin.lab" -Credential (Get-Credential) -Restart
```

Mover `SRV01` a OU `Servers`

```powershell
Get-ADComputer SRV01 | Move-ADObject -TargetPath "OU=Servers,OU=Melvin,DC=melvin,DC=lab"
```

Crear la estructura de directorios

```powershell
$directories = @(
    "C:\Shares",
    "C:\Shares\Finance",
    "C:\Shares\HR",
    "C:\Shares\IT",
    "C:\Shares\Logistics",
    "C:\Shares\Sales",
    "C:\Shares\Management"
)

foreach ($directory in $directories) {
    New-Item -Path $directory -ItemType Directory -Force | Out-Null
}

Get-ChildItem C:\Shares -Directory | Select-Object Name, FullName
```

Una vez creados los grupos de modificación por departamento y vinculados con los grupos globales

Asignar permisos NTFS

```powershell
$permissions = @{
    "Finance"    = "MELVIN\DL_FS_Finance_Modify"
    "HR"         = "MELVIN\DL_FS_HR_Modify"
    "IT"         = "MELVIN\DL_FS_IT_Modify"
    "Logistics"  = "MELVIN\DL_FS_Logistics_Modify"
    "Sales"      = "MELVIN\DL_FS_Sales_Modify"
    "Management" = "MELVIN\DL_FS_Management_Modify"
}

foreach ($department in $permissions.Keys) {
    $path = "C:\Shares\$department"
    $acl = Get-Acl -Path $path

    $acl.SetAccessRuleProtection($true, $false)

    $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
        $permissions[$department],
        "Modify",
        "ContainerInherit,ObjectInherit",
        "None",
        "Allow"
    )

    $acl.AddAccessRule($rule)
    Set-Acl -Path $path -AclObject $acl
}

Get-ChildItem C:\Shares -Directory | ForEach-Object {
    Get-Acl $_.FullName |
        Select-Object @{Name="Folder"; Expression={$_.Path}},
            @{Name="Access"; Expression={
                ($_.Access | ForEach-Object {
                    "$($_.IdentityReference): $($_.FileSystemRights)"
                }) -join "; "
            }}
}
```

`NT AUTHORITY\SYSTEM` debe conservar Control total

```powershell
Get-ChildItem C:\Shares -Directory | ForEach-Object {
    $acl = Get-Acl $_.FullName

    $rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
        "NT AUTHORITY\SYSTEM",
        "FullControl",
        "ContainerInherit,ObjectInherit",
        "None",
        "Allow"
    )

    $acl.SetAccessRule($rule)
    Set-Acl -Path $_.FullName -AclObject $acl
}

Get-ChildItem C:\Shares -Directory | ForEach-Object {
    Get-Acl $_.FullName |
        Select-Object @{Name="Folder"; Expression={$_.Path}},
            @{Name="Access"; Expression={
                ($_.Access | ForEach-Object {
                    "$($_.IdentityReference): $($_.FileSystemRights)"
                }) -join "; "
            }}
}
```

Publicar las seis carpetas mediante SMB

```powershell
$departments = @(
    "Finance",
    "HR",
    "IT",
    "Logistics",
    "Sales",
    "Management"
)

foreach ($department in $departments) {
    $shareName = $department

    New-SmbShare `
        -Name $shareName `
        -Path "C:\Shares\$department" `
        -ChangeAccess "MELVIN\Domain Users" `
        -FullAccess "BUILTIN\Administrators"
}

Get-SmbShare |
    Where-Object Name -in $departments |
    Select-Object Name, Path, Description
```

Habilitar auditorías

```powershell
auditpol /set /subcategory:"File System" /success:enable /failure:enable
auditpol /set /subcategory:"File Share" /success:enable /failure:enable
auditpol /set /subcategory:"Detailed File Share" /success:enable /failure:enable
```

Configurar las SACL (System Access Control Lists) de las carpetas para registrar accesos exitosos y fallidos

```powershell
$path = "C:\Shares"
$acl = Get-Acl -Path $path -Audit

$rule = New-Object System.Security.AccessControl.FileSystemAuditRule(
    "MELVIN\Domain Users",
    "CreateFiles, CreateDirectories, WriteData, AppendData, Delete, DeleteSubdirectoriesAndFiles, ReadData, ReadAttributes",
    "ContainerInherit,ObjectInherit",
    "None",
    "Success,Failure"
)

$acl.AddAuditRule($rule)
Set-Acl -Path $path -AclObject $acl

Get-Acl -Path $path -Audit | Select-Object -ExpandProperty Audit
```

## SOC01

- **Nombre VM**: SOC01
- **RAM**: 8192 MB
- **CPU**: 2
- **EFI**: Deshabilitado
- **Storage**: 50 GB
- **Display**: VMSVGA
- **Conectado a**: Red interna
- **Nombre de la red**: MELVIN-CORP
- **Modo promiscuo**: Denegar
- **Cable conectado**: Habilitado
- **Shared Clipboard**: Bidirectional
- **Hostname**: SOC01
- **Username**: socadmin
- **OpenSSH Server**: Habilitado
- **Instalación**: Ubuntu Server
- **Disco**: Usar el disco completo
- **Particionado**: LVM predeterminado

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 10.10.10.30/24
      nameservers:
        addresses:
          - 10.10.10.10
```

```bash
sudo chmod 600 /etc/netplan/00-soc01.yaml
sudo netplan generate
sudo netplan apply
```

Verificar

```bash
ping -c 4 10.10.10.10
resolvectl status enp0s3
resolvectl query dc01.melvin.lab
resolvectl query melvin.lab
```

## Agentes

Desde el Dashboard de Wazuh:
1. Entrar en `Agents` → `Deploy new agent`.
2. Seleccionar `Windows`.
3. En la dirección del servidor, ingresar `10.10.10.30`
4. Asignarle el nombre `DC01`

En `DC01`:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile "$env:TEMP\wazuh-agent-4.14.11.msi"
msiexec.exe /i "$env:TEMP\wazuh-agent-4.14.11.msi" /q WAZUH_MANAGER="10.10.10.30" WAZUH_AGENT_NAME="DC01"
Start-Service WazuhSvc
Get-Service WazuhSvc
```

En `SRV01`:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile "$env:TEMP\wazuh-agent-4.14.11.msi"
msiexec.exe /i "$env:TEMP\wazuh-agent-4.14.11.msi" /q WAZUH_MANAGER="10.10.10.30" WAZUH_AGENT_NAME="SRV01"
Start-Service WazuhSvc
Get-Service WazuhSvc
```

En `WS01`:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile "$env:TEMP\wazuh-agent-4.14.11.msi"
msiexec.exe /i "$env:TEMP\wazuh-agent-4.14.11.msi" /q WAZUH_MANAGER="10.10.10.30" WAZUH_AGENT_NAME="WS01"
Start-Service WazuhSvc
Get-Service WazuhSvc
```

Verificar

```bash
sudo /var/ossec/bin/agent_control -l
```

## Escenarios

