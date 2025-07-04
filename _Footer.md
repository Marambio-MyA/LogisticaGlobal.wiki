# [Link video presentación entrega 1](https://drive.google.com/file/d/1iy_QP09-2hzqgdrMAzGQ36MIU37k8vSJ/view?usp=sharing)
# [Link presentación pdf entrega 1](https://drive.google.com/file/d/1CrqG-6fW6Ejcn4pP-OrIYoqqbq0gBrHM/view?usp=share_link)

# [Link video presentación entrega 2](https://drive.google.com/file/d/1mR7ad11QxKtMNgblzlNysuddthmfOjuQ/view?usp=sharing)
# [Link presentación pdf entrega 2](https://drive.google.com/file/d/1kG3u0EhmZ0U8huNcVz7L97yHKtB9bbag/view?usp=share_link)

- [Entrega 3](#entrega-3)


# Roles

- #### **Pablo Marambio**: Jefe de equipo y Product Owner
- #### **Franco Reinoso**: Scrum Master
- #### **Daniel Villarroel**: Backend Developer

# Resumen del Proyecto
Cada supervisor debe registrar y reportar los incidentes que sufren los robots encargados de mover y organizar productos en almacenes automatizados. Actualmente, este proceso se realiza de forma manual. Los jefes de turno completan formularios físicos, luego transcriben los datos a Word y los envían como PDF al supervisor. Este revisa, clasifica, asigna técnicos y genera reportes en Excel. Sin embargo, este método se ha vuelto ineficiente, propenso a errores.

### Objetivo:

Crear una plataforma digital que permita registrar, gestionar y reportar incidentes relacionados con robots en los almacenes automatizados, facilitando el trabajo de técnicos y supervisores.
	

### Alcances del proyecto:
- Registro digital de incidentes a partir de formularios.
- Seguimiento de estados del incidente.
- Asociación de múltiples robots a un mismo incidente mediante fichas.
- Interfaz para técnicos para actualizar estado del robot y detallar reparaciones.
- Búsqueda avanzada, filtros y generación automática de reportes mensuales/anuales.
- Gestión de usuarios por roles.

### Requisitos funcionales
- **RF01**: El sistema debe permitir registrar un incidente con fecha, hora, ubicación, tipo de fallo y descripción.
- **RF02**: Debe permitir asociar uno o más robots a un incidente.
- **RF03**: Cada incidente debe comenzar en estado “Creado”.
- **RF07**: Se debe poder consultar incidentes por filtro

### Requisitos no Funcionales: 
- **RNF02**: Seguridad Los datos deben estar cifrados. Acceso solo con credenciales.
- **RNF05**: Rendimiento aceptable para cargar listas de incidentes (<2s).



# Trabajo Realizado

Durante esta fase, el equipo se enfocó en establecer las bases técnicas del sistema, como la creación de la estructura del backend y la autenticación de usuarios. Se trabajó bajo el modelo de ramificación de GitFlow que ayudó a una integración más controlada de nuevas funciones.

Se desarrolló un modelo de base de datos para usarlo en PostgreSQL, definiendo las entidades clave del sistema. A partir de este diseño, se implementaron los endpoints necesarios para operaciones CRUD para el registro de incidentes. Para los usuarios se implementó el sistema de autenticación de usuarios basado en JWT.

La coordinación del equipo se realizó mediante Jira, donde se asignaron y documentaron tareas según las prioridades establecidas. La comunicación y seguimiento de avances se mantuvo a través de Slack, que también se integró con Git para notificar automáticamente los cambios de código, y Discord como canal adicional de comunicación directa entre desarrolladores.

Se aplico el CRUD para la gestión de usuarios y robots directamente desde el frontend.

Se integro Jenkins como herramienta de CI/CD para facilitar la ejecución automatizada de pruebas y despliegues. También se desarrollaron pruebas de flujo con Puppeteer desde el Frontend, que simulan la interacción real del usuario en el navegador en las pagina de incidentes para crear, visualiza, editar y eliminar incidentes y ademas los CRUD de usuarios. (Faltan probar mejor las pruebas debido a problemas de carga de elementos, posible incompatibilidad entre Puppeteer y React)

Para el despliegue de la aplicación se utilizó Railway, configurando entornos separados para producción y testing.  Permitiendo el uso de ambientes aislados que no afecten directamente al ambiente principal y facilitar el trabajo del pipeline de Jenkins

# Tecnologías de aplicación

Frontend será desarrollado en **React** para construir la interfaz de usuario, como experiencia interactiva para técnicos y supervisores que gestionará la creación y manipulación de incidentes. Su estructura basada en componentes facilita la ejecución de pruebas unitarias.

Backend se basa en **NodeJS**, con el framework **Express**, encargado de manejar endpoints que se relacionan con los incidentes. Procesando solicitudes en formato JSON y JWT para autenticar y proteger las rutas privadas del sistema. En el cifrado de contraseñas se utilizará bcrypt, que se encargará de proteger la información de los usuarios. Cada endpoint puede probarse mediante herramientas como Postman.

La información del sistema se almacena en una base de datos relacional **PostgreSQL**, conectada mediante el ORM Sequelize, que facilita el modelado de datos y la ejecución de operaciones CRUD. Sequelize permite validar datos automáticamente, lo que contribuye a detectar errores en pruebas de integración.

Para hacer pruebas automatizadas en el sistema, se utiliza **Puppeteer**, una herramienta que permite simular la interacción real del usuario en el navegador. Permitiendo verificar si el sistema funciona desde la interfaz hasta las bases de datos.

# Evidencia del Trabajo Realizado

### Modelo de Base de datos Relacional
 ![Modelo base de datos](https://github.com/Marambio-MyA/LogisticaGlobal/blob/feature/add-readme/docs/modelo.png)

### Crear incidente
![Crear incidente](https://github.com/Marambio-MyA/LogisticaGlobal/blob/feature/add-readme/docs/crear%20incidente.png)
### Observar incidente
![observar incidente](https://github.com/Marambio-MyA/LogisticaGlobal/blob/feature/add-readme/docs/observar%20incidente.png)

### Borrar incidente
![borrar incidente](https://github.com/Marambio-MyA/LogisticaGlobal/blob/feature/add-readme/docs/borrar_incidente.png)


# Estrategia de Pruebas

Se realizaron pruebas manuales con endpoints de incidentes, utilizando **Postman**  


- `POST /api/incidentes crear` incidente

- `GET /api/incidentes obtener` lista de incidentes

- `GET /api/incidentes/{id}` obtener incidente por ID

- `PUT /api/incidentes/{id}` actualizar incidente

- `DELETE /api/incidentes/{id}` borrar incidente 


Se automatizó el flujo completo de pruebas end-to-end utilizando Puppeteer, abarcando los siguientes casos de uso clave:
- Múltiples casos de pruebas Inicio de sesión del sistema.
- Creación de incidentes mediante el formulario de frontend.
- Visualización de los incidentes.
- Edición y actualización de los incidentes.
- Eliminación de Incidentes.
- Flujo de ejecución del CRUD de usuarios.

# Jenkins

Jenkins es una herramienta de automatización open-source que facilita la integración y el despliegue continuo. En nuestro proyecto, lo usamos para automatizar la construcción, pruebas y despliegue de la aplicación.

El pipeline implementado realiza los siguientes pasos: obtiene el código desde GitHub, verifica que Node.js esté disponible, instala dependencias del frontend y de pruebas, compila el frontend con variables de entorno para pruebas, levanta un servidor estático temporal, ejecuta pruebas automatizadas con Puppeteer y finalmente reporta resultados.

Entre sus principales ventajas destacan la automatización de tareas repetitivas, consistencia en builds y tests, integración con GitHub mediante webhooks y notificación mediante Slack de resultados.

Jenkins se instaló en una instancia EC2 de AWS, usando una Elastic IP para acceso público. Se configuraron reglas de seguridad y variables de entorno seguras. Inicialmente se usó Ngrok para pruebas locales, migrando luego a una configuración más estable con Elastic IP.


# Supuestos
Se asume que, al momento de crear un incidente, ya existen usuarios registrados en la base de datos con sus respectivos roles (como técnicos o supervisores), y que los robots también han sido previamente ingresados en el sistema. Al registrar un nuevo incidente, se puedan asociar directamente los robots involucrados ya existentes en la base de datos. 

⚠️ Advertencia: Si estos supuestos no se cumplen, las pruebas automatizadas fallarán, ya que dependen de estos datos para simular correctamente los flujos del sistema.

# Entrega 3

En esta última entrega, el equipo se centró en la implementación de Selenium para la automatización de pruebas en el frontend. Durante la entrega 2, se desarrollaron casos de prueba utilizando Puppeteer, una herramienta similar que también permite la interacción automatizada con la interfaz de usuario. La transición de Puppeteer a Selenium se realizó sin dificultades, facilitada además por el uso del Selenium IDE, que simplificó la creación y mantenimiento de los tests.

Paralelamente, se avanzó en el desarrollo de requisitos funcionales pendientes, tales como la segmentación de vistas según los roles de usuario, la generación automática de reportes y la visualización detallada de incidentes asociados a cada robot.

Adicionalmente, se integró un nuevo flujo de trabajo para la integración continua mediante GitHub Actions, en reemplazo de la configuración previa basada en Jenkins, optimizando así el proceso de automatización en el ciclo de desarrollo.

Dificultades en esta entrega: Para el correcto uso de la aplicación tendrá que ser levantado en forma local, se nos acabó el cupo gratuito de la aplicación usada para levantar el proyecto en la nube. También tuvimos dificultades para ajustar de forma correcta la ejecución de los test en el flujo de GitHub Actions, queda como deuda técnica que estos se ejecuten de forma automática. 