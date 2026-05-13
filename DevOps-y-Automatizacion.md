# 7 DevOps y Automatización
## 7.1 Descripción de pipelines CI/CD
En el proyecto se implementaron pipelines automatizados utilizando GitHub Actions, diferenciando claramente entre despliegue continuo (CD) e integración continua (CI).

### Pipeline de Despliegue Continuo (CD)

El pipeline de despliegue continuo automatiza la generación y publicación de versiones desplegables del sistema.

Este pipeline:

- Verifica que el CI haya finalizado correctamente
- Compila el proyecto
- Genera automáticamente el archivo `.jar`
- Construye imágenes Docker multi-arquitectura
- Publica automáticamente la imagen en DockerHub
- Genera releases automáticas en GitHub
- Envía notificaciones mediante Telegram

El workflow se ejecuta cuando:

- Se realiza un `push` a `main`
- El pipeline CI finaliza exitosamente
- Se ejecuta manualmente mediante `workflow_dispatch`

---

### Pipeline de Integración Continua (CI) - Pruebas y Calidad

El proyecto implementa un pipeline de integración continua orientado a validar automáticamente la calidad del software antes de integrar cambios en las ramas principales.

Este pipeline:

- Compila automáticamente el proyecto
- Ejecuta pruebas unitarias
- Calcula cobertura con JaCoCo
- Ejecuta análisis estático con Checkstyle
- Valida el Quality Gate mediante SonarCloud

El workflow se ejecuta cuando ocurre:

- `push` hacia `main` o `develop`
- `pull_request` hacia `main` o `develop`
- Ejecución manual mediante `workflow_dispatch`

---

### Pipeline de Integración Continua (CI) - Auto-merge a develop

El proyecto implementa un pipeline de integración continua enfocado en la automatización del merge de ramas personales hacia la rama `develop`.

Este pipeline:

- Se ejecuta sobre eventos de pull request hacia `develop`  
- Requiere que el pull request tenga el label `automerge`  
- Activa el auto-merge utilizando funcionalidades nativas de GitHub  

El proceso delega en GitHub la validación de:

- Conflictos de merge  
- Estado de los checks de compilación  

---

## 7.2 Integración continua
La integración continua del proyecto se basa en la automatización del proceso de validación, pruebas e integración de cambios hacia la rama `develop`.

### Flujo de integración

El proceso implementado es el siguiente:

1. Un desarrollador trabaja sobre una rama personal  
2. Se crea un pull request hacia `develop`  
3. Se ejecuta automáticamente el pipeline de CI  
4. Se realizan validaciones de compilación y calidad  
5. Si el PR posee el label `automerge`, GitHub habilita el merge automático  
6. GitHub valida conflictos y checks obligatorios  
7. Si todas las validaciones son exitosas, el merge se realiza automáticamente  

---

### Validaciones realizadas

El proceso de integración continua verifica:

- Correcta compilación del proyecto  
- Ejecución de pruebas unitarias  
- Cobertura mínima de código  
- Calidad estática mediante Checkstyle  
- Validación del Quality Gate en SonarCloud  
- Ausencia de conflictos de merge  

---

### Beneficios de la integración continua

- Reducción de errores manuales  
- Integración automática de cambios  
- Mayor estabilidad en `develop`  
- Detección temprana de errores  
- Validación continua de calidad del código  

---

## 7.3 Despliegue con Docker
El proyecto utiliza Docker para contenerizar los servicios principales del sistema, permitiendo una ejecución consistente y portable en diferentes entornos.

Los servicios dockerizados son:

- Aplicación Spring Boot  
- PostgreSQL  
- pgAdmin  

---

### Dockerfile

La aplicación backend utiliza un Dockerfile multi-stage dividido en dos etapas.

#### Etapa de build

Se utiliza la imagen:

```dockerfile
maven:3.9.6-eclipse-temurin-17
```

Esta etapa:

- Descarga dependencias Maven  
- Compila el proyecto  
- Genera el `.jar` ejecutable  

---

#### Etapa runtime

Se utiliza una imagen ligera basada en:

```dockerfile
eclipse-temurin:17-jre-jammy
```

Esta etapa:

- Copia únicamente el `.jar` generado  
- Reduce el tamaño final de la imagen  
- Configura variables de entorno  
- Expone el puerto `8081`  
- Implementa un `HEALTHCHECK` automático  

---

### Docker Compose

El entorno completo se orquesta utilizando Docker Compose.

Los servicios definidos son:

| Servicio | Descripción |
|---|---|
| `postgres` | Base de datos PostgreSQL |
| `app` | Aplicación Spring Boot |
| `pgadmin` | Administración web de PostgreSQL |

---

### Características implementadas

El entorno Docker implementa:

- Persistencia mediante volúmenes  
- Variables de entorno configurables  
- Healthchecks automáticos  
- Red privada interna (`bridge`)  
- Dependencias controladas entre servicios  
- Inicialización automática de scripts SQL  

---

## 7.4 Gestión de entornos

## 7.5 Automatización de pruebas
El proyecto implementa un pipeline automatizado de pruebas dentro del proceso de integración continua, permitiendo validar la calidad del sistema antes de integrar cambios o realizar despliegues.

La automatización se ejecuta mediante GitHub Actions y se encuentra dividida en múltiples etapas de validación.

---

### Etapas automatizadas

El pipeline de pruebas realiza:

1. Compilación automática del proyecto  
2. Ejecución de pruebas unitarias  
3. Validación de latencia de endpoints (HU-50)  
4. Generación de reportes HTML de pruebas  
5. Análisis de cobertura con JaCoCo  
6. Verificación de calidad estática con Checkstyle  
7. Validación de Quality Gate mediante SonarCloud  

---

### Entorno de pruebas

Durante la ejecución del pipeline se genera automáticamente un entorno aislado de testing utilizando:

- Base de datos H2 en memoria  
- Configuración temporal de Spring Boot  
- Variables de entorno para pruebas  
- Perfil `test` de Spring  

Esto permite ejecutar validaciones sin depender de la base de datos productiva.

---

### Cobertura y calidad

El pipeline incorpora herramientas de análisis de calidad para asegurar estándares mínimos del proyecto.

Se utilizan:

| Herramienta | Función |
|---|---|
| JUnit | Ejecución de pruebas unitarias |
| Maven Surefire | Gestión de tests |
| JaCoCo | Medición de cobertura |
| Checkstyle | Validación de estilo de código |
| SonarCloud | Quality Gate y análisis de calidad |

---

### Artefactos generados

La automatización genera distintos reportes que son almacenados como artefactos descargables en GitHub Actions:

- Reportes HTML de pruebas  
- Resultados de cobertura JaCoCo  
- Reportes de Checkstyle  
- Estado del Quality Gate de SonarCloud  

---

### Beneficios

La automatización de pruebas aporta:

- Validación continua del sistema  
- Detección temprana de errores  
- Control de calidad automatizado  
- Prevención de integración de código defectuoso  
- Evidencia automática de pruebas y métricas  

```