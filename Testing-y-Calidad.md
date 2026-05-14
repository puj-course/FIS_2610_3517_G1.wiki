# 🧪 Testing y Calidad

La estrategia de calidad de MedTrack estuvo enfocada en garantizar la estabilidad, confiabilidad y correcto funcionamiento del sistema mediante pruebas automatizadas, integración continua y validación constante del código desarrollado.

---

## 🎯 Objetivos del proceso de calidad

El proceso de testing buscó:

- Detectar errores tempranamente
- Validar funcionalidades críticas
- Garantizar estabilidad del backend
- Verificar integraciones entre módulos
- Automatizar validaciones técnicas
- Facilitar mantenimiento del sistema

---

## ⚙️ Herramientas utilizadas

Las principales herramientas utilizadas fueron:

- Pytest
- FastAPI TestClient
- unittest.mock
- MagicMock
- GitHub Actions
- SonarQube Cloud

---

## 🧩 Tipos de pruebas implementadas

### ✅ Pruebas unitarias

Se implementaron pruebas unitarias para validar componentes individuales del sistema.

Componentes evaluados:

- Validaciones
- Services
- Decorators
- Strategies
- Factories
- States
- Repositories

---

### ✅ Pruebas funcionales

Se realizaron pruebas funcionales sobre endpoints REST utilizando FastAPI TestClient.

Endpoints evaluados:

- Autenticación
- Pacientes
- Medicamentos
- Recordatorios
- Tomas
- Historial
- Resumen del paciente

---

### ✅ Pruebas de integración

Las pruebas de integración verificaron:

- Comunicación entre módulos
- Flujo backend-base de datos
- Middleware JWT
- Integración con MongoDB

---

## 🔐 Validación de autenticación

Se realizaron pruebas relacionadas con:

- Login exitoso
- Tokens inválidos
- Tokens expirados
- Protección de endpoints
- Manejo de roles

---

## 🗄️ Adaptación de pruebas a MongoDB

Inicialmente el proyecto utilizaba SQLite. Posteriormente se migró hacia MongoDB Atlas.

Esto implicó:

- Adaptación de pruebas existentes
- Reemplazo de conexiones SQLite
- Uso de mocks para colecciones MongoDB
- Refactorización de fixtures

---

## 🧪 Automatización mediante Pytest

Las pruebas fueron ejecutadas utilizando:

```bash
pytest tests/
```

El sistema cuenta con múltiples archivos de prueba distribuidos por módulo funcional.

---

## 📊 Reportes automáticos

El pipeline genera automáticamente:

- Reporte XML
- Reporte HTML

Comando utilizado:

```bash
pytest tests/ \
--junitxml=report.xml \
--html=report.html --self-contained-html
```

---

## 🔄 Integración continua

Las pruebas son ejecutadas automáticamente mediante GitHub Actions en cada:

- Push
- Pull Request

Esto permite validar cambios antes de integrarlos al proyecto principal.

---

## 📨 Integración con Telegram

El pipeline fue integrado con Telegram Bot API para enviar notificaciones automáticas sobre:

- Éxito de pruebas
- Fallos en el pipeline
- Estado de ejecución

---

## 📈 Calidad del código

Se utilizó SonarQube Cloud para analizar:

- Maintainability
- Reliability
- Security
- Code Smells
- Duplicación

---

## 📌 Beneficios obtenidos

- Mayor estabilidad del sistema
- Reducción de errores
- Validación automática continua
- Mejor mantenibilidad
- Mayor confianza en despliegues
- Automatización del proceso QA

---

## ✅ Resultado final

El sistema alcanzó una ejecución exitosa de más de 160 pruebas automatizadas, integradas completamente al pipeline CI/CD del proyecto.