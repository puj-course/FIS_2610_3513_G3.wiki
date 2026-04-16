# Gestión de Requerimientos
## 2.1 Casos de Uso / Historias de Usuario

### 2.1.1 HU-01 – Registro e inicio de sesión

**Descripción**  
Como estudiante universitario quiero registrarme e iniciar sesión de manera sencilla para acceder a la plataforma sin necesidad de conocimientos técnicos previos.

**Criterios de aceptación**
- El estudiante puede crear una cuenta con su usuario y contraseña.
- El sistema valida que el usuario no esté previamente registrado.
- El estudiante puede iniciar sesión con sus credenciales.
- Si las credenciales son incorrectas, el sistema muestra un mensaje de error.

---

### 2.1.2 HU-02 – Crear trabajo académico

**Descripción**  
Como estudiante quiero crear un trabajo académico dentro de la plataforma para organizar mis entregas de manera estructurada.

**Criterios de aceptación**
- El estudiante puede crear un nuevo trabajo académico.
- El sistema solicita un título para el trabajo.
- El trabajo queda guardado en la plataforma.
- El estudiante puede visualizar el trabajo creado en su panel.

---

### 2.1.3 HU-03 – Invitar compañeros a un trabajo grupal

**Descripción**  
Como estudiante quiero invitar a mis compañeros a un trabajo grupal para colaborar en una misma entrega de forma sencilla.

**Criterios de aceptación**
- El estudiante puede enviar invitaciones a otros usuarios.
- Los usuarios invitados reciben una notificación o invitación al trabajo.
- Los usuarios invitados pueden aceptar la invitación y unirse al trabajo.
- El sistema muestra los integrantes del equipo dentro del trabajo.

---

### 2.1.4 HU-04 – Visualizar progreso del trabajo

**Descripción**  
Como estudiante quiero visualizar el progreso de mi trabajo para saber qué tareas están pendientes o finalizadas.

**Criterios de aceptación**
- El estudiante puede ver la lista de tareas del trabajo.
- El sistema muestra qué tareas están pendientes o completadas.
- El sistema muestra el progreso general del trabajo.
- El estudiante puede identificar fácilmente el estado de cada tarea.

---

### 2.1.5 HU-05 – Crear estructura de roles en el grupo

**Descripción**  
Como sistema quiero tener una estructura de roles dentro de los grupos para poder asignar responsabilidades a los estudiantes.

**Criterios de aceptación**
- El sistema debe permitir definir roles dentro de un grupo.
- Los roles deben poder almacenarse en la base de datos.
- Los roles deben poder ser utilizados posteriormente para asignaciones.

---

### 2.1.6 HU-06 – Asignar rol a un miembro del grupo

**Descripción**  
Como estudiante quiero asignar un rol a un miembro del grupo para definir su responsabilidad dentro del trabajo.

**Criterios de aceptación**
- Solo se pueden asignar roles a miembros del grupo.
- Cada miembro debe tener un rol asignado.
- La asignación debe guardarse correctamente.

---

### 2.1.7 HU-07 – Consultar roles del grupo

**Descripción**  
Como estudiante quiero consultar los roles de los miembros del grupo para entender las responsabilidades de cada integrante.

**Criterios de aceptación**
- El sistema debe retornar una lista de miembros del grupo.
- Cada miembro debe mostrar su rol.
- La información debe provenir de la base de datos.

---

### 2.1.8 HU-08 – Modificar rol de un miembro

**Descripción**  
Como estudiante quiero modificar el rol de un miembro del grupo para ajustar las responsabilidades cuando sea necesario.

**Criterios de aceptación**
- El sistema debe permitir cambiar el rol de un miembro.
- El cambio debe guardarse en la base de datos.
- El rol actualizado debe reflejarse al consultar el grupo.

---

### 2.1.9 HU-09 – Visualizar roles en la interfaz

**Descripción**  
Como estudiante quiero visualizar los roles de cada integrante del grupo en la interfaz para identificar sus responsabilidades.

**Criterios de aceptación**
- Se debe mostrar una lista de integrantes del grupo.
- Cada integrante debe mostrar su rol asignado.
- La información debe provenir del backend.

---

### 2.1.10 HU-10 – Edición de perfil y cambio de contraseña

