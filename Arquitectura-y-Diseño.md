# Arquitectura y Diseño

## Estilo arquitectónico

Se propone una arquitectura en capas:

- Capa de presentación (Frontend)
- Capa de lógica de negocio (Backend)
- Capa de persistencia (Base de datos)

La idea es utilizar un modelo Cliente–Servidor, donde el frontend actúa como cliente y el backend como servidor encargado de procesar la lógica y gestionar los datos.

## Justificación

La arquitectura en capas facilita:

- Separación de responsabilidades.
- Escalabilidad.
- Mantenimiento del sistema.
- Pruebas unitarias.

## Patrones de diseño

- MVC (Modelo-Vista-Controlador)

## Separación de capas

- Frontend: Es la interfaz que utiliza el cuidador para registrar medicamentos, consultar horarios y visualizar alertas.
- Backend: Maneja la lógica del sistema, como el cálculo de adherencia, validaciones y gestión de datos.
- Base de datos: Guarda la información de usuarios, medicamentos y registros de tomas de manera estructurada.

## Diagramas

Los diagramas que presentan el funcionamiento, la arquitectura y en general, como funciona nuestro proyecto están documentados en la carpeta docs:[docs](https://github.com/puj-course/FIS_2610_3517_G1/tree/develop/docs)
