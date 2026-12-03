# 🔐 TechSolutions — Active Directory & IAM Lab
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-blue)
![IAM](https://img.shields.io/badge/IAM-AGDLP-purple)
![PowerShell](https://img.shields.io/badge/PowerShell-Automatización-blue)
![PingCastle](https://img.shields.io/badge/PingCastle-70%20%E2%86%92%205-brightgreen)
---
## 📌 Descripción
Este proyecto consiste en la implementación de un laboratorio empresarial de Active Directory e Identity and Access Management (IAM) utilizando Windows Server 2022.

El objetivo principal fue simular un entorno corporativo en el que se gestionan identidades, accesos, grupos, equipos, políticas de seguridad, recursos compartidos y procesos completos del ciclo de vida de los usuarios.

El laboratorio fue diseñado y validado en un entorno virtualizado, reproduciendo procedimientos habituales de administración de sistemas, soporte IT e IAM.

---

![Progreso del riesgo de dominio](11-Hardening-PingCastle/Evidencias/11-Grafico-Progreso-Score.png)

---

## 🎯 Objetivos del proyecto
- Implementar un dominio empresarial con Active Directory Domain Services.
- Diseñar una estructura organizada de Unidades Organizativas (OU).
- Crear y administrar usuarios y grupos.
- Implementar el modelo de permisos **AGDLP**.
- Configurar recursos compartidos y permisos NTFS.
- Implementar políticas de seguridad mediante Group Policy.
- Configurar auditoría de eventos relacionados con Active Directory.
- Simular procesos de alta, transferencia y baja de usuarios.
- Implementar procedimientos de restablecimiento de contraseña y desbloqueo de cuentas.
- Configurar delegación administrativa para un equipo de Helpdesk.
- Automatizar tareas administrativas mediante PowerShell.
- Validar cada implementación mediante pruebas y evidencias.
- Auditar el dominio con **PingCastle**, aplicar hardening iterativo y bajar el score de riesgo de **70 a 5**.
- Validar las defensas con pruebas desde una VM Kali y detectar la actividad con Event Viewer y Sysmon.
---
## 🏗️ Arquitectura del laboratorio
El entorno representa una infraestructura empresarial simplificada basada en Windows Server 2022 y clientes Windows unidos al dominio.
```text
                         ┌────────────────────────────┐
                         │       TECHSOLUTIONS        │
                         │      Active Directory      │
                         │                            │
                         │   techsolutions.local      │
                         └─────────────┬──────────────┘
                                       │
             ┌─────────────────────────┼─────────────────────────┐
             │                         │                         │
             ▼                         ▼                         ▼
      ┌──────────────┐        ┌────────────────┐        ┌──────────────┐
      │    Usuarios  │        │     Grupos     │        │    Equipos   │
      │              │        │                │        │              │
      │   OUs        │        │ GG / DL        │        │ Windows 10   │
      │ Departamentos│        │ AGDLP          │        │ Windows 11   │
      └──────────────┘        └───────┬────────┘        │ Servidores   │
                                      │                 └──────────────┘
                                      ▼
                              ┌─────────────────┐
                              │  File Server    │
                              │                 │
                              │ NTFS / Recursos │
                              └─────────────────┘
```

> El laboratorio suma una VM **Kali Linux** (para validar defensas) y **Sysmon 15.22** en DC01 y en el cliente Windows 10 como telemetría de detección.

> Las OUs de equipos (`Windows10`, `Windows11`, `Laptops` y `Servidores`) están creadas en `09_Equipos` / `10_Servidores`; hoy el laboratorio tiene un cliente Windows 10 unido al dominio.

---
## 🗂️ Índice
| Carpeta | Contenido |
|---|---|
| [`01-Infraestructura`](01-Infraestructura/) | Instalación de Windows Server 2022, AD DS, DNS |
| [`02-Active-Directory`](02-Active-Directory/) | Unidades Organizativas, usuarios, grupos globales |
| [`03-IAM-AGDLP`](03-IAM-AGDLP/) | Grupos Domain Local y modelo AGDLP completo |
| [`04-File-Server`](04-File-Server/) | Carpetas compartidas, permisos NTFS, control de acceso |
| [`05-Group-Policy`](05-Group-Policy/) | GPOs: banner legal, bloqueo de cuenta, restricciones |
| [`06-Auditoria`](06-Auditoria/) | Auditoría de archivos y de objetos de Active Directory |
| [`07-Casos-IAM`](07-Casos-IAM/) | 7 casos reales resueltos: Joiner, Mover, Leaver, Reset Password, Unlock Account, Disable/Delete User, Delegación de permisos |
| [`08-PowerShell`](08-PowerShell/) | Scripts de automatización (alta masiva, reporte de bajas) |
| [`09-Documentacion`](09-Documentacion/) | Arquitectura y decisiones de diseño |
| [`10-Service-Desk`](10-Service-Desk/) | Simulación de Help Desk L1 en Jira Service Management: 80 tickets en 20 días (un mes), SLA de primera respuesta de 70 % a 100 %, escalamientos al SOC/IAM, incidentes de seguridad detectados desde tickets comunes, informe mensual y guía de resolución manual en la interfaz de AD |
| [`11-Hardening-PingCastle`](11-Hardening-PingCastle/) | Auditoría con PingCastle 4.1.2.0 y 9 iteraciones de hardening: score 70 → 5 |
| [`12-Ataque-y-Deteccion`](12-Ataque-y-Deteccion/) | 5 escenarios validados desde Kali: detección (Event ID / Sysmon), defensa y re-test, mapeados a MITRE ATT&CK |
| [`13-Wazuh-SIEM`](13-Wazuh-SIEM/) | SIEM con Wazuh: agentes en DC01 y Win10, 9 reglas propias (7 de detección + 2 de afinado) validadas repitiendo los ataques reales, triaje de falsos positivos y notas operativas |
---
## 🎯 Habilidades demostradas
- Instalación y configuración de Active Directory Domain Services.
- Diseño de estructura organizativa (OUs) a escala empresarial.
- Gestión de identidades: ciclo de vida completo de usuario (Joiner-Mover-Leaver).
- Modelo de control de acceso AGDLP.
- Permisos NTFS y de recurso compartido, y la diferencia entre ambos.
- Group Policy Objects: seguridad, restricciones, cumplimiento.
- Auditoría de Active Directory (SACL, Advanced Audit Policy, análisis de Event IDs).
- Delegación de permisos siguiendo el principio de mínimo privilegio.
- Automatización con PowerShell (alta masiva, reportes).
- Auditoría de seguridad de AD con PingCastle y hardening iterativo (LAPS, Fine-Grained Password Policy, Protected Users, admin nominal, krbtgt, AES-only, LLMNR/mDNS off).
- Detección con Event IDs de seguridad y Sysmon, mapeada a MITRE ATT&CK (T1558.003, T1558.004, T1110.003, T1003.006, T1222.001, T1557.001).
- Ingeniería de detección en Wazuh: reglas personalizadas sobre el Security log y Sysmon, validadas contra el ataque real (positiva y negativa) y triaje documentado de falsos positivos.
- Redacción de detecciones accionables para un SOC L1 (qué evento, qué campo, qué umbral).
- Gestión de tickets ITSM en Jira Service Management: triaje, SLA, escalamiento, verificación de identidad y base de conocimiento.
- Documentación técnica orientada a portafolio.
---
## ✅ Estado del proyecto
- Laboratorio de IAM + Active Directory (carpetas `01` a `09`): **completo**.
- Hardening con PingCastle (carpeta `11`): **completo**, con pendientes documentados en [`pendientes.md`](11-Hardening-PingCastle/pendientes.md).
- Escenarios de ataque y detección (carpeta `12`): **completo** (5 escenarios).
- SIEM con Wazuh (carpeta `13`): **completo** (9 reglas validadas), con pendientes listados en su [README](13-Wazuh-SIEM/README.md#-pendientes).
- Service Desk con Jira (carpeta `10`): **completo** (4 semanas, 80 tickets, SLA de resolución 100 %), con pendientes en el [informe del mes](10-Service-Desk/informe-mensual.md#6-pendientes-para-el-mes-que-viene).
- Próximas fases: Microsoft 365 / Entra ID híbrido y re-auditoría final con PingCastle 4.1.2.0.

> ⚠️ Laboratorio aislado con fines educativos. Los usuarios y configuraciones débiles que aparecen en la documentación se crearon a propósito en el laboratorio y ya fueron remediados.