**Descripción**  
Como usuario registrado, quiero poder actualizar mi nombre de usuario y cambiar mi contraseña desde una página de perfil, para mantener mis credenciales seguras y actualizadas sin necesidad de contactar a nadie

**Criterios de aceptación**
- Existe una ruta GET /perfil que carga una vista con el username actual del usuario autenticado.
- Al cambiar el username, el sistema valida que no exista otro usuario con ese nombre antes de guardar (restricción unique en User).
- Para cambiar la contraseña se exige ingresar la contraseña actual como verificación; si no coincide, se muestra un error.
- La nueva contraseña se encripta con PasswordConfig antes de persistirse; nunca se guarda en texto plano.
- Tras guardar, la sesión activa se mantiene sin obligar al usuario a volver a iniciar sesión.

---

### 2.1.11 HU-11 – Alertas visuales de tareas vencidas y próximas a vencer

**Descripción**  
Como colaborador de un trabajo, quiero ver indicadores visuales cuando una tarea esté vencida o a menos de 24 horas de su fecha límite, para poder priorizar mi trabajo y no perder entregas importantes.

**Criterios de aceptación**
- En la tabla de tareas de detalle.html, las filas con fechaFinal ya pasada y no completadas muestran un badge rojo "Vencida".
- Las tareas con fechaFinal dentro de las próximas 24 horas muestran un badge amarillo "Vence pronto".
- El dashboard muestra un contador de tareas vencidas del usuario en el panel de estadísticas.
- Al completar una tarea, los badges de alerta desaparecen sin recargar la página completa.
- Las alertas se calculan en el controlador usando LocalDateTime.now(); no se añade lógica nueva al modelo.

---

### 2.1.12 HU-12 – Historial de invitaciones enviadas con opción de cancelar

**Descripción**  
Como editor o líder de un trabajo, quiero poder editar el nombre, descripción, dificultad, fechas y responsables de una tarea ya creada, para corregir errores o ajustar el alcance sin tener que borrar la tarea y crearla de nuevo

**Criterios de aceptación**
- En la vista del trabajo se lista cada Invitacion con el nombre del destinatario, el remitente y el estado.
- Las invitaciones en estado PENDIENTE muestran un botón "Cancelar" que las elimina de la base de datos.
- Si ya existe una invitación PENDIENTE para un usuario en ese trabajo, el formulario muestra un error y no envía duplicados.
- Las invitaciones en estado ACEPTADA o RECHAZADA son de solo lectura; no aparece botón de cancelar.
- Solo el líder o un editor pueden cancelar invitaciones; un colaborador sin ese rol no ve el botón.

---

### 2.1.13 HU-13 – Edición de tareas existentes

**Descripción**  
Como editor o líder de un trabajo, quiero poder editar el nombre, descripción, dificultad, fechas y responsables de una tarea ya creada, para corregir errores o ajustar el alcance sin tener que borrar la tarea y crearla de nuevo.

**Criterios de aceptación**
- Cada fila de tarea en detalle.html tiene un botón "Editar" que lleva a un formulario pre-cargado con los datos actuales.
- El formulario de edición reutiliza CrearTarea.html con un título diferente y los campos ya rellenados.
- POST /trabajos/{trabajoId}/tareas/{tareaId}/editar actualiza la tarea y redirige al detalle del trabajo.
- Un colaborador sin rol de editor o líder no ve el botón "Editar" en la lista de tareas.
- No se puede cambiar el trabajo al que pertenece la tarea desde este formulario.

---

### 2.1.14 HU-14 – Estructura de roles dentro de los grupos

**Descripción**  
Como líder de un trabajo, quiero poder expulsar a un colaborador del trabajo, para mantener el equipo actualizado cuando alguien ya no deba tener acceso al proyecto

**Criterios de aceptación**
- En la vista de miembros, el líder ve un botón "Expulsar" junto a cada miembro que no sea él mismo.
- POST /trabajos/{trabajoId}/miembros/{userId}/expulsar elimina el registro de ColaboradorTrabajo correspondiente.
- Al expulsar a un miembro, sus asignaciones en tareas (tarea_responsables) se eliminan automáticamente.
- Un líder no puede expulsarse a sí mismo; el botón no aparece en su propia fila.
- Si el trabajo solo tiene un miembro (el líder), el botón no se muestra para evitar dejar el trabajo vacío.

