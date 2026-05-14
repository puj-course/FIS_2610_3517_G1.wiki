# 🩺 Wiki del Proyecto MedTrack

Bienvenido a la documentación oficial del proyecto **MedTrack**, desarrollado en la asignatura **Fundamentos de Ingeniería de Software**.

MedTrack es una solución orientada al seguimiento y control de medicamentos enfocada especialmente en cuidadores novatos, permitiendo gestionar pacientes, medicamentos, recordatorios, historial de tomas y métricas de cumplimiento mediante una arquitectura moderna basada en FastAPI, React y MongoDB Atlas.

---

# 🎯 Objetivo del sistema

El objetivo principal de MedTrack es reducir errores en la administración de medicamentos mediante una plataforma que permita:

- Registrar pacientes y tratamientos
- Gestionar medicamentos y recordatorios
- Llevar historial de tomas
- Generar alertas automáticas
- Monitorear cumplimiento de tratamientos
- Automatizar procesos de calidad y pruebas

---

# 🛠️ Tecnologías utilizadas

- Frontend: React, JavaScript, Vite
- Backend: FastAPI, Python 3.11
- Base de datos: MongoDB Atlas
- Testing: Pytest, FastAPI TestClient
- DevOps: Docker, Docker Compose
- Automatización: GitHub Actions
- Seguridad: JWT / PyJWT
- Integraciones: Telegram Bot API
- Calidad: SonarQube Cloud

---

# 🏗️ Arquitectura del sistema

La arquitectura de MedTrack está basada en una separación cliente-servidor:

```text
Frontend React/Vite
        │
        ▼
Backend FastAPI
        │
        ▼
MongoDB Atlas
```

El sistema utiliza autenticación JWT para proteger endpoints y GitHub Actions para automatizar pruebas y procesos de integración continua.

---

# 📂 Estructura del proyecto

```text
MedTrack/
├── .github/
│   └── workflows/
├── backend/
│   ├── alertas/
│   ├── commands/
│   ├── decorators/
│   ├── factories/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   ├── states/
│   ├── auth.py
│   ├── database.py
│   ├── historial_toma.py
│   ├── main.py
│   ├── models.py
│   ├── scheduler.py
│   ├── toma_repository.py
│   ├── validaciones.py
│   └── requirements.txt
├── medtrack-app/
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── tests/
├── docs/
├── Dockerfile
├── docker-compose.yml
├── README.md
└── requirements.txt
```

---

# 📚 Índice de documentación

## 🧭 Visión General del Proyecto
- Problema que resuelve
- Público objetivo
- Propuesta de valor
- Alcance del sistema

## 🏗️ Arquitectura y Diseño
- Arquitectura cliente-servidor
- Patrones de diseño implementados
- Organización modular backend/frontend

## ⚙️ Componentes y Tecnologías
- Backend FastAPI
- Frontend React
- MongoDB Atlas
- Middleware JWT
- Docker y despliegue

## 🧪 Calidad y Pruebas
- Estrategia de testing
- Automatización con Pytest
- GitHub Actions
- Integración con Telegram
- Reportes HTML/XML

## 🚀 DevOps y CI/CD
- Docker Compose
- Automatización CI/CD
- SonarQube
- Pipelines de integración continua

## 📖 Gestión Scrum
- Historias de usuario
- Sprints
- Issues
- Milestones
- Flujo Gitflow

---

# 👥 Equipo del proyecto

| Integrante | Rol |
|---|---|
| Natalia Quiñonez | Scrum Master |
| Sofía Sierra | Product Owner |
| Valentina Cano | Sprint Planner |
| Vanesa Ramos | Configuration Manager |
| Andrés Felipe Díaz | QA Lead |
| Karol Torres | DevOps Engineer |

---

# 📌 Contexto académico

- Asignatura: Fundamentos de Ingeniería de Software
- Institución: Pontificia Universidad Javeriana
- Proyecto académico desarrollado bajo metodología Scrum