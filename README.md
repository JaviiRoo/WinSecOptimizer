# 🛡️ WinSecOptimizer

Este repositorio contiene una colección de scripts, comandos y buenas prácticas para optimizar, limpiar y reforzar la seguridad de sistemas Windows. Ideal para usuarios técnicos, entusiastas de la ciberseguridad y administradores que buscan mantener sus equipos limpios, rápidos y protegidos.

---

## 📦 Contenido

- 🧼 Limpieza de archivos residuales
- 🛡️ Análisis y eliminación de virus
- 🔒 Revisión de seguridad general
- 🚀 Optimización del arranque
- 📊 Generación de informes
- 🚨 Alertas de reactivación no autorizada
- 🧠 Buenas prácticas de seguridad
- 🧰 Herramientas recomendadas

---

## 🧼 Limpieza de archivos residuales

```powershell
# Ejecuta PowerShell como administrador

# Limpia archivos temporales del sistema
Remove-Item -Path "$env:TEMP\*" -Recurse -Force
Remove-Item -Path "C:\Windows\Temp\*" -Recurse -Force

# Limpia la caché de Windows Update
Stop-Service -Name wuauserv
Remove-Item -Path "C:\Windows\SoftwareDistribution\Download\*" -Recurse -Force
Start-Service -Name wuauserv

# Limpia la papelera de reciclaje
Clear-RecycleBin -Force
```

## 🧹 Herramientas gráficas recomendadas

- **Storage Sense** → Configuración → Sistema → Almacenamiento
- **CCleaner** → Limpieza profunda (versión gratuita disponible)

## 🛡️ Análisis y eliminación de virus

```powershell
# Escaneo rápido
Start-MpScan -ScanType QuickScan

# Escaneo completo
Start-MpScan -ScanType FullScan

# Ver amenazas detectadas
Get-MpThreat
```

## 🧰 Antivirus gratuitos recomendados

| Antivirus	| Características destacadas |
| Malwarebytes |	Excelente para malware y adware |
| Kaspersky Free | Buen motor de detección, bajo consumo |
| Bitdefender Free |	Protección en tiempo real, silencioso |

## 🔒 Revisión de seguridad general

### 🔍 Procesos sospechosos

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

### 🔐 Programas que se inician con Windows

```powershell
Get-CimInstance -ClassName Win32_StartupCommand | Select Name, Command, Location
```

### 📡 Conexiones activas

```powershell
netstat -ano | findstr ESTABLISHED
```

## 🚀 Optimización del arranque

### Script: OptimizeStartup.ps1

Este script:

1. 📋 Lista el estado actual de las apps de inicio
2. ❌ Desactiva las que no son esenciales
3. 📝 Genera un informe en formato .txt
4. 🚨 Configura alertas si alguna app se reactiva sin permiso

📁 Informe generado: Startup_Optimization_Report.txt 
📁 Script de alerta: CheckStartupAlerts.ps1

#### 🧪 ¿Cómo usarlo?

```powershell
.\OptimizeStartup.ps1
.\CheckStartupAlerts.ps1
```

## 🧠 Buenas prácticas de seguridad

- ✅ Mantén Windows y tus programas actualizados
- 🔐 Usa contraseñas fuertes y únicas (Bitwarden recomendado)
- 🧊 Activa el Firewall de Windows
- 📁 No ejecutes scripts o archivos de fuentes desconocidas
- 🧬 Usa una máquina virtual para pruebas

## 🛠️ Eliminación avanzada de amenazas

1. ✅ Escaneo completo con Windows Defender
2. 🧼 Herramienta de eliminación de software malicioso (mrt)
3. 🧹 Revisión manual con Autoruns
4. 🔍 Análisis de archivos sospechosos con [VirusTotal](https://www.virustotal.com) y [Hybrid Analysis](https://www.hybrid-analysis.com)

## 🔐 Reforzar protección contra ransomware

```powershell
Set-MpPreference -EnableControlledFolderAccess Enabled
```

### ➕ Añadir apps de confianza

```powershell
Add-MpPreference -ControlledFolderAccessAllowedApplications "C:\Ruta\A\TuApp.exe"
```

Ejemplo:

```powershell
Add-MpPreference -ControlledFolderAccessAllowedApplications "C:\Program Files\obs-studio\bin\64bit\obs64.exe"
```

## 🧠 Consejo adicional

- 🧯 Desconecta tu equipo de Internet si sospechas actividad maliciosa
- 📦 Usa Windows Sandbox (Windows Pro) para probar archivos sin riesgo
- 💾 Haz copia de seguridad de tus archivos importantes
- 🧼 Desinstala software innecesario desde Configuración → Aplicaciones

## 📚 Créditos

Este proyecto fue creado por [Javier] como parte de una iniciativa personal para reforzar la seguridad y el rendimiento de sistemas Windows. Contribuciones, mejoras y sugerencias son bienvenidas.

## 📜 Licencia

Este repositorio se distribuye bajo la licencia MIT. Puedes usar, modificar y compartir libremente.

## 🤝 Contribuciones

¿Tienes ideas para mejorar este toolkit? ¡Haz un fork, abre un issue o envía un pull request!
