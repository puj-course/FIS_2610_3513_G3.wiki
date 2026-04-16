# 4. Componentes y Tecnologías

## 4.1 Frontend

### Tecnología utilizada
El frontend del sistema utiliza **HTML y CSS** para la construcción de la interfaz web.

### Responsabilidades
Las vistas están definidas mediante plantillas HTML ubicadas en la carpeta `resources/templates`.  
Cada vista incluye:

- **HTML:** estructura de la página y componentes de la interfaz que permiten al usuario interactuar con la plataforma.
- **CSS:** definición del diseño visual de la aplicación, proporcionando una interfaz clara y organizada para el usuario.

Las principales vistas del sistema incluyen:

- `login.html`
- `register.html`
- `dashboard.html`
- carpeta `trabajos/`

---

## 4.2 Backend

El backend está desarrollado utilizando **Java y Spring Boot**, siguiendo una arquitectura en capas basada en el patrón **MVC (Modelo–Vista–Controlador)**.

### Servicios
La capa de servicios implementa la lógica de negocio del sistema.  
Estos servicios gestionan las operaciones relacionadas con los usuarios, los trabajos y las tareas.

Entre los servicios principales se encuentran:

- `CustomUserDetailsService`
- `CustomTareaDetailsService`
- `CustomTrabajoDetailsService`

### Controladores
Los controladores se encargan de manejar las peticiones HTTP provenientes del frontend y delegar las operaciones a la capa de servicios.

El sistema cuenta con controladores para cada entidad principal:

- `AuthController`
- `TareaController`
- `TrabajoController`

### Lógica de negocio
La lógica del sistema se basa en la organización del trabajo académico:

- Un **usuario** puede tener múltiples **trabajos**.
- Cada **trabajo** contiene una lista de **tareas**.
- Las tareas deben completarse antes de una fecha determinada.
- El sistema permite gestionar el progreso de los trabajos y sus tareas asociadas.

---

## 4.3 Base de Datos

### Motor de Base de Datos
El sistema utiliza **PostgreSQL** como sistema de gestión de base de datos relacional.

### Modelo de datos
El modelo de datos se basa en un **modelo Entidad–Relación**, donde se representan las entidades principales del sistema y sus relaciones.

### Relaciones

![Diagrama de base de datos EntregaYa](https://github.com/user-attachments/assets/75ab6393-4ea0-4857-8963-c9ce901b3545)

---

## 4.4 Automatización
### GitHub Actions
### SonarQube

### Docker
Se utiliza **Docker** para contenerizar los servicios del sistema, facilitando la ejecución del entorno de desarrollo.

En particular se dockerizan:

- **PostgreSQL** (base de datos)
- **pgAdmin** (herramienta de administración de la base de datos)
