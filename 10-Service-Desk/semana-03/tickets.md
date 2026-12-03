# 🎫 Tickets de la semana 3

SLA en formato *tiempo restante* al cerrar el reloj (negativo = incumplido). "n/a" = ticket interno, fuera del SLA de primera respuesta. Las respuestas de otras áreas (SOC, IAM, RRHH, gerentes, usuarios y proveedores) son simuladas; los comandos y la evidencia son del laboratorio real.

> **Ajuste del laboratorio:** para que coincidan con los clientes de Jira, el atributo `mail` de los clientes nuevos de esta semana se cambió en el AD al formato `nombre.apellido@techsolutions.local`.

## Día 11

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-47 | Gisela Pereyra | Solicitud · Low | 1:03 / 7:03 | **Hecho.** Cambio de apellido confirmado por RRHH. Se actualizaron el apellido, el nombre para mostrar y el nombre del objeto (Gisela Pereyra Aguirre). Se mantuvieron el usuario `gpereyra`, el UPN y el correo, para no repetir el problema del TSD-30 |
| TSD-48 | Julia Navarro | Incidente · High | **-0:09** / 1:18 | **Hecho.** 5 × 4771 (`0x18`) y 4740 desde WIN10. Causa: un script en el **Inicio común** de WIN10 mapeaba Finanzas con la contraseña **anterior** de Julia, en texto plano, en cada inicio de sesión de cualquier usuario. Hash registrado, script borrado, cuenta desbloqueada y escalado al SOC |
| TSD-49 | Lucía Cabrera (IAM) | Solicitud · Medium | 0:22 / 3:21 | **Hecho.** AGDLP: `GG_Marketing` → `DL_Ventas_R` (nuevo) → lectura sobre `C:\Compartidos\Ventas`. 11 personas de Marketing con lectura. Observación a IAM: `CREATOR OWNER` con Control total en la carpeta |
| TSD-50 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / 3:17 | **Hecho.** Las 28 OU **ya estaban protegidas** desde su creación (metadatos de replicación de agosto). Sin cambios. Aclaración: la protección de una OU no protege a los usuarios de adentro, así que no hubiera evitado el TSD-32 |

## Día 12

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-51 | Romina Vega | Incidente · Highest | 0:09 / 0:49 | **Hecho.** Phishing de "DocuSign": credenciales entregadas. Contención primero: reset con cambio obligatorio (identidad verificada por devolución de llamada). Evidencia: 4624 tipo 3 NTLM desde **192.168.64.128** y 5140 a todos los recursos en el mismo segundo. El SOC bloqueó la IP |
| TSD-52 | Esteban López | Solicitud · Medium | 0:46 / 3:40 | **Hecho.** El "técnico del CRM" lo contactó por WhatsApp. El proveedor, consultado por el número del contrato, no tenía casos abiertos. **No se instaló nada**; informado al SOC |
| TSD-53 | Diego Pérez | Solicitud · Medium | 0:27 / 3:27 | **Hecho.** Revisión de accesos con membresía recursiva: 8 personas con Modificar y 1 con lectura temporal (`dsoule`). El dueño confirmó los accesos y avisó que el puesto de `gperalta` estaba mal |
| TSD-54 | Celeste Núñez | Incidente · High | 0:11 / 1:32 | **Rechazado.** Suplantación: el relato ("la cambié el viernes") no coincidía con el AD (`PasswordLastSet` vacío). Con la devolución de llamada al celular del legajo se confirmó que Celeste no había llamado. **No se reseteó nada** |

## Día 13

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-55 | Mariana Díaz (RRHH) | Solicitud · Medium | 0:25 / 3:20 | **Hecho.** Licencia de `lacosta`: vencimiento automático al 04/12/2026 00:00, **sin quitar grupos ni moverla**. Descripción con las fechas y el ticket. Pendiente: reactivar el 01/03/2027 |
| TSD-56 | Federico Acosta | Incidente · High | 0:04 / 1:27 | **Hecho.** Relación de confianza rota: la cuenta del equipo se restableció **dos veces** con `adm.bfernandez`, sin ticket (4742). Reparada con `Test-ComputerSecureChannel -Repair` desde la cuenta local de LAPS, y LAPS rotada después. **Quinto cambio sin ticket**: al SOC |
| TSD-57 | Gabriela Herrera | Solicitud · Medium | 0:20 / 3:18 | **Hecho.** Fin anticipado del acceso de solo lectura del TSD-23: `trivas` a `GG_RRHH` y fuera de `DL_RRHH_R` |
| TSD-58 | Sofía Álvarez (SOC, interno) | Solicitud · Medium | n/a / 3:18 | **Hecho.** 3 cuentas habilitadas con "La contraseña nunca expira": `svc_sql`, `svc_backup` y `Administrador`. Help Desk informa y propone gMSA; la decisión es de Seguridad |

