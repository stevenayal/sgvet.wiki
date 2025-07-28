# Wiki: Módulo RRHH

## Índice

- [Resumen del Módulo](#resumen-del-módulo)
- [Estructura de Paquetes](#estructura-de-paquetes)
- [Principales Clases](#principales-clases)
- [Funcionalidades](#funcionalidades)
- [Persistencia de Datos](#persistencia-de-datos)
- [Validaciones y Seguridad](#validaciones-y-seguridad)
- [Pruebas Unitarias](#pruebas-unitarias)
- [Buenas Prácticas y Convenciones](#buenas-prácticas-y-convenciones)
- [Checklist de Calidad](#checklist-de-calidad)
- [Consideraciones para CI/CD y SonarQube](#consideraciones-para-cicd-y-sonarqube)
- [Preguntas Frecuentes](#preguntas-frecuentes)

---

## Resumen del Módulo

El módulo **RRHH** gestiona el ciclo de vida de empleados, evaluaciones de desempeño, permisos y vacaciones. Integra funcionalidades CRUD, lógica de negocio y persistencia a base de datos relacional. Se diseñó para ser escalable, modular y testeable.

---

## Estructura de Paquetes

```
com.sgvet.rrhh
├── boundary       # Interfaces de usuario, controladores de entrada/salida, UI simulada
├── control        # Lógica de negocio, controladores de flujo y validaciones
├── entity         # Entidades/POJOs representando empleados y evaluaciones
├── util           # Utilidades, validadores y helpers
```

---

## Principales Clases

### `RRHH`

Entidad que representa a un empleado (id, nombre, apellido, cédula, teléfono, correo, cargo, especialidad).

### `EvaluacionDesempeno`

Entidad que representa evaluaciones de desempeño: puntajes, fecha, observaciones.

### `RRHHController`

Controlador de lógica para CRUD, solicitudes de permiso/vacación, validación de empleados.

### `EvaluacionDesempenoController`

Gestiona las operaciones sobre evaluaciones de desempeño.

### `RRHHRepository`

Capa de acceso a datos. Métodos para insertar, buscar, actualizar y eliminar RRHH en la base de datos.

### `RRHHUI` y `RRHHUISimple`

Clases con menú por consola para operar el módulo y probar funciones.

---

## Funcionalidades

- Alta, baja, modificación y consulta de empleados.
- Gestión de permisos y vacaciones (con validaciones de negocio).
- Registro y consulta de evaluaciones de desempeño.
- Actualización y validación de datos personales.
- Menú interactivo por consola para pruebas.

---

## Persistencia de Datos

- Usa JDBC para acceder a base Derby en modo embedded para pruebas (se puede migrar a MySQL u otro RDBMS).
- Las operaciones utilizan sentencias preparadas y control de transacciones.
- Se implementan validaciones para evitar duplicados (clave primaria en `id`) y campos nulos.

---

## Validaciones y Seguridad

- Validación de datos obligatorios antes de operaciones críticas.
- Control de errores por datos duplicados, inexistentes o malformados.
- Manejo explícito de excepciones y mensajes de error claros en consola.

---

## Pruebas Unitarias

- El módulo cuenta con tests en JUnit 5 para los controladores y el repositorio.
- Se recomienda limpiar la base antes de cada test para evitar interferencias.
- Usar Mockito para simular dependencias donde aplique.

---

## Buenas Prácticas y Convenciones

- Nombres de clases y métodos descriptivos.
- Literales SQL y nombres de columnas/atributos centralizados como constantes.
- Código sin duplicaciones (cumple SonarQube).
- Separación de responsabilidades: UI, control, acceso a datos y entidades bien diferenciadas.

---

## Checklist de Calidad

-

---

## Consideraciones para CI/CD y SonarQube

- Configurar credenciales correctamente para clonar el repo en Jenkins.
- Ejecutar los tests unitarios como paso obligatorio antes de SonarQube.
- Analizar métricas de cobertura, duplicidad y vulnerabilidades en cada build.
- Fails rápidos en caso de errores de estructura o autenticación.

---

## Preguntas Frecuentes

- **¿Qué hacer si falla un test por ID duplicado?**\
  Limpiar la base antes de cada test y/o usar IDs únicos en cada caso de prueba.
- **¿Cómo agregar una nueva validación?**\
  Implementar en el validador correspondiente (`RRHHValidador`) y actualizar los tests.
- **¿Puedo migrar a otra base?**\
  Sí, sólo ajusta el manager de conexión y la sintaxis SQL.
- **¿Cómo amplío la funcionalidad?**\
  Agrega métodos en el controlador, y expone operaciones en el menú UI.

---

Fin.

