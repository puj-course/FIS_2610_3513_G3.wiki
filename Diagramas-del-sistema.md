# 5 Diagramas del Sistema
## 5.1 Diagrama de clases
<img width="1920" height="1280" alt="Diagrama_de_Clases_Sprint_09" src="https://github.com/user-attachments/assets/3e2647f3-4c55-4096-8db7-f021c623c8d9" />

## Diagramas de Clase — Patrones GoF

### Comportamiento

- #### Strategy

Strategy permite encapsular algoritmos intercambiables detrás de una interfaz común. En este caso, cada "algoritmo" es una regla de permiso: solo LIDER o LIDER/EDITOR. El código que consume la regla (verificarPermiso) no necesita conocer cuál aplica; recibe la estrategia como parámetro. Agregar un nuevo rol requiere únicamente crear una nueva clase que implemente PermisoStrategy, sin tocar servicios o controladores existentes. Esto cumple el principio Open/Closed. 

![Strategy](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/Diagramas_de_Clase/GoF_Comportamiento/HU_20_Strategy.png)

- #### Observer

Observer desacopla completamente al emisor del evento (CustomTareaDetailsService, CustomTrabajoDetailsService) de los receptores. Cuando se completa una tarea, todos sus responsables reciben una notificación interna. Cuando un usuario acepta una invitación, todos los miembros del trabajo son notificados. Agregar un canal de notificación nuevo (email, push) requiere únicamente crear una nueva clase observadora, sin modificar los emisores. El mecanismo es extensible por diseño. 

![Observer](https://github.com/puj-course/FIS_2610_3513_G3/blob/develop/docs/diagramas/Diagramas_de_Clase/GoF_Comportamiento/Notification_Observer.png)

### Creacional

- #### Builder 

Builder es el patrón adecuado cuando un objeto tiene múltiples campos opcionales y se requiere validación antes de la creación. Tarea tiene 7 campos (nombre, descripción, fechaInicio, fechaFinal, dificultad, trabajo, responsables) y dos reglas de validación que deben ejecutarse en el momento de construcción. La API fluida (new TareaBuilder().nombre("X").fechaFinal(...).build()) hace el código más legible, y las validaciones están garantizadas en un único lugar: el método build(). 

![Builder](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/Diagramas_de_Clase/Gof_Creador/HU_21_22_Builder.png)

- #### Prototype 

Prototype permite que el propio objeto sepa cómo clonarse (clonar() vive dentro de Trabajo y Tarea), respetando el encapsulamiento. La factory/service solo decide cuándo clonar. Ninguno de los patrones existentes (Builder, Strategy, Facade) cubre este escenario. Al duplicar un Trabajo, se crea un nuevo Trabajo con el mismo nombre + "(copia)", misma descripción y mismas tareas en estado no completado, pero sin copiar colaboradores (el creador queda como único miembro con rol LIDER). 

<img width="429" height="825" alt="Trabajo_Prototype" src="https://github.com/user-attachments/assets/d90e9586-273e-490f-820c-a17ad621f14f" />
<img width="420" height="1054" alt="Tarea_Prototype" src="https://github.com/user-attachments/assets/34d23e61-4b01-49a7-b0dc-5dd7d686f96a" />


### Estructural

- #### Facade 

Facade proporciona una interfaz simplificada sobre un subsistema complejo. El dashboard necesitaba datos de 3 servicios distintos con streams, cálculos de fechas y conteos. Facade agrupa toda esa complejidad en un único método: getDashboardData(username). AuthController pasó de inyectar 4 dependencias a inyectar solo 1, y su método dashboard() quedó reducido a 5 líneas. Si el dashboard necesita un dato nuevo, solo se modifica DashboardFacade, sin tocar el controlador. 

![Facade](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/Diagramas_de_Clase/GoF_Estructural/HU_23_24_Facade.png)

- #### Decorator

Decorator añade comportamiento dinámico a un objeto sin modificar su clase. Cada nivel de urgencia es una clase decoradora que envuelve a Tarea sin modificarla, y TareaDecoratorFactory elige el decorador correcto en tiempo de ejecución según la fechaFinal. El sistema es completamente extensible: agregar un nuevo nivel de urgencia requiere solo crear una nueva clase decoradora, sin tocar las existentes. Las etiquetas se generan en la capa de servicio, no en la vista. 

![Diagrama_Decorator Tarea](https://github.com/puj-course/FIS_2610_3513_G3/blob/develop/docs/diagramas/Diagramas_de_Clase/GoF_Estructural/Decorator_Tarea.png)

## 5.2 Diagrama de base de datos
![Diagrama BD](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/DiagramaDBEntregaYaSprint10.png)

## 5.3 Diagrama de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/architecture/EntregaYa_componentes.png)


## 5.4 Diagrama de despliegue
![Diagrama de Despliegue](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/Diagrama%20de%20despliegue/Diagrama%20de%20despliegue.svg)

## 5.5 Diagramas de comunicación (EBC)
- **Diagrama Análisis EBC**

![Analsis](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/DiagramasEBC/DiagramaAnalisisEBC.jpg)
- **Diagrama Notificación EBC**

![Notificacion](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/DiagramasEBC/DiagramaEBCNotificacion.jpg)

- **Diagrama Seguridad EBC**

![Seguridad](https://raw.githubusercontent.com/puj-course/FIS_2610_3513_G3/develop/docs/diagramas/DiagramasEBC/DiagramaEBCSeguridad.jpg.jpeg)