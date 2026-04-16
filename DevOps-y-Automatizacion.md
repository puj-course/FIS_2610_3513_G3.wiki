# 7 DevOps y Automatización
## 7.1 Descripción de pipelines CI/CD
En el proyecto se implementaron pipelines automatizados utilizando GitHub Actions, diferenciando claramente entre despliegue continuo (CD) e integración continua (CI).

### Pipeline de Despliegue Continuo (CD)

El pipeline principal corresponde al proceso de despliegue continuo, el cual se encarga de:

- Compilar el proyecto desarrollado en Spring Boot  
- Generar el artefacto ejecutable `.jar`  
- Crear automáticamente una release en el repositorio  
- Adjuntar el archivo generado como versión del sistema  

Este pipeline se ejecuta cuando se realiza un `push` a las ramas:

- `main`
- `develop`

Su objetivo es generar versiones desplegables del sistema de forma automática, asegurando la disponibilidad de artefactos listos para distribución.

---
### Pipeline de Integración Continua (CI)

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
La integración continua en el proyecto se implementa mediante la automatización del proceso de integración de cambios hacia la rama `develop`.

### Flujo de integración

El proceso funciona de la siguiente manera:

1. Un desarrollador crea una rama personal  
2. Se abre un pull request hacia `develop`  
3. Se ejecuta el pipeline de compilación del proyecto  
4. Si el pull request tiene el label `automerge`, se habilita el merge automático  
5. GitHub valida que:
   - No existan conflictos  
   - El proyecto compile correctamente  
6. Si las condiciones se cumplen, el merge se realiza automáticamente  

---

### Validaciones realizadas

El proceso de integración continua asegura que:

- El código compile correctamente  
- No existan conflictos entre ramas  
- Solo cambios válidos sean integrados en `develop`  

---

### Beneficios de la integración continua

- Reducción de errores en merges manuales  
- Automatización del flujo de integración  
- Mayor consistencia en la rama `develop`  
- Mejora en la calidad del código  

---

## 7.3 Despliegue con Docker

## 7.4 Gestión de entornos

## 7.5 Automatización de pruebas
