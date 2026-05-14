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

## Sprint 3

Planificación inicial del módulo de registro y gestión de pacientes

Durante el Sprint 3 del proyecto MedTrack, el equipo se enfocó en comenzar el desarrollo del módulo relacionado con el registro y gestión de pacientes dentro del sistema. Este módulo es fundamental para el funcionamiento de la aplicación, ya que permite a los cuidadores almacenar y gestionar la información de los pacientes bajo su cuidado.

Inicialmente, todas las funcionalidades relacionadas con el registro de pacientes se encontraban agrupadas dentro de una sola historia de usuario, lo que implicaba implementar múltiples componentes del sistema al mismo tiempo, incluyendo el diseño de la base de datos, la creación de endpoints en el backend, el desarrollo de la interfaz de registro, la validación de datos y la implementación de pruebas.

Sin embargo, durante el desarrollo del sprint se identificó que esta historia de usuario abarcaba una cantidad considerable de trabajo y requería la implementación de varias funcionalidades interdependientes, lo cual hacía difícil completarla dentro del tiempo asignado al sprint.

Reestructuración del trabajo

Debido a esta situación, el equipo tomó la decisión de dividir la historia de usuario original en varias historias de usuario más pequeñas, cada una enfocada en un aspecto específico del sistema. Esta división permitió organizar mejor el trabajo y facilitar la asignación de tareas dentro del equipo.

Las historias de usuario resultantes fueron las siguientes:

HU-02: Diseñar el modelo de datos de paciente.

HU-03: Implementar un endpoint para registrar pacientes en la base de datos.

HU-04: Visualizar la lista de pacientes registrados.

HU-05: Crear un formulario para registrar pacientes.

HU-06: Validar los datos ingresados al registrar un paciente.

HU-07: Realizar pruebas del registro de pacientes.

Cada una de estas historias aborda un componente específico del flujo de registro de pacientes, permitiendo desarrollar el sistema de forma más modular y organizada.

Resultados del Sprint

Debido a que el trabajo inicialmente estaba concentrado en una sola historia de usuario de gran alcance, el tiempo disponible durante el Sprint 3 no fue suficiente para completar todas las funcionalidades necesarias para finalizarla.

Como resultado, ninguna de las historias de usuario derivadas alcanzó el estado de “Done” durante este sprint. No obstante, el equipo logró avanzar en la planificación, el análisis y la organización de las tareas necesarias para implementar el módulo de registro de pacientes.

Decisión del equipo

Con el fin de completar correctamente las funcionalidades planificadas, el equipo decidió extender el desarrollo de estas historias de usuario al Sprint 4.

Esta decisión permitió reorganizar el trabajo en tareas más pequeñas y manejables, facilitando su implementación progresiva en el siguiente sprint y asegurando que cada componente del sistema pudiera desarrollarse y probarse adecuadamente.

Conclusión

El Sprint 3 permitió identificar la necesidad de dividir una historia de usuario demasiado amplia en varias historias más específicas, lo cual mejoró la organización del trabajo dentro del equipo. Aunque las funcionalidades relacionadas con el registro de pacientes no se completaron durante este sprint, la reestructuración del backlog permitió planificar de manera más eficiente su implementación en el Sprint 4.

Esta decisión contribuyó a mantener un desarrollo más ordenado y acorde con los principios de las metodologías ágiles, favoreciendo la entrega progresiva de funcionalidades completas y verificables en los siguientes sprints.

## Sprint 4
Implementación del módulo de registro y gestión de pacientes

Durante el Sprint 4 del proyecto MedTrack, el equipo se enfocó en completar las historias de usuario relacionadas con el registro y gestión de pacientes, las cuales habían sido planificadas inicialmente en el Sprint 3 pero no pudieron completarse dentro del tiempo establecido. Como resultado, estas historias fueron trasladadas al Sprint 4 con el objetivo de finalizar su implementación e integración dentro del sistema.

Las historias de usuario trabajadas durante este sprint fueron:

HU-02: Diseñar el modelo de datos de paciente.

HU-03: Implementar un endpoint para registrar pacientes en la base de datos.

HU-04: Visualizar la lista de pacientes registrados.

HU-05: Crear un formulario para registrar pacientes.

HU-06: Validar los datos ingresados al registrar un paciente.

HU-07: Realizar pruebas del registro de pacientes.

