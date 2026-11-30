# 🧪 Preparación del laboratorio: semana 2

Antes de cargar los tickets de cada día se corrió la preparación de ese día. La ejecuta "el mundo", no el agente de Help Desk, que trabaja los tickets sin usar esa información.

| Día | Dónde | Preparación |
|---|---|---|
| 6 | WIN10 (PowerShell normal, cualquier sesión) | `1..2 \| ForEach-Object { net use \\DC01\IPC$ /user:TECHSOLUTIONS\Roxfernandez ClaveVieja2026x 2>$null }` (Roxana intenta entrar con su usuario viejo) |
| 7 | DC01 | `(Get-ADOptionalFeature 'Recycle Bin Feature').EnabledScopes.Count` → tiene que dar 1 o más. Después: `Remove-ADUser jtorres -Confirm:$false` |
| 8 | DC01 | `Set-ADAccountExpiration fsilva -DateTime (Get-Date).AddHours(-1)` |
| 9 | WIN10 (PowerShell **como administrador**) | Ver espacio libre: `Get-PSDrive C`. Si sobran más de 5 GB: `fsutil file createnew C:\Users\Public\Documents\respaldo_viejo.bak 3221225472` |
| 10 | DC01 | Ver primero: `Get-ADGroupMember DL_Ventas_RW \| Select Name`. Después: `Remove-ADGroupMember DL_Ventas_RW -Members GG_Ventas -Confirm:$false` |

> En la simulación, los cambios de la preparación que se hicieron con `adm.bfernandez` (borrado de `jtorres`, vencimiento de `fsilva` y quita de `GG_Ventas`) se trataron como **cambios sin ticket** hechos con una cuenta administrativa compartida. Así apareció el patrón que se escaló al SOC.

## Texto original de los tickets

### 📅 Día 6 — Lunes

**T26 · Sofía Álvarez (SOC)** · Portal
> **Asunto:** Rehabilitación de cuentas tras el incidente
> Cerramos la investigación del incidente de la semana pasada. Pueden rehabilitar `ptorres`, `dvera` y `cfernandez`, con contraseña nueva entregada **en persona** y cambio obligatorio al iniciar sesión. Antes de rehabilitar `ptorres`, revisen si corresponde que siga en `SG_Delegados_Helpdesk` y avísennos.

**T27 · Tomás Rivas** · Portal
> **Asunto:** No puedo guardar en la carpeta de RRHH
> Hola, es mi primer día. Puedo abrir los archivos de la carpeta de RRHH pero cuando quiero guardar un cambio me dice que no tengo permiso. ¿Me lo pueden arreglar?

**T28 · Ana Gómez** · Portal
> **Asunto:** Archivo que quedó en Finanzas
> Hoy empecé en RRHH y ya no puedo entrar a la carpeta de Finanzas. Dejé ahí una planilla mía con datos que necesito para liquidar sueldos. ¿Me pueden devolver el acceso a Finanzas por unos días?

**T29 · Roxana Fernandez** · Por teléfono, a través de su asistente
> **Asunto:** No puedo iniciar sesión
> (Llamada) "Roxana no puede entrar a la computadora desde esta mañana, dice que el usuario o la contraseña son incorrectos. La contraseña es la de siempre."

**T30 · Braian Fernandez (interno)** · Mejora de la semana 1
> **Asunto:** Corrección de datos en el directorio
> Corregir los errores detectados en el reporte de cuentas inactivas (TSD-13): `cmedina` tiene departamento "Venta" y `nsosa` tiene el puesto "Sales Represantive".

---

### 📅 Día 7 — Martes

**T31 · Juan Torres** · Por teléfono
> **Asunto:** Mi usuario no existe
> (Llamada) "Cuando pongo mi usuario me dice que no existe. Ayer funcionaba perfecto. Tengo una reunión con un cliente en una hora y necesito la presentación que está en la carpeta de Ventas."

