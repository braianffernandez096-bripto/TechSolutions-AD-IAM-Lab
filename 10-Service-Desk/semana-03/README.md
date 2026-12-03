# 📅 Semana 3 — Diario de trabajo

19 tickets en 5 días simulados (TSD-47 a TSD-65). La semana arrancó con las mejoras aprobadas después de la semana 2 y sumó casos clásicos de L1: bloqueos por credenciales guardadas, licencias, la relación de confianza de un equipo y pedidos de privilegios. El día 12 llegó una **campaña de ingeniería social contra Ventas**: tres intentos en un día, uno funcionó y dos se frenaron por verificación.

- 📊 Métricas, SLA y mejoras: [`informe-semanal.md`](informe-semanal.md)
- 🎫 Cada ticket con su resolución: [`tickets.md`](tickets.md)
- 🧪 Cómo se simuló cada problema en el laboratorio: [`preparacion-laboratorio.md`](preparacion-laboratorio.md)

## Resultado

| Métrica | Semana 1 | Semana 2 | Semana 3 |
|---|---|---|---|
| Tickets | 25 | 20 | 19 (4 incidentes, 15 solicitudes) |
| SLA de resolución | 100 % | 100 % | **100 %** |
| SLA de primera respuesta | 70 % | 86 % | **94 %** (1 incumplimiento) |
| Rechazos | 0 | 0 | 3 (con alternativa) |

## Día 11 — La causa, no el síntoma

![Cola del día 11](Evidencias/01-dia11-cola.png)

**TSD-48:** Julia se bloqueaba todas las mañanas y "no se equivocaba de contraseña". Era cierto: los intentos fallidos venían de WIN10, cada vez que **cualquier usuario** iniciaba sesión. No había credenciales del dominio guardadas ni unidades mapeadas, pero en el **Inicio común** había un script viejo con la contraseña anterior de Julia en texto plano.

| Bloqueo desde WIN10 (4740) | 5 intentos con contraseña incorrecta (4771, `0x18`) |
|---|---|
| ![4740 DESKTOP-AL0N7GD](Evidencias/02-tsd48-evento-4740.png) | ![4771 desde .129](Evidencias/03-tsd48-evento-4771.png) |

| Sin credenciales del dominio ni unidades | Programas de inicio | El script (contraseña difuminada) |
|---|---|---|
| ![cmdkey y net use vacíos](Evidencias/04-tsd48-credenciales-y-unidades.png) | ![mapear_finanzas en Common Startup](Evidencias/05-tsd48-programas-de-inicio.png) | ![mapear_finanzas.bat](Evidencias/06-tsd48-script-y-propietario.png) |

| Hash registrado y script borrado | Cuenta desbloqueada |
|---|---|
| ![SHA256](Evidencias/07-tsd48-hash-y-borrado.png) | ![LockedOut False](Evidencias/08-tsd48-desbloqueo.png) |

**TSD-49:** grupo de lectura para Ventas, aprobado por IAM y por el dueño de la carpeta. AGDLP completo: Marketing (11 personas) lee los reportes de Ventas.

| Antes: solo `DL_Ventas_RW` | Después: `DL_Ventas_R` con `GG_Marketing` |
|---|---|
| ![ACL antes](Evidencias/09-tsd49-acl-ventas-antes.png) | ![ACL después](Evidencias/10-tsd49-acl-ventas-despues.png) |

**TSD-50:** proteger todas las OU contra eliminación. Antes de cambiar, se verificó: **ya estaban protegidas** desde agosto. Se cerró sin cambios y con una aclaración: la protección de una OU no protege a los usuarios que tiene adentro.

| 28 OU protegidas | Desde su creación (metadatos de replicación) |
|---|---|
| ![ProtectedFromAccidentalDeletion True](Evidencias/11-tsd50-ou-protegidas.png) | ![Agosto 2026](Evidencias/12-tsd50-metadatos-replicacion.png) |

**TSD-47:** cambio de apellido. Cambian el apellido y el nombre para mostrar; el usuario y el correo **no**, para no repetir el problema del TSD-30.

| Antes | Después |
|---|---|
| ![Gisela Pereyra](Evidencias/13-tsd47-antes.png) | ![Gisela Pereyra Aguirre, mismo usuario](Evidencias/14-tsd47-despues.png) |

## Día 12 — Tres ataques en un día

![Cola del día 12](Evidencias/15-dia12-cola.png)

**TSD-51 (P1):** Romina puso su contraseña en un falso DocuSign. **Contención primero:** reset con cambio obligatorio, y recién después la investigación. Alguien ya la había usado: un inicio de sesión NTLM desde **192.168.64.128** (el equipo no autorizado de la semana 1) y la enumeración de todos los recursos en el mismo segundo, típica de una herramienta automática.

| Reset de contención | Inicio de sesión del atacante (4624) | Enumeración de recursos (5140) |
|---|---|---|
| ![Reset con cambio obligatorio](Evidencias/16-tsd51-reset-contencion.png) | ![NTLM desde .128](Evidencias/17-tsd51-evento-4624.png) | ![SYSVOL, C$, ADMIN$, Compartidos](Evidencias/18-tsd51-evento-5140.png) |

**TSD-54:** alguien llamó como Celeste para pedir un reset "desde su casa". Dijo que había cambiado la contraseña el viernes, pero en el AD **nunca la había cambiado**. Con la devolución de llamada al número del legajo se confirmó que Celeste no había llamado. **No se reseteó nada.**

