# Gestión de Requerimientos

Esta sección documenta los requerimientos funcionales y no funcionales definidos en la fase de análisis.  
Actualmente, estos están en proceso de definición y validación. En esta etapa el equipo se encuentra consolidando las historias de usuario y criterios de aceptación, los cuales serán documentados en la próxima actualización de la Wiki.


## Requerimientos

| Código-Req | Especificación | Justificación | Alcanzable | Tipo | Prioridad | Label |
|---|---|---|---|---|---|---|
| REQ-001 | El sistema debe permitir registrar cuidadores mediante correo y contraseña | Permite identificar usuarios y proteger información médica | Se puede implementar mediante formularios conectados a base de datos y cifrado de contraseñas | Funcional | Alta | Front |
| REQ-002 | El sistema debe permitir iniciar sesión | Permite acceso seguro a la información | Se puede implementar mediante validación de credenciales almacenadas en base de datos | Funcional | Alta | Front |
| REQ-003 | El sistema debe permitir registrar pacientes asociados a un cuidador | Permite organizar tratamientos y evitar errores entre pacientes | Se puede implementar mediante relaciones en base de datos entre cuidador y paciente | Funcional | Alta | Front |
| REQ-004 | El sistema debe permitir editar información del paciente | Mantiene datos actualizados y correctos | Se puede implementar mediante formularios de edición que actualicen registros en la base de datos | Funcional | Media | Front |
| REQ-005 | El sistema debe permitir eliminar pacientes | Permite mantener la base de datos organizada | Se puede implementar mediante eliminación del paciente de la base de datos con confirmación previa del usuario | Funcional | Media | Front |
| REQ-006 | El sistema debe permitir registrar medicamentos | Permite seguimiento adecuado del tratamiento | Se puede implementar mediante formulario con nombre, dosis, frecuencia y duración almacenados en la base de datos | Funcional | Alta | Front |
| REQ-007 | El sistema debe permitir editar medicamentos registrados | Permite ajustar tratamientos cuando cambien indicaciones médicas | Se puede implementar mediante funcionalidad de actualización sin perder historial | Funcional | Media | Front |
| REQ-008 | El sistema debe permitir programar horarios de toma de medicamentos | Permite crear recordatorios automáticos | Se puede implementar almacenando horarios y usando sistema de notificaciones | Funcional | Alta | Front |
| REQ-009 | El sistema debe enviar recordatorios de toma de medicamentos | Reduce los olvidos y posibles errores | Se puede implementar con notificaciones programadas | Funcional | Alta | Front |
| REQ-010 | El sistema debe registrar si la dosis fue tomada o no | Permite controlar adherencia a los medicamentos y tratamiento | Se puede implementar mediante un botón de confirmación que registre fecha y hora | Funcional | Media | Front, Pruebas |
|REQ-011| El sistema debe generar alertas en caso de mezclas peligrosas de medicamentos | Reduce riesgos médicos | Se puede implementar mediante la validación de medicamentos registrados | Funcional | Media | Diseño, Pruebas|
|REQ-012| El sistema debe generar alertas en caso de dosis duplicadas | Evita sobredosis posibles | Se puede implementar validando horarios y dosis antes de guardar registros | Funcional | Alta | Diseño, Pruebas|
|REQ-013| El sistema debe generar alertas sobre dosis olvidadas | Mejora adherencia a medicamentos y tratamiento | Se puede implementar comparando el horario que se programo vs el registro de confirmación | Funcional | Alta | Diseño, Pruebas|
|REQ-014| El sistema debe mostrar el historial médico a usuarios autorizados | Permite seguimiento clínico preciso | Se puede implementar teniendo una consulta protegida de la base de datos | Funcional | Media | Front |
|REQ-015| El sistema debe generar reportes médicos | Facilita análisis para profesionales de salud o cuidadores | Se puede implementar generando reportes visuales o exportables | Funcional | Baja | Despliegue y Documentación|
|REQ-016| El sistema debe enviar recordatorios en tiempo real | Mejora la precisión del tratamiento y la toma de medicamentos | Se puede implementar mediante notificaciones automatizadas | No Funcional (Rendimiento) | Alta | Despliegue y Documentación |
|REQ-017| El sistema debe ser usable por personas sin conocimiento médico| Es nuestro público objetivo principal | Se puede implementar mediante pruebas de usabilidad y usar diseño centrado en usuario | No Funcional (Usabilidad)| Alta | Diseño|
|REQ-018| El sistema debe tener una interfaz simple e intuitiva | Reduce errores en el uso | Se puede implementar mediante principios de UX | No Funcional (Usabilidad)| Alta | Diseño|
|REQ-019| El sistema debe estar disponible en todo momento | Evita fallas en tratamientos por caídas del sistema | Se puede implementar alojando en servidores con respaldo | No Funcional (Disponibilidad) | Alta | Diseño, Despliegue y Documentación|
|REQ-020| El sistema debe soportar múltiples usuarios simultáneamente | Permite el crecimiento del sistema | Se puede implementar usando arquitectura escalable | No Funcional (Escalabilidad) | Media | Despliegue y Documentación |
|REQ-021| El sistema debe mostrar instrucciones educativas sobre cómo administrar cada medicamento y el tratamiento | Ayuda a cuidadores sin formación médica a reducir errores y hacer un buen cuidado del paciente | Se puede implementar asociando contenido educativo necesario | Funcional | Alta | Front |
|REQ-022| El sistema debe llevar un registro histórico detallado de las tomas | Permite llevar registro y poder trazar todo el tratamiento con precisión | Se puede implementar almacenando la información necesaria de cada toma | Funcional |Media | Diseño |
|REQ-023| El sistema debe proteger los datos | Proteger la información médica sensible | Se puede implementar mediante cifrado de contraseñas y datos importantes | No Funcional (Seguridad) | Alta | Diseño, Pruebas |
|REQ-024| El sistema debe permitir a los usuarios inscribirse a los cursos de salud | Brindar acceso a conocimiento específico relacionado a temas de salud | Se puede implementar mediante formulario con datos de cuenta de usuario |  Funcional  | Alta | Front |
|REQ-025| El sistema debe permitir a los usuarios inscribirse a los conversatorios de salud | Brindar acceso a desarrollo de habilidades relacionadas a la labor de cuidador sin experiencia | Se puede implementar mediante formulario con datos de cuenta de usuario |  Funcional  | Alta | Front |
|REQ-026| El sistema debe permitir a los usuarios inscribirse a los programas de salud mental | Brindar acceso a herramientas relacionadas al desarrollo en la salud mental propia | Se puede implementar mediante formulario con datos de cuenta de usuario |  Funcional  | Alta | Front |






