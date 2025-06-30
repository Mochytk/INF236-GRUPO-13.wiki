## Lo que logramos
- Inicio de sesión: Logramos implementar un sistema de inicio de sesión básico, que aunque de momento no tenga integradas las APIs dadas por el SIP ni el sistema de Google, nos sirve como base para integrarlos y para separar de momento las otras funciones del sistema correspondientes a los alumnos y a los docentes. Este inicio de sesión esta directamente relacionado con la HU005 relacionada con la autenticación de los profesores y a su vez nos sirve como base para el resto de las HU ya que todas requieren un inicio de sesión para acceder a la función ya sea del alumno o del docente.
- Navegar asignaturas: Una vez iniciada la sesión como alumno aparecen opciones de asignaturas para posteriormente ver los ensayos disponibles de estas asignaturas. Esto esta relacionado con la HU004 donde el alumno pide poder elegir y realizar ensayos.
- Realizar pruebas: Se implementaron cuestionarios simples donde aparecen las preguntas escritas, y la opción de elegir respuestas, además de un botón para finalizar la prueba. Esto resuelve la HU004 donde el alumno pide poder realizar los ensayos, además es un paso necesario para resolver la HU002 que pide poder ver los resultados después de responder el ensayo. Además, durante el ensayo aparece un temporizador, el cual inicia automáticamente al iniciar el ensayo y envía el comando de finalización del ensayo al terminar el tiempo, lo cual responde a la HU006.
- Ver resultados: Una vez realizada la prueba, cuando el alumno oprime el botón de finalizar le aparecerá automáticamente el puntaje obtenido, resolviendo directamente la HU002 relacionada a esto.

## Funcionalidades asociadas a cada HU
![image](https://github.com/user-attachments/assets/b07c7e3c-23af-46c6-aa57-ec795e882203)

## ¿Fue un éxito el proyecto?
Como grupo, consideramos que logramos cumplir los objetivos fundamentales que nos planteamos al iniciar el proyecto. Si bien no todas las funcionalidades propuestas fueron completadas, sí se desarrollaron los elementos esenciales para que la plataforma fuera funcional y representara una solución realista al problema planteado.

Durante el período de trabajo logramos:
- Implementar un sistema de inicio de sesión funcional (aunque sin integración con las APIs institucionales aún).
- Permitir que los estudiantes naveguen por las materias, rindan ensayos simples y visualicen sus resultados al finalizar.
- Construir las bases de datos necesarias para sustentar la lógica del sistema y sus distintos perfiles.
- Desarrollar el sistema utilizando tecnologías robustas como Django, Django REST y Vue, garantizando un diseño estructurado y organizado.

Desde nuestra perspectiva, el proyecto fue un éxito, ya que se logró crear una versión funcional y coherente con los objetivos principales del sistema. La plataforma permite a los alumnos interactuar con los ensayos de manera significativa, lo que responde al eje central del encargo.

Factores que influyeron en el resultado del proyecto:
- Tiempo disponible: El proyecto presentaba un desafío considerable en términos de implementación y diseño, algunas funciones como la implementación de APIs externas o el uso de frameworks a los cuales no estabamos familiarizados requerían más tiempo de desarrollo del que teníamos disponible. Aun así, se priorizaron aquellas tareas que consideramos que entregaban valor directo a los usuarios.
- Problemas de planificación en el desarrollo de HU: Un punto importante a destacar fue la planificación de funcionalidades. Durante el desarrollo del proyecto incluimos seis HU, de las cuales las historias 001 y 003 (implementadas al inicio del todo) no lograron implementarse. Esto se debe a que intentamos desarrollar funcionalidades complejas relacionadas con los resultados sin haber construido las bases necesarias. Esta decisión fue un error de enfoque, que afectó el cumplimiento de algunos objetivos y representa un aprendizaje clave: el orden en el que se planifican e implementan los requerimientos es tan importante como los requerimientos mismos.
- Priorización efectiva: A pesar de lo anterior, el grupo supo priorizar correctamente aquellas funciones que permitían entregar una solución real y operativa (al menos parcialmente) para los estudiantes.
- Trabajo colaborativo y compromiso: Los miembros del grupo mantuvimos una buena comunicación, adaptandonos a los desafíos técnicos y se logró construir una solución que funciona correctamente dentro de lo que fue posible desarrollar en el tiempo definido.