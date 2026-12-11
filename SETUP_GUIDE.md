# Setup Guide General

![Imagen 1](images/setup_guide/imagen01.png)

**DESARROLLO ESTÁNDAR**

**Automatización con Power Automate y Copilot Studio para gestión de proyectos**

**[POWR_AUTO_COP_STDIO]**

[https://github.com/Netec-Mx/POWR_AUTO_COP_STDIO](https://github.com/Netec-Mx/POWR_AUTO_COP_STDIO)

## Objetivo

Preparar y validar el ambiente de capacitación para las cuatro prácticas del caso PRJ-ATLAS (250 minutos): seguimiento en SharePoint y Outlook; consolidación de hitos desde Excel Online y OneDrive; análisis de requerimientos con Copilot Studio; y aprobación documental iniciada desde una herramienta del agente. Se requieren una cuenta Microsoft 365, un entorno y una solución no administrada de Power Platform, un sitio SharePoint y acceso a OneDrive for Business.

Los servicios Power Platform, SharePoint y OneDrive se aprovisionan en el tenant; el equipo o la máquina virtual requieren navegador, conectividad e identidad autorizada. La preparación debe habilitar las prácticas, sin adelantar la creación de listas, flujos, agente ni documentos que corresponde construir a los participantes. Se distribuyen cuatro guías y tres recursos de entrada.

## Requisitos de Hardware

Los valores siguientes son recomendaciones operativas de la estación local o máquina virtual (VM) de capacitación, no requisitos mínimos de los servicios cloud. Power Platform, SharePoint y OneDrive se aprovisionan en el tenant, no se instalan en Windows.

| Componente | Preparación recomendada |
|---|---|
| Procesador y memoria | 2 vCPU o núcleos y 8 GB de RAM para navegador, Word/Excel y varios portales. |
| Almacenamiento local | 1 GB libre para descargas de .docx/.xlsx y archivos temporales; datos del curso en Microsoft 365. |
| Pantalla y conectividad | 1366 x 768 o superior; conexión HTTPS estable a servicios Microsoft 365/Power Platform. |
| Equipo o VM por participante | Sesión individual con navegador y cuenta organizacional; MFA y descargas habilitadas. |

## Sistemas Operativos Compatibles

Las prácticas se ejecutan desde navegador en Windows 11 actualizado (equipo o VM). También puede utilizarse macOS con Edge o Chrome actualizados cuando el tenant lo permita. No se necesita sistema operativo de servidor ni instalar Power Automate Desktop, SDK, contenedores, IDE o servicios de Power Platform dentro de la VM.

### Configuración local del equipo o máquina virtual

1. Iniciar sesión en Windows o macOS con una sesión habilitada para el curso y abrir Microsoft Edge o Google Chrome actualizado.

2. Comprobar acceso HTTPS a Microsoft 365, SharePoint, OneDrive, Power Automate y Copilot Studio desde la red real del aula, incluyendo los flujos de autenticación MFA.

3. Confirmar que el navegador permite subir y descargar archivos Office, abrir nuevas pestañas y utilizar el portapapeles. No almacenar contraseñas, secretos ni archivos corporativos reales en la VM.

4. Registrar el tenant y la cuenta asignados. El entorno, la solución, el sitio SharePoint y OneDrive son prerrequisitos del tenant; deben estar disponibles antes de iniciar, pero no se instalan en el sistema operativo.

## Software Requerido

Utilizar servicios SaaS vigentes del tenant y un navegador compatible actualizado. Sus versiones se mantienen en la nube; no instalar releases fijos de Power Automate, SharePoint o Copilot Studio en el equipo. Las aplicaciones Office de escritorio son opcionales.

| Componente | Disponibilidad requerida |
|---|---|
| Edge o Chrome | Navegador estable actualizado, autenticación MFA y carga/descarga de DOCX y XLSX habilitadas. |
| Microsoft 365 | Cuenta laboral o educativa con SharePoint Online, Exchange Online y Word/Excel para la web. |
| OneDrive for Business | Servicio habilitado para el usuario, cuota disponible y permiso para crear carpetas, subir y abrir XLSX. |
| Power Automate cloud | Derecho para diseñar flujos de nube y usar SharePoint, Outlook y Excel Online (Business). |
| Microsoft Copilot Studio | Trial/licencia para crear y probar el agente con SharePoint; capacidad Copilot Studio para convertir e invocar el flujo de aprobación en la Práctica 4. |
| Word y Excel para la web | Edición de archivos DOCX y XLSX con la misma identidad y en el tenant autorizado. |

## Herramientas y Dependencias

| Dependencia | Condición de preparación |
|---|---|
| Entorno Power Platform | Entorno de capacitación no productivo, seleccionado en ambos portales, con Dataverse y roles de creación suficientes. |
| Solución Power Platform | Solución NO administrada ATLAS_Automatizacion, creada en el entorno para alojar el flujo de aprobación. |
| Sitio SharePoint | Sitio CursoAutomatizacionPM (o sitio asignado), biblioteca Documentos y permisos de crear listas/archivos. |
| OneDrive for Business | Unidad de almacenamiento del participante accesible desde navegador; conexión Excel Online (Business) autorizada. |
| Capacidad y aprobaciones | Capacidad Copilot Studio y permiso para cambio de plan; Approvals con Dataverse aprovisionado y revisor real. |
| Conectores estándar | SharePoint, Office 365 Outlook, Excel Online (Business); OneDrive for Business cuando aplique. |
| Identidades y revisor | Usuario de laboratorio con MFA y Exchange Online, y cuenta real del revisor con permisos para aprobar. |
| Conocimiento SharePoint | Lectura autorizada de los dos DOCX desde SharePoint y origen de conocimiento Fuentes_Atlas en Copilot Studio. |

El entorno Power Platform, la solución, SharePoint y OneDrive son servicios del tenant, no programas instalados en la máquina virtual. Las herramientas mencionadas dentro de las especificaciones técnicas son parte del escenario documental; no es necesario instalar plataformas externas, habilitar staging ni ejecutar pipelines CI/CD.

## Instalación y Configuración

### Preparar cuentas y permisos

1. Asignar una cuenta individual de Microsoft 365 con SharePoint, Exchange, Word/Excel y OneDrive for Business; comprobar la Trial/licencia de Copilot Studio y, por separado, la capacidad disponible para Agent Flows. Verificar expiraciones antes del curso.

2. Conceder acceso al entorno de práctica y permisos para crear flujos y agentes (Environment Maker o rol equivalente y privilegios Dataverse requeridos). El alumno no necesita ser administrador global; Soporte debe preparar las tareas administrativas.

3. Conceder edición en el sitio SharePoint y permiso para crear listas, columnas y archivos. Confirmar acceso del revisor al archivo y al centro Approvals. No habilitar permisos sobre sitios productivos.

4. Comprobar con la cuenta del participante el inicio de sesión y MFA en Power Automate, Copilot Studio, SharePoint, OneDrive, Word, Excel y Outlook; no guardar credenciales ni tokens en las guías.

### Preparar el entorno cloud

1. En Power Platform Admin Center, seleccionar un entorno de entrenamiento existente o crear uno no productivo compatible. Verificar nombre, región, base Dataverse, roles y acceso de los usuarios; usar exactamente el mismo entorno en Power Automate y Copilot Studio.

2. Comprobar capacidad de Copilot Studio para integrar el flujo como herramienta del agente. La Trial permite probar el agente, pero no garantiza que se pueda convertir un flujo de nube al plan Copilot Studio. Validar con el administrador la disponibilidad, permisos, costos y carácter irreversible de la conversión antes del curso.

3. Revisar las políticas DLP, permisos de conexión, MFA y acceso condicional: permitir los conectores SharePoint, Office 365 Outlook, Excel Online (Business) y Approvals. No desactivar controles corporativos para resolver bloqueos.

### Crear la solución no administrada en Power Platform

1. En https://make.powerautomate.com seleccionar el entorno de capacitación y abrir Soluciones > Nueva solución.

2. Crear ATLAS_Automatizacion (nombre mostrado: ATLAS - Automatización); seleccionar el publicador predeterminado permitido y la versión 1.0.0.0.

3. Verificar que el participante puede abrir la solución y agregar flujos. En la Práctica 4 creará ATLAS_04_Aprobacion_Despliegue, lo incorporará a la solución y cambiará su plan a Copilot Studio. NO crear ni convertir el flujo durante el Setup.

### Crear las conexiones

En https://make.powerautomate.com, revisar Conexiones en el entorno asignado y autorizar SharePoint, Office 365 Outlook, Excel Online (Business) y, cuando se solicite, OneDrive for Business. Validar previamente con Soporte que Approvals puede crear y resolver una aprobación real con Dataverse disponible y un revisor autorizado.

El conector Excel Online (Business) debe leer una tabla del XLSX almacenado en OneDrive del participante; no elegir OneDrive personal. Si el flujo se incorpora a la solución, confirmar permisos para crear referencias de conexión. Todas las conexiones deben respetar las políticas del tenant.

### Configurar el navegador

Actualizar Edge/Chrome, utilizar el perfil de la cuenta de laboratorio y abrir los portales bajo el mismo tenant. Permitir las solicitudes legítimas de autenticación y verificar la apertura y descarga de DOCX/XLSX. Una VM corporativa requiere la misma validación que un equipo físico.

## Servicios Externos Requeridos

| Servicio | Acceso que debe funcionar |
|---|---|
| Inicio de sesión Entra ID | https://login.microsoftonline.com |
| Power Automate / Soluciones | https://make.powerautomate.com |
| Copilot Studio | https://copilotstudio.microsoft.com |
| SharePoint Online | https://[tenant].sharepoint.com/sites/CursoAutomatizacionPM (sustituir por URL real) |
| OneDrive for Business | https://www.microsoft365.com/launch/onedrive (unidad del usuario) |
| Outlook para la web | https://outlook.office.com |
| Word y Excel web | Acceso desde el iniciador de Microsoft 365 y archivos del sitio/OneDrive. |
| Administración Power Platform | https://admin.powerplatform.microsoft.com (perfil administrador) |

La red debe permitir DNS y tráfico HTTPS saliente TCP 443 hacia Microsoft 365, autenticación y Power Platform. La lista es de portales visibles, no un inventario exhaustivo de dominios de firewall. Verificar el acceso autenticado desde el equipo/VM real; no se requieren puertos entrantes ni instalar servicios cloud localmente.

## Configuración Base para los Laboratorios

### Registrar parámetros comunes

Registrar antes del curso los datos reales de tenant, entorno, solución, sitio y OneDrive. Los nombres deben coincidir con las guías y los recursos se crearán en clase. No requieren archivo .env.

| Parámetro | Valor base o dato por registrar |
|---|---|
| Tenant y usuario | Subdominio real del tenant y cuenta UPN del participante. |
| Entorno Power Platform | Nombre e ID del entorno no productivo asignado. |
| Solución no administrada | ATLAS_Automatizacion; versión 1.0.0.0; mismo entorno que el agente. |
| Sitio SharePoint | https://[tenant].sharepoint.com/sites/CursoAutomatizacionPM o URL real. |
| Biblioteca y carpeta raíz | Documentos (ruta interna real); carpeta ProyectoAtlas dentro de la biblioteca. |
| Lista que creará el alumno | SeguimientoActividades (crear durante Práctica 1, no en preparación). |
| OneDrive para el XLSX | OneDrive for Business del alumno; ProyectoAtlas/Hitos_Proyecto_Atlas.xlsx (cargar en Práctica 2). |
| Agente y flujo de aprobación | ATLAS - Asistente PMO y QA; ATLAS_04_Aprobacion_Despliegue (se crean durante las prácticas). |
| Buzones de prueba | Correo del participante y correo REAL de un revisor del mismo tenant. |

Aprovisionar el sitio si aún no existe y verificar que la biblioteca Documentos está disponible. Registrar la URL real del sitio y el nombre interno de la biblioteca (puede mostrarse como Documentos o Shared Documents); no suponer que el nombre visible coincide con la ruta. El usuario debe poder crear listas y archivos sin concederle privilegios administrativos generales.

### Preparar sitio SharePoint y acceso a OneDrive

1. Preparar un sitio SharePoint con biblioteca Documentos y permiso para crear listas, carpetas y archivos. Los participantes crearán las carpetas ProyectoAtlas/Reportes, /FuentesAgente, /RevisionQA y /EnRevision durante las prácticas.

2. Abrir OneDrive for Business con la cuenta del alumno, comprobar permiso de carga/descarga, cuota y Excel para la Web. Crear y borrar un archivo temporal de prueba. La carpeta ProyectoAtlas y el XLSX se cargarán en la Práctica 2; separar datos por participante o equipo.

## Configuración Base para los Laboratorios

### Referencias de configuración de las listas y carpetas

La lista se creará durante la Práctica 1: Soporte debe comprobar previamente que el usuario puede crearla y asignar tipos de columna. La tabla siguiente es referencia de validación, no una orden de adelantar la actividad académica.

| Lista SeguimientoActividades | Tipo y configuración |
|---|---|
| Title (Título) | Columna integrada; nombre de la actividad. |
| Proyecto | Una línea de texto, requerido; valor de práctica PRJ-ATLAS. |
| Estado | Elección única: Pendiente, En progreso, Bloqueada, Completada. |
| FechaCompromiso | Fecha y hora; solo fecha. |
| Comentarios | Varias líneas de texto; descripción libre de seguimiento. |

| Carpeta en biblioteca Documentos | Finalidad / cuándo crearla |
|---|---|
| ProyectoAtlas | Raíz común del caso; crear antes o durante la primera carga. |
| ProyectoAtlas/Reportes | Resultados de Power Automate; la crea el participante en Práctica 2. |
| ProyectoAtlas/FuentesAgente | Fuentes DOCX para conocimiento SharePoint; preparar en Práctica 3. |
| ProyectoAtlas/RevisionQA | Documento de análisis QA de la Práctica 3; lo crea el participante en Word para la Web. |
| ProyectoAtlas/EnRevision | Documento DOCX para revisión; se carga en la Práctica 4 y se envía a Approvals desde el agente. |

No crear RegistroDespliegues (material anterior): la Práctica 4 inicia la aprobación desde el agente. La lista vigente es SeguimientoActividades y el filtro compara exactamente Estado = Bloqueada.

### Aislar los recursos de cada participante

Preferir un sitio o espacio de trabajo por participante o por equipo con permisos diferenciados. Si se usa un sitio compartido, coordinar los flujos que escuchan la lista y distinguir registros/grupos para evitar notificaciones duplicadas, cruces de datos y accesos no autorizados.

### Mantener disponibles los datos comunes

La Práctica 1 crea seis actividades (dos Bloqueada); conservarlas para la Práctica 2, que combina esos datos con seis hitos del Excel (dos En riesgo). No crear los registros durante el Setup.

## Configuración Base para los Laboratorios

### Preparar los archivos de entrada

El paquete incluye cuatro README de práctica y tres recursos iniciales. Distribuirlos sin alterar nombres ni tblHitos. Los DOCX Analisis_Requerimientos_QA_Atlas.docx y Procedimiento_Despliegue_Atlas_v2_4_0.docx son entregables de las prácticas, no requisitos previos; la copia docente es opcional.

| Archivo | Condición de preparación |
|---|---|
| Hitos_Proyecto_Atlas.xlsx | Recurso de Práctica 2: contiene hoja Hitos y tabla tblHitos con seis registros. Mantener disponible para carga a OneDrive for Business en ProyectoAtlas. |
| Requerimientos_Proyecto_Atlas.docx | Recurso de Práctica 3: requisitos RF-01 a RF-03 y reglas RN-01 a RN-07. Debe poder cargarse y consultarse desde SharePoint. |
| Especificacion_Despliegue_Atlas.docx | Fuente técnica del despliegue 2.4.0 y reversa 2.3.9; se carga en SharePoint en la Práctica 3 y se utiliza en la 4. |

Comprobar que los DOCX se abren en Word para la Web, son legibles y admiten consulta. Para la fuente Fuentes_Atlas del agente, verificar que la URL corresponde al sitio o ubicación de SharePoint accesible con la identidad del participante; no se debe sustituir por una URL inventada ni por un archivo local.

### Comprobar la estructura del libro de hitos

No es necesario crear el Excel desde cero: abrir Hitos_Proyecto_Atlas.xlsx y comprobar que contiene una tabla real llamada tblHitos en la hoja Hitos. Encabezados exactos: IdHito, Hito, Responsable, EstadoHito, FechaObjetivo e Impacto. Los seis registros de referencia son:

| IdHito | Hito | Responsable | EstadoHito | Impacto |
|---|---|---|---|---|
| H-101 | Completar inventario de historias | Coordinacion PMO | En curso | Medio |
| H-102 | Validar escenario de integracion | Lider QA | En riesgo | Alto |
| H-103 | Revisar documento de arquitectura | Arquitectura TI | En curso | Medio |
| H-104 | Confirmar pruebas de seguridad | Lider QA | En riesgo | Alto |
| H-105 | Cerrar control de cambios | Coordinacion PMO | Cerrado | Bajo |
| H-106 | Preparar comunicacion de cierre | Comunicaciones | Pendiente | Medio |

Las filas H-102 y H-104 deben presentar EstadoHito = En riesgo (dos registros). El archivo conserva una columna FechaObjetivo de tipo fecha, aunque no se muestra en la tabla resumida. Durante la Práctica 2, el alumno lo cargará en OneDrive; no predefinir rutas ficticias ni cambiar tblHitos.

### Entregar acceso a los materiales

Entregar las cuatro guías Markdown y los tres archivos iniciales. Verificar que los enlaces desde el README principal apuntan a Capitulo01–Capitulo04 y a los recursos reales. No exigir archivos que no están en el repositorio.

## Instalación y Configuración de Copilot Studio

### Comprobar la preparación del servicio

1. Abrir Copilot Studio con la cuenta asignada y confirmar que la licencia Trial o equivalente permite crear y probar agentes. Verificar que la funcionalidad SharePoint como conocimiento está disponible en el tenant; si el alta de Trial está bloqueada, soporte debe habilitarla antes de la clase.

2. Seleccionar el mismo entorno Power Platform en Copilot Studio y Power Automate. Comprobar la experiencia standard harness, la creación y prueba de agentes y la opción de agregar herramientas; no crear todavía ATLAS - Asistente PMO y QA, que corresponde a la Práctica 3.

3. Comprobar que el participante tiene permiso para crear ProyectoAtlas/FuentesAgente y cargar y leer allí los dos documentos DOCX. La carga definitiva se realiza en la Práctica 3; no es necesario dejar las fuentes preinstaladas ni preindexadas antes de iniciar.

4. Para validar la recuperación, Soporte puede cargar copias temporales de los DOCX en una carpeta de prueba y utilizar un agente temporal con conocimiento SharePoint. Verificar una respuesta basada en la fuente y retirar luego el agente y las copias temporales; mantener intactas las actividades que realizará el alumno.

5. Comprobar con el usuario de prueba la lectura de un requisito RF de Requerimientos_Proyecto_Atlas.docx y de la versión de reversa 2.3.9 de Especificacion_Despliegue_Atlas.docx. Validar permisos y recuperación sin asumir que un documento recién agregado ya está disponible para el agente.

### Validar Trial y capacidad para flujos de agente

La Trial de Copilot Studio habilita la creación y prueba del agente, pero no garantiza capacidad para convertir un flujo de nube en Agent Flow. Verificar solución no administrada, capacidad asignada, permiso para cambiar el plan y posibilidad de agregar el flujo como herramienta. La conversión cambia la facturación y es irreversible; se realiza durante la Práctica 4.

En la Práctica 4, el agente ejecuta la herramienta ATLAS_04_Aprobacion_Despliegue con las entradas nombreDocumento y vinculoDocumento, rellenadas dinámicamente con IA a partir de la conversación. El flujo debe responder primero mediante estadoSolicitud (Respond to the agent, respuesta asíncrona desactivada) y después esperar la decisión humana con Approvals. Turn on Flow del conector Power Automate Management NO sirve para invocarlo. No se ejecuta CI/CD.

### Validar recuperación antes de impartir

No asumir tiempos fijos de indexación de SharePoint, recepción de parámetros o ejecución de Approvals. Comprobar que los documentos pueden abrirse con el usuario de prueba y que el agente fundamenta sus respuestas en fuentes accesibles, sin inventar URL de archivos.

Si no existe Microsoft 365 Copilot y el entorno no admite fundamentación semántica de Tenant Graph, mantener esa función desactivada y probar la recuperación normal de SharePoint con los DOCX suministrados, que son menores de 7 MB. Confirmar políticas de búsqueda, acceso y autenticación Microsoft sin publicar el agente.

## Validación del Entorno

Realizar estas comprobaciones con el mismo usuario, equipo o VM y red que se usarán en clase. La conectividad no reemplaza la verificación de licencias, permisos y capacidad del agente. Si falla un requisito habilitante de cualquiera de las cuatro prácticas, no liberar el ambiente.

| Validación | Resultado esperado |
|---|---|
| Equipo/VM e identidad | Navegador, MFA y Office web disponibles con la misma cuenta/tenant. |
| Power Platform y solución | Entorno con Dataverse, permisos Maker, solución ATLAS_Automatizacion y capacidad Copilot Studio para Agent Flows. |
| SharePoint | Sitio/biblioteca Documentos; permisos para crear lista SeguimientoActividades y carpetas del caso. |
| OneDrive y Excel | OneDrive accesible; Hitos_Proyecto_Atlas.xlsx disponible para cargar en la Práctica 2, con tblHitos y seis registros (dos En riesgo). |
| Conocimiento del agente | Permisos de carga y lectura de ambos DOCX; prueba temporal de recuperación de un requisito RF y de la reversa 2.3.9. |
| Approvals, revisor y Outlook | Approvals crea y resuelve una solicitud con revisor real; Outlook recibe la notificación del resultado. |
| Conexiones y materiales | Conectores autorizados por DLP; cuatro guías y tres recursos de entrada disponibles y enlazados. |

Soporte puede emplear un flujo y un agente temporales para probar conectores y Approvals; debe eliminarlos al terminar. No crear por adelantado la lista SeguimientoActividades, los flujos ATLAS_01/02/04, el agente ATLAS - Asistente PMO y QA ni los documentos de salida de las prácticas.

## Comandos de Verificación

En Windows o VM, abrir PowerShell y ejecutar estos comandos nativos (sin módulos adicionales); sustituir el subdominio real del tenant. No contienen credenciales.

```powershell
$labTenant = 'SUBDOMINIO_REAL'; $labSpHost = ('{0}.sharepoint.com' -f $labTenant); Resolve-DnsName $labSpHost; Test-NetConnection -ComputerName $labSpHost -Port 443
```

Esperado: resolución DNS y TcpTestSucceeded = True. Un proxy corporativo puede afectar las pruebas TCP aunque el navegador funcione; TI debe verificar el acceso autenticado.

```powershell
@('login.microsoftonline.com','make.powerautomate.com','copilotstudio.microsoft.com','outlook.office.com') | ForEach-Object { Test-NetConnection -ComputerName $_ -Port 443 | Select-Object ComputerName,TcpTestSucceeded }
```

Esperado: TcpTestSucceeded = True para cada host, o validación equivalente del proxy; confirmar después el inicio de sesión real en cada portal.

## Troubleshooting

| Síntoma | Corrección de preparación |
|---|---|
| No se permite crear entorno o solución | Revisar roles, tipo de entorno, Dataverse y permisos sobre soluciones no administradas. |
| Plan Copilot Studio aparece deshabilitado | Comprobar que el flujo está en solución, existe capacidad Copilot Studio en el entorno y se cuenta con permisos de conversión. |
| No aparece el flujo como herramienta | Verificar el mismo entorno, solución y plan Copilot Studio; el flujo debe incluir When an agent calls the flow y Respond to the agent. No usar Power Automate Management. |
| OneDrive no está accesible | Comprobar servicio asignado a la cuenta, autenticación, capacidad de almacenamiento y políticas de acceso. |
| Sitio o biblioteca no encontrados | Usar URL real del sitio y nombre interno de la biblioteca, no suponer que Documentos es la ruta interna. |
| No aparece tblHitos | Abrir XLSX en Excel Web, verificar hoja Hitos y nombre de tabla tblHitos; confirmar ruta OneDrive y conexión. |
| SharePoint no aporta conocimiento | Verificar lectura de DOCX, autenticación Microsoft, ubicación de fuente, indexación y políticas del tenant. |
| Approvals solicita base o falla | Comprobar Dataverse y privilegios del primer aprovisionamiento; completar una aprobación de prueba con administrador cuando aplique. |
| Destinatario o revisor inválido | Usar UPN/correo real de Exchange Online y permisos en SharePoint; no usar Claims como email SMTP. |
| Conector bloqueado por DLP | Solicitar a TI revisar agrupación de conectores y políticas; no deshabilitar DLP para resolver. |
| Avisos o tablas duplicadas | Separar flujos y datos compartidos. En Práctica 2, crear tablas HTML una vez desde las matrices filtradas, sin bucles Apply to each adicionales. |

## Checklist Final

☐  Cuenta individual, MFA, navegador del equipo/VM y servicios Microsoft 365 disponibles.

☐  Entorno Power Platform con Dataverse, permisos Maker y solución ATLAS_Automatizacion creados.

☐  Capacidad Copilot Studio y conversión a Agent Flow verificadas; disponible la herramienta con entradas dinámicas.

☐  Sitio SharePoint y biblioteca Documentos accesibles; permiso para crear listas y carpetas.

☐  OneDrive for Business accesible y compatible con Excel Online (Business).

☐  Tres recursos de entrada disponibles; Hitos_Proyecto_Atlas.xlsx conserva la tabla tblHitos (6 filas).

☐  Approvals/Dataverse, Outlook, DLP y revisor real validados; SharePoint admite conocimiento del agente.

☐  Cuatro guías README y enlaces a recursos comprobados; sin anticipar tareas de los participantes.

## Resumen

El ambiente queda habilitado cuando cada participante dispone de Microsoft 365, entorno y solución no administrada de Power Platform, sitio SharePoint con permisos de edición, OneDrive for Business, Word/Excel/Outlook y Copilot Studio. También deben funcionar Approvals/Dataverse y la capacidad para convertir e incorporar el flujo como herramienta del agente.

El equipo o VM solo necesita navegador, conectividad y autenticación. Los participantes desarrollarán la lista y notificaciones (Práctica 1, 35 min), el reporte HTML desde SharePoint y Excel (Práctica 2, 65 min), el agente de QA (Práctica 3, 75 min) y el procedimiento con aprobación documental (Práctica 4, 75 min). Liberar el entorno tras completar el checklist con usuarios reales.

### Registro de validación técnica

| Campo | Registro por completar antes de la impartición |
|---|---|
| Responsable y fecha | ____________________________________________ |
| Tenant / entorno Power Platform | ____________________________________________ |
| Solución / capacidad Agent Flows | ____________________________________________ |
| Sitio SharePoint / biblioteca | ____________________________________________ |
| Cuenta OneDrive / revisor | ____________________________________________ |
| Resultado del checklist | Conforme / Con pendientes |
| Pendientes y responsable | ____________________________________________ |
| Fecha de resolución | ____________________________________________ |

El registro documental no sustituye la validación funcional en el tenant. Liberar el entorno únicamente después de comprobar permisos, conexiones, capacidad para Agent Flows, acceso OneDrive, fuente SharePoint y una aprobación real de prueba.

### Fuentes de preparación

Base de configuración: cuatro guías del caso PRJ-ATLAS y tres recursos de entrada, complementados por documentación técnica oficial de Microsoft. Conservar los nombres de objetos, permisos y enlaces definidos por las prácticas; revisar los cambios del fabricante antes de impartir el curso.

[Repositorio POWR_AUTO_COP_STDIO (verificar versión de guías publicada)](https://github.com/Netec-Mx/POWR_AUTO_COP_STDIO)

[[1] Microsoft Learn \| Crear y administrar entornos Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/create-environment)

[[2] Microsoft Learn \| Agregar flujos de nube existentes a soluciones](https://learn.microsoft.com/en-us/power-automate/create-flow-solution)

[[3] Microsoft Learn \| Agent Flows, conversión y capacidad de Copilot Studio](https://learn.microsoft.com/es-es/microsoft-copilot-studio/flows-overview)

[[4] Microsoft Learn \| Aprovisionamiento de Approvals y Dataverse](https://learn.microsoft.com/en-us/power-automate/get-started-approvals)

[[5] Microsoft Learn \| Conector Excel Online (Business)](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)

[[6] Microsoft Learn \| SharePoint como fuente de conocimiento del agente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)

[[7] Microsoft Learn \| Conector OneDrive for Business](https://learn.microsoft.com/en-us/connectors/onedriveforbusiness/)

[[8] Microsoft Learn \| Modificar un flujo para llamarlo desde un agente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-modify-use-with-agent)
