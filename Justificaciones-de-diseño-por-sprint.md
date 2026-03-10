Argumentar las decisiones tomadas en el diseño del flujo del trabajo ágil, como la división de tarea en Sprints y el uso de Labels y Milestones optimizan la gestión y el seguimiento del proyecto.  

## Sprint 1
[justificación de diseño sprint 1 ](https://github.com/puj-course/FIS_2610_3517_G1/issues/7)

## Sprint 2
Historia de Usuario: HU-01 – Inicio de sesión de usuarios

Durante el Sprint 2 del proyecto MedTrack, el equipo se enfocó en implementar la funcionalidad de autenticación de usuarios, permitiendo que los cuidadores puedan iniciar sesión utilizando su correo electrónico y contraseña para acceder de manera segura a la información de los pacientes bajo su cuidado.

La implementación de esta funcionalidad fue dividida en varias sub-issues, asignadas a diferentes roles del equipo Scrum, con el objetivo de distribuir las responsabilidades de acuerdo con las competencias y responsabilidades propias de cada rol dentro del proceso de desarrollo ágil.

División de tareas y asignación de roles

La historia de usuario HU-01 fue descompuesta en cinco sub-issues que cubren diferentes aspectos del diseño e implementación del sistema de autenticación.

Diseño del modelo de usuario en base de datos (#24) – Product Owner

La sub-issue relacionada con el diseño del modelo de usuario fue asignada al Product Owner, ya que este rol es responsable de asegurar que los elementos del sistema reflejen correctamente las necesidades del usuario final. En este caso, el diseño de la estructura de la tabla de usuarios debía contemplar atributos fundamentales para la autenticación, como nombre, correo electrónico, contraseña y rol del usuario.

La decisión de incluir el correo como identificador único responde a la necesidad de garantizar la unicidad de cada cuenta y facilitar el proceso de autenticación dentro del sistema. Además, se estableció una restricción en el campo de rol para limitar los valores permitidos a “cuidador” y “administrador”, lo que contribuye a mantener la integridad de los datos y facilitar la gestión futura de permisos dentro de la aplicación.

Encriptación de contraseñas (#27) – Scrum Master

La implementación del mecanismo de encriptación de contraseñas fue asignada al Scrum Master, con el objetivo de asegurar que el sistema cumpla con prácticas básicas de seguridad en el manejo de credenciales.

La decisión de no almacenar las contraseñas en texto plano responde a principios fundamentales de seguridad en aplicaciones web. En su lugar, se implementó un proceso de encriptación que protege las credenciales de los usuarios frente a posibles accesos no autorizados a la base de datos.

Esta decisión de diseño contribuye a garantizar que la información sensible de los usuarios se maneje de manera segura, reduciendo riesgos de exposición de datos y alineando el sistema con prácticas recomendadas en el desarrollo de software seguro.

Creación de la interfaz de inicio de sesión (#28) – Sprint Planner

La interfaz de inicio de sesión fue diseñada como una página web sencilla e intuitiva, permitiendo a los cuidadores ingresar su correo electrónico y contraseña para acceder al sistema.

Esta tarea fue asignada al Sprint Planner, quien se encargó de organizar la estructura visual y funcional del formulario de autenticación. Se priorizó una interfaz clara y minimalista, con el fin de facilitar su uso por parte de cuidadores que pueden no tener experiencia técnica.

La interfaz incluye campos de entrada para correo y contraseña, así como mecanismos básicos de validación para garantizar que los datos requeridos sean ingresados antes de enviar la solicitud al backend.

Manejo de sesión (#29) – QA Lead

El manejo de sesión fue asignado al QA Lead, quien se encargó de definir y verificar la lógica necesaria para mantener el estado de autenticación del usuario dentro del sistema.

El diseño del manejo de sesión permite que, una vez autenticado, el usuario pueda acceder a las funcionalidades del sistema sin necesidad de volver a ingresar sus credenciales en cada interacción. Este comportamiento mejora la experiencia del usuario y permite mantener un flujo de navegación más natural dentro de la aplicación.

Además, esta funcionalidad establece la base para futuros mecanismos de control de acceso a diferentes secciones del sistema, dependiendo del rol del usuario autenticado.

Pruebas iniciales de autenticación (#30) – Configuration Manager y DevOps Engineer

Las pruebas iniciales del sistema de autenticación fueron asignadas al Configuration Manager y al DevOps Engineer, quienes se encargaron de verificar el correcto funcionamiento de la lógica de inicio de sesión y su integración con el resto del sistema.

Estas pruebas permitieron validar escenarios como:

Inicio de sesión con credenciales válidas.

Intentos de acceso con credenciales incorrectas.

Verificación del correcto funcionamiento del proceso de encriptación de contraseñas.

Validación de la comunicación entre la interfaz de usuario y el backend.

La implementación de estas pruebas contribuye a detectar posibles errores tempranamente y garantiza que la funcionalidad desarrollada cumpla con los requisitos definidos en la historia de usuario.

Conclusión

La implementación de la funcionalidad de inicio de sesión durante el Sprint 2 se diseñó siguiendo un enfoque modular y alineado con las responsabilidades de los roles Scrum dentro del equipo.

La división de la historia de usuario en sub-issues permitió abordar diferentes aspectos del sistema de autenticación de forma organizada, incluyendo el diseño de la base de datos, la seguridad de las credenciales, la interfaz de usuario, el manejo de sesiones y las pruebas iniciales de funcionamiento.

Este enfoque permitió desarrollar una funcionalidad de autenticación básica pero segura, que servirá como base para futuras mejoras del sistema MedTrack, tales como el control de permisos por rol, la gestión avanzada de sesiones y la integración con otras funcionalidades del sistema.