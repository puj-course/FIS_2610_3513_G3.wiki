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

### 1. Pipeline de Despliegue Continuo (CD)

#### ¿Qué hace?

Este pipeline automatiza completamente el proceso de despliegue y publicación del proyecto.

Las tareas realizadas son:

- Verificar que el pipeline de CI haya finalizado exitosamente antes de desplegar  
- Compilar el proyecto desarrollado en Spring Boot  
- Ejecutar pruebas y validaciones  
- Generar el archivo ejecutable `.jar`  
- Construir y publicar una imagen Docker automáticamente en DockerHub  
- Crear automáticamente una release en GitHub  
- Adjuntar el artefacto `.jar` generado  
- Generar tags automáticos con versión y commit  
- Enviar notificaciones automáticas a Telegram sobre éxito o fallo del despliegue  

---

#### ¿Cuándo se ejecuta?

Se activa cuando ocurre:

- `push` a la rama `main`
- Ejecución manual mediante `workflow_dispatch`
- Finalización exitosa del workflow:
```yaml
CI - Pruebas y Cobertura
```

---

#### Dependencias necesarias

- Sistema operativo: `ubuntu-22.04`
- Java 17 (Temurin)
- Maven
- Docker
- DockerHub
- GitHub CLI
- Telegram Bot API

---

#### Proceso de construcción y despliegue

El pipeline realiza los siguientes pasos:

1. Verifica que el workflow de CI haya sido exitoso  
2. Descarga el código del repositorio  
3. Configura Java 17 y Maven  
4. Calcula dinámicamente la versión del proyecto y genera un tag automático  
5. Compila y ejecuta pruebas:

```bash
mvn clean verify
```

6. Genera el archivo `.jar`  
7. Publica el `.jar` como artefacto temporal del workflow  
8. Construye una imagen Docker multi-arquitectura (`amd64` y `arm64`)  
9. Publica automáticamente la imagen en DockerHub  
10. Crea automáticamente una GitHub Release  
11. Adjunta el `.jar` generado a la release  
12. Envía notificaciones automáticas a Telegram en caso de éxito o fallo  

---

#### ¿Qué problema resuelve?

Permite automatizar completamente el proceso de construcción, empaquetado y despliegue del sistema, evitando tareas manuales repetitivas y reduciendo errores humanos.

---

#### ¿Qué beneficios aporta?

- Automatización total del despliegue  
- Publicación automática de imágenes Docker  
- Integración con control de calidad mediante CI  
- Generación automática de releases y versionamiento  
- Reducción de errores manuales  
- Mayor trazabilidad de cambios y despliegues  
- Notificaciones automáticas del estado del pipeline  

---

### 2. Pipeline de Integración Continua (CI) - Pruebas y Cobertura

#### ¿Qué hace?

Este pipeline implementa un proceso completo de integración continua para validar la calidad del software antes de permitir despliegues.

El workflow realiza:

- Compilación automática del proyecto  
- Ejecución de pruebas unitarias  
- Validación de tiempos de respuesta (HU-50)  
- Generación de reportes HTML de pruebas  
- Medición de cobertura de código mediante JaCoCo  
- Análisis estático con Checkstyle  
- Análisis de calidad con SonarCloud  
- Validación automática del Quality Gate  

---

#### ¿Cuándo se ejecuta?

Se activa automáticamente cuando ocurre:

- `push` a `main`
- `push` a `develop`
- `pull_request` hacia `main`
- `pull_request` hacia `develop`

También puede ejecutarse manualmente mediante:

- `workflow_dispatch`

---

#### Arquitectura del pipeline

El pipeline está dividido en cinco etapas principales:

| Stage | Función |
|---|---|
| Stage 1 | Compilación |
| Stage 2 | Pruebas Unitarias |
| Stage 3 | Cobertura con JaCoCo |
| Stage 4 | Análisis Estático con Checkstyle |
| Stage 5 | Quality Gate con SonarCloud |

---

#### Proceso ejecutado

##### Stage 1 - Compilación

- Descarga el repositorio
- Configura Java 17
- Compila el proyecto utilizando Maven

Comando utilizado:

```bash
mvn compile
```

---

##### Stage 2 - Pruebas Unitarias

- Genera automáticamente configuración de pruebas con H2
- Ejecuta pruebas unitarias
- Ejecuta validaciones de latencia asociadas a la HU-50
- Genera reportes HTML del plan de pruebas
- Publica artefactos de resultados

Comando utilizado:

```bash
mvn test
```

---

##### Stage 3 - Cobertura de Código

- Ejecuta pruebas instrumentadas con JaCoCo
- Calcula cobertura de código
- Verifica umbral mínimo de cobertura
- Publica reporte HTML de cobertura

Comando utilizado:

