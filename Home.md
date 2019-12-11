# Página de inicio (Home)

_El Examen **Clínico Objetivo Estructurado (ECOE)** es un tipo de evaluación de las habilidades y competencias clínicas en la Licenciatura de Medicina. Pueden incluir diferentes elementos para valorar el desempeño de los médicos en formación. Es una forma de evaluar las habilidades clínicas, está constituido por estaciones que forman un circuito, en cada estación el alumno se enfrenta a un escenario que evalúa la habilidad clínica en tres áreas de dominio: cognitivo, actitudinal y psicomotriz. Su implementación es de gran ayuda en la evaluación de competencias profesionales de un plan de estudios con cualidades clínicas._

**OpenECOE** es una aplicación que permite la implentación de dicho examen y su posterior corrección automatizada. Este sistema está basado en Web y dispone de una API para su la integración con otros sistemas.
* El acceso la haremos mediante la url: [openecoe.umh.es](http://openecoe.umh.es)

![Página de Inicio](http://www.uv.es/scubero/images/openecoe/home.png)

* Se nos abrirá la pagina de inicio mostrándonos dos enlaces: **Evaluation** y **Admin**
1. **Evaluation**: esta sección nos mostrará los cuestionarios de evaluación ECOE.
2. **Admin**: esta sección nos mostrará la sección de administración de la plataforma donde crear y administrar todos los aspectos que construirán nuestra ecoe (áreas, estaciones, cronómetros, planificador, alumnos y preguntas).
# Página de acceso (Login)
* Una vez seleccionada la opción **Admin**, se nos abrirá la siguiente página, donde introduciremos nuestras credenciales:

![Login](http://www.uv.es/scubero/images/openecoe/login.png)

* **Credenciales**: Si has instalado el sistema por defecto mediante ansible el usuario será: 'admin@openecoe.umh.es' con el password: '1234567890'.

# Administración de ECOES

* En esta sección de la aplicación podremos crear diferentes exámenes ECOE e integrar sus elementos asociados.

* La **ECOE** consiste en un circuito de N **estaciones** (boxes) o situaciones por las que los alumnos pasarán de forma consecutiva con un **tiempo** de N minutos (ej: 9 min por estación y/o 2 min de descanso entra estaciones). 
* Desde el menú de administración podremos ir diseñando todos estos aspectos asociados a nuestra ECOE.


![Login](http://www.uv.es/scubero/images/openecoe/createECOE.png)
# Crear nueva ECOE

* En el menú de la izquierda veremos 2 enlaces: '**+ Crear nueva ECOE**' y '**Panel de Control**'.

* Si seleccionamos el enlace '**+ Crear nueva ECOE**', se nos mostrará una nueva ventana donde podremos 
introducir el nombre identificativo que queramos poner a nuestra ECOE.

![Login](http://www.uv.es/scubero/images/openecoe/createECOE2.png)

* Finalmente una vez introducido el texto (único campo obligatorio) el botón '**Aceptar**' estará activo pudiendo confirmar el formulario y mostrándose una página similar a esta:

![Login](http://www.uv.es/scubero/images/openecoe/EdicionECOE.png)

# ÁREAS
* Como hemos comentado anteriormente, el exámen ECOE está constituido por estaciones que forman un circuito, en cada estación el alumno enfrenta un escenario que evalúa la habilidad clínica en tres áreas de dominio: **cognitivo, actitudinal y psicomotriz**.
* La prueba ECOE evalua 8 competencias clínicas: 
1. Anamnesis
2. Exploración física
3. Comunicación
4. Habilidades técnicas
5. Juicio clínico
6. Manejo diagnóstico y tratamiento
7. Prevención y promoción de la salud
8. Relaciones interprofesionales y aspectos éticos y legales.



![Login](http://www.uv.es/scubero/images/openecoe/areas.png)
## Añadir Áreas

![Login](http://www.uv.es/scubero/images/openecoe/addAreas.png)
* Como vemos en la imagen podemos añadir tantas áreas como deseemos y sólo es necesario añadir el nombre del área y asignar un código de identificación.

# Estaciones
* En el ECOE existen **3 tipos de estaciones**: 
1. Con **paciente simulado estandarizado**: donde el alumno interactúa con el paciente como si estuviera en consultorio u hospital. 
2. De **silla o banco**: donde el estudiante interpreta estudios de laboratorio o gabinete y establece un diagnóstico y el posible tratamiento. 
3. Con **simuladores o maniquíes**: donde habitualmente se evalúan competencias instrumentales o procedimientos, estando presente un evaluador que valora el desempeño del alumno. 

![station](http://www.uv.es/scubero/images/openecoe/estaciones.png)

## Añadir Estaciones
![addstation](http://www.uv.es/scubero/images/openecoe/addEstacion.png)
# Cronómetros
* El tiempo para cada una de las estaciones suele ser de
entre 10 y 15 minutos y cada estación representa un instrumento de evaluación independiente. 
## Fases
![chrone](http://www.uv.es/scubero/images/openecoe/cronometros.png)
### Añadir Fases
![Login](http://www.uv.es/scubero/images/openecoe/addFase.png)
# Planificador/Planner
* El planificador nos permitirá distribuir en número de rondas a nuestros estudiantes y asignarles un turno (número de rondas por turno)
![turn](http://www.uv.es/scubero/images/openecoe/turno.png)
![addturn](http://www.uv.es/scubero/images/openecoe/addturno.png)
### Seleccionar estudiantes
![addstudentstoplanner](http://www.uv.es/scubero/images/openecoe/Selectstudentstoplanner.png)
## Rondas/RUEDAS

* Numero de grupos de estudiantes que pasarán por las estaciones de prueba. Un ejemplo:

  * Si el centro quiere pasar el ECOE a un número de 100 alumnos y dispone de 10 estaciones, 
  podemos examinar a 10 alumnos por ronda, se necesitan realizar 10 rondas para poder evaluar 
  a los 100 alumnos, por lo que se necesitan programar 10 rondas. En la plataforma debemos 
  crear 10 rondas.

![planner](http://www.uv.es/scubero/images/openecoe/planner_rondas.png)

### Añadir Rondas a nuestra ECOE

* Una vez sabemos cuantas rondas vamos a necesitar, pasaremos a crearlas:

![addronda](http://www.uv.es/scubero/images/openecoe/addRonda.png)
## Turnos
![turn](http://www.uv.es/scubero/images/openecoe/turno.png)
### Añadir Turnos
* Las rondas que hemos creado previamente las podermos distribuir por turnos decidiendo cuantas rondas realizaremos por turno. Siguendo con el ejemplo anterior podemos realizar la prueba en un dia, diseñando 2 turnos (uno de mañana y otro de tarde), quedando 5 rondas por la mañana y 5 por la tarde. La ronda implica diferencias en los tiempos de espera antes de realizar el examen. 
![Login](http://www.uv.es/scubero/images/openecoe/addturno.png)
# Gestión de alumnos
![Alumnos](http://www.uv.es/scubero/images/openecoe/studentsTable.png)
## Añadir Alumnos
![addstudents](http://www.uv.es/scubero/images/openecoe/addStudents.png)
## Importar Alumnos
* Botón **Import**: mediante este botón podremos realizar importaciones masivas (bulk imports)mediante ficheros CSV, puedes descargar un ejemplo desde esta [URL](https://www.uv.es/scubero/json/studentTest.json).
# Preguntas
![questions](http://www.uv.es/scubero/images/openecoe/preguntas.png)
## Importar Preguntas
Botón **Import**: mediante este botón podremos realizar importaciones masivas (bulk imports) mediante ficheros CSV, puedes descargar un ejemplo desde esta [URL](https://www.uv.es/scubero/json/questions.json).
## Añadir Bloque
![block](http://www.uv.es/scubero/images/openecoe/addQuestion2.png)
![addblock](http://www.uv.es/scubero/images/openecoe/addQuestion.png)
## Añadir Preguntas al Bloque

### Tipos de Preguntas.
![typequestions](http://www.uv.es/scubero/images/openecoe/tipospregunta.png)

* **Respuesta única**: Este tipo de pregunta permite elegir una y sólo una respuesta, al proporcionar botones de elección al lado de las respuestas. 
* **Respuesta múltiple**: Este tipo de pregunta permite seleccionar una o más respuestas por medio de casillas de verificación. 
* **Rango de valores**: Este tipo de pregunta permite seleccionar entre un rango de valores predefinidos.
# Dashboard

![Login](http://www.uv.es/scubero/images/openecoe/dashboard.png)
