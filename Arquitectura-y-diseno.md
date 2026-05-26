# 3 Arquitectura y Diseño
 
## 3.1 Estilo arquitectónico
 
El sistema **EntregaYa** utiliza una arquitectura basada en el patrón **MVC (Modelo–Vista–Controlador)** implementada mediante el framework **Spring Boot 3.5** con Java 17.
 
Este estilo arquitectónico permite separar la lógica de negocio, la gestión de datos y la interfaz de usuario, facilitando la organización del código y el mantenimiento del sistema.
 
La aplicación sigue una arquitectura de capas típica en aplicaciones web empresariales:
 
- **Capa de presentación (View):** Interfaz de usuario construida con plantillas Thymeleaf y soporte de Spring Security para control de acceso en vistas.
- **Capa de control (Controller):** Gestiona las peticiones HTTP y coordina la comunicación entre la vista y la lógica de negocio (`AuthController`, `TareaController`, `TrabajoController`, `PerfilController`, `InvitacionController`, `NotificacionController`).
- **Capa de servicio (Service):** Contiene la lógica de negocio del sistema (`CustomTareaDetailsService`, `CustomTrabajoDetailsService`, `CustomUserDetailsService`, `PdfExportService`, etc.).
- **Capa de acceso a datos (Repository):** Permite la interacción con la base de datos mediante interfaces JPA que gestionan las operaciones CRUD (`TareaRepository`, `TrabajoRepository`, `UserRepository`, entre otros).
- **Capa de modelo (Model):** Representa las entidades del sistema: `Tarea`, `Trabajo`, `User`, `Invitacion`, `Notificacion`, `Comentario`, `HistorialEvento`, `ColaboradorTrabajo`.
---
 
## 3.2 Justificación
 
La arquitectura MVC fue seleccionada porque permite una clara separación de responsabilidades dentro del sistema, facilitando el mantenimiento, la escalabilidad y la colaboración entre miembros del equipo de desarrollo.
 
El uso de **Spring Boot** proporciona herramientas integradas para la gestión de dependencias, la seguridad del sistema (Spring Security) y la conexión con bases de datos, reduciendo la complejidad del desarrollo. La integración con **JPA/Hibernate** permite un manejo eficiente de las entidades y las consultas a la base de datos **PostgreSQL** en producción, con **H2 en memoria** para pruebas.
 
Esta arquitectura también permite modificar o extender componentes del sistema sin afectar significativamente a otras partes de la aplicación.
 
---
 
## 3.3 Patrones de diseño utilizados
 
Durante el desarrollo de EntregaYa se implementaron múltiples patrones GoF (Gang of Four) organizados según su categoría:
 
### Patrones de Comportamiento
 
**MVC (Model–View–Controller)**
Patrón estructural base del sistema. Separa la lógica de negocio (Service), la interfaz de usuario (Thymeleaf templates) y la gestión de peticiones (Controller), coordinando el flujo de datos entre las tres capas.
 
**Observer**
Implementado en el paquete `observer/`. Permite que varios componentes reaccionen automáticamente ante cambios de estado en tareas y trabajos sin acoplamiento directo. Los observers activos son:
 
- `MiembroNotificacionObserver` — genera notificaciones internas cuando cambia el estado de una tarea.
- `TareaHistorialObserver` — registra eventos en el historial de auditoría de cada tarea.
- `SmsMiembroObserver` — dispara el envío de SMS vía Twilio cuando ocurre un evento relevante.
- `TrabajoObserver` y `TareaObserver` — interfaces base del mecanismo de suscripción.
**Strategy**
Implementado en el paquete `strategy/`. Permite intercambiar en tiempo de ejecución la política de permisos aplicada a un usuario sobre un trabajo:
 
- `Permisostrategy` — interfaz base de la estrategia.
- `Lideroeditorstrategy` — permisos para roles de líder o editor.
- `Sololiderstrategy` — permisos exclusivos para el rol de líder.
### Patrones Creacionales
 
**Builder**
Implementado en `builder/TareaBuilder.java`. Facilita la construcción de objetos `Tarea` complejos paso a paso, evitando constructores con múltiples parámetros y garantizando objetos en estado consistente.
 
