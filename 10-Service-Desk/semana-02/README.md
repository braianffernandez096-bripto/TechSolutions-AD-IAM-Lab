# 📅 Semana 2 — Diario de trabajo

20 tickets en 5 días simulados (TSD-27 a TSD-46). La semana arrancó con las consecuencias del incidente de la semana 1 (cuentas a rehabilitar, empleados con usuario o área nuevos) y terminó con un patrón: **cuatro cambios en AD sin ticket hechos con la misma cuenta administrativa compartida**.

- 📊 Métricas, SLA y mejoras: [`informe-semanal.md`](informe-semanal.md)
- 🎫 Cada ticket con su resolución: [`tickets.md`](tickets.md)
- 🧪 Cómo se simuló cada problema en el laboratorio: [`preparacion-laboratorio.md`](preparacion-laboratorio.md)
- 🖱️ Los mismos tickets resueltos manualmente desde la interfaz gráfica: [`procedimientos-aduc`](../procedimientos-aduc/)

## Resultado

| Métrica | Semana 1 | Semana 2 |
|---|---|---|
| Tickets | 25 | 20 (8 incidentes, 12 solicitudes) |
| SLA de resolución | 100 % | **100 %** |
| SLA de primera respuesta | 70 % (6 incumplimientos) | **86 %** (2 incumplimientos) |
| Escalamientos al SOC | 7 | 6 |

La mejora de la semana 1 (mandar el acuse en el triaje) funcionó: de 6 incumplimientos se bajó a 2.

## Día 6 — Las consecuencias de la semana 1

![Cola del día 6](Evidencias/01-dia6-cola-carga.png)

**TSD-27:** el SOC cierra la investigación y pide rehabilitar las tres cuentas comprometidas. Antes de rehabilitar `ptorres` había que decidir si seguía con privilegios delegados: lo aprobó el IT Manager, con contraseña de 16+ caracteres y monitoreo.

![Tres cuentas rehabilitadas con cambio obligatorio](Evidencias/02-tsd27-rehabilitacion.png)

**TSD-28:** "no puedo guardar" no siempre es un error. Tomás tiene solo lectura **a propósito**, por pedido de su jefa durante la capacitación.

| Grupos de Tomás | Permisos de la carpeta de RRHH |
|---|---|
| ![trivas en DL_RRHH_R](Evidencias/03-tsd28-trivas-solo-lectura.png) | ![DL_RRHH_RW y DL_RRHH_R](Evidencias/04-tsd28-acl-rrhh.png) |

**TSD-29:** Ana pidió que le devolvieran el acceso a Finanzas "por unos días". No se le devolvió; con la autorización de los dos responsables se le **copió** el archivo que necesitaba.

![Planilla copiada de Finanzas a RRHH](Evidencias/05-tsd29-copia-planilla.png)

**TSD-30:** la asistente de la CEO llama porque Roxana "no puede entrar". El motivo del fallo (`0xc0000064`, usuario inexistente) mostró que usaba el usuario viejo. La información se le dio **solo a la titular**.

![4625 con el usuario anterior](Evidencias/06-tsd30-4625-usuario-viejo.png)

**TSD-31:** ticket interno para corregir los errores de datos que dejó el reporte de la semana 1.

| Corrección | Ticket interno (fuera del SLA de primera respuesta) |
|---|---|
| ![cmedina y nsosa corregidos](Evidencias/07-tsd31-correccion-datos.png) | ![TSD-31 con etiqueta interno](Evidencias/08-tsd31-ticket-interno.png) |

## Día 7 — "Mi usuario no existe"

![Cola del día 7](Evidencias/09-dia7-cola-carga.png)

**TSD-32:** un usuario que ayer funcionaba y hoy "no existe". La cuenta estaba **eliminada**, sin ticket, por `adm.bfernandez`. Antes de restaurar se confirmó con el jefe y con RRHH que no había una baja.

| Quién y cuándo (4726) | Restaurada desde la Papelera: mismo SID, OU y grupos |
|---|---|
| ![jtorres eliminada por adm.bfernandez](Evidencias/10-tsd32-4726-borrado.png) | ![jtorres restaurada](Evidencias/11-tsd32-restaurado-papelera.png) |

**TSD-34:** instalar 7-Zip con la cuenta de administrador local de LAPS. Antes de instalar se verificó, y **ya estaba instalado**. La contraseña de LAPS se rotó igual, porque se había usado.

| LAPS (contraseña cifrada en AD) | 7-Zip ya instalado | Contraseña rotada |
|---|---|---|
| ![Cifrada](Evidencias/12-tsd34-laps-cifrada.png) | ![7-Zip 26.00](Evidencias/13-tsd34-7zip-instalado.png) | ![Nueva fecha de expiración](Evidencias/14-tsd34-laps-rotada.png) |

**TSD-35:** ¿puedo usar mi pendrive? Antes de responder se verificó si había una política técnica, y no la había.

![Sin GPO de medios extraíbles](Evidencias/15-tsd35-sin-gpo-medios-extraibles.png)

