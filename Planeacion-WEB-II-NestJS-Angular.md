# Planeación WEB II: NestJS + Angular

## Descripción general

Este curso está orientado a construir una aplicación web completa, separando claramente backend, frontend y base de datos.

Durante 10 semanas se desarrollará un proyecto integrador usando:

- **Backend:** NestJS.
- **Base de datos:** PostgreSQL.
- **ORM y migraciones:** Prisma.
- **Autenticación:** JWT con access token y refresh token.
- **Frontend:** Angular.
- **Plantilla visual:** Sakai para Angular.
- **Pruebas manuales de API:** Postman.

La idea del curso no es construir pantallas aisladas ni endpoints sueltos, sino entender cómo se comunican las capas de una aplicación real:

```text
Frontend Angular -> API NestJS -> PostgreSQL
Frontend Angular <- API NestJS <- PostgreSQL
```

## Proyecto integrador

Cada estudiante o equipo desarrollará una aplicación con:

- Login y registro.
- Administración de usuarios.
- Roles básicos.
- Un segundo módulo funcional elegido por el estudiante o asignado por el docente.
- Integración frontend-backend.
- Interfaz construida sobre Sakai.
- Validaciones.
- Rutas protegidas.
- Reportes o visualización final de datos.

Ejemplos de segundo módulo funcional:

- Productos y categorías.
- Publicaciones y comentarios.
- Órdenes y clientes.
- Reservas y servicios.
- Cursos y estudiantes.
- Inventario y movimientos.

## Semana 1: instalación, contexto e inicio del proyecto

**Objetivo:** comprender la arquitectura general e iniciar el proyecto base.

Temas:

- Qué es una API y cómo se comunica con un frontend.
- Diferencia entre backend, frontend y base de datos.
- Introducción a NestJS.
- Introducción a Angular.
- Presentación de Sakai como plantilla frontend.
- Instalación y verificación de herramientas necesarias:
  - Node.js.
  - Nest CLI.
  - Angular CLI.
  - PostgreSQL.
  - Postman.
- Creación del proyecto NestJS desde cero.
- Creación o descarga del proyecto Angular con Sakai.
- Estructura inicial de carpetas en backend y frontend.
- Uso básico de Git para versionar avances.

Actividad práctica:

- Crear el proyecto backend.
- Levantar el proyecto NestJS.
- Levantar el frontend Angular con Sakai.
- Verificar que ambos proyectos funcionen localmente.

Entregable sugerido:

- Repositorio creado.
- Backend y frontend iniciales ejecutándose.
- Captura o evidencia de ambos proyectos levantados.

## Semana 2: base de datos, Prisma y CRUD inicial

**Objetivo:** modelar la base de datos y crear el primer CRUD desde el backend.

Temas:

- Configuración de variables de entorno.
- Conexión a PostgreSQL.
- Introducción a Prisma.
- Configuración de `prisma/schema.prisma`.
- Creación de modelos.
- Migraciones con Prisma.
- Generación de Prisma Client.
- Creación de seed inicial.
- Estructura por capas en NestJS:
  - Module.
  - Controller.
  - Service.
  - Repository.
  - DTO.
- Creación del CRUD de usuarios.
- Validación de datos con `class-validator` y `ValidationPipe`.

Actividad práctica:

- Crear modelo `User`.
- Ejecutar migración.
- Crear usuario administrador con seed.
- Crear endpoints de usuarios.
- Probar en Postman:
  - Listar usuarios.
  - Crear usuario.
  - Buscar usuario por id.
  - Actualizar usuario.
  - Desactivar usuario.

Entregable sugerido:

- CRUD de usuarios funcionando desde Postman.
- Base de datos con migraciones aplicadas.
- Seed inicial ejecutado.

## Semana 3: autenticación, JWT y protección de rutas

**Objetivo:** implementar autenticación en el backend y preparar el frontend para consumirla.

Temas:

- Concepto de autenticación.
- Diferencia entre autenticación y autorización.
- Hash de contraseñas con bcrypt.
- Login con email y password.
- Access token.
- Refresh token.
- Refresh tokens revocables.
- Guards en NestJS.
- Strategies con Passport:
  - Local strategy.
  - JWT strategy.
- Decorador `@Public()`.
- Decorador `@CurrentUser()`.
- Protección global de rutas.
- Manejo de errores comunes:
  - `400 Bad Request`.
  - `401 Unauthorized`.
  - `409 Conflict`.

Actividad práctica:

