# 📊 Informe semanal — Mesa de Ayuda L1 · Semana 3

**Para:** Giovanni Lo Celso (IT Manager) · **De:** Braian Fernandez (Help Desk L1) · **Período:** días 11 a 15 (TSD-47 a TSD-65)
**Fuente:** exportación de Jira Service Management (`project = TSD AND labels in (dia-11 … dia-15)`)

---

## 1. Resumen ejecutivo

- **19 tickets**: 18 resueltos y 1 en curso (este informe).
- **SLA de resolución: 100 %** (18 de 18).
- **SLA de primera respuesta: 94 %** (15 de 16 medidos). Tercera semana de mejora: 70 % → 86 % → 94 %.
- **Campaña de ingeniería social contra Ventas el día 12:** tres intentos en un día. **Uno funcionó** (phishing de "DocuSign", TSD-51), contenido en minutos; **dos se frenaron** por verificación (AnyDesk, TSD-52; suplantación para un reset, TSD-54).
- **Quinto cambio en AD sin ticket con `adm.bfernandez`** (TSD-56: se rompió la relación de confianza de un equipo). El SOC pide cuentas administrativas nominales esta semana.
- **Tres pedidos de acceso rechazados con alternativa** (TSD-54, 59, 62): el mínimo privilegio aplicado al día a día.

## 2. Volumen

| Día | Tickets | Claves |
|---|---|---|
| Día 11 | 4 | TSD-47 a TSD-50 |
| Día 12 | 4 | TSD-51 a TSD-54 |
| Día 13 | 4 | TSD-55 a TSD-58 |
| Día 14 | 4 | TSD-59 a TSD-62 |
| Día 15 | 3 | TSD-63 a TSD-65 |
| **Total** | **19** | |

| Por tipo | Cantidad | | Por prioridad | Cantidad |
|---|---|---|---|---|
| Incidentes | 4 | | Highest (P1) | 1 |
| Solicitudes de servicio | 15 | | High (P2) | 4 |
| | | | Medium (P3) | 13 |
| | | | Low (P4) | 1 |

**Resoluciones:** 15 *Hecho*, **3 *Rechazado*** (TSD-54 reset fraudulento, TSD-59 acceso a Dirección, TSD-62 Admins. del dominio) y 1 en curso. TSD-52 (AnyDesk) quedó como *Hecho*: el pedido de instalación no se cumplió y la respuesta explica que era un intento de engaño.

## 3. Cumplimiento de SLA

| SLA | Cumplidos | Incumplidos | % | Semana 2 | Semana 1 |
|---|---|---|---|---|---|
| Primera respuesta | 15 | 1 | **94 %** | 86 % | 70 % |
| Resolución | 18 | 0 | **100 %** | 100 % | 100 % |

**El incumplimiento:** TSD-48 (Julia, High, 30 min), excedido por **9 minutos**. El acuse salió 39 minutos después de crear el ticket, después de la carga de los cuatro tickets del día, y además estaba **dirigido a otra persona** ("Hola Sofía"). Lección: el acuse se manda durante el triaje, ticket por ticket, y se revisa el nombre antes de enviar.

*No se miden los internos (TSD-50, 58, 65).*

**Corrección de datos:** TSD-64 (baja inmediata con acceso a toda la cartera de clientes) quedó en *Medium*; por el riesgo, correspondía *High*. Se resolvió en 9 minutos, así que no tuvo impacto.

## 4. La campaña del día 12

| Ticket | Vector | Qué pasó | Qué lo resolvió |
|---|---|---|---|
| TSD-51 | Correo (falso DocuSign) | ❌ Romina ingresó sus credenciales. 4624 NTLM desde **192.168.64.128** y enumeración automática de todos los recursos en el mismo segundo | Reset a los pocos minutos del aviso. El SOC bloqueó la IP, que es la del equipo no autorizado de la semana 1 |
| TSD-52 | WhatsApp (falso proveedor del CRM) | ✅ Esteban preguntó antes de instalar AnyDesk | Verificación con el proveedor por el número del contrato |
| TSD-54 | Teléfono (suplantación de Celeste) | ✅ Pidieron un reset en nombre de otra persona | El relato no coincidía con el AD (`PasswordLastSet` vacío) + devolución de llamada al número del legajo |

**Lectura:** las dos defensas que funcionaron fueron **procedimientos de Help Desk** (verificar por un canal propio). La que falló dependía del usuario. El SOC trata los tres casos, junto con TSD-11, 33 y 42, como una sola campaña de ingeniería social.

## 5. Escalamientos y aprobaciones

| Destino | Tickets | Motivo |
|---|---|---|
| SOC (Sofía Álvarez) | TSD-48, 51, 52, 54, 56, 58 | Contraseña en un script, credenciales comprometidas, ingeniería social, quinto cambio sin ticket, higiene de cuentas |
| Security Manager (Sebastián Morales) | TSD-62 | Rechazo de Admins. del dominio |
| IAM (Lucía Cabrera) | TSD-49 | Implementación de `DL_Ventas_R` |
| RRHH | TSD-47, 54, 55, 63, 64 | Cambio de apellido, teléfono de verificación, licencia, altas y baja |
| Dueños de recursos | TSD-53, 57, 59, 60 | Revisión de Finanzas, adelanto de permisos, Dirección, revocación |

