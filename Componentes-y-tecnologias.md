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

![Diagrama BD](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/DiagramaDBEntregaYaSprint10.png)


---

## 4.4 Automatización
### GitHub Actions
En el proyecto se implementaron múltiples workflows utilizando GitHub Actions, con el objetivo de automatizar procesos clave tanto del ciclo de desarrollo como de la gestión del proyecto.

---

### 1. Pipeline de Despliegue Continuo(CD)

#### ¿Qué hace?

Este pipeline se encarga de:

- Compilar el proyecto desarrollado en Spring Boot  
- Generar el archivo ejecutable `.jar`  
- Crear automáticamente una release en GitHub  
- Adjuntar el artefacto generado  

---

#### ¿Cuándo se ejecuta?

Se activa automáticamente cuando ocurre un:

- `push` a la rama `main`  
- `push` a la rama `develop`  

---

#### Dependencias necesarias

- Sistema operativo: `ubuntu-22.04`  
- Java 17 (Temurin)  
- Maven

---

#### Proceso de construcción

El pipeline realiza los siguientes pasos:

1. Descarga el código del repositorio  
2. Configura el entorno con Java 17  
3. Ejecuta la compilación del proyecto:

```
mvn clean package -DskipTests
```

4. Verifica la existencia del archivo `.jar` generado  
5. Obtiene dinámicamente la versión del proyecto  
6. Genera una release automática con el artefacto  

---

#### ¿Qué problema resuelve?

Permite automatizar la generación de artefactos del proyecto sin intervención manual, asegurando que cada cambio relevante genere una versión ejecutable.

---

#### ¿Qué beneficios aporta?

- Automatización del build  
- Generación automática de versiones  
- Trazabilidad de cambios mediante releases  
- Reducción de errores manuales  

---

### 2. Pipeline de Integración continua (CI) - Auto-Merge hacia develop

#### ¿Qué hace?

Este workflow habilita el merge automático de pull requests hacia la rama `develop`, siempre que se cumplan las condiciones establecidas.

El proceso utiliza el comando:
```
gh pr merge --auto
```
lo que delega en GitHub la decisión final del merge.

---

#### ¿Cuándo se ejecuta?

Se activa cuando ocurre un evento sobre un pull request hacia `develop`:

- Creación (`opened`)  
- Actualización (`synchronize`)  
- Reapertura (`reopened`)  
- Asignación de label (`labeled`)  

---

#### Condiciones para el merge

El merge automático solo se habilita si:

- El pull request contiene el label `automerge`  
- No existen conflictos  
- Los checks de CI se ejecutan correctamente  

---

#### ¿Qué problema resuelve?

Evita la necesidad de realizar merges manuales desde ramas personales hacia `develop`, reduciendo errores humanos y mejorando la eficiencia del equipo.

---

#### ¿Qué beneficios aporta?

- Integración continua automatizada   
- Validación automática de conflictos  
- Dependencia de checks de calidad (CI)  
- Flujo de trabajo más ágil  

---

### 3. Validación de Historias de Usuario (Automatización del proyecto kamban)

#### ¿Qué hace?

Este workflow valida automáticamente que los issues etiquetados como `user-story` cumplan con una estructura mínima definida.

---

#### ¿Cuándo se ejecuta?

Se activa cuando un issue es:

- Creado (`opened`)  
- Editado (`edited`)  

---

#### Validaciones realizadas

- Presencia de la estructura:
  - “Como”  
  - “quiero”  
  - “para”  
- Inclusión de la sección INVEST  
- Inclusión de criterios de aceptación  
- Inclusión de Definition of Done  
- Longitud mínima del contenido  

---

#### ¿Qué problema resuelve?

Evita la creación de historias de usuario incompletas o mal estructuradas.

---

#### ¿Qué beneficios aporta?

- Mejora la calidad de los requisitos  
- Estandariza la documentación  
- Facilita la comprensión del equipo  

---

### 4. Cambio de estado de issues (Automatización del proyecto kamban)

Además de los workflows de Actions, se implementó una automatización en el tablero de proyecto.

---

#### ¿Qué hace?

Automáticamente actualiza el estado de los issues en el tablero Kanban.

---

#### Comportamiento implementado

- Cuando un issue es cerrado  
- Su estado cambia automáticamente a:

```
Done
```

---

#### ¿Qué problema resuelve?

Evita la actualización manual del estado de los issues en el tablero.

---

#### ¿Qué beneficios aporta?

- Mantiene el tablero actualizado en tiempo real  
- Reduce trabajo manual  
- Mejora la visibilidad del progreso del proyecto  

---

### 5. Generación automática de reporte de sprint (Automatización del proyecto Kanban)

#### ¿Qué hace?

Este workflow genera automáticamente un reporte en formato Markdown con el estado del sprint actual, incluyendo:

- Issues completados y pendientes  
- Historias de usuario (identificadas por prefijo HU-)  
- Métricas por usuario asignado  
- Porcentaje de cumplimiento del sprint  

El reporte se guarda en el repositorio dentro de la carpeta:
```
docs/reporte/
```

---

#### ¿Cuándo se ejecuta?

Se ejecuta automáticamente:

- Cada sábado a las 12:00 PM (hora Colombia)  

También puede ejecutarse manualmente mediante:

- `workflow_dispatch`  

---

#### ¿Cómo funciona?

El pipeline realiza los siguientes pasos:

1. Consulta el Project Kanban mediante la API GraphQL de GitHub  
2. Obtiene todos los issues y sus campos (incluyendo el campo Sprint de tipo Iteration)  
3. Detecta automáticamente el sprint activo según fechas  
4. Filtra los issues pertenecientes a ese sprint  
5. Clasifica los issues en:
   - Completados (closed)  
   - Pendientes (open)  
6. Identifica historias de usuario mediante el prefijo HU-  
7. Calcula métricas por usuario  
8. Genera un archivo `.md` con el reporte  
9. Realiza commit automático del archivo en el repositorio  

---

#### Dependencias necesarias

- GitHub CLI (`gh`)  
- Node.js (ejecución de script interno)  
- Personal Access Token (PAT) con permisos:
  - `repo`  
  - `read:org`  
  - `project`  

---

#### ¿Qué problema resuelve?

Permite obtener una visión clara del estado del sprint sin necesidad de revisar manualmente el tablero Kanban, centralizando la información en un reporte automático.

---

#### ¿Qué beneficios aporta?

- Automatización del seguimiento del sprint  
- Mejora en la visibilidad del progreso del equipo  
- Generación de evidencia para entregas académicas  
- Reducción del análisis manual del tablero  
- Integración directa con el flujo de trabajo del proyecto  

---
### SonarQube

### Docker
Se utiliza **Docker** para contenerizar los servicios del sistema, facilitando la ejecución del entorno de desarrollo.

En particular se dockerizan:

- **PostgreSQL** (base de datos)
- **pgAdmin** (herramienta de administración de la base de datos)
