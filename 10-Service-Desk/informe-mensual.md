# 📅 Informe del mes — Mesa de Ayuda L1 · TechSolutions

**Para:** Giovanni Lo Celso (IT Manager) · **De:** Braian Fernandez (Help Desk L1) · **Período:** 20 días hábiles (4 semanas simuladas) · TSD-1 a TSD-81
**Fuente:** exportación completa del proyecto en Jira Service Management (`project = TSD`), más los informes semanales 1 a 4

---

## 1. Resumen ejecutivo

- **80 tickets en 20 días** (26 incidentes y 54 solicitudes): 78 resueltos y 2 en curso (los informes de cierre).
- **SLA de resolución: 100 % todo el mes** (78 de 78).
- **SLA de primera respuesta: de 70 % a 100 %** en cuatro semanas. La mejora vino de un cambio de procedimiento: **acuse durante el triaje, con *Responder al cliente***.
- **Tres frentes de seguridad**, todos detectados desde tickets de Help Desk:
  1. **Password spraying y 4 cuentas comprometidas** (semana 1), detectado a partir de un bloqueo de cuenta.
  2. **Cinco cambios en AD sin ticket con una cuenta administrativa compartida** (`adm.bfernandez`), que dejaron gente sin trabajar. Se cerró con **cuentas nominales** (semana 4).
  3. **Una campaña de ingeniería social** de 3 semanas (correo, teléfono y WhatsApp): de 7 intentos reportados, **uno tuvo éxito** y se contuvo en minutos.
- **El mínimo privilegio, aplicado:** 5 pedidos rechazados con una alternativa, accesos temporales con fecha de fin registrada, y grupos de lectura en lugar de accesos completos.

## 2. Volumen

| Semana | Días | Tickets | Incidentes | Solicitudes |
|---|---|---|---|---|
| 1 | 1–5 | 25 | 10 | 15 |
| 2 | 6–10 | 20 | 8 | 12 |
| 3 | 11–15 | 19 | 4 | 15 |
| 4 | 16–20 | 16 | 4 | 12 |
| **Total** | **20** | **80** | **26** | **54** |

| Prioridad | Tickets | | Resolución | Tickets |
|---|---|---|---|---|
| Highest (P1) | 6 | | Hecho | 73 |
| High (P2) | 16 | | Rechazado | 5 |
| Medium (P3) | 47 | | En curso | 2 |
| Low (P4) | 11 | | | |

**Tendencia:** los incidentes bajaron de 10 a 4 por semana, y las solicitudes pasaron a ser mayoría. La operación pasó de **apagar incendios** (semana 1) a **cambios planificados y auditorías** (semana 4).

## 3. SLA

| SLA | Sem. 1 | Sem. 2 | Sem. 3 | Sem. 4 | **Mes** |
|---|---|---|---|---|---|
| Primera respuesta | 70 % (14/20) | 86 % (12/14) | 94 % (15/16) | **100 % (10/10)** | **85 % (51/60)** |
| Resolución | 100 % | 100 % | 100 % | 100 % | **100 % (78/78)** |

**Por qué mejoró la primera respuesta:**

| Semana | Causa de los incumplimientos | Cambio aplicado |
|---|---|---|
| 1 | Acuses tardíos: se respondía recién al resolver | Acuse en el triaje |
| 2 | Un acuse olvidado en un lote y uno enviado como nota interna | Acuse a **todos** los tickets del lote, siempre con *Responder al cliente* |
| 3 | Un acuse tardío y dirigido a otra persona | Revisar el nombre antes de enviar |
| 4 | Ninguno | — |

*No se miden los tickets internos. En la semana 1 se excluye el TSD-7 (escalamiento interno al SOC), como en su informe.*

## 4. Incidentes de seguridad del mes

| Semana | Incidente | Cómo se detectó | Resultado |
|---|---|---|---|
| 1 | **Password spraying** desde un equipo no autorizado (192.168.64.128): 4 cuentas comprometidas | Bloqueo de una usuaria (TSD-1) y alerta de Wazuh (TSD-14) | Contención (cuentas deshabilitadas, luego rehabilitadas en el TSD-27) y equipo no autorizado identificado; su IP se bloqueó en la semana 3 (TSD-51) |
| 2–4 | **Cambios en AD sin ticket con `adm.bfernandez`**: cambio de grupo, borrado de usuario, vencimiento de cuenta, quita de grupo y reset de equipo (TSD-3, 32, 36, 44, 56) | Investigación con eventos 4729, 4726, 4738, 4733 y 4742 en cada ticket | Cuentas administrativas nominales y contraseña rotada (TSD-67) |
| 2 | **Cuentas creadas fuera de proceso** por la cuenta integrada `Administrador` (TSD-37) | Un pedido de "baja de ex empleados" que RRHH no tenía registrados | Deshabilitadas y conservadas; en el TSD-71 se identificó el lote de origen (22/11) |
| 1–4 | **Campaña de ingeniería social**: correos (TSD-11, 33, 51, 78), llamadas (TSD-42, 54) y WhatsApp (TSD-52) | Reportes de usuarios y verificación de Help Desk | **1 compromiso** (TSD-51), contenido con un reset en minutos; **6 intentos frenados** |

