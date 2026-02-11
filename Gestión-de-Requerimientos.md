# Gestión de Requerimientos

Esta sección documenta los requerimientos funcionales y no funcionales definidos en la fase de análisis.  
Actualmente, estos están en proceso de definición y validación. En esta etapa el equipo se encuentra consolidando las historias de usuario y criterios de aceptación, los cuales serán documentados en la próxima actualización de la Wiki.


## Requerimientos
| Código-Req | Especificación | Justificación | Alcanzable | Tipo| Prioridad | 
|------------|---------------|--------------|------------|---------|-----------|
| REQ-001 | El sistema debe permitir registrar cuidadores mediante correo y contraseña | Permite identificar usuarios y proteger información médica | Se puede implementar con sistemas que existen de autenticación y bases de datos | Funcional | Alta | 
| REQ-002 | El sistema debe permitir iniciar sesión | Permite acceso seguro a la información | Se puede implementar con mecanismos estándar de login seguro | Funcional | Alta | 
| REQ-003 | El sistema debe permitir registrar pacientes asociados a un cuidador | Permite organizar a cuidadores los tratamientos por pacientes y evitar errores | Se puede implementar mediante bases de datos | Funcional | Alta| 
| REQ-004 | El sistema debe permitir editar información del paciente | Permite mantener los datos actualizados y correctos |  | Funcional | Media | 
| REQ-005 | El sistema debe permitir eliminar pacientes | Permite mantener los datos y las bases de datos actualizadas y correctas | | Funcional | Media | 
| REQ-006 | El sistema debe permitir registrar medicamentos | Permite el correcto seguimiento del tratamiento del paciente | | Funcional | Alta | 
| REQ-007 | El sistema debe permitir registrar medicamentos | Permite actualizar medicamentos del tratamiento | | Funcional | Media | 
| REQ-008 | El sistema debe permitir programar horarios de toma de medicamentos | Permite crear recordatorios automáticos para asegurarse de que el paceinte tome los medicamentos | | Funcional | Alta | 
| REQ-009 | El sistema debe enviar recordatorios de toma de medicación | Reduce olvidos y posibles deterioros en los tratamientos debido a fallas en toma de medicamentos| | Funcional | Alta | 
| REQ-010 | El sistema debe registrar si la dosis fue tomada o no | Permite controlar el tratamiento y mejorar el cuidado del paciente | | Funcional  | Alta| 
| REQ-011 | El sistema debe generar alertas en caso de mezclas peligrosas de medicamentos | Reduce posibles riesgos médicos | Se puede implementar mediante reglas y bases de datos sobre medicamentos y sus dosis | Funcional | Alta | 
| REQ-012 | El sistema debe generar alertas en caso de dosis duplicadas | Evita la ocurrencia de sobredosis | | Funcional | Alta | 
| REQ-013 | El sistema debe generar alertas sobre dosis olvidadas | Mejora la adherencia | Se puede implementar haciendo uso de la comparación de horarios establecidos y registros de medicamentos | Funcional | Alta | 
| REQ-014 | El sistema debe mostrar el historial medico a usuarios autorizados | Permite un seguimiento clinico  más preciso | | Funcional | Media | 
| REQ-015 | El sistema debe generar reportes médicos | Facilita análisis médico en caso de que sea necesario | | Funcional | Media | 
| REQ-016 | El sistema debe enviar recordatorios en tiempo real | Mejora precisión del tratamiento y toma de medicamentos | | No Funcional (Rendimiento) | Alta | 
| REQ-017 | El sistema debe ser usable por personas sin conocimiento médico | Estas personas son nuestro público objetivo y son a quienes queremos ayudar | | No Funcional (Usabilidad) | Alta | 
| REQ-018 | El sistema debe tener una interfaz simple e intuitiva | Reduce los errores en su uso y facilita la navegación del usuario | Se puede implementar mediante diseño centrado en usuarios | No Funcional (Usabilidad) | Alta | 
| REQ-019 | El sistema debe estar disponible en todo momento | El sistema no puede dañarse o parar ya que puede generar problemas en el tratamiento por demoras en la toma de medicamentos o dosis diferentes | | No Funcional (Disponibilidad) | Alta | 
| REQ-020 | El sistema debe soportar múltiples usuarios simultáneamente | Permite que el sistema crezca | | No Funcional (Escalabilidad) | Media | 