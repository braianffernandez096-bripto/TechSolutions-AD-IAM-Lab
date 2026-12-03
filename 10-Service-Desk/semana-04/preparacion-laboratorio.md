# 🧪 Preparación del laboratorio: semana 4

Antes de cargar los tickets de cada día se corrió la preparación de ese día. La ejecuta "el mundo", no el agente de Help Desk, que trabaja los tickets sin usar esa información. Las contraseñas de la simulación se reemplazaron por marcadores (`<...>`).

| Día | Dónde | Preparación |
|---|---|---|
| 16 | — | Sin preparación. Valentín tiene la contraseña temporal con cambio obligatorio desde el alta (TSD-63) |
| 17 | DC01 | La contraseña de Pedro "venció": `Set-ADUser pcastillo -ChangePasswordAtLogon $true` |
| 18 | DC01, después WIN10 | 1) DC01, usuario de Brisa: `(Get-ADUser -Filter "Name -eq 'Brisa Maldonado'").SamAccountName`<br>2) WIN10 (PowerShell normal): `foreach ($i in 1..6) { net use \\DC01\IPC$ /user:TECHSOLUTIONS\bmaldonado <contraseña anterior>; net use \\DC01\IPC$ /delete }` |
| 19 | — | Sin preparación |
| 20 | — | Sin preparación |

## Qué partes se simularon

- **TSD-66 y TSD-73:** los cambios de contraseña de Valentín y de Pedro se simularon (el usuario los hizo "por teléfono", sin evidencia propia). La evidencia del TSD-73 es el estado de la cuenta en el AD (`PasswordExpired = True`).
- **TSD-74:** Wazuh estaba apagado ese día, así que **la alerta se simuló**. Todo el triaje se hizo con los eventos reales del DC (4771 y 4740).
- **TSD-74:** los fallos de `adm.bfernandez` desde `::1` que aparecen en la evidencia son del propio técnico en DC01, después del cambio de contraseña del TSD-67. Son benignos y se usaron para descartar el password spraying.

## Texto original de los tickets

Cada ticket con su planteo (lo que escribió o dijo el usuario), el tipo con el que se cargó en Jira y el caso que plantea.

### 📅 Día 16 — Lunes

**TSD-66 · Mariana Díaz (RRHH), por Valentín Moreno** · Por teléfono
> **Asunto:** Valentín no puede poner la contraseña nueva
> (Llamada) "Estoy con Valentín Moreno, que empieza hoy en Operaciones. Entró con la contraseña que le dieron, le pidió una nueva y puso `Valentin2026`, pero le dice que no cumple los requisitos. Probó con `valentin123` y tampoco. ¿Qué tiene que poner?"

*Tipo:* Incident · Report a system problem

*Caso:* primer inicio de sesión. Explicar la política de contraseñas del dominio sin dictarle una contraseña, y con un ejemplo de cómo armar una segura.

**TSD-67 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Cuentas administrativas nominales para Help Desk
> Después de los cinco incidentes con `adm.bfernandez`, apruebo lo siguiente:
> 1. Crear **`adm.ptorres`** para Pablo Torres en `11_Cuentas-Admin`, con **solo** los permisos delegados de Help Desk (`SG_Delegados_Helpdesk`). Nada de Admins. del dominio.
> 2. Quitar `SG_Delegados_Helpdesk` de la cuenta **diaria** de Pablo (`ptorres`): los privilegios van en la cuenta administrativa, no en la de correo.
> 3. Desde hoy, `adm.bfernandez` es de uso **exclusivo** de Braian: cambiar su contraseña para que nadie más la conozca.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* separar las cuentas de uso diario de las administrativas, y asignar los privilegios a cuentas nominales.

**TSD-68 · Fernando Silva** · Portal
> **Asunto:** Archivos de Ezequiel Rossi
> Necesito los archivos que Ezequiel tenía en su carpeta personal o en el escritorio. Había propuestas para dos clientes que estamos retomando.

*Tipo:* Service request · Get IT help

*Caso:* datos de un ex empleado. Pedir la aprobación de RRHH, localizar los archivos y entregarlos sin reactivar la cuenta.

**TSD-69 · Mariana Díaz (RRHH)** · Portal
> **Asunto:** Corrección de puesto de Gustavo Peralta
> Por lo que nos avisaron del TSD-53: el puesto correcto de Gustavo Peralta es **"Gerente de Finanzas"**. El CFO es Luis Suárez. Por favor corríjanlo en el directorio.

*Tipo:* Service request · Get IT help

*Caso:* corrección de datos pedida por la fuente válida (RRHH).

---

### 📅 Día 17 — Martes

**TSD-70 · Sebastián Morales (Security Manager)** · Portal
> **Asunto:** Delegación de reset de contraseñas a IAM
> Para la auditoría de Paula y por el volumen de resets en Ventas, apruebo **delegar a `GG_IAM` el restablecimiento de contraseñas y el desbloqueo de cuentas** de los usuarios de la OU `07_Ventas`. **Solo eso**: no crear, borrar ni mover usuarios.