Estas historias conforman el flujo completo necesario para que un cuidador pueda registrar pacientes en el sistema y gestionar su información de manera estructurada.

Enfoque de diseño del sprint

El diseño de las funcionalidades implementadas en este sprint siguió una arquitectura modular, separando las responsabilidades entre el backend, el frontend y el módulo de pruebas, con el fin de facilitar la mantenibilidad del sistema y permitir futuras extensiones.

Modelo de datos de pacientes (HU-02)

Se diseñó una estructura de base de datos capaz de almacenar la información esencial de cada paciente. Este modelo incluye campos como nombres, apellidos, fecha de nacimiento, género, tipo de documento, número de documento, teléfono de contacto, EPS o aseguradora, diagnóstico principal y observaciones adicionales.

Se decidió establecer una restricción de unicidad entre el tipo de documento y el número de documento, con el objetivo de evitar registros duplicados dentro del sistema y garantizar la integridad de los datos almacenados.

Endpoint para registrar pacientes (HU-03)

A partir del modelo de datos definido, se implementó un endpoint en el backend utilizando FastAPI que permite recibir la información enviada desde el formulario de registro y almacenarla en la base de datos.

El endpoint se diseñó para manejar diferentes escenarios mediante códigos de respuesta HTTP adecuados, tales como:

201 (Created) cuando el registro del paciente se realiza correctamente.

400 (Bad Request) cuando los datos enviados no cumplen con las validaciones requeridas.

409 (Conflict) cuando se intenta registrar un paciente que ya existe en la base de datos.

Este diseño permite una comunicación clara entre el frontend y el backend, facilitando la gestión de errores y la interacción con el sistema.

Validación de datos (HU-06)

Para asegurar la calidad de la información almacenada, se implementó un módulo de validación encargado de revisar que los datos ingresados por el usuario cumplan con los requisitos definidos.

Entre las validaciones implementadas se incluyen:

Verificación de campos obligatorios.

Validación del formato de la fecha de nacimiento.

Control de fechas futuras.

Validación de valores permitidos para el género.

Verificación de que el número de documento contenga únicamente valores numéricos.

Validación del número telefónico.

Este proceso de validación se ejecuta antes de almacenar la información en la base de datos, evitando registros incorrectos o incompletos.

Formulario de registro de pacientes (HU-05)

En el frontend se implementó un formulario que permite a los cuidadores ingresar la información del paciente de forma estructurada y sencilla. La interfaz fue diseñada priorizando la claridad y facilidad de uso, considerando que muchos cuidadores pueden no tener experiencia técnica.

El formulario se conecta con el endpoint del backend para enviar los datos ingresados y recibir las respuestas correspondientes del sistema.

Visualización de pacientes (HU-04)

Como parte de la gestión de pacientes, se desarrolló una interfaz que permite visualizar la lista de pacientes registrados en el sistema. Esta funcionalidad facilita la consulta de la información almacenada y constituye la base para futuras funcionalidades relacionadas con el seguimiento del tratamiento de los pacientes.

Pruebas del registro de pacientes (HU-07)

Finalmente, se implementaron pruebas automatizadas utilizando pytest con el objetivo de verificar el correcto funcionamiento del flujo de registro de pacientes.

Las pruebas realizadas cubren diferentes escenarios, incluyendo:

Validaciones de datos obligatorios.

Validaciones de formato de información.

Detección de pacientes duplicados.

Registro exitoso de pacientes.

Manejo de errores en el endpoint.

En total se ejecutaron 15 pruebas automatizadas, todas con resultados exitosos, lo que confirma que la funcionalidad implementada opera correctamente en los escenarios evaluados.

Resultados del Sprint

Durante el Sprint 4 se logró completar la implementación del flujo completo de registro de pacientes, integrando los componentes del modelo de datos, la lógica del backend, la interfaz del frontend y el módulo de pruebas.

La finalización de estas historias de usuario permitió establecer una funcionalidad central del sistema MedTrack, que servirá como base para futuras características relacionadas con la administración de medicamentos y el seguimiento de pacientes.

Conclusión

El Sprint 4 permitió finalizar las funcionalidades relacionadas con el registro y gestión de pacientes que habían sido planificadas en el Sprint anterior. Gracias a la integración de los diferentes componentes del sistema y a la implementación de pruebas automatizadas, se logró desarrollar una solución funcional que garantiza la integridad de los datos y el correcto funcionamiento del flujo de registro.

