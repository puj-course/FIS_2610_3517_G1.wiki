# 🏗️ Arquitectura del Sistema

## 📌 Visión general

La arquitectura de MedTrack fue diseñada bajo un enfoque cliente-servidor, separando claramente las responsabilidades del frontend, backend y base de datos.

Esta organización permite mantener una estructura modular, escalable y mantenible, facilitando futuras extensiones y mejoras del sistema.

---

# 🧱 Arquitectura general

```text
Frontend React/Vite
        │
        ▼
Backend FastAPI
        │
        ▼
MongoDB Atlas
```

---

# ⚙️ Componentes principales

## 🎨 Frontend

El frontend fue desarrollado utilizando React y Vite.

Se encarga de:

- Interacción con el usuario
- Formularios
- Visualización de información
- Gestión de navegación
- Consumo de endpoints REST

### Tecnologías utilizadas

- React
- JavaScript
- JSX
- CSS
- Vite

---

## 🧠 Backend

El backend fue desarrollado utilizando FastAPI bajo una arquitectura modular.

Se encarga de:

- Procesamiento de lógica de negocio
- Validaciones
- Gestión de autenticación
- Control de medicamentos
- Historial de tomas
- Alertas
- Exposición de endpoints REST

### Tecnologías utilizadas

- FastAPI
- Python 3.11
- JWT / PyJWT
- Pytest

---

## 🗄️ Base de datos

El sistema utiliza MongoDB como base de datos NoSQL.

Las principales colecciones implementadas son:

- usuarios
- pacientes
- medicamentos
- recordatorios
- tomas_medicamento

MongoDB permitió mayor flexibilidad estructural y facilitó la evolución del sistema.

---

# 🔐 Seguridad y autenticación

La autenticación se implementó mediante JWT (JSON Web Tokens).

El middleware de autenticación valida:

- Existencia del token
- Firma del token
- Expiración
- Roles de usuario

### Flujo de autenticación

```text
Usuario inicia sesión
        │
        ▼
Backend valida credenciales
        │
        ▼
Generación JWT
        │
        ▼
Frontend almacena token
        │
        ▼
Requests autenticadas usando Bearer Token
```

---

# 🧩 Arquitectura modular backend

El backend fue organizado por responsabilidades:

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
├── historial_toma.py
├── main.py
├── models.py
├── scheduler.py
├── toma_repository.py
└── validaciones.py
```

---

# 🧠 Organización por capas

## 🔹 Routes
Definen endpoints HTTP y manejo de requests/responses.

## 🔹 Services
Contienen la lógica de negocio principal.

## 🔹 Validaciones
Gestionan reglas de validación y consistencia de datos.

## 🔹 Middleware
Controlan autenticación y seguridad.

## 🔹 Factories
Centralizan creación de entidades complejas.

## 🔹 Decorators
Permiten extender funcionalidades dinámicamente.

## 🔹 States
Gestionan estados de medicamentos y tomas.

## 🔹 Commands
Encapsulan operaciones ejecutables.

---

# 🐳 Contenerización con Docker

El sistema fue preparado para ejecutarse mediante contenedores Docker.

Se implementaron:

- Dockerfile backend
- Dockerfile frontend
- docker-compose.yml

Esto permite:

- Entornos reproducibles
- Despliegue simplificado
- Aislamiento de dependencias
- Portabilidad del sistema

---

# 🔄 Integración continua CI/CD

MedTrack implementa automatización mediante GitHub Actions.

El pipeline realiza automáticamente:

1. Instalación de dependencias
2. Ejecución de pruebas
3. Generación de reportes
4. Validación del proyecto
5. Notificaciones automáticas vía Telegram

---

# 📈 Ventajas de la arquitectura implementada

- Separación clara de responsabilidades
- Mayor mantenibilidad
- Escalabilidad futura
- Modularidad
- Seguridad centralizada
- Automatización del proceso de calidad
- Facilidad de despliegue
- Integración continua automatizada

---

# 🚀 Evolución arquitectónica

Durante el desarrollo, la arquitectura evolucionó desde una estructura monolítica básica basada en SQLite hacia una arquitectura modular moderna utilizando:

- MongoDB 
- Middleware JWT
- Docker
- React
- GitHub Actions
- Automatización CI/CD
- Integraciones externas