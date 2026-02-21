## 4.1 Frontend
* Tecnología utilizada: HTML, CSS Y Bootstrap.
* Responsabilidades: Mostrar la interfaz visual al usuario, incluyendo el formulario de inicio de sesión y el dashboard principal. Se comunica con el backend enviando y recibiendo datos. 

## 4.2 Backend
* Servicios: El servidor recibe la información del usuario cuando intenta iniciar sesión.
* Controladores
* Lógica de negocio: auth.py es el archivo que ayuda a verificar la contraseña y le da, o no, acceso al usuario.

## 4.3 Base de Datos
* Motor de BD: SQLite
* Modelo de datos: Tabla usuarios con los campos id, nombre, correo, contraseña y rol.
* Relaciones: Por ahora una sola tabla, en proximos sprints se revisará como se va cambiando y alterando para irlo acomodando al proyecto. 

## 4.4 Automatización
* GitHub Actions: Para la integración continua del proyecto. 
* pytest: Para la ejecución automática de pruebas de autenticación. 