También: un segundo intento de phishing desde un dominio nuevo, reportado sin clic (TSD-33).

## Día 8 — Desconfiar del pedido

![Cola del día 8](Evidencias/16-dia8-cola-carga.png)

**TSD-36:** el gerente de Ventas aparece con la cuenta vencida. Alguien le puso fecha de vencimiento, otra vez con `adm.bfernandez` y sin ticket. Es el tercer caso: se escaló.

| Cuenta vencida | Quién la modificó (4738) | Vencimiento quitado |
|---|---|---|
| ![fsilva vencida](Evidencias/17-tsd36-cuenta-vencida.png) | ![adm.bfernandez](Evidencias/18-tsd36-evento-4738.png) | ![Sin vencimiento](Evidencias/19-tsd36-vencimiento-quitado.png) |

**TSD-37:** el pedido era "deshabilitar dos ex empleados". Al revisar el origen, no eran ex empleados: RRHH no los tenía registrados, se crearon de noche con 2 segundos de diferencia, con la cuenta integrada `Administrador`, y tenían acceso a Finanzas y Ventas. **El pedido terminó siendo un hallazgo de seguridad.**

| Datos de las cuentas | Creadas por `Administrador` (4720) | Deshabilitadas y conservadas |
|---|---|---|
| ![Nunca iniciaron sesión](Evidencias/20-tsd37-cuentas-sospechosas.png) | ![22/11 22:21](Evidencias/21-tsd37-evento-4720.png) | ![Grupos registrados en la descripción](Evidencias/22-tsd37-deshabilitadas.png) |

**TSD-38:** el aviso de vencimiento era por la contraseña temporal del TSD-1, que nunca se cambió. **TSD-39:** carpeta nueva para toda la empresa, con AGDLP.

| Contraseña temporal sin cambiar | Capacitaciones: RRHH modifica, el resto lee |
|---|---|
| ![Vencimiento "1600"](Evidencias/23-tsd38-contrasena-temporal.png) | ![ACL de Capacitaciones](Evidencias/24-tsd39-capacitaciones-agdlp.png) |

## Día 9 — Ingeniería social por teléfono

![Cola del día 9](Evidencias/25-dia9-cola-carga.png)

**TSD-42 (P1):** alguien que se hizo pasar por Soporte le pidió un código a Paula por teléfono. Ella cortó. No hubo ningún intento de uso de su cuenta, así que no hizo falta reset. Se escaló como parte de la misma campaña de phishing.

![Sin eventos de pbenitez](Evidencias/26-tsd42-sin-actividad.png)

**TSD-40:** disco lleno. El archivo de 3 GB tenía como propietario a `Administradores`, así que no lo había creado el usuario. Se borró recién con la confirmación de TI de que tenía copia.

| Archivo de 3 GB | Propietario |
|---|---|
| ![respaldo_viejo.bak](Evidencias/27-tsd40-archivo-3gb.png) | ![BUILTIN\Administradores](Evidencias/28-tsd40-propietario.png) |

**TSD-41:** artículo de base de conocimiento sobre phishing y vishing, con los casos reales de las dos semanas. **TSD-43:** alta de una pasante con vencimiento automático al terminar la pasantía.

| Artículo publicado | Alta con vencimiento |
|---|---|
| ![Phishing y vishing](Evidencias/29-tsd41-kb-phishing.png) | ![mquiroga, vence el 01/04/2027 00:00](Evidencias/30-tsd43-alta-mquiroga.png) |

## Día 10 — Todo un equipo sin acceso

**TSD-44:** nadie de Ventas puede entrar a su carpeta en pleno cierre de mes. Los usuarios estaban bien en `GG_Ventas`: lo que faltaba era el vínculo entre el grupo global y el de dominio local. Lo quitó `adm.bfernandez`, sin ticket: **cuarto caso**.

| `DL_Ventas_RW` vacío | Quién lo quitó (4733) | Restaurado |
|---|---|---|
| ![Sin miembros](Evidencias/31-tsd44-dl-ventas-vacio.png) | ![adm.bfernandez](Evidencias/32-tsd44-evento-4733.png) | ![GG_Ventas](Evidencias/33-tsd44-restaurado.png) |

**TSD-45:** relevamiento para IAM de qué carpetas tienen grupo de lectura.

![Grupos de dominio local](Evidencias/34-tsd45-grupos-dl.png)

## 🔎 El patrón de la semana

| Ticket | Cambio sin ticket hecho con `adm.bfernandez` | Evento |
|---|---|---|
| TSD-3 (semana 1) | Quitó a `cfernandez` de `GG_Finanzas` | 4729 |
| TSD-32 | Eliminó a `jtorres` | 4726 |
| TSD-36 | Le puso vencimiento a `fsilva` | 4738 |
| TSD-44 | Quitó `GG_Ventas` de `DL_Ventas_RW` | 4733 |

Cada caso por separado parecía un error aislado. Juntos muestran el problema real: una cuenta administrativa **compartida** no permite saber quién hizo cada cambio. La mejora propuesta es pasar a cuentas administrativas nominales y exigir un ticket para todo cambio en AD.