---

### 2.1.15 HU-15 – Editar informacion de un trabajo

**Descripción**  
Como líder de un trabajo, quiero poder editar el nombre, descripción y fechas de un trabajo existente, para mantener la información del proyecto actualizada ante cambios de alcance o cronograma.

**Criterios de aceptación**
- El formulario de edición está prellenado con los valores actuales del trabajo.
- Solo un usuario con rol LIDER puede acceder al formulario de edición.
- Al guardar, los cambios se reflejan inmediatamente en la lista y detalle.
- Si el nombre nuevo ya existe en otro trabajo, se muestra un error claro.
- El nombre del trabajo no puede quedar vacío.

---

### 2.1.16 HU-16 – Registar correo

**Descripción**  
Como usuario registrado, quiero tener un correo electrónico asociado a mi cuenta, para poder ser contactado por mis colaboradores y recibir información relevante de mis trabajos.

**Criterios de aceptación**
- El formulario de registro incluye un campo email obligatorio con validación de formato.
- No se permite registrar dos usuarios con el mismo email.
- El email aparece visible en la página de perfil.
- El usuario puede actualizar su email desde la página de perfil.
- El email no puede quedar vacío ni tener formato inválido al actualizar.

---

### 2.1.17 HU-17 – Buscar o filtrar tareas por estado o nombre

**Descripción**  
Como colaborador de un trabajo, quiero poder buscar tareas por nombre y filtrarlas por estado o dificultad, para encontrar rápidamente las tareas relevantes en proyectos con muchas tareas.

**Criterios de aceptación**
- Existe una barra de búsqueda que filtra tareas en tiempo real por nombre.
- Se puede filtrar por estado: todas, completadas, pendientes, en progreso.
- Se puede filtrar por dificultad: SIMPLE, MEDIA, ALTA.
- Los filtros son combinables (ej: buscar 'login' entre tareas ALTA pendientes).
- Si no hay resultados, se muestra un mensaje 'No se encontraron tareas'.

---

### 2.1.18 HU-18 – Dejar comentarios en una tarea

**Descripción**  
Como colaborador de un trabajo, quiero poder dejar comentarios en las tareas, para comunicar avances, dudas o aclaraciones directamente en el contexto de cada tarea sin necesidad de canales externos.

**Criterios de aceptación**
- Cada tarea tiene una sección de comentarios visible en la vista de detalle.
- Cualquier colaborador del trabajo puede escribir y publicar comentarios.
- Los comentarios muestran el autor y la fecha/hora de publicación.
- Los comentarios se ordenan del más antiguo al más reciente.
- Un comentario no puede publicarse vacío

---

### 2.1.19 HU-19 – Calendario

**Descripción**  
Como líder de un trabajo, quiero visualizar las tareas del trabajo en un calendario mensual, para planificar mejor los plazos de entrega e identificar de un vistazo semanas con alta carga de trabajo.

**Criterios de aceptación**
- Existe una vista de calendario accesible desde el detalle del trabajo.
- Cada tarea con fecha de inicio o fecha final aparece como evento en el calendario.
- Las tareas completadas se muestran con un estilo visual diferenciado.
- Las tareas vencidas se resaltan en el calendario.
- Al hacer clic en un evento, se muestra el nombre y la dificultad de la tarea.

---

### 2.1.20 HU-20 – Centralizar verificacion de permisos con Strategy

**Descripción**  
Como sistema, quiero que las reglas de acceso por rol (solo LIDER, LIDER o EDITOR) esten encapsuladas en clases intercambiables PermisoStrategy, para eliminar los bloques de logica duplicados que hoy existen en CustomTrabajoDetailsService, CustomInvitacionDetailsService y TareaController