Este módulo representa un componente fundamental del sistema MedTrack, ya que permite centralizar la información de los pacientes y constituye el punto de partida para el desarrollo de futuras funcionalidades orientadas al seguimiento del tratamiento y la administración de medicamentos.

## Sprint 5

Historia de Usuario: HU-08 a HU-13 – Gestión de medicamentos por paciente

Durante el Sprint 5 del proyecto MedTrack, el equipo se enfocó en la implementación del módulo de gestión de medicamentos por paciente, una funcionalidad fundamental que permite a los cuidadores registrar, organizar y consultar los medicamentos asociados a cada paciente, incluyendo información como dosis y horarios de administración.

Las historias de usuario desarrolladas en este sprint abarcan el flujo completo de esta funcionalidad:

HU-08: Diseñar el modelo de datos de medicamento.
HU-09: Implementar endpoint de registro de medicamentos.
HU-10: Crear formulario de registro de medicamentos.
HU-11: Listado de medicamentos por paciente.
HU-12: Validaciones del módulo.
HU-13: Pruebas del módulo.

Estas historias permiten construir una funcionalidad integral que servirá como base para módulos posteriores como recordatorios, alertas y seguimiento del tratamiento.

Enfoque de diseño del sprint

El desarrollo del módulo se realizó siguiendo una arquitectura modular, separando responsabilidades entre backend, frontend y pruebas. Esto permite mejorar la mantenibilidad del sistema y facilita la incorporación de nuevas funcionalidades en el futuro.

Modelo de datos de medicamentos (HU-08)

Se diseñó una estructura de base de datos que permite almacenar la información relevante de cada medicamento, incluyendo nombre, dosis, frecuencia y horario. Además, se estableció una relación directa con el paciente para asegurar la correcta asociación de los tratamientos.

Endpoint de registro de medicamentos (HU-09)

Se implementó un endpoint que permite registrar medicamentos en la base de datos, manejando distintos escenarios mediante códigos HTTP adecuados para garantizar una comunicación clara con el frontend.

Formulario de registro (HU-10)

Se desarrolló un formulario en el frontend que permite a los cuidadores ingresar la información de los medicamentos de manera estructurada, priorizando la usabilidad y claridad en la interfaz.

Listado de medicamentos (HU-11)

Se implementó una vista que permite consultar los medicamentos registrados por paciente, facilitando la visualización y gestión de la información.

Validaciones (HU-12)

Se incorporaron validaciones tanto en frontend como en backend para asegurar la calidad de los datos, evitando registros incompletos o incorrectos.

Pruebas del módulo (HU-13)

Se desarrollaron pruebas automatizadas para validar el correcto funcionamiento del registro, consulta y validación de medicamentos.

Resultados del Sprint

Durante este sprint se logró implementar el flujo completo de gestión de medicamentos por paciente, integrando correctamente los componentes del sistema y asegurando su funcionamiento mediante pruebas.

Conclusión

El Sprint 5 permitió establecer una de las funcionalidades centrales del sistema MedTrack, proporcionando una base sólida sobre la cual se construyen los módulos de recordatorios, alertas y seguimiento del tratamiento.

## Sprint 6

Historia de Usuario: HU-12 a HU-17 – Módulo de recordatorios de medicamentos

Durante el Sprint 6, el equipo se enfocó en la implementación del módulo de recordatorios de medicamentos, el cual complementa directamente la funcionalidad desarrollada en el sprint anterior.

Las historias de usuario trabajadas fueron:

HU-12: Modelo de datos del recordatorio.
HU-13: Endpoint para crear recordatorio.
HU-14: Endpoint para consultar recordatorios.
HU-15: Formulario para programar recordatorio.
HU-16: Listado de recordatorios activos.
HU-17: Pruebas funcionales del módulo.
Enfoque de diseño del sprint

Este sprint se planteó como una extensión del módulo de medicamentos, manteniendo coherencia en la arquitectura y reutilizando componentes previamente desarrollados.

Modelo de datos y endpoints

Se diseñó un modelo de datos que permite asociar recordatorios a medicamentos y pacientes, junto con endpoints para su creación y consulta.

Interfaz de usuario

Se implementó un formulario para programar recordatorios y una vista que permite visualizar los recordatorios activos, facilitando la interacción del usuario.

