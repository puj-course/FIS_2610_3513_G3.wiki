# Arquitectura y Diseño

## Estilo arquitectónico

El sistema **EntregaYa** utiliza una arquitectura basada en el patrón **MVC (Modelo–Vista–Controlador)** implementada mediante el framework **Spring Boot**.  
Este estilo arquitectónico permite separar la lógica de negocio, la gestión de datos y la interfaz de usuario, facilitando la organización del código y el mantenimiento del sistema.

La aplicación sigue una arquitectura de capas típica en aplicaciones web empresariales:

- **Capa de presentación (View):** Encargada de la interfaz de usuario mediante plantillas HTML.
- **Capa de control (Controller):** Gestiona las peticiones HTTP y coordina la comunicación entre la vista y la lógica de negocio.
- **Capa de servicio (Service):** Contiene la lógica de negocio del sistema.
- **Capa de acceso a datos (Repository):** Permite la interacción con la base de datos.
- **Capa de modelo (Model):** Representa las entidades del sistema.

---

## Justificación

La arquitectura MVC fue seleccionada debido a que permite una clara separación de responsabilidades dentro del sistema. Esto facilita el mantenimiento, la escalabilidad y la colaboración entre los miembros del equipo de desarrollo.

Además, el uso de **Spring Boot** proporciona herramientas integradas para la gestión de dependencias, la seguridad del sistema y la conexión con bases de datos, lo que reduce la complejidad del desarrollo y mejora la organización del proyecto.

Esta arquitectura también permite modificar o extender componentes del sistema sin afectar significativamente a otras partes de la aplicación.

<img width="2122" height="3060" alt="Diagrama en blanco" src="https://github.com/user-attachments/assets/a6b349f3-b4f7-44f1-824d-e316b09fd4fc" />

---

## Patrones de diseño utilizados

Durante el desarrollo del sistema se utilizan varios patrones de diseño comunes en aplicaciones basadas en Spring Boot:

**MVC (Model–View–Controller)**  
Permite separar la lógica de negocio, la interfaz de usuario y la gestión de datos.

## Separación de capas

La estructura del proyecto refleja claramente la separación de responsabilidades entre las diferentes capas del sistema:

**config/**  
Contiene configuraciones del sistema, incluyendo seguridad y manejo de contraseñas.

**controller/**  
Gestiona las peticiones HTTP provenientes de la interfaz web y dirige las solicitudes hacia la lógica del sistema.

**service/**  
Implementa la lógica de negocio y coordina las operaciones entre controladores y repositorios.

**repository/**  
Permite la interacción con la base de datos mediante interfaces que gestionan las operaciones CRUD.

**model/**  
Define las entidades principales del sistema, como usuarios, tareas y trabajos.

**templates/**  
Contiene las vistas HTML que conforman la interfaz de usuario del sistema.

Esta organización permite mantener el sistema modular, escalable y fácil de mantener.