**La lección del mes:** los tres frentes se detectaron desde **tickets comunes** (un bloqueo, un "mi usuario no existe", un pedido de baja, un reset por teléfono). Investigar la causa con los eventos del DC, en lugar de solo resolver el síntoma, es lo que convierte a Help Desk en la primera línea de seguridad.

## 5. Mejoras implementadas en el mes

| Mejora | Ticket |
|---|---|
| SLA de primera respuesta que excluye los tickets internos (etiqueta `interno`) | Semana 1 |
| Base de conocimiento: contraseñas y bloqueos; phishing y vishing | TSD-21, TSD-41 |
| Grupos de solo lectura (AGDLP): Dirección, Finanzas, RRHH, Capacitaciones y Ventas | TSD-10, 18, 23, 39, 49 |
| Carpeta Capacitaciones con herencia controlada | TSD-39 |
| Revisión de accesos con membresía recursiva, confirmada por el dueño del recurso | TSD-53 |
| Cuentas administrativas nominales; privilegios fuera de las cuentas diarias | TSD-67 |
| Delegación por OU para IAM (en lugar de Admins. del dominio) | TSD-70 |
| Lectura de registros con grupo integrado (en lugar de Admins. del dominio) | TSD-77 |
| Protección contra eliminación en las 89 cuentas de usuario habilitadas (las 28 OU ya estaban protegidas desde su creación, verificado en el TSD-50) | TSD-79 |
| Accesos temporales y licencias registrados en la cuenta (ticket + fecha de fin) | TSD-55, 76, 77 |
| Verificación de identidad por un canal propio para resets y accesos remotos | TSD-30, 54, 75 |
| Uso de LAPS para la administración local, con rotación después de cada uso | TSD-34, 56 |
| Guía de resolución manual en ADUC (23 tickets) | Semanas 1–2 |

## 6. Pendientes para el mes que viene

### Fechas comprometidas

| Fecha | Pendiente | Ticket |
|---|---|---|
| 10/12/2026 | Quitar `nromero` de `DL_Finanzas_R` | TSD-76 |
| 31/12/2026 | Quitar `pfigueroa` de Lectores del registro de eventos | TSD-77 |
| 01/03/2027 | Reactivar `lacosta` al volver de la licencia | TSD-55 |

### Mejoras propuestas que siguen abiertas (por prioridad)

1. **MFA** para la VPN y las cuentas con privilegios. Se propuso en la semana 2 y se repitió en las semanas 3 y 4.
2. **Contraseñas temporales únicas** en las altas masivas, y revisar el lote del 22/11: 86 cuentas sin usar con la contraseña inicial.
3. **Alertas en Wazuh** para 4720, 4726, 4733, 4738 y 4742 (cambios críticos en AD), y para el uso de `Administrador`.
4. **Restringir la cuenta integrada `Administrador`** y migrar `svc_sql` y `svc_backup` a **gMSA**.
5. **Auditoría de acceso a archivos (5145)** en las carpetas compartidas.
6. **Bloquear herramientas de acceso remoto** no aprobadas (AppLocker) y crear una **GPO de medios extraíbles**.
7. **Base de verificación** (teléfono verificado) para los resets remotos.
8. **Delegación de Help Desk:** sumar el desbloqueo (`lockoutTime`).
9. **Calidad de datos en el AD:** unificar departamentos, formato único de baja y revisar `storres` y `mgimenez`.
10. **Higiene de equipos:** el administrador local `Brian` está fuera de LAPS; revisar `CREATOR OWNER` en las carpetas; alerta de poco espacio en disco.

## 7. Conclusión

En un mes la mesa de ayuda pasó de **reaccionar** a **anticipar**: el SLA de primera respuesta llegó al 100 %, los incidentes por semana bajaron de 10 a 4, y los pedidos riesgosos se resolvieron con **verificación y mínimo privilegio** en lugar de un "sí" automático. Los tres frentes de seguridad del mes empezaron como tickets comunes. Las mejoras abiertas del punto 6, empezando por **MFA** y las **contraseñas iniciales**, son las que más reducirían el riesgo para el mes que viene.