Pruebas del módulo (HU-17)

Se desarrollaron pruebas funcionales para validar la correcta creación y consulta de recordatorios, asegurando su integración con el sistema existente.

Planificación y estimación

Se utilizó la técnica de Scrum Poker para estimar la complejidad de las historias de usuario, lo que permitió una mejor organización del trabajo y distribución de tareas.

Resultados del Sprint

Se logró implementar un sistema funcional de recordatorios, completamente integrado con el módulo de medicamentos.

Conclusión

El Sprint 6 permitió extender la funcionalidad del sistema hacia la gestión temporal de los tratamientos, incrementando significativamente el valor del producto para los usuarios.

## Sprint 7

Historia de Usuario: HU-20 a HU-25 – Integración frontend y backend

Durante el Sprint 7, el equipo se enfocó en la integración del frontend con el backend, con el objetivo de que el sistema funcione con datos reales almacenados en la base de datos.

Las historias de usuario desarrolladas fueron:

HU-20: Conectar login con endpoint.
HU-21: Conectar registro de pacientes.
HU-22: Conectar dashboard.
HU-23: Conectar registro de medicamentos.
HU-24: Conectar vista de medicamentos.
HU-25: Conectar lista de recordatorios.
Enfoque del sprint

El objetivo principal fue establecer la comunicación entre las interfaces de usuario y los servicios del backend mediante el consumo de APIs.

Integración de funcionalidades

Cada vista del frontend fue conectada a su respectivo endpoint, asegurando que las operaciones realizadas por el usuario se reflejen correctamente en la base de datos.

Resultados del Sprint

El sistema dejó de depender de datos simulados y comenzó a operar con datos reales, logrando una integración completa entre frontend y backend.

Conclusión

Este sprint marcó un avance significativo en el proyecto, transformándolo en una aplicación funcional con persistencia de datos y comportamiento real.

## Sprint 8

Historia de Usuario: HU-27 a HU-29 – Mejora de arquitectura y patrones de diseño

Durante el Sprint 8, el equipo se enfocó en mejorar la arquitectura del sistema e implementar patrones de diseño.

Las historias de usuario trabajadas fueron:

HU-27: Gestión de alertas de medicamentos.
HU-28: Creación estandarizada de pacientes.
HU-29: Punto centralizado de acceso a servicios.
Enfoque de diseño del sprint

Cada historia fue diseñada para implementar al menos un patrón de diseño, con el objetivo de mejorar la organización del sistema.

Implementaciones clave

Se desarrolló un sistema de alertas para detectar inconsistencias en la administración de medicamentos, se centralizó la creación de objetos de pacientes y se implementó un punto único de acceso a los servicios del backend.

Resultados del Sprint

Se logró mejorar la estructura del sistema, reduciendo el acoplamiento y facilitando la mantenibilidad.

Conclusión

El Sprint 8 permitió fortalecer la calidad técnica del proyecto, asegurando que el sistema esté preparado para escalar y evolucionar.

## Sprint 9

Historia de Usuario: HU-30 a HU-35 – Panel de control diario

Durante el Sprint 9, el equipo se enfocó en la implementación de un panel de control diario para la gestión de medicamentos.

Las historias de usuario fueron:

HU-30: Resumen diario de medicamentos.
HU-31: Marcar medicamento como tomado.
HU-32: Visualización de estados.
HU-33: Endpoint de tomas del día.
HU-34: Alertas por retraso.
HU-35: Historial de tomas.
Enfoque del sprint

Se buscó centralizar la información del día en una sola vista que facilite la toma de decisiones del cuidador.

Funcionalidades implementadas

Se desarrolló un sistema que permite visualizar el estado de los medicamentos, registrar su toma y generar alertas en caso de retrasos.

Resultados del Sprint

Se logró implementar una vista integral que mejora significativamente la experiencia del usuario.

Conclusión

Este sprint aportó una funcionalidad de alto valor que permite un seguimiento claro y eficiente del tratamiento.

## Sprint 10

Historia de Usuario: Historial de tomas y preparación para pre-sustentación

Durante el Sprint 10, el equipo enfocó sus esfuerzos en preparar el sistema para la pre-sustentación del proyecto.

Enfoque del sprint

Se priorizaron funcionalidades clave relacionadas con el historial de tomas de medicamentos, junto con requerimientos no funcionales necesarios para la presentación.

