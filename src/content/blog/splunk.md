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