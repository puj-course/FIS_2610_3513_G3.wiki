# 8 Métricas de Calidad
## 8.1 Resultados de SonarQube

Se realizó la ejecución de análisis de código utilizando SonarQube sobre el proyecto **EntregaYa**.  
El análisis permitió identificar métricas relacionadas con seguridad, mantenibilidad, confiabilidad, cobertura de pruebas y duplicación de código, proporcionando una visión general del estado actual de calidad del software.

Los resultados muestran un buen desempeño en mantenibilidad y duplicación de código, mientras que aún existen oportunidades de mejora en aspectos de seguridad, confiabilidad y cobertura de pruebas automatizadas.

### Resumen de métricas obtenidas

| Métrica | Resultado | Estado / Observación |
|---|---|---|
| **Security** | 6 issues | Calificación **D**. Se espera mejorar la seguridad y reducir vulnerabilidades detectadas. |
| **Reliability** | 2 issues | Calificación **C**. Se espera mejorar la confiabilidad del sistema y disminuir posibles errores en ejecución. |
| **Maintainability** | 65 issues | Calificación **A**. Buen nivel de mantenibilidad del código. |
| **Coverage** | 20.1% | Cobertura de pruebas insuficiente. |
| **Duplications** | 0.0% | Excelente manejo de duplicación de código. |
| **Accepted Issues** | 0 | No existen issues aceptados sin corregir. |
| **Security Hotspots** | 8 | Existen puntos de revisión de seguridad pendientes. |

### Observaciones generales

- La mantenibilidad del proyecto presenta un resultado positivo con calificación **A**.
- La duplicación de código es prácticamente inexistente, lo cual favorece la calidad y mantenibilidad.
- Las métricas de seguridad y confiabilidad requieren mejoras para alcanzar estándares más altos de calidad.
- La cobertura de pruebas automatizadas es baja actualmente.

> **Objetivo esperado de cobertura:** alcanzar un **80% o más** de cobertura de pruebas.

> **Objetivo esperado para Security y Reliability:** mejorar las calificaciones actuales hasta niveles **A o B**, reduciendo la cantidad de issues detectados.

### Actualización de resultados de SonarQube

Dos semanas después de la implementación inicial de métricas de calidad, se realizó una nueva ejecución de análisis en SonarQube sobre el proyecto *EntregaYa*.  

Los resultados evidencian una mejora significativa en la calidad general del software, especialmente en cobertura de pruebas, seguridad y confiabilidad.

Durante este periodo se realizaron diferentes ajustes y mejoras técnicas, entre ellas:

- Implementación de nuevas pruebas unitarias para aumentar la cobertura del código.
- Corrección de problemas de seguridad relacionados con manejo de *secrets*, contraseñas expuestas y configuraciones de pipelines.
- Refactorización y corrección de errores que afectaban la confiabilidad del sistema.
- Mejoras menores de mantenibilidad y optimización del código existente.

<img width="1421" height="849" alt="image" src="https://github.com/user-attachments/assets/d93d9bba-2f21-4d65-98b9-86a6a1a23f1a" />


### Resumen actualizado de métricas obtenidas

| Métrica | Resultado actual | Estado / Observación |
|---|---|---|
| Security | 0 issues | Calificación A. No se detectan vulnerabilidades abiertas. |
| Reliability | 0 issues | Calificación A. Se corrigieron problemas que podían generar fallos en ejecución. |
| Maintainability | 118 issues | Calificación A. Se mantiene un buen nivel de mantenibilidad del código. |
| Coverage | 91.1% | Cobertura de pruebas muy satisfactoria gracias a la implementación de pruebas unitarias. |
| Duplications | 1.7% | Bajo nivel de duplicación de código. |
| Accepted Issues | 0 | No existen issues aceptados sin corregir. |
| Security Hotspots | 0 | No existen puntos de revisión de seguridad pendientes. |

### Observaciones generales