- Crear módulo de autenticación.
- Implementar registro.
- Implementar login.
- Implementar refresh token.
- Implementar logout.
- Probar rutas protegidas desde Postman.
- Preparar servicio de autenticación en Angular.

Entregable sugerido:

- Endpoints de autenticación funcionando:
  - `POST /auth/register`.
  - `POST /auth/login`.
  - `POST /auth/refresh`.
  - `POST /auth/logout`.
  - `GET /auth/me`.

## Semana 4: presentación 1, login y registro

**Objetivo:** sustentar el primer avance funcional e iniciar la integración visual con Angular.

Temas:

- Integración de Angular con la API NestJS.
- Configuración de environments en Angular.
- Servicios HTTP en Angular.
- Login desde frontend.
- Registro desde frontend.
- Almacenamiento básico de tokens.
- Interceptor HTTP para enviar token.
- Guards de rutas en Angular.
- Uso de componentes y layout de Sakai.
- Mensajes visuales con toast o alertas.

Actividad práctica:

- Crear pantalla de login usando Sakai.
- Crear pantalla de registro.
- Conectar formularios con la API.
- Mostrar mensajes de éxito y error.
- Redirigir al dashboard después del login.

Presentación 1:

- Sustentación del módulo de autenticación.
- Demostración de login y registro desde Angular.
- Explicación del flujo:

```text
Formulario Angular -> API NestJS -> Validación -> JWT -> Respuesta al frontend
```

Entregable sugerido:

- Login funcional desde frontend.
- Registro funcional desde frontend.
- Token almacenado y enviado en peticiones protegidas.
- Evidencia de rutas protegidas.

## Semana 5: administración de usuarios, roles y permisos

**Objetivo:** construir un módulo administrativo con control de acceso.

Temas:

- Roles de usuario:
  - `ADMIN`.
  - `USER`.
  - `SUPERVISOR`.
- Protección de endpoints según rol.
- Guards personalizados por rol.
- Validación de permisos en backend.
- Menú dinámico en Angular según rol.
- Administración de usuarios desde Sakai.
- Tablas con filtros.
- Paginación.
- Formularios de creación y edición.
- Activación y desactivación de usuarios.

Actividad práctica:

- Crear vista de usuarios en Angular.
- Consumir endpoints del CRUD de usuarios.
- Crear formulario de usuario.
- Editar usuario.
- Desactivar usuario.
- Mostrar u ocultar opciones según rol.

Entregable sugerido:

- Módulo de administración de usuarios funcional desde Angular.
- Roles aplicados en backend y frontend.
- Validaciones y mensajes visibles para el usuario.

## Semana 6: segundo módulo funcional, parte 1

**Objetivo:** iniciar el segundo módulo principal del proyecto.

Temas:

- Definición del segundo módulo funcional.
- Identificación de entidades.
- Diseño del modelo de datos.
- Relaciones en Prisma:
  - Uno a muchos.
  - Muchos a muchos, si aplica.
- Migraciones del nuevo módulo.
- DTOs de creación y actualización.
- Controller, service y repository del nuevo módulo.
- CRUD backend del segundo módulo.

Actividad práctica:

- Crear modelo o modelos del segundo módulo.
- Ejecutar migración.
- Crear endpoints REST.
- Probar endpoints en Postman.
- Validar datos de entrada.

Entregable sugerido:

- CRUD backend del segundo módulo.
- Relaciones básicas modeladas.
- Pruebas en Postman.

## Semana 7: segundo módulo funcional, parte 2

**Objetivo:** integrar el segundo módulo con Angular y completar relaciones.

Temas:

- Servicios HTTP en Angular para el segundo módulo.
- Creación de vistas con Sakai:
  - Listado.
  - Formulario.
  - Edición.
  - Detalle, si aplica.
- Componentes reutilizables.
- Relaciones entre entidades en frontend.
- Selects, tablas y formularios relacionados.
- Seeders para datos relacionados.
- Validaciones más completas.
- Manejo de estados de carga y errores.

Actividad práctica:

- Construir pantalla principal del segundo módulo.
- Conectar Angular con endpoints NestJS.
- Mostrar datos relacionados.
- Crear y editar registros desde frontend.
- Mostrar mensajes con toast.

Entregable sugerido:

- Segundo módulo visible y funcional desde Angular.
- Integración completa con backend.
- Validaciones aplicadas en frontend y backend.

## Semana 8: presentación 2, segundo módulo funcional

**Objetivo:** sustentar el segundo módulo y revisar el avance general del proyecto.

