# Resumen del Proyecto
Este proyecto busca desarrollar una aplicación para optimizar la gestión de incidentes de robot en almacenes automatizados para LogisticaGlobal. Actualmente tienen un proceso manual ineficiente y proceso a errores lo que dificulta el seguimiento y generación de reportes

### Objetivo:

Crear una plataforma digital que permita registrar, gestionar y reportar incidentes relacionados con robots en los almacenes automatizados, facilitando el trabajo de técnicos y supervisores.
	

### Alcances del proyecto:
- Registro digital de incidentes a partir de formularios.
- Seguimiento de estados del incidente.
- Asociación de múltiples robots a un mismo incidente mediante fichas.
- Interfaz para técnicos para actualizar estado del robot y detallar reparaciones.
- Búsqueda avanzada, filtros y generación automática de reportes mensuales/anuales.
- Gestión de usuarios por roles.

# Trabajo Realizado

Durante esta fase, el equipo se enfocó en establecer las bases técnicas del sistema, como la creación de la estructura del backend y la autenticación de usuarios. Se trabajó bajo el modelo de ramificación de GitFlow que ayudó a una integración más controlada de nuevas funciones.

Se desarrolló un modelo de base de datos para usarlo en PostgreSQL, definiendo las entidades clave del sistema. A partir de este diseño, se implementaron los endpoints necesarios para operaciones CRUD para el registro de incidentes. Para los usuarios se implementó el sistema de autenticación de usuarios basado en JWT.

La coordinación del equipo se realizó mediante Jira, donde se asignaron y documentaron tareas según las prioridades establecidas. La comunicación y seguimiento de avances se mantuvo a través de Slack, que también se integró con Git para notificar automáticamente los cambios de código, y Discord como canal adicional de comunicación directa entre desarrolladores.

# Tecnologías de aplicación

Frontend será desarrollado en **React** para construir la interfaz de usuario, como experiencia interactiva para técnicos y supervisores que gestionarán los incidentes. Su estructura basada en componentes facilita la ejecución de pruebas unitarias.

Backend se basa en **NodeJS**, con el framework **Express**, encargado de manejar endpoints que se relacionan con usuarios, incidentes, robots, etc. Procesando solicitudes en formato JSON y JWT para autenticar y proteger las rutas privadas del sistema. En el cifrado de contraseñas se utilizará bcrypt, que se encargará de proteger la información de los usuarios. Cada endpoint puede probarse mediante herramientas como Postman.

La información del sistema se almacena en una base de datos relacional **PostgreSQL**, conectada mediante el ORM Sequelize, que facilita el modelado de datos y la ejecución de operaciones CRUD. Sequelize permite validar datos automáticamente, lo que contribuye a detectar errores en pruebas de integración.

Para hacer pruebas automatizadas en el sistema, se utiliza **Puppeteer**, una herramienta que permite simular la interacción real del usuario en el navegador. Permitiendo verificar si el sistema funciona desde la interfaz hasta las bases de datos.

# Evidencia del Trabajo Realizado

## Modelo de Base de datos

## Ejecución de endpoints principales

- Crear usuario
- Crear robot
- Crear incidente
- Mostrar incidente y robots involucrados.

## Ejecución de autenticación de usuario

# Estrategia de Pruebas

Se realizaron pruebas manuales con endpoints de usuarios, robots, incidentes e incidentes-robots, utilizando **Postman**  

- `POST /api/usuarios` registrar usuario

- `GET /api/usuarios` obtener lista de usuarios

- `GET /api/usuarios/{id}` obtener usuario por ID

- `PUT /api/usuarios/{id}` actualizar usuario

- `DELETE /api/usuarios/{id}` eliminar usuario 

- `POST /api/robots` crear robot

- `GET /api/robots` obtener lista de robots

- `GET /api/robots/{id}` obtener robot por ID

- `PUT /api/robots/{id}` actualizar robot

- `DELETE /api/robots/{id}` eliminar robot

- `POST /api/incidentes crear` incidente

- `GET /api/incidentes obtener` lista de incidentes

- `GET /api/incidentes/{id}` obtener incidente por ID

- `PUT /api/incidentes/{id}` actualizar incidente

- `DELETE /api/incidentes/{id}` borrar incidente 

- `GET /api/incidentes/{id}/robots` obtener incidente y robots involucrados en el incidente

- `POST /api/incidente-robot` crear incidente-robot

- `GET /api/incidente-robot` obtener lista de incidentes-robot

- `GET /api/incidente-robot/{id}` obtener incidentes-robot por ID

- `PUT /api/incidente-robot/{id}` actualizar incidente-robot

- `DELETE /api/incidente-robot/{id}` borrar incidentes-robot