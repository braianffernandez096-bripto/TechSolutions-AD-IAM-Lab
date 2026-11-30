# 📊 Informe semanal — Mesa de Ayuda L1 · Semana 2

**Para:** Giovanni Lo Celso (IT Manager) · **De:** Braian Fernandez (Help Desk L1) · **Período:** días 6 a 10 (TSD-27 a TSD-46)
**Fuente:** exportación de Jira Service Management (`project = TSD AND labels in (dia-06 … dia-10)`)

---

## 1. Resumen ejecutivo

- **20 tickets** gestionados: 19 resueltos y 1 en curso (este informe).
- **SLA de resolución: 100 % cumplido** (19 de 19 resueltos dentro del objetivo).
- **SLA de primera respuesta: 86 % cumplido** (12 de 14 medidos). Mejora de **16 puntos** frente a la semana 1 (70 %).
- **Hallazgo principal:** la cuenta administrativa compartida `adm.bfernandez` hizo **4 cambios en AD sin ticket** que dejaron usuarios o equipos sin trabajar (TSD-3, TSD-32, TSD-36, TSD-44). Escalado al SOC.
- **Otros temas de seguridad:** 2 cuentas creadas fuera de proceso con la cuenta integrada `Administrador` (TSD-37) y la campaña de phishing que pasó a un dominio nuevo y al teléfono (TSD-33, TSD-42). Ninguna cuenta comprometida esta semana.

## 2. Volumen

| Día | Tickets | Claves |
|---|---|---|
| Día 6 | 5 | TSD-27 a TSD-31 |
| Día 7 | 4 | TSD-32 a TSD-35 |
| Día 8 | 4 | TSD-36 a TSD-39 |
| Día 9 | 4 | TSD-40 a TSD-43 |
| Día 10 | 3 | TSD-44 a TSD-46 |
| **Total** | **20** | |

| Por tipo | Cantidad | | Por prioridad | Cantidad |
|---|---|---|---|---|
| Incidentes | 8 | | Highest (P1) | 1 |
| Solicitudes de servicio | 12 | | High (P2) | 5 |
| | | | Medium (P3) | 9 |
| | | | Low (P4) | 5 |

**Resoluciones:** 19 *Hecho* · 1 en curso (TSD-46, este informe). Sin rechazos: los pedidos que no correspondía cumplir tal como venían se resolvieron con una alternativa (TSD-29: se copió el archivo en lugar de devolver el acceso; TSD-35: correo corporativo en lugar de pendrive).

## 3. Cumplimiento de SLA

| SLA | Objetivo (P1 / P2 / P3 / P4) | Cumplidos | Incumplidos | % | Semana 1 |
|---|---|---|---|---|---|
| Primera respuesta | 15 min / 30 min / 1 h / 2 h | 12 | 2 | **86 %** | 70 % |
| Resolución | 1 h / 2 h / 4 h / 8 h | 19 | 0 | **100 %** | 100 % |

**Incumplimientos de primera respuesta y causa**

| Ticket | Prioridad | Excedido | Causa |
|---|---|---|---|
| TSD-27 | High | 16 min | Lote de 5 tickets del día 6: se mandó el acuse a TSD-28, TSD-29 y TSD-30, pero no a TSD-27. La primera respuesta pública salió junto con la resolución |
| TSD-42 | Highest | 42 min | El acuse de las 18:59 no detuvo el reloj de Jira (no salió como respuesta al cliente). La respuesta pública llegó a las 19:42, después de pausar el ticket para triar alertas reales de Wazuh |

*No se miden los tickets internos (TSD-31, 41, 46). En TSD-28 y TSD-35 Jira no registró el SLA de primera respuesta, igual que en 4 tickets de la semana 1.*

**Corrección de datos:** el TSD-44 (Ventas sin acceso) quedó cargado con la etiqueta `interno` y prioridad *High*. Era un incidente de cliente que afectaba a todo un equipo en el cierre de mes, o sea **Highest (P1)**. Por la etiqueta, Jira no midió su primera respuesta; el acuse salió a los **2 minutos**, así que habría cumplido igual.

**Patrón:** la mejora de la semana 1 (mandar el acuse en el triaje) funcionó: de 6 incumplimientos se bajó a 2. Los 2 que quedan se deben a acuses que no se mandaron, o que se mandaron por el canal equivocado, cuando la atención se fue a otra tarea urgente.

## 4. Escalamientos y aprobaciones

| Destino | Tickets | Motivo |
|---|---|---|
| SOC (Sofía Álvarez) | TSD-27, 33, 36, 37, 42, 44 | Rehabilitación post-incidente, phishing y vishing, cuentas fuera de proceso, cambios sin ticket |
| IT Manager | TSD-27, 32, 36, 39, 40, 44 | `SG_Delegados_Helpdesk`, uso de `adm.bfernandez`, recurso para toda la empresa, borrado de archivo |
| IAM (Lucía Cabrera) | TSD-39, 45 | Carpeta Capacitaciones (AGDLP) y relevamiento de grupos `_R` |
| RRHH | TSD-32, 36, 43 | Confirmar que no había bajas (Juan, Fernando) y el alta de la pasante |
| Dueños de recursos | TSD-29, 39, 43 | Copia de la planilla (Diego y Gabriela), Capacitaciones (Gabriela), accesos de la pasante (Julieta) |

## 5. Hallazgos de seguridad

