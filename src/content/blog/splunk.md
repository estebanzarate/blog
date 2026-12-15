---
type: post
title: Splunk
description: Qué carajo es Splunk, pa' qué sirve y cómo. Todo eso y mucho más.
lang: es
featured: false
---

## Queries

Click en la flecha de la izquierda de cada evento para ver sus detalles.

```spl
index="main" earliest=0
```

```spl
index="main" | stats count by sourcetype
```

```spl
index="main" sourcetype="WinEventLog:Sysmon"
```

Buscar todas las instancias posibles de `uniwaldo.local`:

```spl
index="main" uniwaldo.local
```

Buscar todas las instancias posibles de `uniwaldo.local` concatenadas a otros strings antes o después usando un asterisco `*` (wildcard):

```spl
index="main" *uniwaldo.local*
```

Buscar el string `uniwaldo.local` en el campo `ComputerName` concatenado a un string al comienzo:

```spl
index="main" ComputerName="*uniwaldo.local"
```

Buscar eventos con el formato de los registros de eventos de Windows que genera Sysmon y mostrar cuántos eventos de cada tipo de código hay:

```spl
index="main" sourcetype="WinEventLog:Sysmon" | stats count by EventCode
```

Filtrar todos los eventos de creación de procesos en Sysmon y contar cuántas veces cada proceso padre ejecutó a un proceso hijo:

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 | stats count by ParentImage, Image
```

Filtrar los eventos de creación de procesos en Sysmon donde el programa ejecutado sea específicamente `cmd.exe` o `powershell.exe`, y contar cuántas veces cada proceso padre los lanzó:

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 (Image="*cmd.exe" OR Image="*powershell.exe") | stats count by ParentImage, Image
```