**T32 · Mariana Díaz** · Portal
> **Asunto:** Otro mail raro
> Me llegó un mail de "Soporte IT TechSolutions" diciendo que mi contraseña vence hoy y que la actualice en un link. No hice clic. Se los reenvío por si sirve.

**T33 · Giovanni Lo Celso** · Portal
> **Asunto:** Instalar 7-Zip en el equipo de Pedro Castillo
> El proveedor de Pedro solo puede enviar en .rar. Aprobé 7-Zip como software estándar. Instalalo en su equipo (WIN10) usando la cuenta de administrador local administrada.

**T34 · Camila Ortiz** · Portal
> **Asunto:** ¿Puedo usar mi pendrive?
> Hola! Quiero pasar unos diseños desde mi casa en un pendrive. ¿Está permitido conectarlo a la compu del trabajo?

---

### 📅 Día 8 — Miércoles

**T35 · Fernando Silva** · Por teléfono
> **Asunto:** Cuenta vencida
> (Llamada) "Me aparece un mensaje que dice que mi cuenta expiró. Soy el gerente de Ventas, no me voy a ningún lado. Necesito entrar ya."

**T36 · Sebastián Morales** · Portal
> **Asunto:** Deshabilitar cuentas de ex empleados
> De la revisión de cuentas inactivas, `hvillalba` y `ygodoy` son personas que ya no trabajan acá y RRHH nunca pidió la baja. Por favor deshabilitalas hoy.

**T37 · Luciana Silva** · Portal
> **Asunto:** Me avisa que vence la contraseña
> Me aparece un aviso de que mi contraseña vence en pocos días. ¿Qué tengo que hacer?

**T38 · Gabriela Herrera** · Portal
> **Asunto:** Carpeta nueva para capacitaciones
> Necesitamos una carpeta compartida "Capacitaciones" donde RRHH pueda subir material y **toda la empresa** pueda leerlo (sin modificar). La apruebo como responsable de RRHH.

---

### 📅 Día 9 — Jueves

**T39 · Federico Acosta** · Portal
> **Asunto:** Disco lleno
> Me dice que me estoy quedando sin espacio en el disco C y no puedo guardar nada. No descargué nada grande.

**T40 · Giovanni Lo Celso (interno)** · Interno
> **Asunto:** Campaña anti-phishing
> Por pedido del SOC: armá un artículo en la base de conocimiento sobre cómo reconocer y reportar un correo de phishing, usando los casos reales de estas semanas. Y un comunicado corto para mandar a toda la empresa.

**T41 · Paula Benítez** · Por teléfono
> **Asunto:** Me llamaron de "soporte"
> (Llamada) "Recién me llamó alguien diciendo que era de la mesa de ayuda, que estaban revisando lo del mail de la semana pasada, y me pidió que le leyera un código que me iba a llegar. Le corté porque me pareció raro. ¿Eran ustedes?"

**T42 · Julieta Castro** · Portal
> **Asunto:** Alta de pasante
> El lunes ingresa **Martina Quiroga** como pasante de Marketing (Community Manager Trainee), reporta a mí. La pasantía termina el **31/03/2027**. Necesita usuario y acceso a la carpeta de Marketing. RRHH ya está al tanto.

---

### 📅 Día 10 — Viernes

**T43 · Fernando Silva** · Por teléfono, **urgente**
> **Asunto:** Nadie de Ventas puede entrar a la carpeta
> (Llamada) "Ninguno de mi equipo puede abrir la carpeta de Ventas. A todos les sale acceso denegado. Hoy cerramos el mes y tenemos que cargar los pedidos."

**T44 · Lucía Cabrera (IAM)** · Portal
> **Asunto:** Propuesta de grupos de solo lectura
> Vi en el informe de la semana pasada la propuesta de grupos de lectura por departamento. ¿Me pasás qué carpetas tienen hoy grupo `_R` y cuáles no, así lo evaluamos?

**T45 · Giovanni Lo Celso** · Interno
> **Asunto:** Informe semanal (semana 2)
> Mandame el resumen de la semana con las métricas y la comparación con la semana 1.