Requerimientos no funcionales

Se trabajó en integración continua, despliegue, documentación y mejoras de visualización.

Resultados del Sprint

Se logró consolidar el sistema tanto a nivel funcional como técnico, asegurando su correcto funcionamiento para la presentación.

Conclusión

El Sprint 10 permitió preparar el proyecto de manera integral para su evaluación, garantizando una presentación sólida y completa del sistema MedTrack.

## Sprint 11

El objetivo principal de este sprint fue mejorar la visualización y análisis del tratamiento de los pacientes mediante la implementación de un módulo de resumen clínico centralizado. Para ello, se desarrollaron funcionalidades orientadas a mostrar información relevante de forma clara, rápida y organizada para el cuidador.

Durante el Sprint Planning se identificó la necesidad de consolidar los datos de medicamentos, historial de tomas y métricas de cumplimiento en una única vista, permitiendo al usuario comprender el estado general del tratamiento sin navegar entre múltiples pantallas.

La HU-38 se enfocó en la construcción de una tarjeta resumen del paciente, mostrando medicamentos activos e información esencial del tratamiento. Esta funcionalidad buscó mejorar la accesibilidad y rapidez de consulta para el cuidador.

La HU-39 estuvo orientada al cálculo del porcentaje de cumplimiento del tratamiento, permitiendo medir qué tan correctamente se están administrando los medicamentos. Para esto se implementó lógica de procesamiento sobre el historial de tomas registradas.

La HU-40 permitió incorporar alertas visuales relacionadas con tomas atrasadas u omitidas, facilitando la identificación de posibles riesgos en el tratamiento y apoyando la toma de decisiones del cuidador.

La HU-41 se centró en la implementación de un endpoint especializado para retornar el resumen completo del paciente, integrando métricas, historial y medicamentos en una sola respuesta estructurada para el frontend.

La HU-42 permitió construir el objeto resumen de forma centralizada desde la capa de servicios, garantizando consistencia en los datos mostrados y desacoplando la lógica de negocio de los endpoints.

Finalmente, la HU-43 buscó mejorar la navegación del sistema permitiendo acceder directamente al resumen detallado desde la lista de pacientes, reduciendo pasos innecesarios y mejorando la experiencia de usuario.

Con la implementación de estas historias de usuario se logró fortalecer el módulo de seguimiento clínico del sistema, proporcionando información más clara, métricas de cumplimiento y alertas visuales que facilitan el monitoreo del tratamiento por parte del cuidador.

## Sprint 12

El objetivo principal de este sprint fue realizar la migración progresiva de los módulos principales del sistema hacia MongoDB Atlas, permitiendo centralizar la información en una base de datos compartida en la nube y garantizar persistencia multiusuario.

Durante el Sprint Planning se identificó que el uso de SQLite limitaba la sincronización de información entre integrantes y dispositivos, dificultando las pruebas colaborativas y el acceso concurrente a los datos del sistema. Por esta razón, se definió como prioridad la migración de los módulos principales a MongoDB.

La HU-44 estuvo orientada a migrar el módulo de autenticación, permitiendo que los usuarios registrados fueran almacenados en una base de datos compartida y accesible desde cualquier entorno de ejecución. Esto permitió mantener consistencia en los datos de autenticación entre todos los integrantes del equipo.

La HU-45 se enfocó en la migración del módulo de pacientes hacia MongoDB y en la asociación de cada paciente con el cuidador que lo registró. Esta decisión permitió mejorar la organización de los datos y restringir el acceso únicamente a los pacientes relacionados con cada usuario autenticado.

La HU-46 permitió trasladar el módulo de medicamentos hacia MongoDB, garantizando persistencia centralizada y consulta de medicamentos desde diferentes computadores o entornos de trabajo.

La HU-47 estuvo orientada a migrar los recordatorios hacia MongoDB, permitiendo mantener sincronización de horarios y configuraciones de recordatorios en tiempo real.

La HU-48 correspondió a la migración del módulo de tomas, permitiendo almacenar y consultar registros de administración de medicamentos directamente desde la base de datos.

Finalmente, la HU-49 permitió centralizar el historial de tomas en MongoDB Atlas, facilitando la consulta del cumplimiento del tratamiento desde cualquier dispositivo y garantizando persistencia continua de la información histórica.