```bash
mvn verify
mvn jacoco:check
```

---

##### Stage 4 - Análisis Estático

- Ejecuta análisis estático usando Checkstyle
- Detecta problemas de estilo y convenciones de código
- Publica reporte XML generado

Comando utilizado:

```bash
mvn checkstyle:check
```

---

##### Stage 5 - SonarCloud Quality Gate

- Ejecuta análisis completo de SonarCloud
- Evalúa métricas de calidad
- Consulta automáticamente el estado del Quality Gate
- Bloquea el pipeline si el Quality Gate falla

Comando utilizado:

```bash
mvn verify sonar:sonar
```

---

#### Dependencias necesarias

- Sistema operativo: `ubuntu-latest`
- Java 17 (Temurin)
- Maven
- SonarCloud
- JaCoCo
- Checkstyle
- Base de datos H2

---

#### ¿Qué problema resuelve?

Permite detectar errores, problemas de calidad y fallos de integración antes de desplegar el sistema.

---

#### ¿Qué beneficios aporta?

- Automatización de validaciones técnicas  
- Mejora continua de la calidad del software  
- Prevención de despliegues defectuosos  
- Validación automática de cobertura y calidad  
- Detección temprana de errores  
- Integración continua real del proyecto  

---

### 3. Pipeline de Integración continua (CI) - Auto-Merge hacia develop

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

### 4. Validación de Historias de Usuario (Automatización del proyecto kamban)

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

### 5. Cambio de estado de issues (Automatización del proyecto kamban)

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

### 6. Generación automática de reporte de sprint (Automatización del proyecto Kanban)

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

### 7. Generación automática de reporte general de metodología ágil

#### ¿Qué hace?

Este workflow genera automáticamente un reporte general en formato Markdown con métricas ágiles y estadísticas del repositorio obtenidas directamente desde GitHub Projects y la API de GitHub.

El reporte incluye:

- Métricas generales de issues
- Historias de usuario detectadas automáticamente
- Pull Requests del proyecto
- Participación por commits
- Participación por issues
- Milestones del proyecto
- Estructura de ramas del repositorio

El archivo generado se almacena automáticamente en:

```text
docs/reporte/reporte-general-metodologia.md
```

---

#### ¿Cuándo se ejecuta?

El workflow puede ejecutarse manualmente mediante:

- `workflow_dispatch`

---

#### ¿Cómo funciona?

El pipeline realiza los siguientes pasos:

1. Clona el repositorio  
2. Consulta GitHub Projects mediante GraphQL API  
3. Obtiene todos los issues y asignaciones del proyecto  
4. Consulta milestones del repositorio  
5. Consulta Pull Requests mediante GitHub API  
6. Consulta ramas del repositorio  
7. Obtiene métricas reales de commits usando GitHub Contributors API  
8. Detecta automáticamente historias de usuario usando patrones como `HU-`, `Historia de Usuario`, `R1`, `R2` y `NF`  
9. Filtra issues técnicos o diagramas que no corresponden a historias reales  
10. Calcula métricas de participación por integrante  
11. Analiza la estructura de ramas del proyecto  
12. Genera automáticamente un reporte Markdown  
13. Realiza commit automático del reporte generado  

---

#### Métricas generadas

El reporte incluye:

- Total de issues del proyecto
- Issues abiertos y cerrados
- Historias de usuario abiertas y cerradas
- Listado completo de historias detectadas
- Pull Requests mergeados
- Participación por commits
- Participación por issues
- Milestones del proyecto
- Ramas principales
- Feature branches
- Ramas personales
- Resumen general del repositorio

---

#### Dependencias necesarias

- GitHub CLI (`gh`)
- Node.js
- GitHub GraphQL API
- Personal Access Token (PAT)

Permisos requeridos:

- `repo`
- `read:org`
- `project`

---

#### ¿Qué problema resuelve?

Permite generar automáticamente evidencia objetiva del trabajo realizado durante el proyecto, centralizando métricas ágiles, actividad del equipo y estadísticas reales del repositorio sin necesidad de realizar análisis manuales.

---

#### ¿Qué beneficios aporta?

- Automatización de métricas ágiles
- Generación automática de documentación
- Seguimiento del avance del proyecto
- Evidencia automática para entregas académicas
- Métricas reales del trabajo colaborativo
- Visualización centralizada del estado del repositorio
- Reducción del trabajo manual de análisis

---

### SonarQube

### Docker

Se utiliza Docker para contenerizar los servicios del sistema, facilitando la ejecución y despliegue del entorno.

En particular se dockerizan:

- PostgreSQL (base de datos)
- pgAdmin (herramienta de administración)
- Backend Spring Boot

Además, el pipeline de CD publica automáticamente imágenes Docker en DockerHub.