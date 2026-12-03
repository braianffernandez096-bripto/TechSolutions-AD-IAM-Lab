# 📅 Semana 4 — Diario de trabajo

16 tickets en 5 días simulados (TSD-66 a TSD-81). La última semana del mes cerró los temas abiertos de las anteriores: **cuentas administrativas nominales**, delegación por OU para IAM, auditorías de higiene de cuentas y protección de las cuentas de usuario. Por primera vez, **ningún incumplimiento de SLA** y ningún incidente de seguridad nuevo. Terminó con el informe semanal y el [informe del mes](../informe-mensual.md).

- 📊 Métricas, SLA y mejoras: [`informe-semanal.md`](informe-semanal.md)
- 📅 Cierre del mes (80 tickets): [`informe-mensual.md`](../informe-mensual.md)
- 🎫 Cada ticket con su resolución: [`tickets.md`](tickets.md)
- 🧪 Cómo se simuló cada problema en el laboratorio: [`preparacion-laboratorio.md`](preparacion-laboratorio.md)

## Resultado

| Métrica | Semana 1 | Semana 2 | Semana 3 | Semana 4 |
|---|---|---|---|---|
| Tickets | 25 | 20 | 19 | 16 (4 incidentes, 12 solicitudes) |
| SLA de resolución | 100 % | 100 % | 100 % | **100 %** |
| SLA de primera respuesta | 70 % | 86 % | 94 % | **100 %** (10 de 10) |

## Día 16 — Cuentas nominales

![Cola del día 16](Evidencias/01-dia16-cola.png)

**TSD-67:** después de cinco incidentes con la cuenta compartida `adm.bfernandez`, el IT Manager aprobó separar las cuentas. Pablo tiene ahora una cuenta administrativa **nominal**, con solo los permisos de Help Desk, y su cuenta diaria (la del correo) ya no tiene privilegios. La contraseña de `adm.bfernandez` se cambió para que la use una sola persona, después de verificar que ningún servicio ni tarea programada dependiera de ella.

| Antes: privilegios en la cuenta diaria | `adm.ptorres`, sin delegación Kerberos |
|---|---|
| ![ptorres en SG_Delegados_Helpdesk](Evidencias/03-tsd67-antes.png) | ![adm.ptorres en 11_Cuentas-Admin](Evidencias/04-tsd67-adm-ptorres.png) |

| Ningún servicio ni tarea usa `adm.bfernandez` | Contraseña cambiada |
|---|---|
| ![Sin resultados](Evidencias/05-tsd67-sin-servicios.png) | ![PasswordLastSet 03/12 15:30](Evidencias/06-tsd67-contrasena-rotada.png) |

**TSD-66:** Valentín, en su primer día, no podía poner una contraseña nueva. Se le explicó la política **sin dictarle ninguna contraseña**, con un consejo para armar una segura.

![12 caracteres, complejidad, historial 24 y FGPP de 25 para las cuentas de servicio](Evidencias/02-tsd66-politica-contrasenas.png)

**TSD-68:** el jefe pidió los archivos de un ex empleado. Con la aprobación de RRHH se buscaron **sin reactivar la cuenta**, y no había nada en ubicaciones administradas. Se informó al SOC.

| Sin carpeta personal ni inicios de sesión | Ningún archivo suyo en Ventas | Sin perfil en WIN10 |
|---|---|---|
| ![erossi](Evidencias/07-tsd68-cuenta.png) | ![Sin resultados](Evidencias/08-tsd68-carpeta-ventas.png) | ![Test-Path False](Evidencias/09-tsd68-perfil-win10.png) |

**TSD-69:** corrección de puesto pedida por RRHH, la fuente válida.

![Gerente de Finanzas](Evidencias/10-tsd69-puesto.png)

## Día 17 — Delegar lo justo

![Cola del día 17](Evidencias/11-dia17-cola.png)

**TSD-70:** el Security Manager aprobó que IAM pueda restablecer contraseñas y desbloquear cuentas en Ventas, **y nada más**. Se delegó con `dsacls` sobre los objetos `user` de la OU: el derecho *Reset Password* y la escritura de `pwdLastSet` (forzar el cambio) y `lockoutTime` (desbloquear). Revisando la OU apareció un hallazgo: la delegación de Help Desk tiene el reset, pero **no el desbloqueo**.

| Antes: ninguna entrada de `GG_IAM` | Después: tres permisos, solo sobre usuarios |
|---|---|
| ![Sin resultados](Evidencias/13-tsd70-antes.png) | ![Reset Password, pwdLastSet, lockoutTime](Evidencias/14-tsd70-delegacion.png) |

**TSD-72:** auditoría de bajas. Las 7 cuentas deshabilitadas están sin grupos, pero tres no tienen el registro completo, y dos (`storres` y `mgimenez`) no las conoce RRHH: coinciden con los usuarios de ejemplo del script de alta masiva.