**Prototype**
Implementado en el paquete `prototype/` con `TareaPrototype` y `TrabajoPrototype`. Permite clonar tareas y trabajos existentes como punto de partida para crear nuevos elementos, reutilizando configuraciones ya definidas.
 
### Patrones Estructurales
 
**Decorator**
Implementado en el paquete `decorator/`. Añade comportamiento dinámico a los objetos `TareaInfo` sin modificar su clase base:
 
- `TareaInfoBase` — implementación concreta base.
- `CompletadaDecorator`, `UrgenteDecorator`, `ProximaDecorator`, `VencidaDecorator`, `SinFechaDecorator` — cada uno agrega lógica de presentación y etiquetado según el estado de la tarea.
- `TareaDecoratorFactory` — fábrica que selecciona y aplica el decorador correspondiente según el estado actual de la tarea.
**Facade**
Implementado en `facade/DashboardFacade.java`. Ofrece una interfaz unificada y simplificada que consolida datos de múltiples servicios (`CustomTrabajoDetailsService`, `CustomTareaDetailsService`, `CustomInvitacionDetailsService`, `NotificacionRepository`) para construir el objeto `DashboardDTO`. De este modo, el controlador no necesita interactuar directamente con cada servicio.
 
---
 
## 3.4 Separación de capas
 
La estructura del proyecto refleja claramente la separación de responsabilidades:
 
**`config/`**
Configuraciones del sistema: seguridad (`SecurityConfig`), encriptación de contraseñas (`PasswordConfig`) y registro de interceptores HTTP (`WebMvcConfig`).
 
**`controller/`**
Gestiona las peticiones HTTP provenientes de la interfaz web y dirige las solicitudes hacia la lógica del sistema.
 
**`service/`**
Implementa la lógica de negocio y coordina las operaciones entre controladores y repositorios. Incluye servicios de exportación PDF (`PdfExportService`), recordatorios programados (`RecordatorioScheduler`) y notificaciones SMS (`TwilioSmsService`).
 
**`repository/`**
Interacción con la base de datos mediante interfaces JPA con operaciones CRUD y consultas personalizadas `@Query`.
 
**`model/`**
Define las entidades principales del sistema: `Tarea`, `Trabajo`, `User`, `Invitacion`, `Notificacion`, `Comentario`, `HistorialEvento`, `ColaboradorTrabajo`.
 
**`dto/`**
Data Transfer Objects que desacoplan las entidades JPA de la capa de presentación, transfiriendo solo los datos necesarios (`DashboardDTO`, `TareaCrearDTO`, `TareaEditarDTO`, `TrabajoCrearDTO`, etc.).
 
**`facade/`**
Simplifica el acceso a múltiples servicios desde los controladores.
 
**`observer/`, `strategy/`, `decorator/`, `builder/`, `prototype/`**
Implementaciones de los patrones GoF descritos en la sección 3.3.
 
**`interceptor/`**
Componentes transversales que actúan antes y después de cada petición HTTP (ver sección 3.5).
 
**`templates/`**
Vistas HTML con Thymeleaf que conforman la interfaz de usuario.
 
---
 
## 3.5 Técnicas de arquitectura orientadas al rendimiento
 
El sistema incorpora varias técnicas específicas para garantizar un comportamiento eficiente y monitoreable en producción.
 
### Interceptor de Latencia HTTP
 
**Clase:** `interceptor/LatenciaInterceptor.java`  
**Patrón:** Interceptor (variante del patrón Chain of Responsibility)
 
Implementa la interfaz `HandlerInterceptor` de Spring MVC y se registra sobre todas las rutas de la aplicación (excluyendo recursos estáticos). Su funcionamiento es el siguiente:
 
- En `preHandle`: almacena el timestamp de inicio en el atributo del request (`latencia_inicio_ms`).
- En `afterCompletion`: calcula la latencia total de la petición y la registra en el log junto con el método HTTP, la URI y el código de respuesta.
- Si la latencia supera el **umbral de 1 000 ms**, emite una advertencia de nivel `WARN`; de lo contrario, registra un mensaje de nivel `INFO`.
Esta técnica permite identificar endpoints lentos en producción sin instrumentación externa, sirviendo como base para futuras optimizaciones o alertas automáticas.
 