| Ticket | Hallazgo | Estado |
|---|---|---|
| TSD-3, 32, 36, 44 | `adm.bfernandez` (cuenta compartida): cambio de grupo de `cfernandez`, borrado de `jtorres`, vencimiento de `fsilva` y quita de `GG_Ventas` de `DL_Ventas_RW`. Ninguno con ticket | SOC investiga |
| TSD-37 | `hvillalba` y `ygodoy`: creadas el 22/11 a las 22:21 con la cuenta integrada `Administrador`, sin registro en RRHH, con acceso a Finanzas y Ventas | Deshabilitadas y conservadas como evidencia; SOC investiga |
| TSD-33, 42 | Campaña de phishing desde `techsolutions-it.net` (6 destinatarios, ningún clic) y llamada de vishing pidiendo un código (no se entregó) | Cerrado: bloqueo del dominio, KB y comunicado (TSD-41) |
| TSD-35 | No existe una GPO que controle los medios extraíbles | Mejora propuesta |
| Triaje Wazuh | 7 alertas reales de "movimiento lateral" en Telegram: todas benignas (Defender, arranque de WIN10, UAC, autenticación propia del DC). El administrador local `Brian` de WIN10 no está gestionado por LAPS | Documentado en `13-Wazuh-SIEM` |

## 6. Cambios realizados en el dominio

- **Rehabilitadas:** `cfernandez`, `dvera` y `ptorres`, con contraseña nueva en persona y cambio obligatorio (`ptorres` mantiene `SG_Delegados_Helpdesk` con aprobación del IT Manager).
- **Restaurada desde la Papelera de AD:** `jtorres` (mismo SID, OU y grupos).
- **Vencimiento quitado:** `fsilva`.
- **Deshabilitadas y movidas a `13_Disabled_Users`:** `hvillalba`, `ygodoy`.
- **Altas:** `mquiroga` (pasante de Marketing, vence el 31/03/2027, solo `GG_Marketing`).
- **Datos corregidos:** departamento de `cmedina` y puesto de `nsosa`.
- **Recurso nuevo:** `\\DC01\Compartidos\Capacitaciones` con `DL_Capacitaciones_RW` (RRHH) y `DL_Capacitaciones_R` (toda la empresa).
- **Membresía restaurada:** `GG_Ventas` → `DL_Ventas_RW`.
- **Equipos:** contraseña LAPS de `DESKTOP-AL0N7GD` rotada después de usarla; 3 GB liberados en el disco C.
- **Base de conocimiento:** publicado "Cómo reconocer y reportar correos y llamadas falsas (phishing y vishing)".

## 7. Mejoras propuestas

1. **Cuentas administrativas nominales.** Reemplazar `adm.bfernandez` y cualquier cuenta compartida por una cuenta administrativa por técnico, y exigir un ticket para todo cambio en AD. Es la causa de 4 incidentes en dos semanas.
2. **Alertas de cambios críticos en AD.** Sumar en Wazuh alertas para los eventos 4720 (alta), 4726 (borrado), 4733 (quita de grupos) y 4738 (cambio de cuenta) fuera del horario laboral o hechos por cuentas compartidas.
3. **Restringir la cuenta integrada `Administrador`** (sin inicio de sesión interactivo) y revisar si hay otras cuentas del lote del 22/11.
4. **MFA** para cuentas con privilegios delegados (pedido del IT Manager en TSD-27).
5. **GPO de medios extraíbles** y **alerta de poco espacio en disco**.
6. **Administrador local `Brian` fuera de LAPS:** deshabilitarlo o gestionarlo con LAPS.
7. **Avisos de cambio de usuario con confirmación de lectura** (TSD-30: Roxana no había leído el aviso).
8. **Reporte semanal de cuentas con la contraseña temporal sin cambiar** (TSD-38).
9. **Verificar el software instalado antes de una instalación** (TSD-34: 7-Zip ya estaba).
10. **Grupos `_R` para Ventas y Marketing**, en evaluación por IAM (TSD-45).
11. **Jira:** mandar el acuse siempre con *Responder al cliente*, revisar la etiqueta y la prioridad al cargar (TSD-44) y averiguar por qué algunos tickets no registran el SLA de primera respuesta.
12. **Integración de Telegram:** el mapeo MITRE del mensaje no coincide con la regla de Wazuh (mostró T1021.002 para alertas de Defender) y genera falsas alarmas de movimiento lateral.

**Pendiente de la semana 1:** recordatorios de vencimiento del 30/12 (`trivas`) y el 31/12 (`dsoule`).

## 8. Lo que funcionó bien

- **Acuse en el triaje:** 12 de 14 primeras respuestas a tiempo (6 incumplimientos la semana pasada, 2 esta).
- **Investigar antes de corregir:** en TSD-32, 36 y 44 se buscó quién hizo el cambio y cuándo (eventos 4726, 4738 y 4733) antes de restaurar. Así apareció el patrón de `adm.bfernandez`.
- **Verificación de identidad y de terceros:** ningún dato se dio a terceros (TSD-30) y se confirmó con RRHH o con el jefe antes de restaurar cuentas (TSD-32, 36).
- **Desconfiar del pedido:** TSD-37 pedía dar de baja "ex empleados", pero RRHH no los tenía registrados. Al revisar el origen, el pedido terminó siendo un hallazgo de seguridad.
- **Mínimo privilegio:** la pasante recibió solo su grupo y una cuenta con vencimiento automático; a Ana se le copió un archivo en lugar de devolverle el acceso a Finanzas.