Con la ejecución de estas historias de usuario se logró consolidar una arquitectura basada en MongoDB Atlas, mejorando la escalabilidad, sincronización y disponibilidad de los datos del sistema, además de preparar la aplicación para futuras funcionalidades multiusuario y despliegues.

# Sprint 13

El objetivo principal de este sprint fue consolidar la modernización tecnológica del proyecto mediante la integración completa del frontend React/Vite con el backend FastAPI, además de fortalecer el proceso de calidad y automatización del sistema.

Durante el Sprint Planning se identificó la necesidad de reemplazar las interfaces iniciales estáticas por una arquitectura frontend moderna que permitiera una navegación más fluida, organizada y escalable. Asimismo, se priorizó la estabilización del sistema mediante pruebas automatizadas y pipelines CI/CD.

La HU-50 estuvo orientada a implementar una interfaz web moderna utilizando React/Vite, buscando mejorar la experiencia de usuario, la navegación entre módulos y la organización visual de la aplicación.

La HU-51 permitió configurar completamente el frontend React/Vite y garantizar su comunicación funcional con el backend FastAPI, habilitando la navegación desde navegador y la interacción dinámica con los endpoints del sistema.

La HU-52 se enfocó en la reorganización de componentes y rutas del frontend, permitiendo estructurar las vistas de pacientes, medicamentos, tomas y recordatorios de manera modular y reutilizable para facilitar el mantenimiento futuro de la aplicación.

La HU-53 estuvo orientada a corregir, adaptar y automatizar las pruebas unitarias y funcionales del sistema tras la migración hacia MongoDB y la integración del nuevo frontend. Además, se implementaron pipelines CI/CD y notificaciones automáticas mediante Telegram para monitorear continuamente el estado del proyecto.

La HU-54 correspondió a la integración del entorno Docker con frontend y backend, permitiendo ejecutar toda la aplicación mediante contenedores y garantizando compatibilidad entre entornos de desarrollo y despliegue.

Finalmente, la HU-55 permitió establecer la comunicación completa entre React y FastAPI, asegurando que funcionalidades como login, pacientes, medicamentos y tomas funcionaran correctamente tanto en ejecución local como dentro de Docker.

Con la ejecución de estas historias de usuario se logró consolidar una arquitectura moderna basada en React, FastAPI y MongoDB, además de fortalecer la automatización, integración continua y estabilidad general del sistema.

# Sprint 14

El objetivo principal de este sprint fue finalizar los procesos de calidad, despliegue, documentación y monitoreo del proyecto, preparando la versión final de MedTrack para su entrega académica y ejecución estable en diferentes entornos.

Durante el Sprint Planning se identificó la necesidad de fortalecer la evidencia técnica del proyecto mediante métricas de calidad, automatización de despliegue, documentación estructurada y mecanismos de notificación para mejorar el monitoreo del tratamiento.

La HU-56 estuvo orientada a implementar y documentar métricas de calidad utilizando SonarQube Cloud y métricas internas del proyecto, permitiendo evidenciar aspectos relacionados con mantenibilidad, confiabilidad, seguridad y calidad técnica del backend.

La HU-57 se enfocó en la implementación de alertas automáticas mediante servicios de mensajería para notificar al cuidador cuando una toma de medicamento no fuera registrada dentro del tiempo esperado. Esta funcionalidad buscó mejorar la capacidad de reacción ante posibles olvidos o incumplimientos del tratamiento.

La HU-58 permitió actualizar la configuración de despliegue utilizando Docker y Docker Compose, garantizando que la versión final del sistema pudiera ejecutarse de manera consistente y reproducible en diferentes entornos de desarrollo y ejecución.

La HU-59 estuvo orientada al seguimiento y documentación del proceso ágil del proyecto, recopilando métricas relacionadas con commits, issues, milestones y participación colaborativa del equipo, con el objetivo de evidenciar la aplicación de Scrum y la trazabilidad técnica del desarrollo.

Finalmente, la HU-60 permitió actualizar y reorganizar la documentación del proyecto tanto en el README como en la Wiki de GitHub, consolidando información relacionada con arquitectura, tecnologías, despliegue, testing, automatización y estructura general del sistema.

Con la ejecución de estas historias de usuario se logró consolidar la etapa final del proyecto, fortaleciendo la calidad técnica, la documentación, la automatización y la preparación del sistema para su entrega final.
