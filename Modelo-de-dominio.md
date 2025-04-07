![Blank diagram (1)](https://github.com/user-attachments/assets/f680e27d-3a0c-4176-97f2-b4ccc1a69b9b)

Alumno:
* Nombre: Nombre del alumno.
* Colegio: Establecimiento educacional al que pertenece el alumno.
* Curso: Curso que actualmente cursa el alumno.

Docente:
* Nombre: Nombre del docente.
* Colegio: Institución en la que trabaja el docente.
* Asignatura: Asignatura que imparte el docente.

Ensayo:
* Asignatura: Categoría del ensayo (Ej: Lenguaje, M1, etc.)
* Resultado: Resultado obtenido por el alumno en el ensayo.

Pregunta:
* Etiqueta ejetemático: Corresponde a la categoría temática asignada a la pregunta (Ej: Álgebra, Ecuaciones, etc.)
*Asignatura: Asignatura a la que pertenece la pregunta.

Visualizador:
* Estadística Resultado: Analiza los resultados obtenidos por los alumnos de un curso, entregando un promedio general.

Departamento:
Encargado de gestionar las preguntas que serán seleccionadas para los ensayos, así como la información asociada a estas. 

------------------------------------------------------------------
Alumno-Docente
* Uno o muchos alumnos cursan con un docente.
* Un docente esta a cargo de un curso que contiene varios alumnos.

Alumno-Ensayo
* Uno o muchos alumnos pueden realizar uno o muchos ensayos.
* Un alumno puede realizar ensayos de varias categorías.

Docente-Ensayo
* Un docente crea un ensayo.
* Un docente puede crear varios ensayos para cursos distintos.

Ensayo-Visualizador
* Un ensayo o varios ensayos pueden analizarse por el visualizador.
* El visualizador analiza los resultados obtenidos por los alumnos en los ensayos, dando así un promedio de este.

Ensayo-Pregunta
* Un ensayo contiene muchas preguntas.
* Un ensayo administra varias preguntas de una asignatura y estas pueden ser elegidas según si categoría.

Pregunta-Departamento
* Un departamento administra las preguntas.



