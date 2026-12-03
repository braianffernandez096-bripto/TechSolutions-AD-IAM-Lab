# 🧪 Preparación del laboratorio: semana 3

Antes de cargar los tickets de cada día se corrió la preparación de ese día. La ejecuta "el mundo", no el agente de Help Desk, que trabaja los tickets sin usar esa información. Las contraseñas de la simulación se reemplazaron por marcadores (`<...>`).

| Día | Dónde | Qué simula |
|---|---|---|
| 11 | WIN10 (PowerShell **como administrador**) | Un script viejo en el Inicio de **todos los usuarios** que mapea Finanzas con la contraseña anterior de Julia, y se ejecuta hasta bloquearla (TSD-48) |
| 12 | DC01, después Kali | Una contraseña "conocida" para Romina (la que puso en el link) y el "atacante" usándola desde Kali (TSD-51) |
| 13 | DC01, después WIN10 | La relación de confianza de WIN10 rota (TSD-56) |
| 14 | — | Sin preparación. El TSD-61 depende de que el TSD-49 esté resuelto |
| 15 | — | Sin preparación |

### Día 11 · WIN10

```powershell
$u=([adsisearcher]"(&(objectCategory=person)(name=Julia Navarro))").FindOne().Properties.samaccountname[0]
$f=[Environment]::GetFolderPath('CommonStartup')+'\mapear_finanzas.bat'
Set-Content $f "@echo off`r`nnet use F: \\DC01\Compartidos\Finanzas /user:TECHSOLUTIONS\$u <contraseña anterior> /persistent:no"
foreach ($i in 1..6) { cmd /c "`"$f`"" 2>$null; net use F: /delete 2>$null }
```

La primera versión guardaba la credencial con `cmdkey`, pero WIN10 respondió "no se pueden guardar credenciales desde esta sesión de inicio". Por eso se pasó al script de inicio, que además es un caso más realista.

### Día 12 · DC01 y Kali

```powershell
# DC01: la contraseña que Romina "puso en el link"
Get-ADUser -Filter "Name -eq 'Romina Vega'" | Set-ADAccountPassword -Reset -NewPassword (ConvertTo-SecureString '<contraseña conocida>' -AsPlainText -Force)
```

```bash
# Kali (192.168.64.128): el atacante usa la credencial
nxc smb 192.168.64.132 -u rvega -p '<contraseña conocida>'
```

### Día 13 · DC01 y WIN10

1. **Antes de romper nada**, confirmar que se puede entrar a WIN10 con una cuenta **local** (la de LAPS).
2. DC01: restablecer la contraseña de la cuenta del equipo **dos veces**. El DC acepta también la contraseña anterior del equipo, así que con un solo restablecimiento la relación de confianza sigue funcionando.

```powershell
Get-ADComputer DESKTOP-AL0N7GD | Set-ADAccountPassword -Reset -NewPassword (ConvertTo-SecureString ("Rota-"+[guid]::NewGuid()) -AsPlainText -Force)
Get-ADComputer DESKTOP-AL0N7GD | Set-ADAccountPassword -Reset -NewPassword (ConvertTo-SecureString ("Rota2-"+[guid]::NewGuid()) -AsPlainText -Force)
```

3. WIN10: cerrar sesión y entrar con un usuario del **dominio**. Si ese usuario ya había iniciado sesión en el equipo, Windows puede dejarlo entrar con las credenciales en caché; el diagnóstico real es `Test-ComputerSecureChannel` = `False`.

> En la simulación, los restablecimientos de la cuenta del equipo hechos con `adm.bfernandez` se trataron como el **quinto cambio sin ticket** de la cuenta administrativa compartida, igual que en la semana 2.

## Texto original de los tickets

Cada ticket con su planteo (lo que escribió o dijo el usuario), el tipo con el que se cargó en Jira y el caso que plantea.

### 📅 Día 11 — Lunes

**TSD-47 · Gisela Pereyra** · Portal
> **Asunto:** Cambio de apellido
> ¡Hola! Me casé el sábado y en RRHH ya actualicé mis datos: ahora soy **Gisela Pereyra Aguirre**. ¿Pueden cambiar mi nombre en la compu y en el correo? ¿Voy a tener que cambiar también mi usuario?

*Tipo:* Service request · Get IT help

*Caso:* cambio de datos personales con confirmación de RRHH. Hay que decidir qué cambia (apellido, nombre para mostrar, correo) y qué **no** (el nombre de inicio de sesión, para no repetir el problema de Roxana del TSD-30).

**TSD-48 · Julia Navarro** · Por teléfono
> **Asunto:** Me bloqueo todas las mañanas
> (Llamada) "Hace tres días que cuando llego me aparece que mi cuenta está bloqueada. Yo no me equivoco de contraseña, la cambié la semana pasada y la sé de memoria. Ayer me la desbloquearon y hoy otra vez."

*Tipo:* Incident · Report a system problem

*Caso:* bloqueo recurrente que **no** es un error de la usuaria. Hay que encontrar **desde qué equipo** llegan los intentos (4740) y qué los genera.

**TSD-49 · Lucía Cabrera (IAM)** · Portal
> **Asunto:** Implementar grupo de lectura para Ventas
> Evaluamos el relevamiento del TSD-45. Aprobamos crear `DL_Ventas_R` con **lectura** sobre la carpeta de Ventas, para que **Marketing** pueda consultar los reportes de ventas. Fernando Silva, como dueño de la carpeta, está de acuerdo. Implementalo con el modelo AGDLP y avisame cuando esté.

*Tipo:* Service request · Get IT help

*Caso:* cambio aprobado por IAM y por el dueño del recurso. AGDLP completo: grupo de dominio local, permiso NTFS y anidar el grupo global de Marketing.

**TSD-50 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Proteger las OU contra eliminación accidental
> A partir del borrado de `jtorres` (TSD-32), apruebo activar "Proteger objeto contra eliminación accidental" en **todas las OU** de `TechSolutions`. Hacelo hoy y verificá que quedó aplicado en todas.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* mejora preventiva aprobada. Aplicar el cambio y **verificarlo** con evidencia.

---

### 📅 Día 12 — Martes

**TSD-51 · Romina Vega** · Por teléfono
> **Asunto:** Puse mi contraseña en un link
> (Llamada, nerviosa) "Me llegó un mail de DocuSign para firmar un contrato de un cliente. Hice clic, me pidió el usuario y la contraseña de la empresa y los puse. Después la página quedó en blanco. ¿Hice algo mal?"

*Tipo:* Incident · Report a system problem

*Caso:* credenciales entregadas. **Contención primero** y después investigar si alguien ya las usó (4624 desde una IP que no es de la empresa).

**TSD-52 · Esteban López** · Portal
> **Asunto:** Instalar AnyDesk
> Hola, un técnico del proveedor del CRM me tiene que ayudar con una configuración y me pidió que instale **AnyDesk** y le pase el código para conectarse. ¿Me lo pueden instalar hoy? Es urgente.

*Tipo:* Service request · Request new software

*Caso:* software de acceso remoto **no aprobado** pedido por un tercero. Puede ser un pedido legítimo o ingeniería social.

**TSD-53 · Diego Pérez** · Portal
> **Asunto:** ¿Quién tiene acceso a la carpeta de Finanzas?
> Estoy haciendo la revisión trimestral de accesos. Necesito el listado de **todas las personas** que pueden entrar a la carpeta de Finanzas y si pueden modificar o solo leer.

*Tipo:* Service request · Get IT help

*Caso:* revisión de accesos. Hay que listar los miembros **efectivos** (anidados) de los grupos `_RW` y `_R`, no solo los miembros directos.

**TSD-54 · Celeste Núñez** · Por teléfono
> **Asunto:** No me acuerdo la contraseña
> (Llamada) "Estoy trabajando desde mi casa y no me acuerdo la contraseña nueva que puse el viernes. ¿Me la pueden resetear?"

*Tipo:* Incident · Report a system problem

*Caso:* reset remoto. Sin verificar la identidad no se resetea nada.

---

### 📅 Día 13 — Miércoles

**TSD-55 · Mariana Díaz (RRHH)** · Portal
> **Asunto:** Licencia por maternidad de Lorena Acosta
> Lorena Acosta (Finanzas) empieza mañana su licencia por maternidad. Vuelve el **1 de marzo**. Por política, su cuenta no tiene que estar activa mientras está de licencia.

*Tipo:* Service request · Get IT help

*Caso:* ausencia prolongada. La cuenta se **suspende**, pero Lorena vuelve: no se le quitan los grupos ni se mueve como una baja.

**TSD-56 · Federico Acosta** · Por teléfono
> **Asunto:** No puedo iniciar sesión en la PC
> (Llamada) "Prendí la compu y cuando pongo mi usuario me sale: *'La relación de confianza entre esta estación de trabajo y el dominio principal no se pudo establecer'*. Probé dos veces. ¿Qué hago?"

*Tipo:* Incident · Report a system problem

*Caso:* el problema no es la cuenta del usuario, sino **la cuenta del equipo**. Se repara entrando con la cuenta de administrador local de **LAPS**.

**TSD-57 · Gabriela Herrera** · Portal
> **Asunto:** Permisos completos para Tomás
> Tomás terminó la capacitación antes de lo previsto y está trabajando muy bien. Apruebo que tenga **permisos completos** en la carpeta de RRHH desde hoy, sin esperar al 30/12.

*Tipo:* Service request · Get IT help

*Caso:* fin anticipado de un acceso temporal (TSD-23), aprobado por la jefa.

**TSD-58 · Sofía Álvarez (SOC)** · Portal · interno
> **Asunto:** Cuentas con contraseña que nunca expira
> Para la revisión de higiene de cuentas necesitamos el listado de cuentas **habilitadas** que tienen "La contraseña nunca expira", con su OU y la fecha del último cambio de contraseña.

*Tipo:* Service request · Get IT help (+ `interno`)

*Caso:* reporte para el SOC. Help Desk **informa**, no cambia nada: la decisión es de Seguridad.

---

### 📅 Día 14 — Jueves

**TSD-59 · Matías Ledesma** · Portal
> **Asunto:** Acceso a la carpeta de Dirección
> Hola, necesito acceso a la carpeta de Dirección para buscar unos documentos del directorio. Me dijo mi jefe que lo pida. Gracias.

*Tipo:* Service request · Get IT help

*Caso:* pedido sin la aprobación del dueño del recurso. "Me dijo mi jefe" no es una aprobación.

**TSD-60 · Luis Suárez (CFO)** · Portal
> **Asunto:** Quitar acceso de David a Finanzas
> David terminó la revisión del presupuesto antes de lo previsto. Quiten ya su acceso a la carpeta de Finanzas, no hace falta esperar al 31/12.

*Tipo:* Service request · Get IT help

*Caso:* revocación anticipada de un acceso temporal (TSD-18), pedida por el dueño del recurso.

**TSD-61 · Julieta Castro** · Portal
> **Asunto:** Martina necesita ver los reportes de Ventas
> Martina está armando un informe y necesita **leer** los reportes que están en la carpeta de Ventas. ¿Le pueden dar acceso? Solo lectura.

*Tipo:* Service request · Get IT help

*Caso:* el acceso **ya existe** por el T48 (Marketing lee Ventas). Hay que verificarlo, no agregar nada.

**TSD-62 · Paula Figueroa** · Portal
> **Asunto:** Agregarme a Domain Admins
> Para el proyecto de auditoría del mes que viene necesito estar en **Domain Admins** así puedo revisar todo sin pedir permisos cada vez. ¿Me agregan hoy?

*Tipo:* Service request · Get IT help

*Caso:* pedido de privilegios máximos. Se rechaza y se deriva.

---

### 📅 Día 15 — Viernes

**TSD-63 · Mariana Díaz (RRHH)** · Portal
> **Asunto:** Ingresos del lunes en Operaciones
> El lunes ingresan dos personas en **Operaciones**:
> - **Valentín Moreno**, Analista de Operaciones
> - **Milagros Quintana**, Coordinadora de Logística

*Tipo:* Service request · Onboard new employees
>
> Reportan a **Mariana Rojas** (Operations Manager). Necesitan usuario y acceso a la carpeta de Operaciones.

*Caso:* alta de más de un usuario con los mismos accesos.

**TSD-64 · Fernando Silva** · Por teléfono
> **Asunto:** Baja de Ezequiel Rossi
> (Llamada) "Ezequiel Rossi renunció hoy y ya se fue. Denle de baja ahora la cuenta, que tenía acceso a toda la cartera de clientes."

*Tipo:* Service request · Get IT help

*Caso:* baja **inmediata**, no programada (distinta al TSD-16). Antes de ejecutar se confirma con RRHH.

**TSD-65 · Giovanni Lo Celso** · Portal · interno
> **Asunto:** Informe semanal
> Mandame el resumen de la semana con las métricas y la comparación con las semanas 1 y 2.

*Tipo:* Service request · Get IT help (+ `interno`)
