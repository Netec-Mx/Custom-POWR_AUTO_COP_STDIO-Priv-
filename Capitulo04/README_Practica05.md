# Práctica 5. Construir un flujo en Power Automate que verifique el cumplimiento de las condiciones necesarias para realizar un despliegue, utilizando una lista de SharePoint con los controles técnicos, responsables, evidencias y estados de cumplimiento.

## Metadatos

| Atributo | Detalle |
| :--- | :--- |
| **Duración** | **45 minutos** (preparación 5, listas 10, flujo 12, decisión y registro 10, pruebas 8). |
| **Complejidad** | Intermedia. |
| **Nivel Taxonómico de Bloom** | **Evaluar (nivel 5)**: determinar, con base en controles y evidencias, si un despliegue está preparado para pasar a revisión humana. |
| **Licencia Requerida** | Microsoft 365 con SharePoint Online, Outlook y Power Automate para conectores estándar. No requiere Copilot Studio, Approvals ni conectores Premium. |
| **Plataformas Principales** | SharePoint Online (Microsoft Lists) y Power Automate (SharePoint, Data Operations, Control y Office 365 Outlook estándar). |

---

## Descripción General

En el laboratorio 4 el equipo Atlas obtuvo la revisión documental del procedimiento de despliegue de la versión **2.4.0** del Portal Atlas para **staging**. Antes de que una persona revise si el cambio `CHG-ATLAS-024` puede avanzar, la PMO necesita comprobar que se cumplen las condiciones previas: respaldo de la versión `2.3.9`, evidencia de QA, pruebas de humo, plan de reversa y ventana confirmada, entre otras.

Construirás una lista de SharePoint con los **controles técnicos**, sus **responsables**, **evidencias** y **estados de cumplimiento**, y un flujo de Power Automate que evalúa esos controles, identifica los pendientes, determina si el despliegue está **preparado para pasar a revisión humana**, notifica a cada responsable cuando existe un incumplimiento y **registra el resultado** de cada evaluación. El flujo no aprueba ni ejecuta el despliegue: solo indica si está listo para que una persona lo revise.

---

## Objetivos de Aprendizaje

Al finalizar este laboratorio, serás capaz de:

- [ ] **Modelar controles de despliegue** en una lista de SharePoint con responsable, evidencia, obligatoriedad y estado de cumplimiento.
- [ ] **Identificar controles pendientes** con una regla explícita aplicada mediante **Filter array**.
- [ ] **Determinar la preparación del despliegue** para revisión humana sin confundirla con una aprobación ni con una ejecución.
- [ ] **Notificar y registrar**, enviando un aviso a cada responsable con incumplimientos y guardando el resultado de la evaluación en SharePoint.

---

## Prerrequisitos

### Conocimientos Previos

- Haber creado en los laboratorios 1 y 2 flujos con SharePoint, condiciones y contenido dinámico.
- Comprender la diferencia entre **cumplir los controles previos**, **aprobar un documento** (laboratorio 4) y **ejecutar un despliegue**.

### Requisitos de Acceso y Entorno

- Haber completado el laboratorio 4 y conservar `Procedimiento_Despliegue_Atlas_v2_4_0.docx` en `ProyectoAtlas/EnRevision`. Su revisión documental es la evidencia del primer control.
- Tener permiso para crear listas en el sitio SharePoint de práctica y para crear flujos estándar en Power Automate.
- Disponer de **dos cuentas reales del tenant** para asignar como responsables: la tuya y la del revisor del laboratorio 4 (u otra autorizada por el instructor). No usar direcciones inventadas: el flujo enviará correos reales.
- Tener habilitadas las conexiones **SharePoint** y **Office 365 Outlook**. No se requieren Approvals, HTTP, AI Builder ni licencias Premium.

> **Condición de inicio:** Si no dispones de una segunda cuenta, asigna todos los controles a tu propia cuenta y registra esta limitación en la comprobación final. No sustituyas la notificación por un mensaje escrito manualmente.

---

## Entorno de Laboratorio

### Especificaciones de Software y Servicios Cloud

