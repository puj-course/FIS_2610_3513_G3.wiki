# Arquitectura y Diseño

## Estilo arquitectónico
### Frontend
Carpetas anidadas según la navegación del usuario y sus necesidades
### Backend
**Controladores:** Conectan el front y hace llamados de servicios desde la vista actual.

**Services:** Administra y ofrece servicios a los controladores.

**Repository:** Ofrece servicios a Services para la consulta o incorpora nuevos datos a los modelos.

**Model:** Clases de las entidades en la base de datos.

## Justificación
Genera bajo acoplamiento entre clases y estas hacen sus mínimas funcionalidades independientes, teniendo clases específicas para para funcionalidades en común.

## Patrones de diseño utilizados
La base del patrón utilizado es el MVC (Modelo Vista Controlador).

## Separación de capas
Templates -> Controller -> Services -> Repository -> Model