**Criterios de aceptación**
- Existe strategy/PermisoStrategy.java con el metodo boolean tienePermiso(ColaboradorTrabajo) y Javadoc que explica el patron.
- Existe strategy/SoloLiderStrategy.java anotada con @component que retorna true solo para rol LIDER.
- Existe strategy/LiderOEditorStrategy.java anotada con @component que retorna true para LIDER o EDITOR.
- CustomTrabajoDetailsService expone verificarPermiso(Long trabajoId, String username, PermisoStrategy strategy) y lo usa en eliminarColaborador().
- CustomInvitacionDetailsService.cancelar() usa verificarPermiso(..., liderOEditorStrategy); el bloque puedeGestionar ha sido eliminado.
- TareaController inyecta LiderOEditorStrategy y usa verificarPermiso() en formularioEditar() y guardarEdicion(); no existe ninguna llamada a puedeEditarTarea().
- Busqueda en el repositorio confirma cero bloques anyMatch de verificacion de rol fuera de las clases Strategy.
- La aplicacion arranca sin errores y los permisos funcionan igual que antes del refactor.

---

### 2.1.21 HU-21 – Implementar Builder para tareas

**Descripción**  
Como desarrollador del equipo, quiero una clase TareaBuilder que permita construir objetos Tarea de forma encadenada y que valide que el nombre no este vacio y que la fecha final no sea anterior a la inicial antes de crear el objeto, para prevenir tareas con datos inconsistentes desde el origen.

**Criterios de aceptación**
- Existe builder/TareaBuilder.java en el paquete com.example.entregaya.builder.
- La clase tiene metodos fluidos para los 7 campos de Tarea: nombre(), descripcion(), fechaInicio(), fechaFinal(), dificultad(), trabajo() y responsables().
- Cada metodo retorna this para permitir encadenamiento (method chaining).
- build() lanza IllegalStateException con mensaje claro si el nombre es nulo o en blanco.
- build() lanza IllegalStateException si fechaFinal es anterior a fechaInicio cuando ambas estan presentes.
- build() retorna un objeto Tarea completamente configurado con todos los campos asignados correctamente.
- El archivo compila sin errores con ./mvnw compile.

---

### 2.1.22 HU-22 – Integrar el Builder de tarea en servicio y controlador

**Descripción**  
Como lider de un trabajo, quiero que al crear o editar una tarea el sistema use TareaBuilder para construir el objeto con validaciones automaticas, para que los errores de datos se detecten antes de llegar a la base de datos y el mensaje de error llegue al formulario de forma clara.

**Criterios de aceptación**
- CustomTareaDetailsService.crearTarea() instancia TareaBuilder, encadena los campos y llama a build() en lugar de asignar campos manualmente.
- CustomTareaDetailsService.editarTarea() tambien usa TareaBuilder para reconstruir el objeto actualizado.
- TareaController captura IllegalStateException proveniente del Builder y redirige con el mensaje de error como flash attribute.
- El formulario CrearTarea.html muestra el mensaje de error al usuario cuando los datos son invalidos.
- Una tarea valida se crea y guarda correctamente en la base de datos usando el flujo con Builder.
- No existen asignaciones directas de campos de Tarea (tarea.setNombre(), tarea.setDescripcion(), etc.) en el servicio para los flujos de creacion y edicion.

---

### 2.1.23 HU-23 – Crear Dashboard facade y Dashboard DTO

**Descripción**  
Como desarrollador, quiero una clase DashboardFacade que encapsule los calculos de trabajos activos, progresos, proximos a vencer, tareas vencidas e invitaciones pendientes, para sacar esa logica del controlador y exponerla a traves de un unico punto de acceso.

**Criterios de aceptación**
- Existe dto/DashboardDTO.java con los campos: trabajosActivos, progresos, totalTrabajos, completados, proximosVencer, tareasVencidas, invitaciones.
- Existe facade/DashboardFacade.java anotada con @component que inyecta CustomTrabajoDetailsService, CustomTareaDetailsService y CustomInvitacionDetailsService.
- DashboardFacade tiene el metodo publico DashboardDTO getDashboardData(String username).
- getDashboardData() encapsula toda la logica de filtrado (trabajos activos, proximos a vencer en 7 dias, conteo de tareas vencidas) que hoy vive en el controlador.
- La clase compila sin errores con ./mvnw compile.
- Un test manual llamando a getDashboardData() retorna datos coherentes con los que hoy muestra el dashboard.

---

### 2.1.24 HU-24 – Refactorizar DashboardFacade y AuthController