## Día 14

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-59 | Matías Ledesma | Solicitud · Medium | 0:38 / 3:38 | **Rechazado.** "Me dijo mi jefe" no es una aprobación. El jefe confirmó que solo necesitaba dos actas; la dueña de la carpeta (la CEO) no aprobó el acceso a Dirección y le mandó las actas por correo |
| TSD-60 | Luis Suárez (CFO) | Solicitud · Medium | 0:44 / 3:43 | **Hecho.** Revocación anticipada del acceso temporal del TSD-18: `dsoule` sale de `DL_Finanzas_R`. El acceso no estaba registrado en la cuenta (mejora) |
| TSD-61 | Julieta Castro | Solicitud · Medium | 0:38 / 3:38 | **Hecho.** El acceso **ya existía** por el TSD-49 (`GG_Marketing` → `DL_Ventas_R`). Verificado, sin cambios |
| TSD-62 | Paula Figueroa | Solicitud · Medium | 0:42 / 3:42 | **Rechazado.** Admins. del dominio para una cuenta de uso diario. El Security Manager confirmó el rechazo: la auditoría se hace en modo lectura (PingCastle) y, si hace falta escritura, con delegación por OU |

## Día 15

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-63 | Mariana Díaz (RRHH) | Solicitud · High | 0:16 / 1:46 | **Hecho.** Altas de `vmoreno` y `mquintana` en `08_Operaciones`, con jefa Mariana Rojas, `GG_Operaciones`, contraseña temporal con cambio obligatorio y entrega en persona |
| TSD-64 | Fernando Silva | Solicitud · Medium | 0:50 / 3:50 | **Hecho.** Baja inmediata de `erossi` **confirmada por RRHH**: grupos registrados en la descripción, contraseña aleatoria, deshabilitada, sin grupos y movida a `13_Disabled_Users` |
| TSD-65 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / 3:43 | **Hecho.** [Informe semanal](informe-semanal.md) |

## Tipo de cada ticket en Jira

| Clave | Canal | Tipo de actividad | Tipo de solicitud |
|---|---|---|---|
| TSD-47 | Portal | Service request | Get IT help |
| TSD-48 | Teléfono | Incident | Report a system problem |
| TSD-49 | Portal | Service request | Get IT help |
| TSD-50 | Portal | Service request | Get IT help (+ `interno`) |
| TSD-51 | Teléfono | Incident | Report a system problem |
| TSD-52 | Portal | Service request | Request new software |
| TSD-53 | Portal | Service request | Get IT help |
| TSD-54 | Teléfono | Incident | Report a system problem |
| TSD-55 | Portal | Service request | Get IT help |
| TSD-56 | Teléfono | Incident | Report a system problem |
| TSD-57 | Portal | Service request | Get IT help |
| TSD-58 | Portal | Service request | Get IT help (+ `interno`) |
| TSD-59 a TSD-62 | Portal | Service request | Get IT help |
| TSD-63 | Portal | Service request | Onboard new employees |
| TSD-64 | Teléfono | Service request | Get IT help |
| TSD-65 | Portal | Service request | Get IT help (+ `interno`) |

## Lecciones que dejó cada error

| Error | Ticket | Qué se cambió |
|---|---|---|
| Acuse 9 minutos tarde y dirigido a otra persona ("Hola Sofía") | TSD-48 | El acuse se manda durante el triaje, ticket por ticket, y se revisa el nombre antes de enviar |
| Baja inmediata con acceso a toda la cartera de clientes cargada como *Medium* | TSD-64 | Por el riesgo, correspondía *High*. Se resolvió en minutos, sin impacto |
| La descripción del ticket quedó con el texto de un borrador ("Valentín Rojas" y el jefe sin completar) | TSD-63 | El alta se hizo con los datos correctos de RRHH (Valentín Moreno, jefa Mariana Rojas). Revisar la descripción al cargar |
