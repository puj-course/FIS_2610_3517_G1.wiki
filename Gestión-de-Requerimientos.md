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