| El relato no coincide con el AD | Ningún intento sobre la cuenta |
|---|---|
| ![PasswordLastSet vacío](Evidencias/19-tsd54-datos-cuenta.png) | ![Sin 4625, 4771 ni 4740](Evidencias/20-tsd54-sin-intentos.png) |

**TSD-52:** un supuesto técnico del CRM pidió por WhatsApp que Esteban instalara AnyDesk. El proveedor, consultado por el número del contrato, no tenía ningún caso abierto. No se instaló nada.

**TSD-53:** revisión de accesos de Finanzas con **membresía recursiva**, no solo los miembros directos de los grupos.

| ACL de Finanzas | Personas efectivas por grupo |
|---|---|
| ![DL_Finanzas_RW y DL_Finanzas_R](Evidencias/21-tsd53-acl-finanzas.png) | ![8 con Modificar, 1 con lectura](Evidencias/22-tsd53-miembros-efectivos.png) |

## Día 13 — La cuenta del equipo

![Cola del día 13](Evidencias/23-dia13-cola.png)

**TSD-56:** "la relación de confianza no se pudo establecer". El problema no era la cuenta del usuario, sino la **cuenta del equipo**: alguien la había restablecido dos veces en el AD con `adm.bfernandez`, sin ticket. Se reparó entrando con la cuenta local de **LAPS**, que después se rotó. **Quinto cambio sin ticket de la cuenta compartida.**

| Canal seguro roto | Reparado | Verificado con `nltest` |
|---|---|---|
| ![False](Evidencias/24-tsd56-canal-seguro-roto.png) | ![True](Evidencias/25-tsd56-reparacion.png) | ![NERR_Success](Evidencias/26-tsd56-verificacion.png) |

| LAPS rotada después de usarla | Quién y cuándo (4742) |
|---|---|
| ![Nueva expiración](Evidencias/27-tsd56-laps-rotada.png) | ![2 resets con adm.bfernandez y la reparación](Evidencias/28-tsd56-evento-4742.png) |

**TSD-55:** licencia por maternidad. La cuenta se **suspende** con un vencimiento automático, pero Lorena vuelve: no se le quitan grupos ni se mueve como una baja. **TSD-57:** fin anticipado del acceso de solo lectura de Tomás, aprobado por su jefa.

| Licencia con vencimiento | Tomás con permisos completos |
|---|---|
| ![Vence el 04/12, conserva GG_Finanzas](Evidencias/29-tsd55-licencia.png) | ![trivas en GG_RRHH](Evidencias/30-tsd57-permisos-completos.png) |

**TSD-58:** el SOC pidió las cuentas con "La contraseña nunca expira". Help Desk **informa, no cambia**: son las dos cuentas de servicio y `Administrador`.

![svc_sql, svc_backup y Administrador](Evidencias/31-tsd58-nunca-expira.png)

## Día 14 — Mínimo privilegio

![Cola del día 14](Evidencias/32-dia14-cola.png)

**TSD-62:** una especialista de IAM pidió estar en **Admins. del dominio** para una auditoría. Se rechazó con el Security Manager: la auditoría se hace en modo lectura y, si hace falta escritura, con delegación por OU (se implementó en la semana 4).

![Admins. del dominio: 2 miembros; Paula en GG_IAM](Evidencias/34-tsd62-admins-dominio.png)

**TSD-59:** "me dijo mi jefe que lo pida" no es una aprobación. Se le preguntó al jefe qué necesitaba (dos actas) y la dueña de la carpeta se las mandó, sin abrir el acceso a Dirección.

![Jefe de Matías: Gustavo Peralta](Evidencias/35-tsd59-jefe-de-matias.png)

**TSD-60:** revocación anticipada del acceso de David a Finanzas. **TSD-61:** el acceso que pedían para Martina **ya existía** por el TSD-49; se verificó sin tocar nada.

| David sin acceso a Finanzas | Martina ya lee Ventas |
|---|---|
| ![dsoule solo en GG_Direccion](Evidencias/33-tsd60-revocacion.png) | ![Membresía recursiva True](Evidencias/36-tsd61-acceso-existente.png) |

## Día 15 — Altas y una baja inmediata

![Cola del día 15](Evidencias/37-dia15-cola.png)

**TSD-64:** baja **inmediata** de un vendedor con acceso a toda la cartera de clientes. Antes de ejecutar, se confirmó con RRHH. **TSD-63:** dos ingresos en Operaciones con los mismos accesos.

| Baja de `erossi` | Altas de `vmoreno` y `mquintana` |
|---|---|
| ![Deshabilitada, sin grupos, en 13_Disabled_Users](Evidencias/38-tsd64-baja-inmediata.png) | ![GG_Operaciones, jefa Mariana Rojas](Evidencias/39-tsd63-altas.png) |

## 🔎 El patrón de la semana

| Ticket | Vector | Resultado | Qué lo resolvió |
|---|---|---|---|
| TSD-51 | Correo (falso DocuSign) | ❌ Credenciales usadas desde 192.168.64.128 | Reset de contención en minutos; el SOC bloqueó la IP |
| TSD-52 | WhatsApp (falso proveedor) | ✅ Frenado | Verificación con el proveedor por el número del contrato |
| TSD-54 | Teléfono (suplantación) | ✅ Frenado | Comparar el relato con el AD + devolución de llamada |

Las dos defensas que funcionaron fueron **procedimientos de Help Desk**: verificar por un canal propio. La que falló dependía solo del usuario. El SOC trata estos tres casos, junto con TSD-11, 33 y 42, como una sola campaña.
