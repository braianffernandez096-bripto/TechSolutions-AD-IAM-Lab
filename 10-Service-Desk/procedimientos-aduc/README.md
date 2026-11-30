# 🖱️ Procedimientos en la interfaz gráfica de Active Directory

Cada ticket de las semanas 1 y 2 que se resuelve en Active Directory lo apliqué **de dos formas**:

- **Con PowerShell**, la forma más rápida, documentada en los tickets de cada semana ([semana 1](../semana-01/tickets.md), [semana 2](../semana-02/tickets.md)).
- **Manualmente, paso a paso, desde la interfaz gráfica**, que es lo que documenta esta guía.

Las herramientas gráficas que usé:

- **Usuarios y equipos de Active Directory** (ADUC, `dsa.msc`).
- **Centro de administración de Active Directory** (ADAC, `dsac.exe`), para la Papelera de reciclaje.
- **Visor de eventos** (`eventvwr.msc`), para saber quién hizo un cambio y cuándo.
- **Explorador de archivos**, para los permisos NTFS.

## 🔁 Método

Como cada ticket ya estaba resuelto con PowerShell, para aplicarlo de nuevo a mano seguí estos pasos:

1. **Revertir:** un comando deja el objeto como estaba **antes** del ticket.
2. **Resolver manualmente en la interfaz**, con una captura por paso.
3. **Verificar**, en la misma consola o con un comando de solo lectura.

> Antes de empezar, en ADUC: **Ver → Características avanzadas**. Habilita las pestañas **Editor de atributos** y **Objeto**, que se usan en varios tickets.

## 📑 Índice