Temas:

- Demostración del segundo módulo funcional.
- Revisión de relaciones entre entidades.
- Revisión de validaciones.
- Revisión de roles y permisos aplicados.
- Revisión de integración frontend-backend.
- Revisión del uso de Sakai:
  - Layout.
  - Menú.
  - Tablas.
  - Formularios.
  - Mensajes.
- Retroalimentación técnica intermedia.

Presentación 2:

- Sustentación del segundo módulo.
- Demostración de CRUD completo.
- Demostración de relaciones.
- Demostración de permisos.
- Explicación de decisiones técnicas.

Entregable sugerido:

- Segundo módulo sustentado.
- Backend y frontend integrados.
- Lista de ajustes pendientes para entrega final.

## Semana 9: reportes, cierre técnico y preparación final

**Objetivo:** cerrar funcionalidades, mejorar presentación visual y preparar entrega final.

Temas:

- Reportes o vistas resumen.
- Dashboards básicos en Sakai.
- Filtros avanzados.
- Exportación de datos, opcional:
  - CSV.
  - Excel.
  - PDF.
- Revisión de código backend:
  - Organización por módulos.
  - DTOs.
  - Services.
  - Repositories.
  - Manejo de errores.
- Revisión de código frontend:
  - Servicios HTTP.
  - Componentes.
  - Formularios.
  - Guards.
  - Interceptors.
- Limpieza visual de pantallas.
- Preparación de datos para demostración.

Actividad práctica:

- Crear dashboard o reporte principal.
- Ajustar detalles visuales usando Sakai.
- Revisar errores comunes.
- Preparar guion de sustentación final.

Entregable sugerido:

- Proyecto funcional casi terminado.
- Dashboard, reporte o vista resumen.
- Correcciones aplicadas después de la presentación 2.

## Semana 10: presentación final y sustentación

**Objetivo:** entregar y sustentar el proyecto completo.

Presentación final:

- Entrega del proyecto completo.
- Sustentación individual o por equipo, según indicación docente.
- Demostración del flujo completo:

```text
Login -> Dashboard -> Usuarios -> Segundo módulo -> Reporte o resumen
```

- Explicación de la arquitectura:

```text
Angular + Sakai -> NestJS -> Prisma -> PostgreSQL
```

- Demostración de:
  - Autenticación.
  - Rutas protegidas.
  - Roles.
  - CRUD de usuarios.
  - Segundo módulo funcional.
  - Validaciones.
  - Integración frontend-backend.
  - Reporte o vista resumen.

Entregable final:

- Código fuente backend.
- Código fuente frontend.
- Base de datos migrable con Prisma.
- Seed o datos mínimos para probar.
- Manual corto o README de ejecución.
- Sustentación funcional.

## Criterios de evaluación sugeridos

| Criterio | Descripción |
| --- | --- |
| Backend | Módulos organizados, endpoints funcionales, validaciones, autenticación y conexión a base de datos |
| Base de datos | Modelos claros, migraciones, relaciones y seed inicial |
| Frontend | Uso correcto de Angular, Sakai, servicios HTTP, formularios y navegación |
| Integración | Comunicación real entre frontend y backend |
| Seguridad básica | Login, JWT, rutas protegidas y roles |
| Funcionalidad | Cumplimiento de usuarios, segundo módulo y reportes/resumen |
| Calidad visual | Interfaz clara, ordenada y consistente con Sakai |
| Sustentación | Capacidad para explicar flujo, arquitectura y decisiones |

## Hitos del curso

| Semana | Hito |
| --- | --- |
| Semana 2 | CRUD de usuarios probado desde Postman |
| Semana 3 | Autenticación backend funcionando |
| Semana 4 | Presentación 1: login y registro desde Angular |
| Semana 5 | Administración de usuarios con roles |
| Semana 6 | Segundo módulo iniciado en backend |
| Semana 7 | Segundo módulo integrado con Angular |
| Semana 8 | Presentación 2: segundo módulo |
| Semana 9 | Reporte, dashboard o vista resumen |
| Semana 10 | Presentación final |

## Recomendación de ritmo por clase

Cada semana puede organizarse con esta estructura:

1. Explicación conceptual corta.
2. Demostración guiada por el docente.
3. Desarrollo práctico en clase.
4. Prueba del avance.
5. Tarea o ajuste para la siguiente semana.

Esto ayuda a que el curso avance por entregables pequeños y no deje toda la funcionalidad para el final.