```
[LATENCIA] GET /trabajo/5/tareas → 243 ms [HTTP 200]
[LATENCIA] POST /tarea/crear → 1 340 ms (⚠ supera umbral de 1 000 ms) [HTTP 302]
```
 
### Procesamiento Asíncrono Programado (Scheduler)
 
**Clase:** `service/RecordatorioScheduler.java`  
**Técnica:** Tareas programadas con `@Scheduled`
 
Evita que la lógica de recordatorios de vencimiento se ejecute en cada petición de usuario. En su lugar, un job diario (cron `0 0 8 * * *`, todos los días a las 8:00 AM) consulta únicamente las tareas próximas a vencer en las próximas 24 horas, genera notificaciones internas y dispara SMS vía Twilio de forma batch. Esto reduce la carga en tiempo real y desacopla la lógica de notificación del flujo principal de la aplicación.
 
### Consultas JPA Optimizadas
 
**Paquete:** `repository/`  
**Técnica:** JPQL y consultas nativas con `@Query`
 
Los repositorios no dependen exclusivamente de los métodos genéricos de Spring Data JPA. Se definen consultas explícitas para casos donde el rendimiento es crítico:
 
- Consulta nativa SQL (`nativeQuery = true`) en `TareaRepository` para búsquedas por trabajo, evitando joins innecesarios generados por Hibernate.
- Consulta JPQL con `DISTINCT` y `JOIN` para filtrado por etiquetas.
- Consulta acotada por rango de fechas para tareas próximas a vencer, filtrando directamente en base de datos en lugar de cargar todas las tareas en memoria.
### Data Transfer Objects (DTO)
 
**Paquete:** `dto/`  
**Técnica:** Proyecciones y transferencia selectiva de datos
 
Los DTOs (`DashboardDTO`, `TareaCrearDTO`, `TareaEditarDTO`, `TrabajoCrearDTO`, `TrabajoEditarDTO`, `TareaConEtiquetaDTO`, etc.) evitan serializar entidades JPA completas hacia la vista. Esto reduce el volumen de datos transferidos, previene el problema de inicialización perezosa (`LazyInitializationException`) y protege la capa de modelo de la exposición directa.
 
### Gestión de Transacciones
 
**Anotación:** `@Transactional`  
**Técnica:** Demarcación declarativa de transacciones
 
Los métodos de servicio que realizan múltiples operaciones de escritura están anotados con `@Transactional`, garantizando atomicidad y evitando estados inconsistentes en base de datos ante fallos parciales. Esto también permite a Hibernate optimizar el flushing de cambios dentro de una misma unidad de trabajo.
 
### Logging Estructurado
 
**Herramienta:** SLF4J + Logback  
**Técnica:** Trazabilidad por niveles
 
El sistema utiliza logging por niveles (`INFO`, `WARN`, `DEBUG`, `TRACE`) en todas las capas. La configuración en `application.properties` activa `TRACE` en Spring MVC Web y `DEBUG` en Thymeleaf e Hibernate durante desarrollo, mientras que en producción se mantiene `INFO` como nivel raíz. Esto permite activar diagnósticos granulares sin modificar el código.
 
### Separación de Entornos y Base de Datos
 
**Técnica:** Perfiles de Spring (`@Profile`, `application-local.properties`)
 
El sistema usa **PostgreSQL** en producción (configurado vía variables de entorno en Docker) y **H2 en memoria** para pruebas unitarias e integración, garantizando aislamiento total entre entornos y tiempos de ejecución de pruebas mínimos.
 
---
 
## 3.6 Stack tecnológico
 
| Componente | Tecnología |
|---|---|
| Framework principal | Spring Boot 3.5 |
| Lenguaje | Java 17 |
| Plantillas | Thymeleaf + Spring Security Extras |
| Persistencia | Spring Data JPA + Hibernate |
| Base de datos (producción) | PostgreSQL |
| Base de datos (pruebas) | H2 (in-memory) |
| Seguridad | Spring Security 6 |
| Notificaciones SMS | Twilio SDK 10.1 |
| Exportación PDF | Apache PDFBox 2.0 |
| Build | Maven + Maven Checkstyle Plugin + JaCoCo |
| CI/CD | GitHub Actions |
| Contenedores | Docker + Docker Compose |
| Calidad de código | SonarCloud + Checkstyle |