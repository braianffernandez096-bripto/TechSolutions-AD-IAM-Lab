# 🎫 Tickets de la semana 2

SLA en formato *tiempo restante* al cerrar el reloj (negativo = incumplido). "—" = Jira no registró ese SLA; "n/a" = ticket interno, fuera del SLA de primera respuesta. Las respuestas de otras áreas (SOC, IAM, gerentes, usuarios) son simuladas; los comandos y la evidencia son del laboratorio real.

Los tickets que se resuelven en Active Directory también se aplicaron manualmente desde la interfaz gráfica: ver [`procedimientos-aduc`](../procedimientos-aduc/).

## Día 6

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-27 | Sofía Álvarez (SOC) | Solicitud · High | **-0:16** / 1:13 | **Hecho.** `cfernandez`, `dvera` y `ptorres` rehabilitadas con contraseña nueva entregada en persona y cambio obligatorio. `ptorres` mantiene `SG_Delegados_Helpdesk` con aprobación del IT Manager, contraseña de 16+ caracteres y monitoreo del SOC por 2 semanas. MFA propuesto como mejora |
| TSD-28 | Tomás Rivas | Incidente · Medium | — / 3:10 | **Hecho.** Funciona según lo configurado: `trivas` en `DL_RRHH_R` (lectura) por pedido de su jefa durante la capacitación (TSD-23). No se modifican permisos |
| TSD-29 | Ana Gómez | Solicitud · Medium | 0:25 / 3:14 | **Hecho.** No se devuelve el acceso a Finanzas (cambio de área del TSD-19). Con la autorización del dueño del recurso y de la jefa de RRHH, se **copió** la planilla a la carpeta de RRHH |
| TSD-30 | Roxana Fernandez (por su asistente) | Incidente · High | 0:26 / 1:22 | **Hecho.** 2 eventos 4625 con `0xc0000064` (usuario inexistente): usaba el nombre anterior al cambio del TSD-6. No se dio información a la asistente; se contactó a la titular, que entró con `rfernandez` |
| TSD-31 | Help Desk (interno) | Solicitud · Low | n/a / 7:09 | **Hecho.** Corrección de datos detectada en el TSD-13: departamento de `cmedina` y puesto de `nsosa` |

## Día 7

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-32 | Juan Torres | Incidente · High | 0:15 / 1:45 | **Hecho.** `jtorres` **eliminada** por `adm.bfernandez` sin ticket (4726). Confirmado con su jefe y con RRHH que no había baja; identidad verificada por devolución de llamada. Restaurada desde la Papelera de AD con el mismo SID y grupos |
| TSD-33 | Mariana Díaz | Incidente · Medium | 0:41 / 3:41 | **Hecho.** Phishing desde un dominio nuevo (`techsolutions-it.net`), sin clic. El SOC lo bloqueó en el correo y el proxy: llegó a 6 personas, ningún acceso al enlace |
| TSD-34 | Giovanni Lo Celso | Solicitud · Medium | 1:55 / 3:25 | **Hecho.** Con la cuenta de administrador local de LAPS: 7-Zip **ya estaba instalado** (versión oficial 26.00 de la imagen base). Contraseña de LAPS rotada después de usarla |
| TSD-35 | Camila Ortiz | Solicitud · Low | — / 7:12 | **Hecho.** Se desaconseja el pendrive personal (riesgo de malware); alternativa: correo corporativo. No existe una GPO de medios extraíbles: propuesta a Seguridad |

## Día 8

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-36 | Fernando Silva | Incidente · High | 0:19 / 1:48 | **Hecho.** Vencimiento cargado por `adm.bfernandez` sin ticket (4738). RRHH confirma que es empleado permanente; vencimiento quitado. Tercer cambio sin ticket de esa cuenta: escalado al IT Manager y al SOC |
| TSD-37 | Sebastián Morales | Solicitud · Medium | 0:45 / 3:45 | **Hecho.** `hvillalba` e `ygodoy` **no eran ex empleados**: sin registro en RRHH, creadas el 22/11 a las 22:21 por la cuenta integrada `Administrador` (4720), nunca usadas, con acceso a Finanzas y Ventas. Deshabilitadas, sin grupos, conservadas como evidencia y escaladas al SOC |
| TSD-38 | Luciana Silva | Solicitud · Low | 1:45 / 7:43 | **Hecho.** Seguía con la contraseña temporal del TSD-1 (`pwdLastSet` vacío, vencimiento "1600"). Se le indicó cambiarla y se compartió el artículo de la base de conocimiento |
| TSD-39 | Gabriela Herrera | Solicitud · Medium | 0:45 / 3:37 | **Hecho.** Carpeta `Capacitaciones` con AGDLP: `GG_RRHH` → `DL_Capacitaciones_RW` (Modificar); `Usuarios del dominio` → `DL_Capacitaciones_R` (lectura). Herencia deshabilitada, aprobada por la dueña del contenido y el IT Manager |

