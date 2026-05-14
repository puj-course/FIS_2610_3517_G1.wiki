# 🧭 Visión General del Proyecto

## 📌 Descripción general

MedTrack es una plataforma orientada al seguimiento y control de medicamentos, diseñada especialmente para cuidadores novatos que asumen la responsabilidad del cuidado de pacientes sin contar necesariamente con formación médica.

El sistema busca centralizar la información relacionada con pacientes, medicamentos, horarios, recordatorios e historial de tomas, reduciendo errores comunes asociados a la administración manual de tratamientos.

---

# ❗ Problema identificado

En muchos contextos de cuidado informal, la administración de medicamentos suele realizarse mediante:

- Notas manuales
- Alarmas genéricas
- Recordación personal
- Mensajes informales

Estas prácticas generan problemas como:

- Olvidos de tomas
- Duplicación de dosis
- Confusión entre medicamentos
- Desconocimiento del estado del tratamiento
- Ausencia de trazabilidad clínica básica

La falta de herramientas especializadas para cuidadores novatos incrementa el riesgo de errores y afecta directamente la adherencia terapéutica del paciente.

---

# 🎯 Objetivo del sistema

El objetivo principal de MedTrack es proporcionar una solución tecnológica que permita:

- Gestionar pacientes y tratamientos
- Registrar medicamentos
- Controlar horarios y recordatorios
- Llevar historial de tomas
- Generar métricas de cumplimiento
- Reducir errores en la administración de medicamentos

---

# 👥 Público objetivo

MedTrack está dirigido principalmente a:

- Cuidadores sin experiencia médica
- Familiares responsables del cuidado de pacientes
- Personas con tratamientos prolongados
- Entornos de cuidado no clínico

---

# 💡 Propuesta de valor

MedTrack se diferencia de otras soluciones al enfocarse específicamente en la experiencia del cuidador novato.

El sistema prioriza:

- Claridad en la información
- Simplicidad de uso
- Reducción de carga cognitiva
- Prevención de errores comunes
- Historial trazable del tratamiento
- Alertas automatizadas
- Organización centralizada del cuidado

La plataforma no busca reemplazar sistemas clínicos especializados, sino cubrir el vacío existente entre el cuidado informal y las herramientas médicas complejas.

---

# 🧩 Características principales

## Gestión de pacientes
Permite registrar y administrar información básica de pacientes.

## Gestión de medicamentos
Permite asociar tratamientos y medicamentos a cada paciente.

## Recordatorios automáticos
El sistema registra horarios y genera recordatorios configurables.

## Historial de tomas
Cada administración queda registrada para seguimiento posterior.

## Métricas de cumplimiento
El sistema calcula cumplimiento, tomas omitidas y retrasos.

## Alertas inteligentes
Se implementan alertas relacionadas con duplicación y seguimiento.

## Seguridad JWT
Los endpoints protegidos utilizan autenticación basada en tokens JWT.

## Automatización CI/CD
El proyecto integra pipelines automatizados mediante GitHub Actions.

---

# 🏗️ Enfoque arquitectónico

La arquitectura de MedTrack está basada en una separación cliente-servidor:

```text
Frontend React
        │
        ▼
Backend FastAPI
        │
        ▼
MongoDB 
```

El backend implementa una arquitectura modular basada en servicios, rutas, validaciones y patrones de diseño.

---

# ⚙️ Metodología de desarrollo

El proyecto fue desarrollado utilizando metodología ágil Scrum.

Durante el desarrollo se utilizaron:

- GitHub Issues
- Milestones
- Pull Requests
- Gitflow
- Sprints iterativos
- Integración continua CI/CD

---

# 📈 Evolución del proyecto

Inicialmente MedTrack fue construido utilizando SQLite y una estructura backend básica.

Posteriormente el sistema evolucionó hacia:

- MongoDB 
- Middleware JWT
- Docker
- React 
- GitHub Actions
- Telegram Bot API
- SonarQube
- Automatización completa de pruebas

Esto permitió mejorar la escalabilidad, mantenibilidad y calidad técnica del proyecto.
