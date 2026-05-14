# 🧩 Patrones de Diseño Implementados

## 📌 Introducción

Durante el desarrollo de MedTrack se implementaron diferentes patrones de diseño con el objetivo de mejorar la modularidad, mantenibilidad, reutilización y organización del sistema.

La aplicación de estos patrones permitió desacoplar responsabilidades, facilitar pruebas automatizadas y mantener una arquitectura más escalable.

---

# 🏭 Factory Pattern

## 📌 Objetivo

Centralizar y controlar la creación de objetos relacionados con pacientes.

## 📂 Implementación

```text
backend/factories/paciente_factory.py
```

## 🧠 Descripción

El patrón Factory fue utilizado para encapsular la creación de objetos paciente y garantizar la normalización de datos antes de persistirlos en la base de datos.

La fábrica se encarga de:

- Limpiar espacios en blanco
- Manejar campos opcionales
- Construir objetos consistentes
- Reducir lógica dentro de rutas HTTP

## ✅ Beneficios obtenidos

- Desacoplamiento de lógica de construcción
- Mejor mantenibilidad
- Reutilización de creación de objetos
- Validación estructurada

---

# 🏗️ Builder Pattern

## 📌 Objetivo

Construir objetos complejos relacionados con historial de tomas.

## 📂 Implementación

```text
backend/historial_toma.py
```

## 🧠 Descripción

El patrón Builder fue implementado mediante `HistorialTomaBuilder`, permitiendo construir registros completos de historial paso a paso.

El builder permite configurar:

- Paciente
- Medicamento
- Recordatorio
- Fecha programada
- Fecha de toma
- Observaciones

Posteriormente calcula automáticamente:

- Estado de la toma
- Diferencia en minutos

## ✅ Beneficios obtenidos

- Construcción controlada
- Objetos más consistentes
- Mayor legibilidad
- Reducción de errores

---

# 🎯 Strategy Pattern

## 📌 Objetivo

Permitir diferentes estrategias de generación de alertas.

## 📂 Implementación

```text
backend/alertas/strategies.py
```

## 🧠 Descripción

El patrón Strategy fue utilizado para encapsular diferentes algoritmos de validación y generación de alertas.

Se implementaron estrategias como:

- MedicamentoDuplicadoStrategy
- DosisDuplicadaStrategy
- RecordatorioSeguimientoStrategy

Cada estrategia puede ejecutarse dinámicamente mediante `AlertaContext`.

## ✅ Beneficios obtenidos

- Flexibilidad
- Extensibilidad
- Desacoplamiento de algoritmos
- Fácil mantenimiento

---

# 🎭 Decorator Pattern

## 📌 Objetivo

Agregar funcionalidades dinámicamente al historial de tomas.

## 📂 Implementación

```text
backend/decorators/historial.py
```

## 🧠 Descripción

El patrón Decorator fue utilizado para enriquecer el historial de tomas sin modificar la estructura base.

Se implementaron decoradores como:

- CumplimientoDecorator
- AlertasDecorator

Estos decoradores permiten:

- Calcular porcentajes de cumplimiento
- Generar alertas
- Agregar métricas dinámicamente

## ✅ Beneficios obtenidos

- Extensión dinámica de comportamiento
- Bajo acoplamiento
- Reutilización de componentes

---

# 🔄 State Pattern

## 📌 Objetivo

Gestionar estados de medicamentos y tomas.

## 📂 Implementación

```text
backend/states/estado_toma.py
```

## 🧠 Descripción

El patrón State fue utilizado para calcular estados dinámicos de las tomas dependiendo del horario programado y la hora actual.

Estados manejados:

- pendiente
- tomado
- atrasado
- omitida
- a_tiempo
- tarde

## ✅ Beneficios obtenidos

- Manejo centralizado de estados
- Mayor claridad lógica
- Facilidad de mantenimiento

---

# ⚡ Command Pattern

## 📌 Objetivo

Encapsular operaciones ejecutables relacionadas con tomas.

## 📂 Implementación

```text
backend/commands/
```

## 🧠 Descripción

El patrón Command fue utilizado para encapsular solicitudes como objetos independientes.

Componentes implementados:

- Command base
- CommandInvoker
- RegisToma_command

Esto permitió desacoplar la invocación de operaciones de su ejecución concreta.

## ✅ Beneficios obtenidos

- Bajo acoplamiento
- Reutilización
- Mejor organización lógica
- Mayor facilidad para testing

---

# 🧱 Repository Pattern

## 📌 Objetivo

Centralizar acceso a datos relacionados con tomas.

## 📂 Implementación

```text
backend/toma_repository.py
```

## 🧠 Descripción

El patrón Repository encapsula las operaciones de acceso a datos relacionadas con las tomas de medicamentos.

Permite separar:

- Lógica de negocio
- Persistencia de datos

## ✅ Beneficios obtenidos

- Mejor desacoplamiento
- Facilidad de mantenimiento
- Mayor claridad arquitectónica

---

# 📈 Impacto de los patrones implementados

La implementación de patrones de diseño permitió:

- Mejor modularidad
- Reducción de acoplamiento
- Mayor mantenibilidad
- Mejor organización del código
- Facilitar pruebas automatizadas
- Escalabilidad futura del sistema

Los patrones también contribuyeron significativamente a la calidad técnica del proyecto y a la adopción de buenas prácticas de ingeniería de software.