## Día 9

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-40 | Federico Acosta | Incidente · Medium | 0:01 / 2:43 | **Hecho.** Archivo `.bak` de 3 GB en `C:\Users\Public\Documents`, propietario `Administradores`: no lo creó el usuario. TI confirmó que era un respaldo ya copiado al servidor y autorizó borrarlo |
| TSD-41 | Giovanni Lo Celso (interno) | Solicitud · Low | n/a / 6:33 | **Hecho.** [Artículo anti-phishing y vishing](../base-de-conocimiento/phishing-y-vishing.md) publicado y comunicado enviado a toda la empresa. Cierra la campaña de TSD-11, 33 y 42 |
| TSD-42 | Paula Benítez | Incidente · Highest | **-0:42** / 0:01 | **Hecho.** Vishing: le pidieron un código por teléfono y cortó. Sin eventos 4624/4625/4723/4724/4740 de su cuenta: no hace falta reset. Escalado al SOC como parte de la misma campaña |
| TSD-43 | Julieta Castro | Solicitud · Medium | 0:08 / 2:46 | **Hecho.** Alta de `mquiroga` con aprobación de RRHH y de la jefa: OU de Marketing, solo `GG_Marketing`, vencimiento automático al terminar la pasantía (31/03/2027) y contraseña entregada en persona. El puesto quedó como "Pasante de Marketing" en lugar de "Community Manager Trainee"; se corrigió al rehacerlo en ADUC |

## Día 10

| Clave | Solicitante | Tipo · Prioridad | SLA 1.ª resp. / resol. | Resolución |
|---|---|---|---|---|
| TSD-44 | Fernando Silva | Incidente · High | n/a\* / 1:51 | **Hecho.** `adm.bfernandez` quitó `GG_Ventas` de `DL_Ventas_RW` sin ticket (4733). El IT Manager confirmó que no había cambio aprobado; se restauró. Cuarto cambio sin ticket de la cuenta compartida: el SOC abrió una investigación |
| TSD-45 | Lucía Cabrera (IAM) | Solicitud · Low | 1:46 / 7:44 | **Hecho.** Relevamiento de grupos de lectura: Capacitaciones, Dirección, Finanzas y RRHH tienen `_R`; Ciberseguridad, IT, Marketing, Operaciones y Ventas no. Candidatos: Ventas y Marketing. Decisión de IAM |
| TSD-46 | Giovanni Lo Celso (interno) | Solicitud · Medium | n/a / — | [Informe semanal](informe-semanal.md) |

\* Se cargó por error con la etiqueta `interno` y prioridad High (era un P1 de cliente). El acuse salió a los 2 minutos.

## Lecciones que dejó cada error

| Error | Ticket | Qué se cambió |
|---|---|---|
| Acuse olvidado en un lote de 5 tickets | TSD-27 | Al hacer el triaje, acuse a **todos** los tickets del lote antes de trabajar el primero |
| Acuse enviado como nota interna | TSD-42 | El acuse se manda con *Responder al cliente*; una nota interna no detiene el SLA |
| Etiqueta y prioridad mal cargadas | TSD-44 | Revisar tipo, prioridad y etiquetas al crear, sobre todo en un P1 |
| Proponer una instalación sin verificar | TSD-34 | Revisar el software instalado antes de instalar |
| Dato distinto del pedido | TSD-43 | Copiar los datos textuales del ticket (puesto, fechas, nombres) |
| Números de ticket mal citados en una respuesta | TSD-45 | Verificar las referencias antes de enviar. Corregido con un comentario: los `_R` surgieron de TSD-10, 18 y 23, y el acceso rechazado a Ciberseguridad es el TSD-22 |
