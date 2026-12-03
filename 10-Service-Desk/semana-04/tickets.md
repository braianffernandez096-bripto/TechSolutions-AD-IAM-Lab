# 🎫 Tickets de la semana 4

SLA en formato *tiempo restante* al cerrar el reloj (negativo = incumplido). "n/a" = ticket interno, fuera del SLA de primera respuesta. Las respuestas de otras áreas (SOC, IAM, RRHH, gerentes y usuarios) son simuladas; los comandos y la evidencia son del laboratorio real.

> Esta semana no se cargaron clientes nuevos en Jira (límite del trial): todos los tickets usan clientes existentes. Por eso el caso de Valentín Moreno, que todavía no es cliente, lo reporta RRHH.

## Día 16

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-66 | Mariana Díaz (RRHH), por Valentín Moreno | Incidente · Medium | 0:45 / 3:44 | **Hecho.** Primer inicio de sesión: la contraseña nueva no cumplía la política (12 caracteres, complejidad, historial de 24, antigüedad mínima de 1 día). Se explicaron los requisitos **sin dictarle una contraseña** y con un consejo para armar una segura. Ya pudo entrar |
| TSD-67 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / 3:43 | **Hecho.** Cuenta administrativa nominal `adm.ptorres` en `11_Cuentas-Admin` (sin delegación Kerberos, solo `SG_Delegados_Helpdesk`); la cuenta diaria `ptorres` ya no tiene privilegios; contraseña de `adm.bfernandez` cambiada para uso exclusivo, después de verificar que ningún servicio ni tarea la use |
| TSD-68 | Fernando Silva | Solicitud · Medium | 0:41 / 3:41 | **Hecho.** Con la aprobación de RRHH (solo archivos de trabajo) y **sin reactivar la cuenta**: `erossi` no tiene carpeta personal, ni archivos en Ventas, ni perfil en WIN10. No hay archivos en ubicaciones administradas; informado al SOC |
| TSD-69 | Mariana Díaz (RRHH) | Solicitud · Medium | 0:41 / 3:41 | **Hecho.** Puesto de `gperalta` corregido a "Gerente de Finanzas" (lo detectó la revisión de accesos del TSD-53) |

## Día 17

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-70 | Sebastián Morales (Security Manager) | Solicitud · Medium | 0:50 / 3:50 | **Hecho.** Delegación con `dsacls` sobre `07_Ventas` para `GG_IAM`, solo en objetos `user`: *Reset Password*, `pwdLastSet` y `lockoutTime`. Nada de crear, borrar ni mover. **Hallazgo:** la delegación de Help Desk no tiene `lockoutTime` (no puede desbloquear sin resetear) |
| TSD-71 | Sofía Álvarez (SOC, interno) | Solicitud · Medium | n/a / 3:47 | **Hecho.** **86 cuentas** habilitadas con la contraseña inicial (`pwdLastSet = 0`). 47 son de un alta masiva del 22/11 a las 22:21, el mismo lote de `hvillalba` e `ygodoy` (TSD-37). Riesgo y propuesta al SOC; sin cambios |
| TSD-72 | Sofía Álvarez (SOC, interno) | Solicitud · Medium | n/a / 3:42 | **Hecho.** 7 cuentas en `13_Disabled_Users`, todas deshabilitadas y **sin grupos**. `mlopez` con registro parcial; `storres` y `mgimenez` sin registro y desconocidas para RRHH (probablemente de prueba). Propuesta: formato único de baja |
| TSD-73 | Pedro Castillo | Incidente · Medium | 0:56 / 3:55 | **Hecho.** Aviso de contraseña vencida legítimo (`PasswordExpired = True`, sin bloqueo). Se le explicó cómo diferenciarlo de un phishing (pantalla de Windows contra un correo o link). Cambió la contraseña |

## Día 18

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-74 | Sofía Álvarez (SOC) | Incidente · Medium | 0:45 / 3:45 | **Hecho.** Triaje de la alerta de bloqueo de `bmaldonado`: 5 × 4771 desde WIN10 a ritmo manual y 4740. Sin intentos contra otras cuentas desde ese equipo: **no es password spraying**. La usuaria volvió de vacaciones y probó la contraseña anterior. **Verdadero positivo benigno**; desbloqueada |
| TSD-75 | Gisela Pereyra Aguirre | Solicitud · Medium | 0:43 / 3:43 | **Hecho.** VPN para `cnunez`, aprobada por su jefa y **confirmada por llamada interna** con la jefa y la usuaria (la cuenta fue objetivo del TSD-54). Agregada a `GG_VPN`; el SOC monitorea sus accesos remotos |
| TSD-76 | Nicolas Romero | Solicitud · High | 0:11 / 1:41 | **Hecho.** El pedido llegó por chat: se exigió el ticket. Con la aprobación del dueño de Finanzas (Diego Pérez): **solo lectura hasta el 10/12** con `DL_Finanzas_R`, registrada en la descripción de la cuenta |

## Día 19

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-77 | Paula Figueroa\* | Solicitud · Medium | 0:27 / 3:27 | **Hecho.** Con la aprobación del Security Manager: grupo integrado **Lectores del registro de eventos** (`S-1-5-32-573`) hasta el 31/12, en lugar de Admins. del dominio (TSD-62). Registrado en la descripción |
| TSD-78 | Romina Vega | Incidente · High | 0:08 / 1:36 | **Hecho.** Phishing reportado **sin clic**, siguiendo la guía. Sin actividad en la cuenta después del reset del TSD-51. El SOC bloqueó el dominio nuevo de la misma campaña; llegó a 9 personas y nadie ingresó datos |
| TSD-79 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / 3:27 | **Hecho.** Protección contra eliminación en las **89 cuentas de usuario habilitadas** (antes 0 de 89). Corrección al pedido: una cuenta protegida no se puede **mover**, así que el procedimiento de bajas suma "quitar la protección" |

\* En la exportación de Jira el informador figura como Paula Benítez: el cliente se eligió mal al cargar el ticket (dos clientes con el mismo nombre).

## Día 20

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-80 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / — | [Informe semanal](informe-semanal.md) |
| TSD-81 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / — | [Informe del mes](../informe-mensual.md) |

## Tipo de cada ticket en Jira

| Clave | Canal | Tipo de actividad | Tipo de solicitud |
|---|---|---|---|
| TSD-66 | Teléfono | Incident | Report a system problem |
| TSD-67 | Portal | Service request | Get IT help (+ `interno`) |
| TSD-68 a TSD-70 | Portal | Service request | Get IT help |
| TSD-71, TSD-72 | Portal | Service request | Get IT help (+ `interno`) |
| TSD-73 | Teléfono | Incident | Report a system problem |
| TSD-74 | Portal | Incident | Report a system problem |
| TSD-75 | Portal | Service request | Get IT help |
| TSD-76 | Chat → Portal | Service request | Get IT help |
| TSD-77 | Portal | Service request | Get IT help |
| TSD-78 | Portal | Incident | Report a system problem |
| TSD-79 a TSD-81 | Portal | Service request | Get IT help (+ `interno`) |

## Observaciones de carga

Sin incumplimientos de SLA esta semana. Quedan estas correcciones de datos en Jira, ninguna con impacto en el SLA:

| Ticket | Observación |
|---|---|
| TSD-66, TSD-74 | Quedaron en *Medium*. Por la matriz de prioridad correspondía *High* (una persona sin poder trabajar) |
| TSD-77 | Informador cargado como Paula Benítez en lugar de Paula Figueroa |
| TSD-25 (semana 1) | Le falta la etiqueta `dia-05`: no aparece en los filtros por día, pero sí en la exportación completa |
