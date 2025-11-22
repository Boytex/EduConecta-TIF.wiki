1. Introducción

Este manual explica cómo utilizar la aplicación desarrollada con el modelo DAO. Su objetivo es orientar al usuario sobre cómo ejecutar el sistema, cargar datos y realizar las operaciones básicas.

2. Requisitos Previos

Antes de usar la aplicación, es necesario tener instalado:

Java 8 o una versión superior

MySQL o MariaDB

El proyecto configurado en el IDE (NetBeans, IntelliJ o Eclipse)

También es importante que la base de datos esté creada usando el script SQL que se encuentra en la documentación.

3. Cómo iniciar la aplicación

Abrir el IDE que se utilice.

Importar el proyecto desde la carpeta donde está guardado.

Revisar que los datos de conexión (usuario, contraseña, puerto) estén correctos.

Ejecutar el programa con el botón “Run” o “Ejecutar”.

Si la configuración está bien, la aplicación debería iniciarse sin problemas.

4. Funciones Principales

El sistema permite interactuar con la base de datos mediante las operaciones básicas definidas por la arquitectura DAO. Las funciones más importantes son:

Crear un registro

Permite ingresar nuevos datos al sistema. El programa valida la información y la guarda en la base de datos.

Consultar datos

El usuario puede ver la información almacenada. Esto incluye listar todos los registros, buscar uno específico por ID o aplicar filtros.

Actualizar registros

Se pueden modificar datos existentes y volver a guardarlos.

Eliminar registros

El sistema permite borrar registros seleccionados.

5. Flujo de Uso Recomendado

Iniciar la aplicación.

Elegir la operación que se desea realizar (crear, listar, actualizar o eliminar).

Ingresar los datos correspondientes.

Confirmar la operación.

Revisar el mensaje que muestra el programa.

6. Mensajes Frecuentes

La aplicación suele mostrar mensajes como:

“Conexión exitosa a la base de datos”.

“Error de conexión”.

“Registro creado correctamente”.

“No se encontró el registro solicitado”.

7. Cierre del Programa

Para finalizar, se puede cerrar la ventana principal o detener la ejecución desde el IDE usando el botón de detener.

8. Problemas Comunes

En caso de errores, conviene revisar:

Los datos de conexión a la base de datos.

La configuración del DAO.

Si los datos ingresados son correctos.