## 6. Hallazgos de seguridad

| Ticket | Hallazgo | Estado |
|---|---|---|
| TSD-48 | Script en el **Inicio común** de WIN10 con la contraseña anterior de una usuaria en **texto plano**, creado con permisos de administrador. Bloqueaba la cuenta en cada inicio de sesión | Eliminado, hash registrado; el SOC busca archivos similares |
| TSD-51 | Acceso con credenciales robadas desde 192.168.64.128. **Sin auditoría 5145** no se sabe si se leyeron archivos | IP bloqueada; auditoría propuesta |
| TSD-56 | **Quinto cambio sin ticket con `adm.bfernandez`** (después de TSD-3, 32, 36 y 44): reset de la cuenta del equipo WIN10 | En la investigación del SOC |
| TSD-58 | `svc_sql` (con SPN), `svc_backup` y `Administrador` con "La contraseña nunca expira" | Reportado al SOC |
| TSD-53 / 49 | `CREATOR OWNER` con Control total en las carpetas de Finanzas y Ventas | Informado a IAM |
| TSD-54 | El AD no tiene teléfonos cargados: la verificación depende de pedirle el dato a RRHH | Mejora propuesta |

## 7. Cambios realizados en el dominio

- **Grupos:** nuevo `DL_Ventas_R` (`GG_Marketing` → lectura sobre Ventas, 11 personas).
- **Accesos temporales cerrados antes de tiempo:** `trivas` pasa a `GG_RRHH` (se quita `DL_RRHH_R`); `dsoule` sale de `DL_Finanzas_R`.
- **Altas:** `vmoreno` y `mquintana` (Operaciones, jefa Mariana Rojas).
- **Baja inmediata:** `erossi` (contraseña aleatoria, deshabilitada, sin grupos, en `13_Disabled_Users`).
- **Licencia:** `lacosta` con vencimiento automático el 04/12/2026, **sin quitar accesos**.
- **Datos:** `gpereyra` → Gisela Pereyra Aguirre (sin cambiar usuario ni correo).
- **Contraseñas:** reset de `rvega` (contención); `jnavarro` desbloqueada.
- **Equipos:** canal seguro de DESKTOP-AL0N7GD reparado; contraseña de LAPS rotada.
- **Sin cambios por verificación previa:** las 28 OU ya estaban protegidas (TSD-50); `mquiroga` ya tenía el acceso pedido (TSD-61).

## 8. Mejoras propuestas

1. **Cuentas administrativas nominales, ya.** Cinco incidentes con `adm.bfernandez` en tres semanas. En el registro, el cambio indebido y su corrección figuran con la misma cuenta.
2. **MFA** para el acceso remoto y las cuentas con privilegios (TSD-51).
3. **Auditoría de acceso a archivos (5145)** en las carpetas compartidas, para saber qué se leyó en un incidente.
4. **Bloquear herramientas de acceso remoto no aprobadas** (AnyDesk, TeamViewer) con AppLocker o GPO (TSD-52).
5. **Procedimiento de verificación para resets remotos:** teléfono verificado en el AD o en una base de verificación y preguntas de seguridad (TSD-54).
6. **Unidades de red por GPO** y búsqueda de scripts con credenciales en todos los equipos (TSD-48).
7. **gMSA** para `svc_sql` y `svc_backup`; restringir el uso interactivo de `Administrador` (TSD-58).
8. **Todo acceso temporal se anota en la cuenta**, con el ticket y la fecha de fin (TSD-60: el de David no estaba registrado).
9. Revisar **`CREATOR OWNER`** en las carpetas de Finanzas y Ventas (TSD-49, 53).
10. Corregir el puesto de `gperalta` ("Gerente de Finanzas (CFO)") con RRHH (TSD-53).

## 9. Pendientes

| Fecha | Pendiente | Ticket |
|---|---|---|
| Lunes | Entregar en persona las contraseñas temporales de `vmoreno` y `mquintana` | TSD-63 |
| — | Traspaso de archivos personales de `erossi`, si el jefe lo pide | TSD-64 |
| 01/03/2027 | Reactivar `lacosta` (`Clear-ADAccountExpiration`) y confirmar con RRHH | TSD-55 |
| ~~30/12~~ | ~~Revisión de `trivas`~~: resuelto antes (TSD-57) | TSD-23 |
| ~~31/12~~ | ~~Fin del acceso de `dsoule`~~: revocado antes (TSD-60) | TSD-18 |

## 10. Lo que funcionó bien

- **Verificar por un canal propio** frenó dos de los tres ataques del día 12.
- **Contener primero en un P1:** en el TSD-51, el reset fue lo primero, y recién después se investigó.
- **Verificar antes de cambiar:** el TSD-50 (OU ya protegidas) y el TSD-61 (acceso ya existente) se cerraron sin tocar nada, con evidencia.
- **Buscar la causa, no solo el síntoma:** en el TSD-48, desbloquear habría servido hasta el día siguiente; encontrar el script lo resolvió y además destapó una contraseña en texto plano.
- **AGDLP rindiendo:** el acceso de Marketing a Ventas se creó una sola vez (TSD-49), y al pedido de Martina (TSD-61) no hubo que tocarle la cuenta.