**Descripción**  
Como usuario autenticado, quiero que el dashboard siga mostrando mis trabajos activos, progreso, proximos a vencer, tareas vencidas e invitaciones pendientes exactamente igual que antes, mientras que como desarrollador quiero que AuthController solo tenga una dependencia (DashboardFacade) y el metodo dashboard() no supere 5 lineas de codigo.

**Criterios de aceptación**
- AuthController solo inyecta DashboardFacade en su constructor; los 4 servicios anteriores han sido eliminados.
- El metodo dashboard() tiene como maximo 5 lineas de codigo: obtener DTO, agregar atributos al modelo y retornar la vista.
- La plantilla dashboard.html referencia los campos del DashboardDTO correctamente (sin errores de Thymeleaf).
- El dashboard muestra los mismos trabajos activos, progresos, proximos a vencer, tareas vencidas e invitaciones que antes del refactor.
- La aplicacion arranca sin errores y el login redirige al dashboard correctamente.
- No existe logica de negocio (streams, filtros, calculos de fechas) dentro del metodo dashboard() del controlador.

---

### 2.1.25 HU-25 – Duplicar trabajo como plantilla

**Descripción**  
Como líder de un trabajo, quiero duplicar un trabajo existente como plantilla, para crear rápidamente nuevos proyectos con la misma estructura sin comenzar desde cero.

**Criterios de aceptación**
- El sistema ofrece un botón '✦ Duplicar como plantilla' visible únicamente para colaboradores con rol LIDER en la vista de lista de trabajos.
- Al duplicar, se crea un nuevo Trabajo con el mismo nombre seguido de (copia), misma descripción y mismas tareas (en estado no-completada).
- Los colaboradores del trabajo original NO se copian al nuevo trabajo; el creador queda como único miembro con rol LIDER.
- Si el nombre generado ya existe, el sistema agrega un sufijo numérico incremental (ej. 'Proyecto (copia) 2').
- El endpoint POST /trabajos/{id}/clonar retorna HTTP 201 con el objeto del nuevo trabajo en formato JSON.
- Si el usuario autenticado no es LIDER del trabajo original, el endpoint retorna HTTP 403 Forbidden.

---

### 2.1.26 HU-26 – Visualizar progreso del trabajo

**Descripción**  
Como estudiante quiero visualizar el progreso de mi trabajo para saber qué tareas están pendientes o finalizadas.

**Criterios de aceptación**
- El estudiante puede ver la lista de tareas del trabajo.
- El sistema muestra qué tareas están pendientes o completadas.
- El sistema muestra el progreso general del trabajo.
- El estudiante puede identificar fácilmente el estado de cada tarea.

---

### 2.1.26 HU-26 – Clonar tarea dentor de un trabajo

**Descripción**  
Como colaborador con rol EDITOR o LIDER dentro de un trabajo, quiero clonar una tarea existente dentro del mismo trabajo, para reutilizar su configuración (nombre, descripción, dificultad, responsables) en tareas repetitivas sin reescribir manualmente cada campo.

**Criterios de aceptación**
- El botón Clonar tarea aparece en la vista detalle_tarea.html solo para usuarios con rol EDITOR o LIDER en el trabajo.
- Al clonar, se crea una nueva Tarea con nombre '[Copia] ', misma descripción, dificultad y responsables; completada=false, fechaInicio y fechaFinal en null.
- La tarea clonada queda asociada al mismo Trabajo que la original.
- El endpoint POST /trabajos/{wId}/tareas/{tId}/clonar retorna HTTP 201 con la nueva tarea serializada.
- Si el usuario no tiene permiso EDITOR/LIDER, el endpoint retorna HTTP 403.
- La copia se refleja inmediatamente en la lista de tareas del trabajo sin recargar la página.

---

### 2.1.27 HU-27 – Notificar al cambiar un estado de una tareao

**Descripción**  
Como colaborador asignado como responsable de una tarea, quiero recibir una notificación interna cuando dicha tarea sea marcada como completada o revertida, para mantenerme informado del avance del trabajo sin necesidad de revisar constantemente la vista de detalle.