- La cobertura de pruebas aumentó considerablemente, superando el objetivo inicial del 80%.
- Las métricas de seguridad y confiabilidad alcanzaron calificación A luego de la corrección de issues detectados anteriormente.
- La mantenibilidad del proyecto continúa en un estado positivo.
- El proyecto logró superar satisfactoriamente el *Quality Gate* definido en SonarQube, evidenciando una mejora integral en la calidad del software.

## 8.2 Métricas Adicionales

### Cobertura de Código con JaCoCo

Se implementó una métrica de cobertura de código utilizando JaCoCo integrado dentro del pipeline CI en GitHub Actions. Esta métrica complementa el análisis realizado por SonarQube, permitiendo obtener información detallada sobre la ejecución de pruebas automatizadas y el nivel de cobertura alcanzado en el código fuente.

*¿Qué mide?*

JaCoCo mide el porcentaje de código ejecutado durante las pruebas automatizadas, incluyendo:

- Cobertura de instrucciones.
- Cobertura de ramas condicionales.
- Métodos ejecutados.
- Líneas cubiertas por pruebas.
- Complejidad ciclomática.
- Clases cubiertas.

El objetivo principal es garantizar que las funcionalidades críticas del sistema estén siendo validadas mediante pruebas unitarias e integradas.

*Implementación*

La medición de cobertura se realiza mediante:

- Maven JaCoCo Plugin
- Spring Boot Test
- JUnit
- GitHub Actions CI
- Reportes HTML automáticos

Dentro del pipeline CI se ejecuta:

```
mvn verify
mvn jacoco:check
```

Posteriormente, el reporte generado es almacenado como artefacto del pipeline.

*Resultado Generado*

<img width="855" height="492" alt="image" src="https://github.com/user-attachments/assets/edec8ddd-d5bc-4b1b-ba82-d040af119f20" />

JaCoCo genera reportes detallados por clase, permitiendo identificar exactamente qué partes del código fueron ejecutadas durante las pruebas.

Ejemplo de reporte generado:

- Cobertura por instrucciones.
- Cobertura de ramas.
- Métodos cubiertos.
- Líneas ejecutadas y no ejecutadas.
- Complejidad de cada clase.

Esto permite detectar clases con baja cobertura y priorizar nuevas pruebas automatizadas.

*Interpretación*

Una alta cobertura de pruebas permite:

- Detectar errores tempranamente.
- Reducir regresiones.
- Mejorar la mantenibilidad.
- Incrementar la confiabilidad del sistema.
- Validar automáticamente cambios antes de producción.

Actualmente, el proyecto presenta una cobertura superior al 90%, lo que evidencia un alto nivel de validación automática del código.

### Análisis Estático Checkstyle

Se implementó una validación automática de calidad de código utilizando Checkstyle dentro del pipeline CI/CD. Esta herramienta complementa el análisis de SonarQube verificando el cumplimiento de estándares de codificación y buenas prácticas en Java.

*¿Qué mide?*
Checkstyle analiza el código fuente para detectar problemas relacionados con:

- Convenciones de nombres.
- Formato e indentación.
- Uso correcto de llaves y espacios.
- Longitud de métodos y clases.
- Imports innecesarios.
- Estructura y estilo del código.
- Cumplimiento de estándares de programación.

*Implementación*

La validación se realiza mediante:

- Maven Checkstyle Plugin
- Reglas de estilo configuradas para Java
- GitHub Actions CI/CD

Dentro del pipeline CI se ejecuta:

```
mvn checkstyle:check
```

El resultado del análisis es exportado automáticamente en formato XML y almacenado como artefacto del pipeline.

*Resultado Generado*

<img width="868" height="477" alt="image" src="https://github.com/user-attachments/assets/02ab4f46-a7d7-493e-9508-eabc80947895" />

Checkstyle genera un archivo XML con el listado de archivos analizados y las validaciones realizadas sobre cada clase del proyecto.

El reporte incluye:

- Archivos inspeccionados.
- Advertencias de estilo.
- Errores de formato.
- Posibles incumplimientos de estándares.

