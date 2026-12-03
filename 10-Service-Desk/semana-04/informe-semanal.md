# 📊 Informe semanal — Mesa de Ayuda L1 · Semana 4

**Para:** Giovanni Lo Celso (IT Manager) · **De:** Braian Fernandez (Help Desk L1) · **Período:** días 16 a 20 (TSD-66 a TSD-81)
**Fuente:** exportación completa del proyecto en Jira Service Management (`project = TSD`)

---

## 1. Resumen ejecutivo

- **16 tickets:** 14 resueltos y 2 en curso (este informe y el informe del mes).
- **SLA de primera respuesta: 100 %** (10 de 10 medidos), por primera vez en el mes.
- **SLA de resolución: 100 %** (14 de 14).
- **Semana de cierre de pendientes:** cuentas administrativas nominales (TSD-67), delegación por OU para IAM (TSD-70), protección de las cuentas de usuario (TSD-79) y auditorías de higiene (TSD-71, 72).
- **Sin incidentes de seguridad nuevos.** La alerta de la semana fue un verdadero positivo benigno (TSD-74), y el único phishing **se reportó sin clic** (TSD-78), por la misma usuaria que había entregado sus credenciales en el TSD-51.

## 2. Volumen

| Día | Tickets | Claves |
|---|---|---|
| Día 16 | 4 | TSD-66 a TSD-69 |
| Día 17 | 4 | TSD-70 a TSD-73 |
| Día 18 | 3 | TSD-74 a TSD-76 |
| Día 19 | 3 | TSD-77 a TSD-79 |
| Día 20 | 2 | TSD-80 y TSD-81 |
| **Total** | **16** | |

| Por tipo | Cantidad | | Por prioridad | Cantidad |
|---|---|---|---|---|
| Incidentes | 4 | | High (P2) | 2 |
| Solicitudes de servicio | 12 | | Medium (P3) | 14 |

**Resoluciones:** 14 *Hecho* · 2 en curso. Ningún rechazo: los pedidos que podían ser riesgosos (acceso urgente de Nicolas, VPN de Celeste, registros para Paula) se resolvieron con **verificación y mínimo privilegio**, no con un "no".

## 3. Cumplimiento de SLA

| SLA | Cumplidos | Incumplidos | % | S3 | S2 | S1 |
|---|---|---|---|---|---|---|
| Primera respuesta | 10 | 0 | **100 %** | 94 % | 86 % | 70 % |
| Resolución | 14 | 0 | **100 %** | 100 % | 100 % | 100 % |

*No se miden los internos (TSD-67, 71, 72, 79, 80, 81).*

**Observaciones de carga:**
- TSD-66 (primer día de Valentín, sin poder entrar) y TSD-74 (usuaria bloqueada) quedaron en *Medium*. Por la tabla de prioridades correspondía *High*, aunque ambos se resolvieron en tiempo.
- TSD-77 quedó con **Paula Benítez** como informadora, y el pedido es de **Paula Figueroa** (clientes con el mismo nombre). Corregir.

## 4. Lo más relevante de la semana

| Ticket | Tema | Resultado |
|---|---|---|
| TSD-67 | Cuentas administrativas nominales | `adm.ptorres` creada (sin delegación Kerberos, solo `SG_Delegados_Helpdesk`); la cuenta **diaria** `ptorres` ya no tiene privilegios; contraseña de `adm.bfernandez` cambiada (uso exclusivo) |
| TSD-70 | Delegación para IAM en Ventas | `GG_IAM` puede restablecer contraseñas y desbloquear en `07_Ventas`, nada más. **Hallazgo:** Help Desk no puede desbloquear sin resetear (`SG_Delegados_Helpdesk` no tiene `lockoutTime`) |
| TSD-71 | Contraseñas temporales | **86 cuentas** habilitadas nunca cambiaron la contraseña inicial. 47 son de un **alta masiva del 22/11 a las 22:21**, el mismo lote en el que se colaron `hvillalba` e `ygodoy` (TSD-37) |
| TSD-72 | Bajas sin registro | 7 cuentas deshabilitadas, **ninguna con grupos**. `storres` y `mgimenez` sin registro (probablemente de prueba); `mlopez` hecha con `Administrador` |
| TSD-74 | Alerta de bloqueo | **Verdadero positivo benigno**: usuaria que volvió de vacaciones; password spraying descartado. La alerta de Wazuh se simuló (el SIEM estaba apagado) y la evidencia es del DC |
| TSD-75 / 76 | VPN y acceso "urgente" | VPN confirmada por un segundo canal; el pedido por chat pasó a ticket, con aprobación del dueño y lectura temporal hasta el 10/12 |
| TSD-77 | Registros para la auditoría | **Lectores del registro de eventos** hasta el 31/12, en lugar de Admins. del dominio (TSD-62) |
| TSD-79 | Proteger las cuentas de usuario | 89 de 89. **Corrección:** una cuenta protegida no se puede mover, así que el procedimiento de bajas suma "quitar la protección" |

## 5. Cambios realizados en el dominio

- **Cuentas privilegiadas:** `adm.ptorres` (nueva); `SG_Delegados_Helpdesk` pasa de `ptorres` a `adm.ptorres`; contraseña de `adm.bfernandez` rotada.
- **Delegación:** `GG_IAM` sobre `07_Ventas` (Reset Password, `pwdLastSet`, `lockoutTime`).
- **Accesos temporales:** `nromero` → `DL_Finanzas_R` hasta el 10/12; `pfigueroa` → Lectores del registro de eventos hasta el 31/12. Los dos quedaron registrados en la descripción.
- **Accesos:** `cnunez` → `GG_VPN` (el grupo ahora tiene descripción).
- **Datos:** puesto de `gperalta` corregido.
- **Protección:** 89 cuentas de usuario habilitadas protegidas contra eliminación.
- **Desbloqueos:** `bmaldonado`.

## 6. Mejoras propuestas (nuevas esta semana)

1. **Agregar `lockoutTime` a la delegación de Help Desk** (TSD-70).
2. **Contraseñas temporales únicas en las altas masivas**, y revisar si el lote del 22/11 usó una contraseña común: 86 cuentas sin usar podrían tomarse con ella (TSD-71).
3. **Unificar los nombres de departamento** ("RRHH" / "Recursos Humanos", "Direccion" / "Dirección") (TSD-71).
4. **Formato único de baja:** "motivo - fecha - ticket - grupos previos", y confirmar o eliminar `storres` y `mgimenez` (TSD-72).
5. **Proteger las cuentas nuevas en el alta** y **quitar la protección antes de mover en las bajas** (TSD-79).
6. **MFA para la VPN** antes de sumar más usuarios remotos (TSD-75).
7. Verificar que el grupo integrado **Opers. de cuentas** esté vacío: puede crear y borrar usuarios en las OU (TSD-70).

## 7. Pendientes

| Fecha | Pendiente | Ticket |
|---|---|---|
| 10/12/2026 | Quitar `nromero` de `DL_Finanzas_R` | TSD-76 |
| 31/12/2026 | Quitar `pfigueroa` de Lectores del registro de eventos | TSD-77 |
| 01/03/2027 | Reactivar `lacosta` | TSD-55 |
| — | Entregar en persona la temporal de `adm.ptorres` | TSD-67 |