**Criterios de aceptación**
- Cuando cualquier usuario marca una tarea como completada (o la revierte), todos los responsables de esa tarea reciben una notificación interna.
- La notificación incluye: nombre de la tarea, nombre del trabajo, nuevo estado, fecha y hora del evento, y quién realizó el cambio.
- Las notificaciones aparecen en el dashboard del usuario receptor con un indicador visual de 'no leída' (badge con contador).
- El usuario puede marcar una notificación como leída; el badge se actualiza en consecuencia.
- El mecanismo de notificación es desacoplado: agregar o quitar observers no requiere modificar CustomTareaDetailsService.
- Si una tarea no tiene responsables, el evento se registra igualmente pero no se genera ninguna notificación.

---

### 2.1.28 HU-28 – Alertar al equipo por cambio en el equipo de trabajo

**Descripción**  
Como miembro activo de un trabajo, quiero recibir una notificación interna cuando un nuevo integrante se une al trabajo o un miembro lo abandona, para mantener al equipo al tanto de los cambios en su composición sin depender de comunicación externa.

**Criterios de aceptación**
- Cuando un usuario acepta una invitación y se une a un trabajo, todos los miembros existentes reciben una notificación: ' se unió al trabajo '.
- Cuando un miembro abandona un trabajo (o es removido por el LIDER), los demás miembros activos reciben la notificación correspondiente.
- Las notificaciones de membresía se distinguen visualmente de las de tarea en el dashboard (ícono o color diferente).
- El nuevo miembro NO recibe notificación de su propio ingreso.
- El mecanismo usa la misma infraestructura Observer de HU-3 (TareaObserver se generaliza o se crea MiembroObserver reutilizando Notificacion).
- Si el trabajo tiene solo un miembro (el LIDER) y no hay más, no se genera ninguna notificación.

---

### 2.1.29 HU-29 – Etiqueta dinamica de urgencia en tareas

**Descripción**  
Como colaborador de un trabajo, quiero ver una etiqueta de urgencia dinámica en cada tarea (Normal / Próxima / Urgente / Vencida) según su fecha de cierre, para priorizar visualmente mis tareas sin necesidad de revisar fechas manualmente.

**Criterios de aceptación**
- Las tareas se etiquetan automáticamente según su fechaFinal: Normal (>7 días), Próxima (entre 3 y 7 días), Urgente (0 a 2 días), Vencida (fecha pasada y no completada).
- Las tareas ya completadas no muestran etiqueta de urgencia (o muestran 'Completada' en verde).
- Las tareas sin fechaFinal muestran la etiqueta 'Sin fecha' en color neutro.
- La etiqueta se genera en la capa de servicio mediante decoradores, NO con lógica if-else en las plantillas Thymeleaf.
- El sistema de decoradores es extensible: agregar un nuevo nivel de urgencia requiere solo crear una nueva clase decoradora, sin modificar las existentes.
- Las etiquetas son visibles en la vista lista de tareas del detalle de trabajo (detalle.html) y en la vista detalle_tarea.html.

---

### 2.1.30 HU-30 – Diagrama de componentes

**Descripción**  
Como desarrollador del equipo de EntregaYa, quiero elaborar el diagrama de componentes UML que muestre la estructura de capas del sistema (Controller, Service, Repository, Model/DTO y Config), sus interfaces provistas y requeridas, las dependencias entre capas y el rol transversal de Spring Security, en notación UML 2.x, para que el equipo disponga de una referencia visual clara de la arquitectura en capas que facilite la detección de dependencias circulares, el análisis del impacto de cambios y el onboarding de nuevos integrantes al proyecto.

**Criterios de aceptación**
- El diagrama muestra las 5 capas del sistema como paquetes UML: Controller, Service, Repository, Model/DTO y Config.
- Cada capa contiene sus componentes principales: p. ej. Controller incluye TrabajoController, TareaController, AuthController, NotificacionController; Service incluye CustomTrabajoDetailsService, CustomTareaDetailsService, etc.
- Las dependencias entre capas están representadas con flechas de uso UML (línea discontinua con punta abierta): Controller → Service, Service → Repository, Service → Model.
- El diagrama verifica que no existen dependencias inversas ni circulares (p. ej. Service no depende de Controller).
- Spring Security (SecurityConfig, DaoAuthenticationProvider) está representado como componente transversal que intercepta las peticiones antes de llegar a los Controllers.
- Los patrones estructurales con rol de componente (DashboardFacade, TareaDecoratorFactory, PermisosStrategy) están identificados con su estereotipo dentro de su capa correspondiente.
- El diagrama incluye las interfaces relevantes: TareaObserver, PermisosStrategy, TareaPrototype y TrabajoPrototype.
- El diagrama está justificado con un párrafo que explica las decisiones de la arquitectura en capas y las razones para el sentido único de dependencias.