| Ticket | Clave | Procedimiento | Herramienta |
|---|---|---|---|
| [T1](#t1--tsd-1-cuenta-bloqueada) | TSD-1 | Desbloquear y restablecer contraseña | ADUC |
| [T2](#t2--tsd-2-alta-de-usuario) | TSD-2 | Alta de usuario | ADUC |
| [T3](#t3--tsd-3-agregar-a-un-grupo) | TSD-3 | Agregar a un grupo (desde el usuario) | ADUC |
| [T4](#t4--tsd-5-corregir-el-puesto) | TSD-5 | Corregir el puesto | ADUC |
| [T5](#t5--tsd-6-cambiar-el-nombre-de-inicio-de-sesión) | TSD-6 | Cambiar el nombre de inicio de sesión | ADUC |
| T6 · T9 | TSD-8 · TSD-11 | Restablecer contraseña (igual que T1) | ADUC |
| [T8](#t8--tsd-10-agregar-a-un-grupo-desde-el-grupo) | TSD-10 | Agregar a un grupo (desde el grupo) | ADUC |
| [T11](#t11--tsd-13-cuentas-inactivas-hace-más-de-90-días) | TSD-13 | Consulta guardada de inactivos y exportación a CSV | ADUC |
| [T12](#t12--tsd-14-cuentas-bloqueadas) | TSD-14 | Consulta LDAP de cuentas bloqueadas | ADUC |
| [T14 + T24](#t14--t24--tsd-16-baja-programada) | TSD-16 | Baja programada: vencimiento y ejecución | ADUC |
| [T17](#t17--tsd-19-cambio-de-área) | TSD-19 | Cambio de área: puesto, jefe, grupos y OU | ADUC |
| [T21](#t21--tsd-23-acceso-de-solo-lectura) | TSD-23 | Acceso de solo lectura temporal | ADUC |
| [T22](#t22--tsd-24-contención-deshabilitar-una-cuenta) | TSD-24 | Contención: deshabilitar y hora exacta | ADUC + Visor de eventos |
| [T26](#t26--tsd-27-rehabilitar-cuentas) | TSD-27 | Rehabilitar cuentas | ADUC |
| [T30](#t30--tsd-31-corregir-datos-del-directorio) | TSD-31 | Corregir departamento y puesto | ADUC |
| [T31](#t31--tsd-32-restaurar-un-usuario-eliminado) | TSD-32 | Restaurar desde la Papelera de AD | ADAC |
| [T33](#t33--tsd-34-rotar-la-contraseña-de-laps) | TSD-34 | Rotar la contraseña de LAPS | ADUC |
| [T35](#t35--tsd-36-quitar-el-vencimiento-de-una-cuenta) | TSD-36 | Quitar el vencimiento y ver quién lo puso | ADUC + Visor de eventos |
| [T36](#t36--tsd-37-cuentas-creadas-fuera-de-proceso) | TSD-37 | Investigar el origen y deshabilitar en lote | ADUC + Visor de eventos |
| [T37](#t37--tsd-38-vencimiento-de-la-contraseña) | TSD-38 | Leer el vencimiento de la contraseña | ADUC (Editor de atributos) |
| [T38](#t38--tsd-39-carpeta-con-agdlp) | TSD-39 | Grupos AGDLP y permisos NTFS | ADUC + Explorador |
| [T42](#t42--tsd-43-alta-con-vencimiento) | TSD-43 | Alta de pasante con vencimiento | ADUC |
| [T43](#t43--tsd-44-restaurar-el-vínculo-entre-grupos) | TSD-44 | Restaurar el vínculo G → DL | ADUC + Visor de eventos |

**No incluidos:** los tickets que no se resuelven en AD (permisos de administrador local, programas, PC lenta, phishing, disco lleno, pendrive, artículos de la base de conocimiento, informes) y el **T16** (acceso hasta el 31/12), porque ADUC no permite poner vencimiento a una membresía (ver [Limitaciones](#limitaciones-de-aduc)).

---

# Semana 1

## T1 · TSD-1: cuenta bloqueada

**Revertir** (en WIN10): bloquea a `lsilva` con 6 contraseñas incorrectas.

```powershell
1..6 | ForEach-Object { net use \\DC01\IPC$ /user:TECHSOLUTIONS\lsilva "Incorrecta$_" 2>$null }
```

1. Buscar `lsilva` → **Propiedades → Cuenta**. Una cuenta bloqueada muestra la casilla **sin tildar** con el texto *"Esta cuenta está bloqueada actualmente en este controlador de dominio"*.

   ![Cuenta bloqueada](Evidencias/aduc-t01-01-bloqueada.png)

2. Si la usuaria **no recuerda la contraseña**: clic derecho → **Restablecer contraseña**, con ☑ *El usuario debe cambiar la contraseña en el siguiente inicio de sesión* y ☑ *Desbloquear la cuenta del usuario*. La ventana indica el estado de bloqueo actual.

   ![Restablecer contraseña](Evidencias/aduc-t01-02-restablecer.png)

3. Si **solo hay que desbloquear**, alcanza con tildar la casilla de la pestaña **Cuenta** y Aplicar. Después del desbloqueo, la casilla queda sin el texto de aviso.

   ![Cuenta desbloqueada](Evidencias/aduc-t01-03-desbloqueada.png)

> **Desbloquear ≠ restablecer.** Desbloquear solo levanta el bloqueo; restablecer además asigna una contraseña temporal. Antes de cualquiera de los dos se verifica la identidad por un canal conocido. Los T6 (TSD-8) y T9 (TSD-11) usan la misma ventana de **Restablecer contraseña**.

## T2 · TSD-2: alta de usuario

**Revertir:** se eliminó la cuenta original (`Remove-ADUser trivas`). Ver la nota sobre el SID en el [T31](#t31--tsd-32-restaurar-un-usuario-eliminado).

1. Clic derecho en la OU del área (`02_RRHH`) → **Nuevo → Usuario**.

   ![Menú Nuevo](Evidencias/aduc-t02-00-menu-nuevo.png)

2. Nombre, apellido y nombre de inicio de sesión con la convención del dominio (**inicial + apellido**).

   ![Datos del usuario](Evidencias/aduc-t02-01-nuevo-usuario.png)

3. Contraseña temporal con **cambio obligatorio** en el primer inicio de sesión.

   ![Contraseña](Evidencias/aduc-t02-02-contrasena.png)
   ![Resumen](Evidencias/aduc-t02-03-resumen.png)

4. **Propiedades → General:** correo. **Organización:** puesto, departamento, organización y jefe (botón *Cambiar*). El departamento se escribe igual que en el resto del área (`Recursos Humanos`, no `RRHH`), porque los reportes filtran por ese campo.

   ![Organización](Evidencias/aduc-t02-04-organizacion.png)

5. **Miembro de → Agregar:** solo el grupo que aprobó el pedido.

   ![Miembro de](Evidencias/aduc-t02-05-miembro-de.png)

## T3 · TSD-3: agregar a un grupo

**Revertir:**

```powershell
Remove-ADGroupMember GG_Finanzas -Members cfernandez -Confirm:$false
```

1. `cfernandez` → **Miembro de**: falta `GG_Finanzas`.

   ![Sin grupo](Evidencias/aduc-t03-01-sin-grupo.png)

2. **Agregar** → `GG_Finanzas` → **Comprobar nombres** → Aceptar → Aplicar.

   ![Con grupo](Evidencias/aduc-t03-03-con-grupo.png)

> El cambio aplica cuando el usuario **cierra sesión y vuelve a entrar**, porque los grupos viajan en el ticket de Kerberos. Es lo que pasó en el TSD-12.

## T4 · TSD-5: corregir el puesto

**Revertir:** `Set-ADUser cortiz -Title 'Fronted Developer'`

**Propiedades → Organización → Puesto** → `Frontend Developer` → Aplicar.

![Puesto con error](Evidencias/aduc-t04-01-puesto-error.png)
![Puesto corregido](Evidencias/aduc-t04-02-puesto-ok.png)

## T5 · TSD-6: cambiar el nombre de inicio de sesión

**Revertir:**

```powershell
Set-ADUser rfernandez -SamAccountName Roxfernandez -UserPrincipalName Roxfernandez@techsolutions.local
```

**Propiedades → Cuenta** → cambiar **los dos campos**: el nombre de inicio de sesión (UPN) y el *anterior a Windows 2000* (sAMAccountName).

![Usuario viejo](Evidencias/aduc-t05-01-usuario-viejo.png)
![Usuario nuevo](Evidencias/aduc-t05-02-usuario-nuevo.png)

> Renombrar **no cambia el SID**: la usuaria conserva sus grupos, permisos y contraseña. Lo que sí cambia es el nombre con el que inicia sesión, así que hay que avisarle y confirmar que leyó el aviso (TSD-30).

## T8 · TSD-10: agregar a un grupo desde el grupo

Misma operación que el T3, desde el otro lado: **grupo → Miembros** en lugar de **usuario → Miembro de**.

`11_Grupos` → `DL_Direccion_R` → **Miembros → Agregar** → `agomez`.

![Miembros antes](Evidencias/aduc-t08-01-miembros-antes.png)
![Miembros después](Evidencias/aduc-t08-02-miembros-despues.png)

| Pestaña | Muestra |
|---|---|
| **Miembros** (en un grupo) | Quién está **dentro** del grupo |
| **Miembro de** (en un usuario o grupo) | En qué grupos está **metido** ese objeto |

## T11 · TSD-13: cuentas inactivas hace más de 90 días

1. Búsqueda puntual: clic derecho en el dominio → **Buscar → Consultas comunes → Usuarios → Días desde el último inicio de sesión: 90**. Con **Ver → Elegir columnas** se agrega *Departamento*.

   ![Búsqueda](Evidencias/aduc-t11-01-busqueda.png)
   ![Resultado con departamento](Evidencias/aduc-t11-02-resultado-departamento.png)

2. Para reutilizarla: **Consultas guardadas → Nuevo → Consulta** con la misma definición. Queda en el árbol y se actualiza sola.

   ![Consulta guardada](Evidencias/aduc-t11-03-consulta-guardada.png)

3. Clic derecho sobre la consulta → **Exportar lista…** → CSV. La ventana de *Buscar* no exporta; la consulta guardada sí.

   ![Exportar](Evidencias/aduc-t11-04-exportar.png)

> **Limitaciones:** la consulta usa `lastLogonTimestamp`, así que **no ve las cuentas que nunca iniciaron sesión** (dio 6 resultados contra 38 con PowerShell). Tampoco excluye las deshabilitadas: se reconocen por la flecha hacia abajo en el ícono.

## T12 · TSD-14: cuentas bloqueadas

**Consultas guardadas → Nuevo → Consulta → Búsqueda personalizada → Opciones avanzadas**, con el filtro LDAP:

```
(&(objectCategory=person)(objectClass=user)(lockoutTime>=1))
```

![Filtro LDAP](Evidencias/aduc-t12-01-ldap.png)
![Resultado](Evidencias/aduc-t12-02-resultado.png)

La consulta trajo dos cuentas, pero al abrirlas **ninguna estaba bloqueada**: el bloqueo de 15 minutos ya había vencido.

![Cuenta sin bloqueo](Evidencias/aduc-t12-03-cuenta-sin-bloqueo.png)

Repitiendo el bloqueo y revisando antes de los 15 minutos, la pestaña **Cuenta** sí muestra el bloqueo activo:

![Luciana bloqueada](Evidencias/aduc-t12-04-luciana-bloqueada.png)

> `lockoutTime` se limpia recién en el próximo inicio de sesión correcto. **La consulta encuentra candidatas; el estado real se confirma en la pestaña Cuenta.** Como pidió el SOC, no se desbloquea ninguna cuenta sin confirmar antes con su titular.

## T14 + T24 · TSD-16: baja programada

**Revertir:**

```powershell
Enable-ADAccount nmolina; Clear-ADAccountExpiration nmolina; Set-ADUser nmolina -Clear Description; Add-ADGroupMember GG_RRHH -Members nmolina; Get-ADUser nmolina | Move-ADObject -TargetPath 'OU=02_RRHH,OU=TechSolutions,DC=techsolutions,DC=local'
```

### T14: programar el vencimiento

**Cuenta → La cuenta expira → Fin de: viernes 27/11/2026.**

![Sin vencimiento](Evidencias/aduc-t14-01a-sin-vencimiento.png)
![Con vencimiento](Evidencias/aduc-t14-01b-vencimiento.png)

> **ADUC no permite elegir la hora.** "Fin de: 27/11" vence la cuenta a las **00:00 del 28/11**, que es lo que AD guarda. Al revés, un vencimiento cargado con hora desde PowerShell (27/11 18:00) **se muestra en ADUC como "Fin de: 26/11"**, porque la consola resta un día y muestra solo la fecha:
>
> ![Vencimiento cargado por PowerShell](Evidencias/aduc-t14-00-vencimiento-powershell.png)

### T24: ejecutar la baja

El orden importa: **primero se registra, después se quita.**

1. **General → Descripción:** `Baja 27/11/2026 - TSD-16 - grupos previos: GG_RRHH`.

   ![Descripción](Evidencias/aduc-t24-01-descripcion.png)

2. **Miembro de** → Quitar `GG_RRHH`.

   ![Grupos antes](Evidencias/aduc-t24-02a-grupos-antes.png)
   ![Sin grupos](Evidencias/aduc-t24-02b-sin-grupos.png)

3. Clic derecho → **Deshabilitar cuenta**.

   ![Deshabilitada](Evidencias/aduc-t24-03-deshabilitada.png)

4. Clic derecho → **Mover…** → `13_Disabled_Users`.

   ![Disabled Users](Evidencias/aduc-t24-04-disabled-users.png)

> **Deshabilitar, no eliminar:** se conservan el SID, la auditoría y la posibilidad de recuperar accesos. En la misma OU aparecen cuentas **sin descripción**, de antes de la simulación: no hay registro de cuándo ni por qué se dieron de baja.

## T17 · TSD-19: cambio de área

**Revertir** (deja a Ana como estaba antes del T8):

```powershell
$d=Get-ADUser -Filter "Name -eq 'Diego Pérez'"; Remove-ADGroupMember GG_RRHH -Members agomez -Confirm:$false; Add-ADGroupMember GG_Finanzas -Members agomez; Set-ADUser agomez -Department Finanzas -Title 'Senior Accountant' -Manager $d; Get-ADUser agomez | Move-ADObject -TargetPath 'OU=03_Finanzas,OU=TechSolutions,DC=techsolutions,DC=local'
```

1. **Organización:** puesto `Payroll Specialist`, departamento `Recursos Humanos`, jefa `Gabriela Herrera`.

   ![Organización antes](Evidencias/aduc-t17-00-organizacion-antes.png)
   ![Organización después](Evidencias/aduc-t17-01-organizacion.png)

2. **Miembro de:** quitar `GG_Finanzas` **y** `DL_Direccion_R`; agregar `GG_RRHH`.

   ![Grupos antes](Evidencias/aduc-t17-02a-grupos-antes.png)
   ![Grupos después](Evidencias/aduc-t17-02b-grupos-despues.png)

3. Clic derecho → **Mover…** → `02_RRHH`.

   ![Mover](Evidencias/aduc-t17-03-mover.png)

> Quitar `DL_Direccion_R` es la clave del ticket: si no, Ana arrastra un acceso de su puesto anterior (**acumulación de privilegios**).

## T21 · TSD-23: acceso de solo lectura

1. `trivas` → **Miembro de** → Quitar `GG_RRHH` → Agregar `DL_RRHH_R`.

   ![Grupos antes](Evidencias/aduc-t21-01a-grupos-antes.png)
   ![Grupo quitado](Evidencias/aduc-t21-01b-quitar.png)
   ![DL_RRHH_R](Evidencias/aduc-t21-01c-dl-rrhh-r.png)

2. **Descripción** como recordatorio: `Lectura RRHH hasta 30/12 - TSD-23 - luego GG_RRHH`.

   ![Descripción](Evidencias/aduc-t21-02-descripcion.png)

> ADUC no permite poner vencimiento a una membresía. La descripción y el recordatorio en el ticket son los que aseguran la revisión del 30/12.

## T22 · TSD-24: contención (deshabilitar una cuenta)

1. Buscar `cfernandez` → clic derecho → **Deshabilitar cuenta**.

   ![Deshabilitada](Evidencias/aduc-t22-01-deshabilitada.png)

2. **Hora exacta para el SOC:** Visor de eventos → **Seguridad → Filtrar registro actual → 4725** (cuenta deshabilitada).

   ![Filtro 4725](Evidencias/aduc-t22-02-filtro-4725.png)
   ![Evento 4725](Evidencias/aduc-t22-03-evento-4725.png)

> Deshabilitar **no cierra las sesiones abiertas** (caso `ptorres` del TSD-20). La contención completa incluye cerrar las sesiones activas y reiniciar el equipo afectado.

---

# Semana 2

## T26 · TSD-27: rehabilitar cuentas

**Revertir:** `Disable-ADAccount ptorres; Disable-ADAccount dvera` (`cfernandez` ya estaba deshabilitada por el T22).

1. Clic derecho → **Habilitar cuenta**.

   ![Habilitar cfernandez](Evidencias/aduc-t26-01a-habilitar-cfernandez.png)
   ![Habilitar ptorres](Evidencias/aduc-t26-01b-habilitar-ptorres.png)
   ![Habilitar dvera](Evidencias/aduc-t26-01c-habilitar-dvera.png)

2. **Restablecer contraseña** con cambio obligatorio (16+ caracteres para la cuenta con privilegios delegados).

   ![Restablecer](Evidencias/aduc-t26-02-restablecer.png)
   ![Contraseña cambiada](Evidencias/aduc-t26-02b-contrasena-cambiada.png)
   ![Restablecer dvera](Evidencias/aduc-t26-02c-restablecer-dvera.png)
   ![Contraseña dvera](Evidencias/aduc-t26-02d-contrasena-dvera.png)

3. `ptorres` conserva `SG_Delegados_Helpdesk` con la aprobación del IT Manager.

   ![Grupos de ptorres](Evidencias/aduc-t26-03-ptorres-delegados.png)

4. Verificación: `Enabled = True` y `pwdLastSet = 0` (cambio obligatorio pendiente).

   ![Verificación](Evidencias/aduc-t26-04-verificacion.png)

## T30 · TSD-31: corregir datos del directorio

**Revertir:** `Set-ADUser cmedina -Department 'Venta'; Set-ADUser nsosa -Title 'Sales Represantive'`

**Organización** → corregir el departamento de `cmedina` (`Ventas`) y el puesto de `nsosa` (`Sales Representative`).

![cmedina antes](Evidencias/aduc-t30-01-cmedina-antes.png)
![cmedina después](Evidencias/aduc-t30-02-cmedina-despues.png)
![nsosa antes](Evidencias/aduc-t30-03-nsosa-antes.png)
![nsosa después](Evidencias/aduc-t30-04-nsosa-despues.png)

## T31 · TSD-32: restaurar un usuario eliminado

**Revertir:** `Remove-ADUser jtorres -Confirm:$false`

ADUC **no tiene** la Papelera de reciclaje: se usa el **Centro de administración de Active Directory** (`dsac.exe`).

1. **techsolutions (local) → Deleted Objects.** La columna *Principal último conocido* indica la OU original.

   ![Deleted Objects](Evidencias/aduc-t31-01-deleted-objects.png)

2. Clic derecho → **Restaurar** (a la OU original) o **Restaurar en…** (a otra OU).

   ![Restaurar](Evidencias/aduc-t31-02-restaurar.png)

3. El usuario vuelve a `07_Ventas` **con sus grupos**, sin agregarlos a mano.

   ![Restaurado en su OU](Evidencias/aduc-t31-03-restaurado-ou.png)
   ![Grupos conservados](Evidencias/aduc-t31-04-grupos.png)

> **Restaurar, no recrear.** En la Papelera se ve la cuenta original de Tomás Rivas, eliminada para rehacer el T2. La cuenta nueva es **otro objeto con otro SID**. Sus permisos siguieron funcionando solo porque se otorgan por grupos (AGDLP); cualquier permiso dado directamente a la cuenta vieja se habría perdido.

## T33 · TSD-34: rotar la contraseña de LAPS

Equipo → **Propiedades → LAPS.** La contraseña se usa con **Copiar contraseña** (no queda visible en pantalla) y después se rota con **Expirar ahora**.

| Captura | Expiración |
|---|---|
| ![Antes](Evidencias/aduc-t33-01-pestana-laps.png) | 27/12/2026: la rotación anterior |
| ![Expirar ahora](Evidencias/aduc-t33-02-expirar.png) | 30/11/2026 12:37: vence en el momento |
| ![Rotada](Evidencias/aduc-t33-03-rotada.png) | 30/12/2026 12:44: después de `gpupdate /force` en WIN10 |

> El cambio de fecha prueba que la contraseña rotó **sin tener que mostrarla**.

## T35 · TSD-36: quitar el vencimiento de una cuenta

**Revertir:** `Set-ADAccountExpiration fsilva -DateTime (Get-Date).AddHours(-1)`

1. **Cuenta → La cuenta expira:** muestra *Fin de: 29/11*, aunque la cuenta venció el 30/11 (el desfase del T14). Se cambia a **Nunca**.

   ![Vencida](Evidencias/aduc-t35-01-vencida.png)
   ![Nunca](Evidencias/aduc-t35-02-nunca.png)

2. **Quién lo puso:** Visor de eventos → **4738** (cuenta de usuario modificada).

   ![Evento 4738](Evidencias/aduc-t35-03-evento-4738.png)

> El cambio indebido y la corrección figuran con la **misma cuenta** (`adm.bfernandez`). Con una cuenta administrativa compartida, el registro no permite distinguir quién hizo cada cosa.

## T36 · TSD-37: cuentas creadas fuera de proceso

**Revertir:** se habilitaron las cuentas, se les devolvieron los grupos que registraba la descripción y se movieron a su OU.

### Investigar antes de actuar

1. Pestaña **Objeto**: las dos cuentas se crearon el 22/11 a las 22:21, con **2 segundos** de diferencia.

   ![Objeto hvillalba](Evidencias/aduc-t36-01a-objeto-hvillalba.png)
   ![Objeto ygodoy](Evidencias/aduc-t36-01b-objeto-ygodoy.png)

2. Visor de eventos → **4720** (cuenta creada): la creó la cuenta integrada `Administrador`.

   ![Evento 4720](Evidencias/aduc-t36-02-evento-4720.png)

> La misma pestaña **Objeto** tiene **"Proteger objeto contra eliminación accidental"**. Activada, habría evitado el borrado de `jtorres` del TSD-32.

### Registrar y quitar accesos

3. Descripción con el ticket y los grupos previos; después se quitan los grupos.

   ![Descripción hvillalba](Evidencias/aduc-t36-03a-descripcion-hvillalba.png)
   ![Grupos hvillalba antes](Evidencias/aduc-t36-04a-grupos-hvillalba-antes.png)
   ![Grupos hvillalba después](Evidencias/aduc-t36-04b-grupos-hvillalba-despues.png)
   ![Descripción ygodoy](Evidencias/aduc-t36-03b-descripcion-ygodoy.png)
   ![Grupos ygodoy antes](Evidencias/aduc-t36-04c-grupos-ygodoy-antes.png)
   ![Grupos ygodoy después](Evidencias/aduc-t36-04d-grupos-ygodoy-despues.png)

### Deshabilitar y mover en lote

4. **Buscar** por *Descripción = Deshabilitada* → seleccionar las dos con **Ctrl + clic** → clic derecho → **Deshabilitar cuenta** y **Mover…**

   ![Búsqueda por descripción](Evidencias/aduc-t36-05a-busqueda-descripcion.png)
   ![Menú en lote](Evidencias/aduc-t36-05b-menu-multiple.png)
   ![Deshabilitadas](Evidencias/aduc-t36-05c-deshabilitadas.png)
   ![Mover en lote](Evidencias/aduc-t36-05d-mover-multiple.png)
   ![En Disabled Users](Evidencias/aduc-t36-06-disabled-users.png)

## T37 · TSD-38: vencimiento de la contraseña

**Propiedades → Editor de atributos.**

1. `pwdLastSet = (nunca)`: la usuaria todavía tiene la contraseña temporal.

   ![pwdLastSet](Evidencias/aduc-t37-01-pwdlastset.png)

2. **Filtro → Construidos** para ver `msDS-UserPasswordExpiryTimeComputed`: `(nunca)`, que PowerShell muestra como la "fecha 1600". Justo arriba, `msDS-User-Account-Control-Computed = PASSWORD_EXPIRED`.

   ![Atributos construidos](Evidencias/aduc-t37-02-expiry-computed.png)

> Los **atributos construidos** no se guardan en AD: se calculan al consultarlos. Por eso están ocultos hasta activar ese filtro.

## T38 · TSD-39: carpeta con AGDLP

**Revertir** (la carpeta estaba vacía):

```powershell
Remove-Item C:\Compartidos\Capacitaciones; Remove-ADGroup DL_Capacitaciones_RW -Confirm:$false; Remove-ADGroup DL_Capacitaciones_R -Confirm:$false
```

```
GG_RRHH              → DL_Capacitaciones_RW → Modificar
Usuarios del dominio → DL_Capacitaciones_R  → Lectura y ejecución
```

### A. Grupos (ADUC)

1. `11_Grupos` → **Nuevo → Grupo**, ámbito **Dominio local**, tipo **Seguridad**.

   ![Grupo RW](Evidencias/aduc-t38-01a-nuevo-grupo-rw.png)
   ![Grupo R](Evidencias/aduc-t38-01b-nuevo-grupo-r.png)
   ![Grupos creados](Evidencias/aduc-t38-01c-grupos-creados.png)

2. **Miembros:** `GG_RRHH` en el `_RW` y `Usuarios del dominio` en el `_R`.

   ![RW vacío](Evidencias/aduc-t38-02a-rw-vacio.png)
   ![RW con GG_RRHH](Evidencias/aduc-t38-02b-rw-miembros.png)
   ![R vacío](Evidencias/aduc-t38-03a-r-vacio.png)
   ![R con Usuarios del dominio](Evidencias/aduc-t38-03b-r-miembros.png)

> ⚠️ Error a evitar: poner *Usuarios del dominio* en el `_RW` le da a **toda la empresa** permiso para modificar y borrar. Se verifica la membresía **antes** de asignar los permisos NTFS.

### B. Permisos NTFS (Explorador)

3. **Propiedades → Seguridad → Opciones avanzadas → Deshabilitar herencia** (convertir en explícitos) y dejar solo SYSTEM y Administradores. El propietario pasa a **Administradores**: quien es dueño de una carpeta siempre puede cambiarle los permisos.

   ![Sin herencia](Evidencias/aduc-t38-04-sin-herencia.png)
   ![Propietario](Evidencias/aduc-t38-04b-propietario.png)

4. **Agregar** `DL_Capacitaciones_RW` con **Modificar** y `DL_Capacitaciones_R` con **Lectura y ejecución**.

   ![Seleccionar RW](Evidencias/aduc-t38-05a-seleccionar-rw.png)
   ![Permiso RW](Evidencias/aduc-t38-05b-permiso-rw.png)
   ![Seleccionar R](Evidencias/aduc-t38-05c-seleccionar-r.png)
   ![Permiso R](Evidencias/aduc-t38-05d-permiso-r.png)
   ![ACL final](Evidencias/aduc-t38-05e-acl-final.png)

### C. Verificar con Acceso efectivo

5. **Gabriela** (RRHH): lee, escribe y elimina, pero **no puede cambiar permisos ni tomar posesión**.

   ![Gabriela](Evidencias/aduc-t38-06a-efectivo-gabriela.png)
   ![Gabriela detalle](Evidencias/aduc-t38-06b-efectivo-gabriela-detalle.png)

6. **Tomás** (en capacitación, sin `GG_RRHH`): **solo lectura**, que le llega por *Usuarios del dominio*.

   ![Tomás](Evidencias/aduc-t38-07a-efectivo-tomas.png)
   ![Tomás detalle](Evidencias/aduc-t38-07b-efectivo-tomas-detalle.png)

> No hace falta un recurso compartido nuevo: `Capacitaciones` cuelga de `Compartidos`, que ya está compartido. Los permisos NTFS son los que definen quién lee y quién escribe.

## T42 · TSD-43: alta con vencimiento

Alta como en el T2, en `06_Marketing`, con el puesto que pidió la jefa (`Community Manager Trainee`).

1. **Organización:** puesto, departamento, organización y jefa.

   ![Organización](Evidencias/aduc-t42-02-organizacion.png)

2. **Cuenta:** usuario `mquiroga` (convención inicial + apellido) y **Fin de: miércoles 31/03/2027**, que la vence a las 00:00 del 01/04 y le permite trabajar todo el último día.

   ![Cuenta](Evidencias/aduc-t42-03-cuenta.png)

3. **Miembro de:** solo `GG_Marketing`.

   ![Grupos antes](Evidencias/aduc-t42-04a-grupos-antes.png)
   ![GG_Marketing](Evidencias/aduc-t42-04b-grupos.png)

> ADUC permite **Copiar…** un usuario existente, pero hereda **todos** sus grupos. Copiar a la jefa le daría a una pasante los accesos de una jefa. Por mínimo privilegio, alta limpia.

## T43 · TSD-44: restaurar el vínculo entre grupos

**Revertir:** `Remove-ADGroupMember DL_Ventas_RW -Members GG_Ventas -Confirm:$false`

1. `DL_Ventas_RW` → **Miembros**: vacío. Los usuarios siguen en `GG_Ventas`, pero el grupo global ya no está dentro de la DL que da el permiso.

   ![Sin miembros](Evidencias/aduc-t43-01-sin-miembros.png)

2. **Quién y cuándo:** Visor de eventos → **4733** (miembro quitado de un grupo de dominio local).

   ![Evento 4733](Evidencias/aduc-t43-02-evento-4733.png)

3. **Agregar** `GG_Ventas` → Aplicar. Los usuarios tienen que cerrar sesión para que tome efecto.

   ![Restaurado](Evidencias/aduc-t43-03-restaurado.png)

---

## Limitaciones de ADUC

| Necesidad | ADUC | Alternativa |
|---|---|---|
| Vencimiento con hora exacta | Solo "Fin de" un día (vence a las 00:00 del día siguiente) | `Set-ADAccountExpiration -DateTime` |
| Ver un vencimiento cargado con hora | Lo muestra **un día antes** | `Get-ADUser -Properties AccountExpirationDate` |
| Vencimiento de una membresía (acceso temporal) | No existe | `Add-ADGroupMember -MemberTimeToLive` (requiere PAM) o recordatorio en el ticket |
| Restaurar un objeto eliminado | No tiene Papelera | ADAC → Deleted Objects |
| Inactivos que nunca iniciaron sesión | La consulta común no los ve | `Get-ADUser` filtrando por `LastLogonDate` vacío y `whenCreated` |
| Cuentas bloqueadas ahora | La consulta por `lockoutTime` trae falsos positivos | Confirmar en la pestaña Cuenta o `Search-ADAccount -LockedOut` |
| Quién hizo un cambio | No lo muestra | Visor de eventos: 4720, 4725, 4726, 4729/4733, 4738 |
| Exportar resultados | Solo desde una consulta guardada | `Export-Csv` |

## 🧠 Eventos de seguridad usados

| Evento | Significado | Tickets |
|---|---|---|
| 4720 | Cuenta de usuario creada | T36 |
| 4725 | Cuenta deshabilitada | T22 |
| 4733 | Miembro quitado de un grupo de dominio local | T43 |
| 4738 | Cuenta de usuario modificada | T35 |

## 📌 Lo que deja la comparación

- **La interfaz es más clara para ver**: la pestaña Cuenta muestra el bloqueo, Objeto la fecha de creación y Acceso efectivo el permiso real de una persona.
- **PowerShell es más preciso para cambiar**: horas exactas, membresías temporales, búsquedas completas y exportación directa.
- **Ninguna de las dos dice quién hizo el cambio**: eso solo lo responde el Visor de eventos, y solo si cada técnico usa su propia cuenta administrativa.