| Herramienta / Servicio | Versión / Release | Enlace Oficial / Origen | Licencia / Permisos |
| :--- | :--- | :--- | :--- |
| SharePoint Online / Microsoft Lists | Cloud vigente; columnas Persona, Elección y Sí/No. | [Microsoft Lists](https://www.microsoft.com/microsoft-365/microsoft-lists) / [Conector SharePoint](https://learn.microsoft.com/en-us/connectors/sharepointonline/) | Crear listas y elementos en el sitio de práctica. |
| Power Automate | Flujo de nube instantáneo; `Get items`, `Filter array`, `Select`, `Condition`, `Apply to each`, `Create item`. | [Power Automate](https://make.powerautomate.com/) / [Data Operations](https://learn.microsoft.com/en-us/power-automate/data-operations) | Conectores estándar. |
| Office 365 Outlook | `Send an email (V2)` vigente. | [Conector Outlook](https://learn.microsoft.com/en-us/connectors/office365/) | Buzones reales de los responsables. |

**Datos constantes de este laboratorio**

| Parámetro / Campo | Valor / Configuración |
| :--- | :--- |
| Proyecto / cambio | `PRJ-ATLAS` / `CHG-ATLAS-024`. |
| Versión propuesta y anterior | `2.4.0` / `2.3.9`. |
| Lista de controles | `ControlesDespliegue`. |
| Lista de resultados | `EvaluacionesDespliegue`. |
| Flujo | `ATLAS_05_Verificacion_Despliegue`. |
| Regla de incumplimiento | Control **obligatorio** cuyo estado **no es** `Cumple` **o** que no tiene evidencia registrada. |
| Resultado positivo | `Preparado para revisión humana` (no autoriza ejecutar `PIPE-ATLAS-REL`). |

---

## Instrucciones Paso a Paso

### Paso 1: Comprobar el entorno y la evidencia del laboratorio 4 (5 min)

**Objetivo:** Confirmar que existen las conexiones, los permisos y la evidencia documental antes de crear las listas.

1. Abrir el sitio SharePoint de práctica y comprobar que el archivo `Procedimiento_Despliegue_Atlas_v2_4_0.docx` está en `ProyectoAtlas/EnRevision`. Anotar el resultado de su revisión documental (aprobado o rechazado) en el laboratorio 4.
2. Abrir [Power Automate](https://make.powerautomate.com/) con la misma cuenta, seleccionar el entorno de formación autorizado y comprobar en **Conexiones** que **SharePoint** y **Office 365 Outlook** están disponibles.
3. Confirmar con el instructor las dos cuentas reales que se usarán como responsables de los controles.

> **Nota técnica:** El resultado de este flujo es una **verificación de condiciones previas**. La revisión humana posterior y cualquier autorización operativa quedan fuera del flujo.

**Resultado esperado:** Evidencia del laboratorio 4 localizada, conexiones disponibles y responsables identificados.

**Comprobación:** El documento abre desde SharePoint y Power Automate muestra las dos conexiones sin errores.

---

### Paso 2: Crear las listas de controles y de resultados (10 min)

**Objetivo:** Preparar los datos que evaluará el flujo y el lugar donde quedará registrado cada resultado.

1. Seleccionar en SharePoint **Contenido del sitio > Nuevo > Lista > Lista en blanco** y crear la lista `ControlesDespliegue`.
2. Conservar la columna **Título** (`Title`) para el nombre del control y agregar las columnas siguientes, escribiendo los nombres **sin espacios**:

   | Columna | Tipo | Configuración |
   | :--- | :--- | :--- |
   | `CodigoControl` | Una línea de texto | Requerido. |
   | `Cambio` | Una línea de texto | Requerido. Valor `CHG-ATLAS-024`. |
   | `Responsable` | Persona o grupo | Solo personas; una persona. |
   | `Evidencia` | Una línea de texto | Nombre o ubicación de la evidencia; vacía si no existe. |
   | `EstadoCumplimiento` | Elección (una opción) | `Cumple`; `Pendiente`; `No cumple`; `No aplica`. |
   | `Obligatorio` | Sí/No | Valor predeterminado **Sí**. |

3. Seleccionar **Editar en vista de cuadrícula** e introducir los ocho controles. En todas las filas escribir `CHG-ATLAS-024` en `Cambio` y asignar en `Responsable` una de las dos cuentas reales (alternarlas):

   | Título | CodigoControl | Evidencia | EstadoCumplimiento | Obligatorio |
   | :--- | :--- | :--- | :--- | :--- |
   | Procedimiento documental revisado | CTL-01 | `ProyectoAtlas/EnRevision/Procedimiento_Despliegue_Atlas_v2_4_0.docx` | Cumple | Sí |
   | Evidencia de pruebas QA registrada | CTL-02 | `Reporte QA Atlas 2.4.0` | Cumple | Sí |
   | Respaldo de la versión 2.3.9 verificado | CTL-03 | *(vacía)* | Pendiente | Sí |
   | Plan de reversa revisado | CTL-04 | `Apartado 9 del procedimiento` | Cumple | Sí |
   | Pruebas de humo definidas | CTL-05 | *(vacía)* | No cumple | Sí |
   | Ventana de despliegue confirmada | CTL-06 | `Correo de Operaciones` | Pendiente | Sí |
   | Artefacto atlas-web_2.4.0.zip identificado | CTL-07 | *(vacía)* | Cumple | Sí |
   | Monitoreo posterior definido | CTL-08 | *(vacía)* | No aplica | No |

4. Crear una segunda lista en blanco llamada `EvaluacionesDespliegue` con la columna **Título** y estas columnas:

   | Columna | Tipo | Configuración |
   | :--- | :--- | :--- |
   | `Cambio` | Una línea de texto | Requerido. |
   | `Resultado` | Elección (una opción) | `Preparado para revisión humana`; `No preparado`. |
   | `ControlesEvaluados` | Número | Sin decimales. |
   | `ControlesPendientes` | Número | Sin decimales. |
   | `Detalle` | Varias líneas de texto | Texto sin formato. |

5. Salir de la vista de cuadrícula y comprobar que `ControlesDespliegue` tiene **8 elementos**.

> **Nota técnica:** `CTL-07` está marcado como `Cumple` pero **no tiene evidencia**: es intencional y debe detectarse como incumplimiento. `CTL-08` no es obligatorio y no debe bloquear la evaluación. No cambiar los nombres de las columnas después de crearlas: las expresiones usan sus nombres internos.

**Resultado esperado:** Lista `ControlesDespliegue` con 8 controles y lista `EvaluacionesDespliegue` vacía, lista para registrar resultados.

**Comprobación:** Según la regla de incumplimiento, los controles pendientes deben ser **4**: `CTL-03`, `CTL-05`, `CTL-06` (estado distinto de `Cumple`) y `CTL-07` (sin evidencia).

---

### Paso 3: Crear el flujo y obtener los controles pendientes (12 min)

**Objetivo:** Consultar los controles del cambio y aislar, con una regla explícita, los que impiden avanzar.

1. Seleccionar en Power Automate **Crear > Flujo de nube instantáneo**, asignar el nombre `ATLAS_05_Verificacion_Despliegue` y elegir el desencadenador **Manually trigger a flow** (activar un flujo manualmente).
2. Agregar en el desencadenador una entrada de tipo **Text / Texto** llamada `codigoCambio`.
3. Agregar **SharePoint > Get items** y cambiar su nombre a `Obtener controles`. Configurar:

   | Campo | Valor / Configuración |
   | :--- | :--- |
   | **Site Address** | Sitio de práctica. |
   | **List Name** | `ControlesDespliegue`. |
   | **Filter Query** | `Cambio eq '` + contenido dinámico **codigoCambio** + `'` |
   | **Top Count** | `100` |

4. Agregar **Data Operations > Filter array** y cambiar su nombre a `Filtrar pendientes`. En **From** seleccionar **value** de `Obtener controles`. Seleccionar **Edit in advanced mode** y escribir la regla:

   ```text
   @and(equals(item()?['Obligatorio'], true), or(not(equals(item()?['EstadoCumplimiento']?['Value'], 'Cumple')), empty(item()?['Evidencia'])))
   ```

5. Agregar **Data Operations > Select** y cambiar su nombre a `Detalle pendientes`. En **From** seleccionar **Body** de `Filtrar pendientes`. Cambiar a modo de texto (**Switch Map to text mode**) y escribir la expresión:

   ```text
   concat(item()?['CodigoControl'], ' - ', item()?['Title'], ' | Estado: ', item()?['EstadoCumplimiento']?['Value'], ' | Evidencia: ', coalesce(item()?['Evidencia'], 'sin evidencia'), ' | Responsable: ', item()?['Responsable']?['DisplayName'])
   ```

6. Guardar el flujo.

> **Nota técnica:** Al cambiar el nombre de una acción, Power Automate sustituye los espacios por guiones bajos en su nombre interno (`Filtrar_pendientes`). Las expresiones de los pasos siguientes usan esos nombres; si conservas los nombres originales, selecciona los valores desde **Contenido dinámico** en lugar de escribirlos.

**Resultado esperado:** El flujo obtiene los controles del cambio indicado y separa los pendientes con su detalle.

**Comprobación:** El flujo se guarda sin errores y las acciones aparecen en el orden `Obtener controles`, `Filtrar pendientes`, `Detalle pendientes`.

---

### Paso 4: Determinar la preparación, notificar y registrar el resultado (10 min)

**Objetivo:** Decidir si el despliegue puede pasar a revisión humana, avisar a los responsables de cada incumplimiento y dejar constancia de la evaluación.

1. Agregar **Control > Condition** y cambiar su nombre a `Preparado para revision`. Configurar **dos filas** unidas con **And**:

   | Valor izquierdo (expresión) | Operador | Valor derecho |
   | :--- | :--- | :--- |
   | `length(body('Obtener_controles')?['value'])` | is greater than | `0` |
   | `length(body('Filtrar_pendientes'))` | is equal to | `0` |

   La primera fila evita declarar como preparado un cambio **sin controles registrados** (por ejemplo, un código mal escrito).

2. En la rama **If yes / Verdadera**, agregar **SharePoint > Create item** en `EvaluacionesDespliegue`:

   | Campo | Valor / Configuración |
   | :--- | :--- |
   | **Title** | Expresión `concat('EVAL-', triggerBody()?['text'], '-', formatDateTime(utcNow(), 'yyyyMMdd-HHmm'))` |
   | **Cambio** | Contenido dinámico **codigoCambio**. |
   | **Resultado** | `Preparado para revisión humana`. |
   | **ControlesEvaluados** | Expresión `length(body('Obtener_controles')?['value'])` |
   | **ControlesPendientes** | `0` |
   | **Detalle** | `Todos los controles obligatorios cumplen y tienen evidencia. Pasa a revisión humana; esta evaluación NO autoriza ejecutar PIPE-ATLAS-REL.` |

3. En la misma rama, agregar **Office 365 Outlook > Send an email (V2)** a tu buzón (PMO) con el asunto `ATLAS - CHG-ATLAS-024 preparado para revisión humana` y en el cuerpo el texto del campo **Detalle** anterior.
4. En la rama **If no / Falsa**, agregar **Control > Apply to each** y cambiar su nombre a `Notificar responsables`. En **Select an output from previous steps** seleccionar **Body** de `Filtrar pendientes`. Dentro del ciclo, agregar **Send an email (V2)**:

   | Campo | Valor / Configuración |
   | :--- | :--- |
   | **To / Para** | Expresión `items('Notificar_responsables')?['Responsable']?['Email']` |
   | **Subject / Asunto** | <code>ATLAS &#124; Control pendiente para CHG-ATLAS-024: </code> + expresión `items('Notificar_responsables')?['CodigoControl']` |
   | **Body / Cuerpo** | `El control ` + expresión `items('Notificar_responsables')?['Title']` + ` impide que el despliegue pase a revisión humana. Estado actual: ` + expresión `items('Notificar_responsables')?['EstadoCumplimiento']?['Value']` + `. Registra la evidencia y actualiza el estado en la lista ControlesDespliegue.` |

5. Después del ciclo (fuera de **Apply to each**, todavía en la rama **If no**), agregar **SharePoint > Create item** en `EvaluacionesDespliegue`:

   | Campo | Valor / Configuración |
   | :--- | :--- |
   | **Title** | La misma expresión del punto 2. |
   | **Cambio** | Contenido dinámico **codigoCambio**. |
   | **Resultado** | `No preparado`. |
   | **ControlesEvaluados** | Expresión `length(body('Obtener_controles')?['value'])` |
   | **ControlesPendientes** | Expresión `length(body('Filtrar_pendientes'))` |
   | **Detalle** | Expresión `join(body('Detalle_pendientes'), decodeUriComponent('%0A'))` |

6. Guardar el flujo y comprobar la estructura:

   1. `Manually trigger a flow`
   2. `Obtener controles`
   3. `Filtrar pendientes`
   4. `Detalle pendientes`
   5. `Preparado para revision` con `Create item` y `Send an email (V2)` en la rama verdadera
   6. `Notificar responsables` y `Create item` en la rama falsa

> **Nota técnica:** Si **Detalle** queda vacío porque el valor de `codigoCambio` no tiene controles, el registro `No preparado` con `ControlesEvaluados = 0` es el comportamiento esperado: el flujo no puede afirmar que un cambio sin controles está listo.

**Resultado esperado:** Flujo completo que decide la preparación, notifica a los responsables de cada incumplimiento y registra cada evaluación.

**Comprobación:** El flujo se guarda sin errores y ninguna acción aprueba, modifica ni ejecuta el despliegue.

---

### Paso 5: Ejecutar dos evaluaciones y comprobar los resultados (8 min)

**Objetivo:** Verificar el comportamiento con incumplimientos y después con todos los controles corregidos.

1. Seleccionar **Test > Manually > Test** (o **Run**), escribir `CHG-ATLAS-024` en `codigoCambio` y ejecutar.
2. Abrir el historial de la ejecución y comprobar:
   - `Obtener controles` devolvió **8** elementos.
   - `Filtrar pendientes` devolvió **4**: `CTL-03`, `CTL-05`, `CTL-06` y `CTL-07`.
   - Se ejecutó la rama **If no** y `Notificar responsables` envió **4** correos.
3. Abrir `EvaluacionesDespliegue` y comprobar un registro `No preparado` con `ControlesEvaluados = 8`, `ControlesPendientes = 4` y el detalle de los cuatro controles. Confirmar con el otro responsable que recibió sus avisos.
4. En `ControlesDespliegue`, corregir los cuatro controles: estado `Cumple` y una evidencia en cada uno (por ejemplo, `Bitácora de respaldo 2.3.9`, `Lista de pruebas de humo`, `Ventana confirmada por Operaciones`, `Ubicación del artefacto`).
5. Ejecutar de nuevo el flujo con `CHG-ATLAS-024` y comprobar que se ejecutó la rama **If yes**, que se creó un registro `Preparado para revisión humana` con `ControlesPendientes = 0` y que llegó el correo a tu buzón.

> **Nota técnica:** El resultado `Preparado para revisión humana` indica que las condiciones previas están documentadas, no que el despliegue esté autorizado. Una persona debe revisar las evidencias antes de cualquier decisión operativa.

**Resultado esperado:** Dos registros en `EvaluacionesDespliegue`, uno `No preparado` y otro `Preparado para revisión humana`, coherentes con el estado de la lista en cada momento.

**Comprobación:** El historial de ejecución, los correos recibidos y los registros de `EvaluacionesDespliegue` coinciden entre sí.

---

## Validación y Pruebas

### Ejecución de Prueba Básica

1. Mostrar la lista `ControlesDespliegue` con los 8 controles, sus responsables reales, evidencias y estados.
2. Mostrar en el historial del flujo la primera ejecución con 4 controles pendientes y 4 correos enviados.
3. Mostrar en `EvaluacionesDespliegue` los registros `No preparado` y `Preparado para revisión humana`.
4. Confirmar que ninguna acción del flujo aprueba, inicia ni modifica `PIPE-ATLAS-REL`.

### Pruebas de Resiliencia y Casos Adversos (Adversarial Testing)

Estas pruebas comprueban la regla de evaluación; no simulan un despliegue real. Restaurar los valores al terminar cada caso.

#### Casos de Prueba Lógica y de Datos

| Escenario | Acción de Prueba | Resultado Esperado en la Validación |
| :--- | :--- | :--- |
| **Estado correcto sin evidencia** | Borrar la evidencia de `CTL-02` y ejecutar. | `CTL-02` aparece como pendiente aunque su estado sea `Cumple`; resultado `No preparado`. |
| **Control no obligatorio** | Dejar `CTL-08` en `No aplica` y `Obligatorio = No`. | `CTL-08` no aparece en los pendientes ni recibe aviso. |
| **Código de cambio inexistente** | Ejecutar con `CHG-ATLAS-999`. | `ControlesEvaluados = 0`; resultado `No preparado`; no se envían avisos a responsables. |
| **Control obligatorio rechazado** | Cambiar `CTL-04` a `No cumple`. | Un aviso al responsable de `CTL-04`; resultado `No preparado`. |

---

## Solución de Problemas

### Problema 1: `Obtener controles` no devuelve elementos

- **Síntomas:** `value` aparece vacío y el resultado es siempre `No preparado` con 0 controles.
- **Causa Raíz:** El valor de `codigoCambio` no coincide con la columna `Cambio`, faltan las comillas simples en **Filter Query** o el nombre interno de la columna es distinto.
- **Solución:**
  1. Revisar en la entrada de la ejecución el valor recibido en `codigoCambio`.
  2. Comprobar que **Filter Query** es exactamente `Cambio eq '<valor>'`.
  3. Abrir la configuración de la columna en SharePoint y verificar en la URL (`Field=`) su nombre interno.

### Problema 2: `Filtrar pendientes` devuelve todos o ninguno de los controles

- **Síntomas:** El número de pendientes no es 4 en la primera ejecución.
- **Causa Raíz:** La regla se escribió en modo básico, el nombre interno de `EstadoCumplimiento` u `Obligatorio` es distinto o falta `?['Value']` en la columna de elección.
- **Solución:**
  1. Abrir la salida de `Obtener controles` y comprobar cómo aparecen `EstadoCumplimiento` y `Obligatorio`.
  2. Volver a escribir la regla en **Edit in advanced mode** copiándola del Paso 3.

### Problema 3: Falla `Send an email (V2)` dentro del ciclo

- **Síntomas:** Error de destinatario o la expresión devuelve un valor vacío.
- **Causa Raíz:** El control no tiene `Responsable`, el nombre del ciclo no es `Notificar responsables` o la cuenta asignada no tiene buzón.
- **Solución:**
  1. Asignar un responsable real a todos los controles obligatorios.
  2. Comprobar que la expresión usa el nombre interno del ciclo (`Notificar_responsables`).
  3. Volver a ejecutar el flujo; no escribir direcciones fijas en el campo **To**.

---

## Limpieza

Una vez validados los resultados:

1. Conservar `ControlesDespliegue` y `EvaluacionesDespliegue` como evidencia de la verificación previa del cambio `CHG-ATLAS-024`.
2. Restaurar los valores modificados en las pruebas adversas para que la lista refleje el estado real.
3. Desactivar el flujo `ATLAS_05_Verificacion_Despliegue` **solo al finalizar el curso** y con autorización del propietario del entorno.
4. No ejecutar `PIPE-ATLAS-REL` ni interpretar el resultado `Preparado para revisión humana` como autorización de despliegue.

---

## Resumen

En este laboratorio has aprendido a:

1. **Modelar controles verificables:** Registrar en SharePoint cada condición previa con responsable, evidencia, obligatoriedad y estado.
2. **Aplicar una regla explícita:** Identificar controles pendientes con **Filter array**, incluidos los que declaran cumplimiento sin evidencia.
3. **Decidir la preparación con seguridad:** Distinguir "preparado para revisión humana" de "aprobado" o "ejecutado", y evitar falsos positivos cuando no hay controles.
4. **Notificar y dejar trazabilidad:** Avisar a cada responsable de sus incumplimientos y registrar cada evaluación en SharePoint.

**Producto verificable:** listas `ControlesDespliegue` y `EvaluacionesDespliegue`, flujo `ATLAS_05_Verificacion_Despliegue`, dos evaluaciones registradas y los avisos enviados a los responsables; **ningún despliegue ejecutado ni autorizado**.