---

### 2.1.31 HU-31 – Diagrama de despliegue

**Descripción**  
Como arquitecto técnico del proyecto EntregaYa, quiero elaborar y documentar el diagrama de despliegue UML del sistema, mostrando los nodos de infraestructura (servidor de aplicación Spring Boot, servidor PostgreSQL, navegador del cliente), los artefactos desplegados (.jar), los protocolos de comunicación (HTTP/8081, JDBC/5432) y las dependencias entre componentes físicos, para que el equipo de desarrollo y operaciones disponga de una referencia visual clara de la arquitectura de despliegue, facilitando la configuración de entornos, la detección de cuellos de botella y las decisiones de escalabilidad futura.

**Criterios de aceptación**
- El diagrama incluye el nodo 'Cliente' (navegador) con el artefacto de presentación (templates Thymeleaf).
- El diagrama incluye el nodo 'Servidor de Aplicación' con el artefacto entregaya.jar (Spring Boot en puerto 8081).
- El diagrama incluye el nodo 'Servidor de Base de Datos' con PostgreSQL en puerto 5432.
- Las comunicaciones están etiquetadas: HTTP sobre puerto 8081 entre cliente y servidor, JDBC sobre puerto 5432 entre Spring Boot y PostgreSQL.
- El diagrama refleja que Spring Security intercepta las peticiones HTTP antes de llegar a los controladores.
- Los artefactos (.jar, templates HTML) están representados como componentes dentro de sus nodos.
- El diagrama está justificado con un párrafo que explica la decisión de arquitectura monolítica vs. microservicios.
- El diagrama cumple la notación UML 2.x para diagramas de despliegue.

---

### 2.1.32 HU-32 – Diagrama de clases

**Descripción**  
Como desarrollador del equipo de EntregaYa, quiero elaborar el diagrama de clases UML del dominio que incluya las 7 entidades JPA con sus atributos, relaciones y cardinalidades, y los 6 patrones de diseño GoF implementados (Builder, Prototype, Decorator, Facade, Observer y Strategy) con sus interfaces y clases concretas, en notación UML 2.x, para que el equipo tenga una referencia visual precisa de la estructura estática del dominio y los patrones aplicados, facilitando el onboarding de nuevos miembros, la toma de decisiones de refactoring y la documentación oficial del proyecto.

**Criterios de aceptación**
- El diagrama incluye las 7 entidades JPA: User, Trabajo, Tarea, ColaboradorTrabajo, Invitacion, Notificacion y Comentario.
- Las relaciones de cardinalidad están correctamente representadas: Trabajo 1..* ColaboradorTrabajo, Trabajo 1..* Tarea, Tarea .. User (tabla tarea_responsables), Tarea 1..* Comentario, User 1..* Notificacion.
- La entidad ColaboradorTrabajo muestra su clave compuesta (trabajoId + userId) y el enum Rol (LIDER, EDITOR, COLABORADOR) como tipo de atributo.
- El diagrama muestra el patrón Builder con TareaBuilder y su relación de creación hacia Tarea.
- El diagrama muestra el patrón Prototype con las interfaces TareaPrototype y TrabajoPrototype y sus implementaciones en Tarea y Trabajo.
- El diagrama muestra el patrón Decorator con la interfaz TareaInfo, la clase base TareaInfoBase y los 5 decoradores concretos (CompletadaDecorator, ProximaDecorator, SinFechaDecorator, UrgenteDecorator, VencidaDecorator).
- El diagrama muestra los patrones Facade (DashboardFacade), Observer (TareaObserver + NotificacionObserver) y Strategy (PermisosStrategy + LiderOEditorStrategy + SoloLiderStrategy) con sus relaciones.
- Cada patrón está identificado con un estereotipo UML o nota aclaratoria, y el diagrama incluye una justificación de las decisiones de diseño.

---

### 2.1.33 HU-33 – Diagramas ER y EBC

