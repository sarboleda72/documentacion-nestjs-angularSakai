# Instalación mínima de PostgreSQL para WEB II

## Objetivo

Instalar solamente el motor de PostgreSQL para usarlo como base de datos local en el curso.

En clase administraremos la base de datos desde **DBeaver**, por eso no necesitamos usar pgAdmin ni herramientas adicionales.

Valores que usaremos durante el curso:

| Dato | Valor |
| --- | --- |
| Motor | PostgreSQL 18 |
| Host | `localhost` |
| Puerto | `5432` |
| Usuario | `postgres` |
| Contraseña | `postgres` |
| Base de datos del proyecto | `api_nestjs_auth` |
| Cliente visual | DBeaver |

## Paso 1: descargar PostgreSQL

Entra a la página oficial:

[https://www.postgresql.org/download/](https://www.postgresql.org/download/)

Selecciona:

```text
Windows -> Download the installer
```

Ese instalador es el instalador interactivo certificado por EDB para Windows.

## Paso 2: ejecutar el instalador

Abre el instalador descargado.

Cuando aparezca la selección de componentes, para este curso deja solo lo necesario:

| Componente | Qué hacer |
| --- | --- |
| PostgreSQL Server | Dejar seleccionado |
| Command Line Tools | Opcional, útil para comandos como `psql` |
| pgAdmin | Puedes desmarcarlo, usaremos DBeaver |
| Stack Builder | Puedes desmarcarlo, no lo necesitamos |

## Paso 3: definir contraseña

Cuando el instalador pida la contraseña del usuario `postgres`, escribe:

```text
postgres
```

Confirma la misma contraseña:

```text
postgres
```

Importante: esta contraseña es solo para el entorno local de clase. En proyectos reales no se debe usar una contraseña tan simple.

## Paso 4: configurar puerto

Cuando el instalador pida el puerto, deja el valor por defecto:

```text
5432
```

Ese es el puerto que usaremos en la conexión desde NestJS y DBeaver.

## Paso 5: finalizar instalación

Continúa con los valores por defecto hasta finalizar.

Si el instalador pregunta si deseas abrir Stack Builder al terminar, puedes desmarcar esa opción.

No necesitamos instalar complementos extra para este curso.

## Paso 6: conectar desde DBeaver

Abre DBeaver y crea una nueva conexión:

```text
Database -> New Database Connection -> PostgreSQL
```

Usa estos datos:

| Campo | Valor |
| --- | --- |
| Host | `localhost` |
| Port | `5432` |
| Database | `postgres` |
| Username | `postgres` |
| Password | `postgres` |

Presiona **Test Connection**.

Si DBeaver pide descargar el driver de PostgreSQL, acepta la descarga.

## Paso 7: crear la base de datos del proyecto

En DBeaver, abre un SQL Script conectado a PostgreSQL y ejecuta:

```sql
CREATE DATABASE api_nestjs_auth;
```

Luego puedes crear una nueva conexión o editar la conexión actual para usar:

| Campo | Valor |
| --- | --- |
| Database | `api_nestjs_auth` |

## Paso 8: URL que usaremos en NestJS

Con los datos anteriores, la variable `DATABASE_URL` queda así:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/api_nestjs_auth?schema=public"
```

Esta URL significa:

| Parte | Valor | Significado |
| --- | --- | --- |
| Motor | `postgresql` | Tipo de base de datos |
| Usuario | `postgres` | Usuario de conexión |
| Contraseña | `postgres` | Password del usuario |
| Host | `localhost` | PostgreSQL corre en tu equipo |
| Puerto | `5432` | Puerto por defecto de PostgreSQL |
| Base de datos | `api_nestjs_auth` | Base del proyecto |
| Schema | `public` | Schema por defecto |

## Problemas frecuentes

| Problema | Causa probable | Solución |
| --- | --- | --- |
| DBeaver no conecta | Contraseña incorrecta | Verifica que sea `postgres` |
| Error de puerto | Otro PostgreSQL ya usa `5432` | Revisa servicios instalados o cambia el puerto |
| No aparece la base `api_nestjs_auth` | No se creó la base | Ejecuta `CREATE DATABASE api_nestjs_auth;` |
| Prisma no conecta | `DATABASE_URL` incorrecta | Compara la URL con los datos de DBeaver |
| DBeaver pide driver | Driver no instalado | Acepta la descarga automática del driver |

## Resumen rápido

Para la clase necesitamos:

- PostgreSQL Server instalado.
- Usuario `postgres`.
- Contraseña `postgres`.
- Puerto `5432`.
- Base de datos `api_nestjs_auth`.
- DBeaver conectado correctamente.

No necesitamos:

- Docker.
- pgAdmin.
- Stack Builder.
- Extensiones adicionales.

## Referencias

- [PostgreSQL Downloads](https://www.postgresql.org/download/)
- [PostgreSQL Windows installers](https://www.postgresql.org/download/windows/)
