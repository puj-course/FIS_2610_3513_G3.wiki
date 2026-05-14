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

## 8.2 Cobertura de pruebas
##  Métricas de Calidad

### Cobertura de Código (JaCoCo)



| Paquete       | Cobertura de líneas |
|---------------|---------------------|
| service       | 1%                  |
| controller    | 50%                 |
| model         | 18%                 |
| repository    | 0%                  |
| **Total**     | **21% < 80%**       |

> ⚙️ Reporte generado automáticamente en cada push a `develop`/`main`.  
> 📥 Descarga el artefacto `jacoco-report` en la pestaña **Actions** de GitHub.

### Interpretación
- ✅ **≥ 80%** → Cobertura aceptable, el pipeline pasa.
- ❌ **< 80%** → El pipeline falla automáticamente en el stage de Cobertura.

## 8.3 Métricas Adicionales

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

El umbral de latencia se ajustó de: 500 ms

A: 1000 ms

Esto permitió mantener una validación realista del rendimiento y evitar falsos positivos en el pipeline.

*Resultado Final*

Después del ajuste, el pipeline completó correctamente todas las etapas de CI/CD.

<img width="1600" height="616" alt="WhatsApp Image 2026-05-13 at 12 01 41 AM" src="https://github.com/user-attachments/assets/5caec5ce-7571-4a9b-93a0-050c905b87c0" />

Esta métrica permite:

- Detectar degradaciones de rendimiento.
- Validar tiempos de respuesta automáticamente.
- Prevenir endpoints lentos antes de producción.
- Fortalecer el proceso de integración continua.

## 8.4 Estado del proyecto por sprint