**Descripción**  
Como desarrollador y analista de datos del proyecto EntregaYa, quiero elaborar el diagrama entidad-relación (ER) de la base de datos PostgreSQL con todas sus tablas, columnas, tipos, claves primarias, foráneas e índices, y además crear el diagrama de comunicación EBC para los flujos más críticos del sistema (cambio de estado de tarea con disparo del Observer de Notificación, y flujo de autenticación con Spring Security), para que el equipo disponga de documentación precisa de la capa de persistencia para optimizar consultas, planificar migraciones de esquema, y que los flujos de comunicación críticos estén documentados para facilitar el diagnóstico de errores y el diseño de pruebas de integración.

**Criterios de aceptación**
- El diagrama ER incluye las 8 tablas de la BD: users, trabajo, tarea, colaboradores, invitacion, notificacion, comentario, tarea_responsables.
- Cada tabla muestra sus columnas con tipo de dato PostgreSQL, restricciones NOT NULL, UNIQUE y DEFAULT.
- Las claves primarias (PK) y foráneas (FK) están representadas con la notación estándar ER.
- La tabla colaboradores muestra su clave compuesta (trabajoid + usersid) y el enum rol como VARCHAR.
- El diagrama EBC del flujo 'cambio de estado de tarea' muestra: TareaController → CustomTareaDetailsService → TareaObserver (interface) → NotificacionObserver → NotificacionRepository, con los mensajes de cada llamada.
- El diagrama EBC del flujo de autenticación muestra: Browser → Spring Security Filter → DaoAuthenticationProvider → CustomUserDetailsService → UserRepository, con los mensajes de cada paso.
- Cada diagrama EBC identifica claramente al iniciador de la comunicación y los objetos/componentes participantes.
- Ambos diagramas incluyen una justificación que explica por qué se eligieron esos flujos como críticos.

---

### 2.1.34 HU-34 – Pipeline CD

**Descripción**  
Como desarrollador del proyecto, quiero implementar un pipeline de despliegue continuo (CD) para el backend en Spring Boot, para automatizar la publicación del artefacto de la aplicación en GitHub Releases cada vez que se integren cambios a la rama principal.

**Criterios de aceptación**
- Existe un workflow en .github/workflows/cd-pipeline.yml para despliegue automático.
- El pipeline se ejecuta únicamente cuando hay un push a la rama main (incluyendo merges de pull requests).
- El proyecto se compila correctamente usando Maven con mvn clean package -DskipTests.
- Se genera el archivo .jar y se verifica su existencia antes de publicar.
- Se crea un GitHub Release automáticamente con el .jar adjunto y metadata del commit (SHA, autor, timestamp).
- El release es visible y descargable desde la pestaña Releases del repositorio.

---

### 2.1.35 HU-35 – Automatiozar merge de ramas a develop

**Descripción**  
Como desarrollador del proyecto quiero automatizar el merge de las ramas personales hacia la rama develop, para integrar cambios de forma rápida y segura sin intervención manual, siempre que no existan conflictos y el código haya sido validado correctamente.

**Criterios de aceptación**
- Existe un workflow en GitHub Actions que gestiona el auto-merge hacia la rama develop.
- El pipeline se ejecuta cuando se crea, actualiza o etiqueta un pull request hacia develop.
- El merge solo se realiza si el pull request no presenta conflictos.
- El merge solo se ejecuta si el pipeline de CI ha finalizado correctamente.
- El pull request debe tener el label automerge para activar la fusión automática.
- En caso de conflictos o errores en CI, el merge no se realiza.

---

### 2.1.36 HU-36 – Automatiozar paso a Done

**Descripción**  
Como miembro del equipo de desarrollo, quiero que los issues que sean cerrados se muevan automáticamente al estado “Done” en el tablero Kanban, para mantener actualizado el flujo de trabajo sin necesidad de intervención manual.
**Criterios de aceptación**
- Existe una automatización configurada en el tablero Kanban.
- Al cerrar un issue, su estado cambia automáticamente a “Done”.
- No se requiere intervención manual para actualizar el estado.
- La automatización funciona correctamente en diferentes issues del proyecto.

---

## Actores
- **Estudiante:** Usuario principal de la plataforma que crea trabajos académicos, colabora con otros estudiantes y realiza seguimiento al progreso de las tareas.

---