Buscar los eventos donde el Bloc de notas de Windows (`notepad.exe`) ejecutó directamente `cmd.exe` o `powershell.exe`:

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 (Image="*cmd.exe" OR Image="*powershell.exe") ParentImage="C:\\Windows\\System32\\notepad.exe"
```

Buscar cualquier evento en el índice main que contenga el texto `10.0.0.229` en alguna parte y agrupa los resultados contando cuántos eventos hay por cada tipo de fuente (`sourcetype`):

```spl
index="main" 10.0.0.229 | stats count by sourcetype
```

Buscar y mostrar todos los eventos crudos del registro del sistema de Linux (`linux:syslog`) dentro del índice main que contengan la dirección IP `10.0.0.229`:

```spl
index="main" 10.0.0.229 sourcetype="linux:syslog"
```

Buscar eventos de Sysmon que mencionen la IP 10.0.0.229 y contar cuántas veces se ejecutó cada comando exacto (`CommandLine`) asociado a ellos:

```spl
index="main" 10.0.0.229 sourcetype="WinEventLog:sysmon" | stats count by CommandLine
```

Buscar eventos de Sysmon que mencionen la IP 10.0.0.229 y contar cuántas veces se ejecutó cada comando exacto (`CommandLine`) asociado a ellos agregando el nombre del equipo (`host`) a la agrupación para saber en qué máquina específica se ejecutó cada comando:

```spl
index="main" 10.0.0.229 sourcetype="WinEventLog:sysmon" | stats count by CommandLine, host
```

Buscar eventos de seguridad de Windows donde una cuenta de usuario (y no una cuenta de máquina) intentó leer o acceder a propiedades críticas de un objeto en Active Directory para detectar un ataque de DCSync:

```spl
index="main" EventCode=4662 Access_Mask=0x100 Account_Name!=*$
```

Buscar eventos de Sysmon donde algún programa accedió a la memoria del proceso `lsass.exe` (el encargado de guardar las credenciales en Windows) y contar qué ejecutables (`SourceImage`) lo hicieron:

```spl
index="main" EventCode=10 lsass | stats count by SourceImage
```

Buscar y mostrar los eventos crudos de Sysmon donde el Bloc de notas de Windows (`notepad.exe`) intentó acceder directamente a la memoria del proceso `lsass.exe`:

```spl
index="main" EventCode=10 lsass SourceImage="C:\\Windows\\System32\\notepad.exe"
```

Buscar eventos de Sysmon donde la pila de llamadas en memoria (`CallTrace`) contiene la palabra `UNKNOWN` (un indicador muy fuerte de inyección de código) y agruparlos contando cuántos hay por cada `EventCode`:

```spl
index="main" CallTrace="*UNKNOWN*" | stats count by EventCode
```

Buscar los eventos de Sysmon donde el `CallTrace` contiene la palabra `UNKNOWN` (señal de ejecución de código inyectado en memoria) y agrupar los resultados contando cuántas veces lo generó cada programa origen (`SourceImage`):

```spl
index="main" CallTrace="*UNKNOWN*" | stats count by SourceImage
```

Filtrar los eventos de Sysmon donde hay ejecución de código no respaldado en disco (`CallTrace="*UNKNOWN*"`), descarta los casos donde un programa se accedió a sí mismo (`SourceImage!=TargetImage`), y contar qué programas interactuaron con otros procesos distintos:

```spl
index="main" CallTrace="*UNKNOWN*" | where SourceImage!=TargetImage | stats count by SourceImage
```

Filtrar los eventos de código no respaldado en disco (`CallTrace="*UNKNOWN*"`) entre procesos distintos agregando tres exclusiones específicas para eliminar el ruido de aplicaciones hechas en .NET antes de contar qué ejecutables (`SourceImage`) lo hicieron:

```spl
index="main" CallTrace="*UNKNOWN*" SourceImage!="*Microsoft.NET*" CallTrace!=*ni.dll* CallTrace!=*clr.dll* | where SourceImage!=TargetImage | stats count by SourceImage
```

Filtrar los eventos de código no respaldado en disco (`CallTrace="*UNKNOWN*"`) entre procesos distintos agregando tres exclusiones específicas para eliminar el ruido de aplicaciones hechas en .NET antes de contar qué ejecutables (`SourceImage`) lo hicieron eliminando el ruido generado por aplicaciones de 32 bits corriendo en un Windows de 64 bits:

```spl
index="main" CallTrace="*UNKNOWN*" SourceImage!="*Microsoft.NET*" CallTrace!=*ni.dll* CallTrace!=*clr.dll* CallTrace!=*wow64* | where SourceImage!=TargetImage | stats count by SourceImage
```

Filtrar los eventos de código no respaldado en disco (`CallTrace="*UNKNOWN*"`) entre procesos distintos agregando tres exclusiones específicas para eliminar el ruido de aplicaciones hechas en .NET antes de contar qué ejecutables (`SourceImage`) lo hicieron eliminando el ruido generado por aplicaciones de 32 bits corriendo en un Windows de 64 bits, quitando el ruido de la interfaz gráfica de Windows antes de mostrar los sospechosos:

```spl
index="main" CallTrace="*UNKNOWN*" SourceImage!="*Microsoft.NET*" CallTrace!=*ni.dll* CallTrace!=*clr.dll* CallTrace!=*wow64* SourceImage!="C:\\Windows\\Explorer.EXE" | where SourceImage!=TargetImage | stats count by SourceImage
```

Filtrar los eventos de código no respaldado en disco (`CallTrace="*UNKNOWN*"`) entre procesos distintos agregando tres exclusiones específicas para eliminar el ruido de aplicaciones hechas en .NET antes de contar qué ejecutables (`SourceImage`) lo hicieron eliminando el ruido generado por aplicaciones de 32 bits corriendo en un Windows de 64 bits, quitando el ruido de la interfaz gráfica de Windows antes de mostrar los sospechosos y muestra la tabla final con el par exacto de proceso atacante, proceso víctima y la ruta completa de la llamada en memoria (`CallTrace`):

```spl
index="main" CallTrace="*UNKNOWN*" SourceImage!="*Microsoft.NET*" CallTrace!=*ni.dll* CallTrace!=*clr.dll* CallTrace!=*wow64* SourceImage!="C:\\Windows\\Explorer.EXE" | where SourceImage!=TargetImage | stats count by SourceImage, TargetImage, CallTrace
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 Image=*\\ipconfig.exe OR Image=*\\net.exe OR Image=*\\whoami.exe OR Image=*\\netstat.exe OR Image=*\\nbtstat.exe OR Image=*\\hostname.exe OR Image=*\\tasklist.exe | stats count by Image,CommandLine | sort - count
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=22  QueryName="*github*" | stats count by Image, QueryName
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=13 Image="C:\\Windows\\system32\\services.exe" TargetObject="HKLM\\System\\CurrentControlSet\\Services\\*\\ImagePath" | rex field=Details "(?<reg_file_name>[^\\\]+)$" | eval reg_file_name = lower(reg_file_name), file_name = if(isnull(file_name),reg_file_name,lower(file_name)) | stats values(Image) AS Image, values(Details) AS RegistryDetails, values(_time) AS EventTimes, count by file_name, ComputerName
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=11 Image=System | stats count by TargetFilename
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=18 Image=System | stats count by PipeName
```

```spl
index="main" EventCode=11 (TargetFilename="*.zip" OR TargetFilename="*.rar" OR TargetFilename="*.7z") | stats count by ComputerName, User, TargetFilename | sort - count
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=11 Image="*powershell.exe*" |  stats count by Image, TargetFilename |  sort + count
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=11 Image="*msedge.exe" TargetFilename=*"Zone.Identifier" |  stats count by TargetFilename |  sort + count
```

```spl
index="main" EventCode=1 | regex Image="C:\\\\Users\\\\.*\\\\Downloads\\\\.*" |  stats count by Image
```

```spl
index="main" EventCode=11 (TargetFilename="*.exe" OR TargetFilename="*.dll") TargetFilename!="*\\windows\\*" | stats count by User, TargetFilename | sort + count
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 (CommandLine="*psexe*.exe" NOT (CommandLine="*PSEXESVC.exe" OR CommandLine="*PsExec64.exe")) OR (ParentCommandLine="*psexe*.exe" NOT (ParentCommandLine="*PSEXESVC.exe" OR ParentCommandLine="*PsExec64.exe")) OR (ParentImage="*psexe*.exe" NOT (ParentImage="*PSEXESVC.exe" OR ParentImage="*PsExec64.exe")) OR (Image="*psexe*.exe" NOT (Image="*PSEXESVC.exe" OR Image="*PsExec64.exe")) |  table Image, CommandLine, ParentImage, ParentCommandLine
```

```spl
index="main" EventCode=3 NOT (DestinationPort=80 OR DestinationPort=443 OR DestinationPort=22 OR DestinationPort=21) | stats count by SourceIp, DestinationIp, DestinationPort | sort - count
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=3 | bin _time span=1h | stats count as NetworkConnections by _time, Image | streamstats time_window=24h avg(NetworkConnections) as avg stdev(NetworkConnections) as stdev by Image | eval isOutlier=if(NetworkConnections > (avg + (0.5*stdev)), 1, 0) | search isOutlier=1
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" Image=*cmd.exe | eval len=len(CommandLine) | table User, len, CommandLine | sort - len
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" Image=*cmd.exe ParentImage!="*msiexec.exe" ParentImage!="*explorer.exe" | eval len=len(CommandLine) | table User, len, CommandLine | sort - len
```

```spl
index="main" EventCode=1 (CommandLine="*cmd.exe*") | bucket _time span=1h | stats count as cmdCount by _time User CommandLine | eventstats avg(cmdCount) as avg stdev(cmdCount) as stdev | eval isOutlier=if(cmdCount > avg+1.5*stdev, 1, 0) | search isOutlier=1
```

```spl
index="main" EventCode=7 | bucket _time span=1h | stats dc(ImageLoaded) as unique_dlls_loaded by _time, Image | where unique_dlls_loaded > 3 | stats count by Image, unique_dlls_loaded
```

```spl
index="main" EventCode=7 NOT (Image="C:\\Windows\\System32*") NOT (Image="C:\\Program Files (x86)*") NOT (Image="C:\\Program Files*") NOT (Image="C:\\ProgramData*") NOT (Image="C:\\Users\\waldo\\AppData*")| bucket _time span=1h | stats dc(ImageLoaded) as unique_dlls_loaded by _time, Image | where unique_dlls_loaded > 3 | stats count by Image, unique_dlls_loaded | sort - unique_dlls_loaded
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1 | transaction ComputerName, Image | where mvcount(ProcessGuid) > 1 | stats count by Image, ParentImage
```

```spl
index="main" sourcetype="WinEventLog:Sysmon" EventCode=1  | transaction ComputerName, Image  | where mvcount(ProcessGuid) > 1 | search Image="C:\\Windows\\System32\\rundll32.exe" ParentImage="C:\\Windows\\System32\\svchost.exe" | table CommandLine, ParentCommandLine
```