@startuml
' Ejemplo de estructura básica UML
skinparam classAttributeIconSize 0

class Persona {
    - id : int
    - nombre : String
    - apellido : String
    - dni : String
}

class Alumno {
    - legajo : String
}

class Profesor {
    - titulo : String
}

class Curso {
    - idCurso : int
    - nombreCurso : String
}

Persona <|-- Alumno
Persona <|-- Profesor
Profesor --> Curso : dicta

@enduml








@startuml
!pragma layout smetana

entity "Persona" as persona {
    * id : int
    nombre : varchar
    apellido : varchar
    dni : varchar
}

entity "Alumno" as alumno {
    * idAlumno : int
    legajo : varchar
}

entity "Profesor" as profesor {
    * idProfesor : int
    titulo : varchar
}

entity "Curso" as curso {
    * idCurso : int
    nombreCurso : varchar
}

persona ||--o{ alumno
persona ||--o{ profesor
profesor ||--o{ curso : dicta

@enduml







CREATE TABLE Persona (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    apellido VARCHAR(255) NOT NULL,
    dni VARCHAR(50) NOT NULL
);

CREATE TABLE Alumno (
    idAlumno INT AUTO_INCREMENT PRIMARY KEY,
    legajo VARCHAR(100),
    persona_id INT,
    FOREIGN KEY (persona_id) REFERENCES Persona(id)
);

CREATE TABLE Profesor (
    idProfesor INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255),
    persona_id INT,
    FOREIGN KEY (persona_id) REFERENCES Persona(id)
);

CREATE TABLE Curso (
    idCurso INT AUTO_INCREMENT PRIMARY KEY,
    nombreCurso VARCHAR(255) NOT NULL,
    profesor_id INT,
    FOREIGN KEY (profesor_id) REFERENCES Profesor(id)
);