| Descripción de cada baja | Ninguna conserva grupos |
|---|---|
| ![13_Disabled_Users](Evidencias/15-tsd72-deshabilitadas.png) | ![Grupos vacíos](Evidencias/16-tsd72-sin-grupos.png) |

**TSD-71:** el SOC pidió las cuentas que nunca cambiaron la contraseña inicial: **86 habilitadas**, 47 de ellas del alta masiva del 22/11 a las 22:21, el mismo lote en el que aparecieron las cuentas del TSD-37. **TSD-73:** el aviso de contraseña vencida de Pedro era legítimo, y se aprovechó para explicarle cómo distinguirlo de un phishing.

![PasswordExpired True, sin bloqueo](Evidencias/12-tsd73-contrasena-vencida.png)

## Día 18 — Triaje de una alerta

![Cola del día 18](Evidencias/17-dia18-cola.png)

**TSD-74:** el SOC asignó a L1 el triaje de un bloqueo. Cinco intentos desde WIN10 en un minuto, a ritmo manual, y ningún intento contra otras cuentas desde ese equipo: los otros fallos de la última hora eran de `facosta` y del técnico después del cambio de contraseña del TSD-67. Con la devolución de llamada se confirmó: la usuaria volvía de vacaciones. **Verdadero positivo benigno.**

| Intentos y bloqueo | Otras cuentas con fallos | Origen de esos fallos | Desbloqueada |
|---|---|---|---|
| ![4771 y 4740 de bmaldonado](Evidencias/18-tsd74-eventos.png) | ![adm.bfernandez, bmaldonado, facosta](Evidencias/19-tsd74-otras-cuentas.png) | ![WIN10 y ::1](Evidencias/20-tsd74-origen.png) | ![LockedOut False](Evidencias/21-tsd74-desbloqueo.png) |

**TSD-75:** VPN para Celeste, aprobada por su jefa. Como Celeste fue el objetivo de la suplantación del TSD-54, el ticket solo no alcanzó: se confirmó por **llamada interna** con la jefa y con la usuaria antes de agregarla al grupo.

| `GG_VPN` antes | Celeste agregada, grupo con descripción |
|---|---|
| ![Miembros de GG_VPN](Evidencias/22-tsd75-gg-vpn.png) | ![cnunez en GG_VPN](Evidencias/23-tsd75-vpn-celeste.png) |

**TSD-76:** un pedido "urgente" que llegó por chat. Se pidió el ticket, se identificó al dueño de la carpeta y se dio el mínimo acceso: **lectura hasta el 10/12**, registrada en la cuenta.

![nromero en DL_Finanzas_R hasta el 10/12](Evidencias/24-tsd76-lectura-temporal.png)

## Día 19 — Lo que dejó el mes

![Cola del día 19](Evidencias/25-dia19-cola.png)

**TSD-78:** Romina, la usuaria que entregó sus credenciales en el TSD-51, reportó el siguiente phishing **sin hacer clic**, siguiendo la guía de la base de conocimiento. Su cuenta no tuvo actividad después del reset.

![Único 4624: el del atacante, antes de la contención](Evidencias/26-tsd78-sin-actividad.png)

**TSD-77:** la auditoría que en el TSD-62 pedía Admins. del dominio se resolvió con un **grupo integrado**: Lectores del registro de eventos, hasta el 31/12.

![pfigueroa en Lectores del registro de eventos](Evidencias/27-tsd77-lectores-registro.png)

**TSD-79:** protección contra eliminación en todas las cuentas de usuario habilitadas, verificada antes y después. El pedido decía que no afectaba las bajas, pero sí: una cuenta protegida **no se puede mover**, así que el procedimiento de bajas suma un paso.

| Antes: 0 de 89 | Después: 89 de 89 |
|---|---|
| ![False 89](Evidencias/28-tsd79-proteccion-antes.png) | ![True 89](Evidencias/29-tsd79-proteccion-despues.png) |

## Día 20 — Cierre

Informe semanal (TSD-80) e [informe del mes](../informe-mensual.md) (TSD-81).

## 🔎 Los pendientes de las semanas anteriores, cerrados

| Pendiente | Origen | Cerrado en |
|---|---|---|
| Cuentas administrativas nominales | TSD-3, 32, 36, 44 y 56 | TSD-67 |
| Delegación en lugar de Admins. del dominio | TSD-62 | TSD-70 y TSD-77 |
| Revisar el lote de cuentas creadas fuera de proceso | TSD-37 | TSD-71 |
| Registro de las bajas | Bajas sin un formato único (semanas 1 y 2) | TSD-72 |
| Proteger las cuentas de usuario | TSD-50 | TSD-79 |
| Puesto mal cargado en el AD | TSD-53 | TSD-69 |