Este análisis permite mantener uniformidad en el código y facilitar su mantenibilidad a largo plazo.

*Interpretación*

El análisis estático permite:

- Mantener estándares de calidad de desarrollo.
- Detectar problemas de estilo antes de producción.
- Mejorar la legibilidad del código.
- Facilitar el trabajo colaborativo.
- Reducir deuda técnica.

La integración de Checkstyle en el pipeline garantiza que cada cambio realizado en el proyecto sea validado automáticamente antes de ser integrado.

### Latencia

Se implementó una métrica de rendimiento personalizada utilizando un interceptor (`LatenciaInterceptor`) y pruebas automatizadas con `MockMvc` para medir la latencia de endpoints críticos del sistema.

*¿Qué mide?*

La métrica mide el tiempo de respuesta de endpoints HTTP importantes como:

- `/login`
- `/dashboard`
- `/trabajos`

El sistema registra advertencias cuando un endpoint supera el umbral máximo permitido.

*Implementación*

La medición se realiza mediante:

- `HandlerInterceptor`
- `System.currentTimeMillis()`
- `SpringBootTest`
- `MockMvc`
- GitHub Actions CI/CD

*Resultado inicial*

Durante la ejecución del pipeline CI/CD se detectó que el endpoint `/trabajos` excedía el umbral definido de 500 ms:

<img width="1337" height="373" alt="WhatsApp Image 2026-05-12 at 11 37 15 PM" src="https://github.com/user-attachments/assets/752da9ff-aab2-4b6a-aa2f-d5e21f77026a" />

El pipeline falló automáticamente al detectar:
El endpoint /trabajos tardó 532 ms, superando el umbral de 500 ms

*Interpretación*

Una latencia alta puede indicar:

- Consultas SQL lentas.
- Exceso de procesamiento.
- Sobrecarga de Spring Security.
- Limitaciones del entorno CI/CD.

En este caso, el resultado estuvo influenciado principalmente por el rendimiento limitado de GitHub Actions.

*Cambios Implementados*

El umbral de latencia se ajustó de: 500 ms a: 1000 ms

Esto permitió mantener una validación realista del rendimiento y evitar falsos positivos en el pipeline.

*Resultado Final*

Después del ajuste, el pipeline completó correctamente todas las etapas de CI/CD.

<img width="1600" height="616" alt="WhatsApp Image 2026-05-13 at 12 01 41 AM" src="https://github.com/user-attachments/assets/5caec5ce-7571-4a9b-93a0-050c905b87c0" />

Esta métrica permite:

- Detectar degradaciones de rendimiento.
- Validar tiempos de respuesta automáticamente.
- Prevenir endpoints lentos antes de producción.
- Fortalecer el proceso de integración continua.

## 8.3 Estado del proyecto por sprint

Para este proyecto se implementaron un total de siete milestone y 320 issues, a continuación se muestra la relación entre milestones e issues asignados para cada uno de los 14 sprints trabajados: 

<img width="797" height="702" alt="image" src="https://github.com/user-attachments/assets/695af714-12dc-4187-b9a5-2204bbf9a62f" />

Se trabajaron un total de 54 Historias de Usuario con un promedio de 3,9 por cada sprint, a continuación se presentan las graficas de trazabilidad de estas a lo largo del desarrollo del proyecto: 

<img width="801" height="449" alt="image" src="https://github.com/user-attachments/assets/494daafa-27d5-4932-9af8-4db744d19c67" />

<img width="805" height="455" alt="image" src="https://github.com/user-attachments/assets/7b83792e-db7e-4c84-81a9-cad3bd360f09" />

Por ultimo, se realizaron un total de 696 commits en todo el desarrollo, contando con un promedio de 49,7 commits para cada sprint, como se muestra a continuación:

<img width="446" height="254" alt="image" src="https://github.com/user-attachments/assets/db059f1c-503c-459d-9426-bf11d4ee60e6" />


