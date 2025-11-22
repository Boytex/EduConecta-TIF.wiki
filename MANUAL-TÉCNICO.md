PÁGINA 4 – MANUAL TÉCNICO
1. Introducción

Este manual está dirigido a desarrolladores o personas que necesiten comprender la estructura técnica del proyecto. Incluye una descripción del código, las clases principales y el funcionamiento interno del modelo DAO.

2. Arquitectura del Proyecto

El sistema utiliza una arquitectura basada en el patrón DAO (Data Access Object).
Este patrón separa la lógica de acceso a la base de datos de la lógica de negocio, lo que facilita el mantenimiento y la escalabilidad del sistema.

Las capas principales son:

Modelo (Model): Clases que representan las entidades.

DAO: Maneja las operaciones CRUD contra la base de datos.

Conexión: Clase encargada de establecer la conexión a MySQL.

Vista o Controlador: Interfaz o clase principal que usa los métodos DAO.

3. Estructura de Carpetas

La estructura típica del proyecto es:

src/
  modelo/
    (clases del modelo)
  dao/
    (interfaces y clases DAO)
  util/
    (clase de conexión)
  main/
    (clase principal)

4. Conexión a la Base de Datos

El proyecto incluye una clase de conexión donde se especifican:

URL de la base de datos

Usuario

Contraseña

Driver de MySQL

El sistema usa DriverManager.getConnection() para abrir la conexión y manejar los errores relacionados.

5. Clases DAO

Cada DAO implementa las operaciones básicas:

crear

listar

buscar

actualizar

eliminar

Cada método utiliza consultas SQL preparadas para evitar errores y mejorar la seguridad.

6. Modelo de Datos

Las clases del modelo representan las tablas del sistema.
Cada clase contiene los atributos correspondientes a las columnas, junto con sus getters y setters.

7. Ejecución del Proyecto

a. Para ejecutar correctamente el sistema, es necesario:

b. Tener la base de datos creada.

c. Configurar correctamente la clase Conexión.

d. Ejecutar la clase principal desde el IDE.