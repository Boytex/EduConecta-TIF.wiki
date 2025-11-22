A)Informe sobre las carpetas src/model, src/DAO y /data

El proyecto está desarrollado en Java con Maven y organiza su estructura siguiendo el patrón DAO (Data Access Object), lo que permite separar responsabilidades y mantener el código ordenado.





 src/model

Contiene las clases que representan entidades del sistema (por ejemplo: Persona, Alumno, Profesor, Curso).
Estas clases tienen:

Atributos privados

Constructores

Getters y setters

Método toString()

Representan las tablas de la base de datos en forma de objetos Java.







 src/DAO

Contiene las clases que se conectan con la base de datos usando JDBC.
Incluye:

Interfaces (ej: PersonaDAO con métodos guardar, buscar, listar, eliminar)

Implementaciones (ej: PersonaDAOH2Impl)

Se escribe SQL acá, aislando la lógica de acceso a datos del resto del proyecto.







 /data

Guarda el archivo de la base H2 (test.mv.db).
Es la capa de persistencia donde quedan almacenados los datos reales.

En conjunto:

model → define los datos

DAO → maneja la lectura/escritura

data → almacena físicamente la info








B)Integrantes

Ezequiel Pierola Tapia

Elías Salazar

Santiago Gutiérres Mamani






C) Problemática social y solución tecnológica (EduConecta)

La problemática abordada es la dificultad de los estudiantes para organizarse, acceder a recursos educativos confiables y recibir apoyo académico.

EduConecta propone:

Materiales educativos (PDF, videos, textos)

Foros de consulta

Calendario inteligente con recordatorios

Tutorías asistidas por IA

Funciona en web y móvil

Permite acceso sin conexión

Objetivo: mejorar el acompañamiento educativo, fomentar el aprendizaje y reducir la desigualdad.