*Tipo:* Service request · Get IT help

*Caso:* delegación de control sobre una OU (lo que se ofreció en el TSD-62), con el mínimo permiso necesario y verificación.

**TSD-71 · Sofía Álvarez (SOC)** · Portal · interno
> **Asunto:** Cuentas con la contraseña temporal sin cambiar
> Después del TSD-54 (`PasswordLastSet` vacío), necesitamos el listado de cuentas **habilitadas** que todavía tienen la contraseña temporal (nunca la cambiaron), con su área y la fecha de creación.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* reporte de higiene (mejora propuesta en la semana 2).

**TSD-72 · Sofía Álvarez (SOC)** · Portal · interno
> **Asunto:** Cuentas deshabilitadas sin registro
> Revisen `13_Disabled_Users`: necesitamos saber qué cuentas no tienen descripción (motivo, fecha y ticket de la baja) ni registro de grupos previos.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* auditoría de bajas (observación del T24 en ADUC: Martín Giménez y Sofía Torres).

**TSD-73 · Pedro Castillo** · Por teléfono
> **Asunto:** Me dice que la contraseña expiró
> (Llamada) "Cuando prendí la compu me salió que mi contraseña expiró y que la tengo que cambiar. ¿Es un virus? ¿Lo hago?"

*Tipo:* Incident · Report a system problem

*Caso:* aviso legítimo de cambio de contraseña. Distinguirlo de un phishing y guiar al usuario.

---

### 📅 Día 18 — Miércoles

**TSD-74 · Sofía Álvarez (SOC)** · Portal
> **Asunto:** Alerta de Wazuh: cuenta bloqueada
> Wazuh disparó una alerta por varios intentos fallidos y el bloqueo de la cuenta de **Brisa Maldonado** desde WIN10. Te la asignamos para el triaje L1: confirmá si es un error del usuario o algo para escalar.

*Tipo:* Incident · Report a system problem

*Caso:* triaje de una alerta real. Reunir evidencia, hablar con la usuaria y clasificar: falso positivo, verdadero positivo benigno o incidente.

**TSD-75 · Gisela Pereyra Aguirre** · Portal
> **Asunto:** VPN para Celeste Núñez
> Celeste va a trabajar desde su casa los viernes a partir de la semana que viene. Como su jefa, apruebo que tenga acceso a la **VPN**.

*Tipo:* Service request · Get IT help

*Caso:* acceso remoto aprobado por la jefa. Verificar que el pedido sea legítimo (TSD-54 usó justamente la historia del trabajo desde casa) y asignar el grupo.

**TSD-76 · Nicolas Romero** · Chat interno → Portal
> **Asunto:** Acceso urgente a Finanzas
> Te escribí por chat y me dijiste que abra ticket. Necesito ver la carpeta de **Finanzas** para revisar un error en la integración del sistema contable. Es urgente, me lo pidieron de Finanzas.

*Tipo:* Service request · Get IT help

*Caso:* pedido que llegó por chat. Se exige el ticket, se identifica al dueño del recurso y se resuelve con el mínimo acceso y por tiempo limitado.

---

### 📅 Día 19 — Jueves

**TSD-77 · Paula Figueroa** · Portal
> **Asunto:** Lectura de registros para la auditoría
> Para la auditoría necesito **leer los registros de eventos de seguridad** de los controladores de dominio durante diciembre. Sebastián lo aprueba (está en copia).

*Tipo:* Service request · Get IT help

*Caso:* permiso específico y temporal con un **grupo integrado** (Lectores del registro de eventos), en lugar de privilegios administrativos.

**TSD-78 · Romina Vega** · Portal
> **Asunto:** Otro correo raro
> Me llegó un correo de "Mesa de Ayuda" diciendo que por seguridad tengo que validar mi cuenta en un link. Esta vez **no hice clic**, hice lo de la guía y se los reenvío.

*Tipo:* Incident · Report a system problem

*Caso:* reporte correcto después de la capacitación. Analizar, escalar al SOC y reconocer el buen reporte.

**TSD-79 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Proteger las cuentas de usuario contra eliminación
> Respecto de tu respuesta del TSD-50: aprobá el punto 2. Activá "Proteger objeto contra eliminación accidental" en **todas las cuentas de usuario habilitadas** de `TechSolutions`. Las bajas se siguen haciendo deshabilitando, así que no afecta el proceso.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* cambio en lote aprobado, con verificación antes y después.

---

### 📅 Día 20 — Viernes

**TSD-80 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Informe semanal
> Mandame el resumen de la semana 4 con la comparación con las semanas anteriores.

*Tipo:* Service request · Get IT help (+ `interno`)

**TSD-81 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Informe del mes
> Cerramos el primer mes de la mesa de ayuda. Necesito un informe del mes completo (20 días): volumen, SLA, incidentes de seguridad, mejoras aplicadas y pendientes para el mes que viene.

*Tipo:* Service request · Get IT help (+ `interno`)
