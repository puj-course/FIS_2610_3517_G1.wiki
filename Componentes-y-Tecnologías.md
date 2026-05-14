# 🔧 Componentes y Tecnologías

Esta sección presenta las tecnologías principales utilizadas en MedTrack y el papel que cumple cada una dentro del sistema.

---

## 4.1 Frontend

El frontend fue desarrollado con **React** y **Vite**, permitiendo construir una interfaz dinámica para la interacción del cuidador con el sistema.

### Tecnologías utilizadas

- React
- Vite
- JavaScript
- JSX
- CSS

### Funcionalidades del frontend

- Inicio de sesión
- Registro de pacientes
- Listado de pacientes
- Registro de medicamentos
- Listado de medicamentos
- Gestión de recordatorios
- Registro de tomas
- Historial de tomas
- Panel diario
- Resumen del paciente

### Ubicación en el proyecto

```text
medtrack-app/
├── public/
├── src/
├── package.json
├── vite.config.js
└── Dockerfile
```

---

## 4.2 Backend

El backend fue desarrollado con **FastAPI** y **Python**, exponiendo una API REST para gestionar la lógica principal del sistema.

### Tecnologías utilizadas

- Python 3.11
- FastAPI
- Uvicorn
- PyJWT
- Pydantic
- Pytest

### Responsabilidades del backend

- Autenticación de usuarios
- Registro y consulta de pacientes
- Registro y consulta de medicamentos
- Creación y consulta de recordatorios
- Registro de tomas
- Generación de historial
- Cálculo de cumplimiento
- Validaciones de datos
- Comunicación con MongoDB

### Ubicación en el proyecto

```text
backend/
├── alertas/
├── commands/
├── decorators/
├── factories/
├── middleware/
├── routes/
├── services/
├── states/
├── auth.py
├── database.py
├── main.py
├── models.py
├── scheduler.py
└── validaciones.py
```

---

## 4.3 Base de Datos

El sistema utiliza **MongoDB Atlas** como base de datos principal para almacenar la información de usuarios, pacientes, medicamentos, recordatorios y tomas.

### Tecnología utilizada

- MongoDB Atlas

### Colecciones principales

- usuarios
- pacientes
- medicamentos
- recordatorios
- tomas

### Información almacenada

| Colección | Información principal |
|---|---|
| usuarios | nombre, correo, contraseña cifrada, rol |
| pacientes | datos personales, diagnóstico, EPS, observaciones |
| medicamentos | nombre, dosis, frecuencia, horarios, paciente asociado |
| recordatorios | medicamento asociado, hora, fecha de inicio, estado |
| tomas | paciente, medicamento, fecha programada, hora tomada, estado |

### Ventajas de MongoDB en el proyecto

- Permite trabajar con documentos flexibles
- Facilita la migración desde estructuras anteriores
- Se integra fácilmente con Python
- Permite almacenar información relacionada de forma adaptable
- Facilita el uso en entornos cloud mediante Atlas

---

## 4.4 Automatización

MedTrack utiliza herramientas de automatización para validar el proyecto, ejecutar pruebas, generar reportes y notificar resultados al equipo.

### Tecnologías utilizadas

- GitHub Actions
- Pytest
- pytest-html
- SonarQube Cloud
- Telegram Bot API

### Automatizaciones implementadas

- Ejecución automática de pruebas
- Generación de reporte XML
- Generación de reporte HTML
- Publicación de reportes como artifacts
- Notificación del resultado del pipeline por Telegram
- Análisis de calidad con SonarQube Cloud

### Flujo general de automatización

```text
Push o Pull Request
        │
        ▼
GitHub Actions
        │
        ▼
Instalación de dependencias
        │
        ▼
Ejecución de pruebas
        │
        ▼
Generación de reportes
        │
        ▼
Notificación a Telegram
```

---

## 4.5 DevOps y despliegue

El proyecto utiliza **Docker** y **Docker Compose** para facilitar la ejecución y despliegue del sistema en entornos reproducibles.

### Tecnologías utilizadas

- Docker
- Docker Compose
- GitHub Actions

### Archivos relacionados

```text
Dockerfile
docker-compose.yml
medtrack-app/Dockerfile
```

### Beneficios

- Facilita la ejecución del sistema
- Reduce problemas de configuración entre equipos
- Permite levantar servicios de forma reproducible
- Mejora la portabilidad del proyecto
- Apoya el proceso de despliegue final
* pytest: Para la ejecución automática de pruebas de autenticación. 