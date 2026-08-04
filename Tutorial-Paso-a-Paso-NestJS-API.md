# Tutorial paso a paso: API NestJS con autenticación, migraciones y CRUD de usuarios

## Objetivo

Este tutorial te guía desde cero para crear una API NestJS con:

- Proyecto NestJS nuevo.
- Variables de entorno.
- Conexión a PostgreSQL 18 local.
- Prisma ORM.
- Migraciones.
- Seed inicial.
- CRUD de usuarios.
- Hash de contraseñas con bcrypt.
- Login con JWT.
- Refresh token revocable.
- Rutas protegidas.
- Usuario autenticado actual.

Se da por entendido que ya tienes instalado:

- Node.js.
- PostgreSQL 18.
- Una base de datos creada para la clase, por ejemplo `api_nestjs_auth`.

## Antes de empezar: qué es una API

Una API, o Application Programming Interface, es una forma ordenada de comunicación entre sistemas.

En una aplicación web moderna, normalmente el usuario no habla directamente con la base de datos. El usuario usa una pantalla, como una página web o una app móvil. Esa pantalla envía peticiones a una API, y la API se encarga de validar, procesar, consultar la base de datos y devolver una respuesta.

En este tutorial vamos a construir una API con NestJS. Esa API será el punto intermedio entre clientes como Postman, un frontend o una app móvil, y la base de datos PostgreSQL.

```mermaid
flowchart LR
  Usuario["Usuario"]
  Frontend["Frontend<br/>React, Angular, Vue o app móvil"]
  Postman["Postman<br/>Pruebas manuales"]
  API["API NestJS<br/>Reglas, seguridad y endpoints"]
  DB["PostgreSQL<br/>Datos persistentes"]
  Servicios["Servicios externos<br/>Correo, pagos, archivos"]

  Usuario --> Frontend
  Frontend --> API
  Postman --> API
  API --> DB
  API --> Servicios
  DB --> API
  Servicios --> API
  API --> Frontend
  API --> Postman
```

La API cumple varias responsabilidades:

| Responsabilidad | Ejemplo en este tutorial |
| --- | --- |
| Exponer endpoints | `GET /api/v1/users`, `POST /api/v1/auth/login` |
| Recibir datos | Body JSON con `email`, `name` y `password` |
| Validar información | Revisar que `email` sea correo válido y que `password` tenga mínimo 8 caracteres |
| Aplicar reglas de negocio | No permitir dos usuarios con el mismo correo |
| Proteger rutas | Exigir token JWT para endpoints privados |
| Consultar base de datos | Crear, listar, actualizar y desactivar usuarios en PostgreSQL |
| Responder al cliente | Devolver JSON con datos o errores controlados |

Pensado de forma simple:

```text
Cliente -> API -> Base de datos
Cliente <- API <- Base de datos
```

La API no es solo "un puente". También decide qué se puede hacer, qué datos son válidos, quién tiene permiso y qué respuesta debe recibir el cliente.

## Mapa inicial: flujo de datos entre capas

Antes de empezar con comandos y archivos, conviene tener claro cómo viajarán los datos dentro de la API.

En este tutorial usaremos una separación por capas:

```mermaid
flowchart LR
  Cliente["Cliente HTTP<br/>Postman, frontend o app móvil"]
  Guard["Guard<br/>¿La ruta necesita token?"]
  Pipe["ValidationPipe + DTO<br/>Valida el body"]
  Controller["Controller<br/>Recibe la petición"]
  Service["Service<br/>Aplica reglas de negocio"]
  Repository["Repository<br/>Centraliza consultas"]
  PrismaService["PrismaService<br/>Conexión a Prisma"]
  DB["PostgreSQL<br/>Base de datos"]

  Cliente --> Guard
  Guard --> Pipe
  Pipe --> Controller
  Controller --> Service
  Service --> Repository
  Repository --> PrismaService
  PrismaService --> DB
  DB --> PrismaService
  PrismaService --> Repository
  Repository --> Service
  Service --> Controller
  Controller --> Cliente
```

La idea principal es esta:

| Capa | Recibe de | Qué recibe | Qué hace | Le entrega a | Qué entrega o devuelve |
| --- | --- | --- | --- | --- | --- |
| Cliente | Usuario, frontend, app móvil o Postman | JSON, token o parámetros | Envía la petición HTTP | Guard | Petición HTTP; al final recibe una respuesta JSON |
| Guard | Cliente | Petición HTTP con headers, ruta y posible token | Decide si la ruta puede continuar | Pipe + DTO | Si permite, deja pasar la petición; si falla, responde `401` al cliente |
| Pipe + DTO | Guard | Body, params o query | Valida y limpia datos de entrada | Controller | Datos válidos; si falla, responde `400` al cliente |
| Controller | Pipe + DTO | Petición ya validada | Conecta la ruta HTTP con el caso de uso | Service | DTOs y parámetros; al final devuelve al cliente el resultado del service |
| Service | Controller | DTOs y parámetros | Aplica reglas de negocio | Repository | Datos preparados para consultar o guardar; recibe el resultado y lo prepara para responder |
| Repository | Service | Datos preparados por el service | Centraliza consultas a la base de datos | PrismaService | Operaciones de Prisma; recibe el resultado de la base de datos |
| PrismaService | Repository | Operación de base de datos | Usa Prisma Client para conectarse | PostgreSQL | Consulta o escritura; devuelve al repository el resultado de PostgreSQL |
| PostgreSQL | PrismaService | SQL generado por Prisma | Guarda, consulta o modifica información | PrismaService | Filas, registros creados, actualizados o errores de base de datos |

### Estados HTTP más usados

Cuando pruebes la API en Postman, cada respuesta tendrá un código de estado HTTP. Ese código resume qué pasó con la petición.

| Estado | Nombre común | Qué significa | Ejemplo en este tutorial |
| --- | --- | --- | --- |
| `200` | OK | La petición salió bien y devuelve información | `GET /api/v1/users`, `PATCH /api/v1/users/:id`, `POST /api/v1/auth/login` |
| `201` | Created | Se creó un recurso correctamente | `POST /api/v1/users`, `POST /api/v1/auth/register` |
| `204` | No Content | La petición salió bien, pero no devuelve body | Útil en deletes reales; en este tutorial devolvemos el usuario desactivado |
| `400` | Bad Request | El cliente envió datos inválidos | Un DTO rechaza un email inválido o un campo extra como `isAdmin` |
| `401` | Unauthorized | Falta autenticación o el token es inválido | Entrar a una ruta protegida sin `Authorization: Bearer TOKEN` |
| `403` | Forbidden | El usuario está autenticado, pero no tiene permiso | Un usuario `USER` intenta hacer algo reservado para `ADMIN` |
| `404` | Not Found | No se encontró el recurso solicitado | Buscar un usuario con un `id` que no existe |
| `409` | Conflict | La petición choca con una regla del sistema | Intentar crear dos usuarios con el mismo correo |
| `500` | Internal Server Error | Error inesperado del servidor | Excepción no controlada o problema interno de la API |

Una forma simple de leerlos:

| Rango | Lectura rápida |
| --- | --- |
| `2xx` | Todo salió bien |
| `4xx` | El cliente envió algo incorrecto o no tiene permiso |
| `5xx` | El servidor falló |

Ejemplo con `POST /api/v1/users`:

1. El cliente envía `email`, `name`, `password` y opcionalmente `role`.
2. `ValidationPipe` revisa `CreateUserDto`.
3. `UsersController.create()` recibe el DTO validado.
4. `UsersService.create()` revisa si el correo ya existe y convierte el password en `passwordHash`.
5. `UsersRepository.create()` llama a Prisma para crear el usuario.
6. `PrismaService` ejecuta la operación contra PostgreSQL.
7. La respuesta vuelve hacia arriba hasta el controller.
8. El cliente recibe el usuario creado sin `passwordHash`.

Regla mental para no enredarse:

| Si quieres cambiar... | Normalmente lo haces en... |
| --- | --- |
| La ruta o verbo HTTP | Controller |
| Qué datos acepta el endpoint | DTO |
| Validaciones generales del request | Pipe |
| Reglas como "correo único" o "hashear password" | Service |
| Consultas específicas a la base de datos | Repository |
| Tablas, campos o relaciones | `prisma/schema.prisma` |
| Conexión a la base de datos | `PrismaService` y `.env` |

## Glosario rápido antes de empezar

Antes de escribir código, conviene aclarar algunos términos que aparecerán durante el tutorial.

| Término | Qué significa | Ejemplo simple |
| --- | --- | --- |
| API | Aplicación que expone endpoints para que otros clientes consuman datos | `GET /api/v1/users` |
| Endpoint | Ruta HTTP específica de la API | `POST /api/v1/auth/login` |
| Module | Clase que agrupa piezas relacionadas en NestJS | `UsersModule` agrupa usuarios |
| Controller | Clase que recibe peticiones HTTP | `UsersController` recibe `GET /users` |
| Service | Clase donde vive la lógica principal de un caso de uso | `UsersService.create()` crea un usuario |
| Provider | Clase que NestJS puede crear e inyectar | `PrismaService`, `UsersService` |
| Repository | Clase que centraliza consultas a la base de datos | `UsersRepository.findMany()` |
| DTO | Clase que define qué datos acepta un endpoint | `CreateUserDto` valida email, nombre y password |
| Pipe | Pieza que valida o transforma datos antes del controller | `ValidationPipe` valida un DTO |
| Decorator | Anotación que agrega metadata a clases o métodos | `@Controller('users')`, `@Post()` |
| Guard | Pieza que decide si una petición puede continuar | `JwtAuthGuard` exige token válido |
| Passport | Librería de autenticación que NestJS puede usar con strategies | `passport-local`, `passport-jwt` |
| Strategy | Regla de Passport para autenticar de una forma concreta | `LocalStrategy`, `JwtStrategy` |
| Common | Carpeta para código compartido por varios módulos | `src/common/decorators/public.decorator.ts` |
| `@nestjs/common` | Paquete oficial de NestJS con decoradores, pipes, guards y excepciones | `Controller`, `Injectable`, `NotFoundException` |
| Migration | Archivo que describe cambios en la base de datos | Crear tabla `User` |
| Seed | Script que inserta datos iniciales | Crear usuario admin |
| Hash | Resultado no reversible de una contraseña | bcrypt genera `passwordHash` |
| Access token | Token corto para consumir rutas protegidas | Se envía en `Authorization: Bearer ...` |
| Refresh token | Token más largo para renovar sesión | Se usa en `/auth/refresh` |

### DTO

DTO significa Data Transfer Object. En este tutorial será una clase que define qué datos puede recibir un endpoint.

Ejemplo:

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(2)
  name!: string;

  @IsString()
  @MinLength(8)
  password!: string;
}
```

Este DTO dice:

- `email` debe ser un correo válido.
- `name` debe ser texto.
- `password` debe tener mínimo 8 caracteres.

### Pipe

Un pipe valida o transforma datos antes de que lleguen al controller.

En este tutorial usaremos `ValidationPipe` globalmente:

```ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

Esto significa:

- `whitelist: true`: elimina campos que no estén definidos en el DTO.
- `forbidNonWhitelisted: true`: rechaza la petición si llegan campos no permitidos.
- `transform: true`: intenta transformar datos al tipo esperado cuando sea posible.

Ejemplo práctico: si el cliente envía este JSON:

```json
{
  "email": "ana@example.com",
  "name": "Ana",
  "password": "Secret123",
  "isAdmin": true
}
```

Y `isAdmin` no existe en el DTO, la API lo rechazará.

### Module

Un module agrupa piezas relacionadas.

Ejemplo:

```ts
@Module({
  imports: [PrismaModule],
  controllers: [UsersController],
  providers: [UsersService, UsersRepository],
  exports: [UsersService],
})
export class UsersModule {}
```

Este módulo dice:

- Usa `PrismaModule`.
- Tiene un controller llamado `UsersController`.
- Tiene providers llamados `UsersService` y `UsersRepository`.
- Exporta `UsersService` para que otro módulo pueda usarlo.

### Controller

Un controller recibe peticiones HTTP.

Ejemplo:

```ts
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findMany() {
    return this.usersService.findMany();
  }
}
```

Este código crea un endpoint:

```text
GET /api/v1/users
```

El controller no debería hacer consultas complejas. Delega en el service.

### Service

Un service contiene lógica de aplicación.

Ejemplo:

```ts
@Injectable()
export class UsersService {
  constructor(private readonly usersRepository: UsersRepository) {}

  findMany() {
    return this.usersRepository.findMany();
  }
}
```

El service decide qué operación ejecutar. Si hay reglas de negocio, viven aquí.

### Repository

Un repository centraliza consultas a base de datos.

Ejemplo:

```ts
@Injectable()
export class UsersRepository {
  constructor(private readonly prisma: PrismaService) {}

  findMany() {
    return this.prisma.user.findMany();
  }
}
```

La idea es que el resto de la aplicación no tenga que conocer todos los detalles de Prisma.

### Guard

Un guard decide si una petición puede continuar.

Ejemplo:

```ts
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Si el token JWT es válido, la petición continúa. Si no, NestJS responde con error `401 Unauthorized`.

### Passport

Passport es una librería de autenticación muy usada en Node.js.

NestJS no nos obliga a usar Passport, pero se integra muy bien con él mediante `@nestjs/passport`.

La idea de Passport es separar la autenticación en **estrategias**.

En este tutorial usaremos dos:

| Estrategia | Paquete | Para qué sirve |
| --- | --- | --- |
| Local strategy | `passport-local` | Validar login con `email` y `password` |
| JWT strategy | `passport-jwt` | Validar peticiones protegidas usando un token JWT |

Ejemplo mental:

```text
Login -> LocalStrategy -> valida email/password -> devuelve usuario
Ruta protegida -> JwtStrategy -> valida token -> deja pasar o responde 401
```

En el código lo veremos así:

```ts
export class LocalStrategy extends PassportStrategy(Strategy, 'local') {}
```

y:

```ts
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {}
```

Luego los guards usan esas estrategias:

```ts
export class LocalAuthGuard extends AuthGuard('local') {}
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Resumen simple:

- Passport ofrece la mecánica de autenticación.
- Las strategies definen cómo autenticar.
- Los guards deciden cuándo aplicar esa autenticación en una ruta.

### Common

En este tutorial aparecerán dos cosas parecidas, pero no significan lo mismo:

| Nombre | Qué es | Ejemplo |
| --- | --- | --- |
| `@nestjs/common` | Paquete oficial de NestJS | `import { Injectable } from '@nestjs/common'` |
| `src/common` | Carpeta creada por nosotros | `src/common/decorators/public.decorator.ts` |

`@nestjs/common` viene instalado con NestJS. De ahí importamos decoradores, excepciones y utilidades como:

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
```

En cambio, `src/common` es una carpeta propia del proyecto. La usamos para guardar código que puede ser usado por varios módulos.

Ejemplo:

```text
src/common/
  decorators/
    public.decorator.ts
```

Ese decorador `@Public()` no pertenece solo a `AuthModule` ni solo a `UsersModule`. Puede servir para cualquier endpoint que queramos marcar como público, por eso lo ubicamos en `common`.

### Migration

Una migration es un cambio versionado en la base de datos.

Cuando ejecutas:

```bash
npx prisma migrate dev --name init
```

Prisma revisa `schema.prisma`, crea SQL y aplica ese cambio en PostgreSQL.

### Seed

Un seed inserta datos iniciales.

Ejemplo de uso:

```bash
npx prisma db seed
```

En este tutorial lo usaremos para crear un usuario administrador inicial.

## Resultado final

Al terminar tendrás una API con estos endpoints:

| Método | Ruta | Descripción | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Registrar usuario | No |
| `POST` | `/api/v1/auth/login` | Iniciar sesión | No |
| `POST` | `/api/v1/auth/refresh` | Renovar tokens | No |
| `POST` | `/api/v1/auth/logout` | Cerrar sesión | Sí |
| `GET` | `/api/v1/auth/me` | Ver usuario actual | Sí |
| `POST` | `/api/v1/users` | Crear usuario | Sí |
| `GET` | `/api/v1/users` | Listar usuarios | Sí |
| `GET` | `/api/v1/users/:id` | Ver usuario | Sí |
| `PATCH` | `/api/v1/users/:id` | Actualizar usuario | Sí |
| `DELETE` | `/api/v1/users/:id` | Desactivar usuario | Sí |

## Paso 1: instalar Nest CLI

```bash
npm install -g @nestjs/cli@latest
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Instala la herramienta `nest` en tu máquina |
| Qué genera | Un comando global llamado `nest` |
| Qué archivos crea | Archivos internos en la carpeta global de npm |
| Por qué existe | Permite crear proyectos y generar módulos, controllers y services |
| Cuándo usarlo | Una vez por máquina o cuando actualices tooling |
| Error común | `nest` no se reconoce: cierra y abre la terminal o revisa el `PATH` |

Verifica:

```bash
nest --version
```

## Paso 2: crear el proyecto

```bash
nest new api-nestjs-auth --package-manager npm
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea un proyecto NestJS nuevo |
| Qué genera | Una aplicación base con TypeScript, Jest y scripts npm |
| Qué archivos crea | `src`, `test`, `package.json`, `tsconfig.json`, `nest-cli.json` |
| Por qué existe | Evita configurar NestJS manualmente desde cero |
| Cuándo usarlo | Al iniciar una API nueva |
| Error común | Fallo de red o carpeta ya existente |

Entra al proyecto:

```bash
cd api-nestjs-auth
```

Arranca en desarrollo:

```bash
npm run start:dev
```

Abre:

```text
http://localhost:3000
```

Si responde `Hello World!`, el proyecto está vivo.

## Paso 3: instalar dependencias principales

### Configuración, validación y utilidades

```bash
npm install @nestjs/config joi class-validator class-transformer
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Permite leer `.env`, validar configuración y validar DTOs |
| Qué genera | Dependencias runtime |
| Qué archivos crea | Modifica `package.json` y `package-lock.json` |
| Por qué existe | La API necesita configuración validada y payloads seguros |
| Cuándo usarlo | Antes de crear módulos reales |
| Error común | DTOs no validan si no activas `ValidationPipe` |

### Prisma y PostgreSQL

```bash
npm install @prisma/client @prisma/adapter-pg pg
npm install --save-dev prisma tsx @types/pg
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Instala Prisma ORM, cliente, adaptador PostgreSQL y herramientas de seed |
| Qué genera | Dependencias runtime y dev |
| Qué archivos crea | Modifica archivos npm |
| Por qué existe | Prisma conectará NestJS con PostgreSQL |
| Cuándo usarlo | Antes de crear schema y migraciones |
| Error común | Prisma Client no existe hasta ejecutar `prisma generate` |

### Autenticación

```bash
npm install @nestjs/passport passport passport-local @nestjs/jwt passport-jwt bcrypt
npm install --save-dev @types/passport-local @types/passport-jwt @types/bcrypt
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Instala Passport, JWT y bcrypt |
| Qué genera | Dependencias de autenticación |
| Qué archivos crea | Modifica archivos npm |
| Por qué existe | Necesitamos login, tokens y hash de contraseñas |
| Cuándo usarlo | Antes de crear `AuthModule` |
| Error común | Login siempre falla si no configuras `usernameField: 'email'` |

## Paso 4: verificar la base de datos PostgreSQL

La clase parte de PostgreSQL 18 instalado y una base de datos ya creada. En este tutorial usaremos como ejemplo una base llamada:

```text
api_nestjs_auth
```

Antes de continuar, confirma que puedes conectarte a esa base desde DBeaver, pgAdmin o tu cliente SQL favorito.

Necesitas tener a mano estos datos:

| Dato | Ejemplo | Para qué sirve |
| --- | --- | --- |
| Host | `localhost` | Dirección donde corre PostgreSQL |
| Puerto | `5432` | Puerto de conexión |
| Usuario | `postgres` | Usuario de base de datos |
| Contraseña | `postgres` | Contraseña del usuario |
| Base de datos | `api_nestjs_auth` | Base donde Prisma creará las tablas |
| Schema | `public` | Schema PostgreSQL por defecto |

En DBeaver, la conexión debería apuntar a:

```text
Host: localhost
Port: 5432
Database: api_nestjs_auth
Username: postgres
Password: postgres
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Confirma que NestJS y Prisma podrán conectarse a PostgreSQL |
| Qué genera | No genera nada; solo valida conexión |
| Qué archivos crea | Ninguno dentro del proyecto |
| Por qué existe | Prisma necesita una base existente para aplicar migraciones |
| Cuándo usarlo | Antes de ejecutar `npx prisma migrate dev` |
| Error común | Contraseña incorrecta, PostgreSQL apagado, puerto distinto o base no creada |

Si tu usuario o contraseña son distintos, no hay problema. Solo tendrás que cambiar el `DATABASE_URL` en el siguiente paso.

## Paso 5: crear variables de entorno

Crea `.env`:

```dotenv
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/api_nestjs_auth?schema=public

JWT_ACCESS_SECRET=local-access-secret-change-me-1234567890
JWT_REFRESH_SECRET=local-refresh-secret-change-me-1234567890
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

BCRYPT_SALT_ROUNDS=12
```

La estructura de `DATABASE_URL` es:

```text
postgresql://USUARIO:CONTRASEÑA@HOST:PUERTO/NOMBRE_BASE_DE_DATOS?schema=SCHEMA
```

Con los datos que venimos usando en el tutorial queda así:

```text
postgresql://postgres:postgres@localhost:5432/api_nestjs_auth?schema=public
```

Con los valores del ejemplo:

| Parte | Valor |
| --- | --- |
| Usuario | `postgres` |
| Contraseña | `postgres` |
| Host | `localhost` |
| Puerto | `5432` |
| Base de datos | `api_nestjs_auth` |
| Schema | `public` |

Crea `.env.example` con el mismo contenido, pero usando valores claramente de ejemplo.

Agrega o confirma estas líneas en `.gitignore`:

```text
.env
src/generated
```

## Paso 6: validar variables de entorno

Crea la carpeta:

```bash
mkdir src/config
```

Crea el archivo:

```bash
New-Item -ItemType File -Path src/config/env.validation.ts
```

Si estás usando macOS, Linux o Git Bash, puedes usar:

```bash
touch src/config/env.validation.ts
```

Crea `src/config/env.validation.ts`:

Nota de capa: esta pieza pertenece a la configuración del proyecto. Sirve para validar variables de entorno antes de que la aplicación arranque; así evitamos errores más difíciles de entender cuando NestJS o Prisma ya están ejecutándose.

```ts
import * as Joi from 'joi';

export const envValidationSchema = Joi.object({
  // Entorno actual de la aplicación. Puedes agregar otros entornos si tu equipo los usa.
  NODE_ENV: Joi.string()
    .valid('development', 'test', 'staging', 'production')
    .default('development'),

  // Puerto donde levantará NestJS. Si no se define en .env, usará 3000.
  PORT: Joi.number().port().default(3000),

  // URL pública/base de la aplicación. En local normalmente será http://localhost:3000.
  APP_URL: Joi.string().uri().required(),

  // Conexión completa a PostgreSQL. Si está mal escrita, Prisma no podrá conectarse.
  DATABASE_URL: Joi.string().uri({ scheme: ['postgresql', 'postgres'] }).required(),

  // Secretos para firmar tokens. Deben ser largos y diferentes entre sí.
  JWT_ACCESS_SECRET: Joi.string().min(32).required(),
  JWT_REFRESH_SECRET: Joi.string().min(32).required(),

  // Tiempos de vida de los tokens. Puedes cambiarlos según la necesidad del sistema.
  JWT_ACCESS_EXPIRES_IN: Joi.string().default('15m'),
  JWT_REFRESH_EXPIRES_IN: Joi.string().default('7d'),

  // Costo de bcrypt. Mientras más alto, más seguro, pero también más lento.
  BCRYPT_SALT_ROUNDS: Joi.number().integer().min(10).max(15).default(12),
});
```

Ahora edita `src/app.module.ts`.

Cuando NestJS crea el proyecto, el archivo normalmente viene así:

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

En este punto no vamos a agregar unas líneas sueltas. Vamos a reemplazar completo el contenido de `src/app.module.ts` por el siguiente código.

Esto significa que por ahora quitamos:

- `AppController`.
- `AppService`.
- `controllers: [AppController]`.
- `providers: [AppService]`.

No pasa nada si los archivos `app.controller.ts` y `app.service.ts` siguen existiendo en `src`; simplemente ya no estarán registrados en el módulo principal.

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { envValidationSchema } from './config/env.validation';

@Module({
  imports: [
    // ConfigModule carga el archivo .env y valida sus valores al iniciar la aplicación.
    ConfigModule.forRoot({
      // isGlobal permite usar ConfigService en cualquier módulo sin volver a importar ConfigModule.
      isGlobal: true,

      // cache evita releer las variables muchas veces durante la ejecución.
      cache: true,

      // Si falta una variable obligatoria o tiene formato inválido, NestJS no arranca.
      validationSchema: envValidationSchema,
    }),
  ],
})
export class AppModule {}
```

Ahora edita `src/main.ts`.

Antes de cambiarlo, aclaremos una palabra importante: `bootstrap`.

En NestJS, `bootstrap()` es la función de arranque de la aplicación. Es el primer lugar donde se crea la app, se configuran reglas globales y se le dice al servidor en qué puerto debe escuchar.

Puedes pensar en `bootstrap()` como:

```text
preparar aplicación
crear NestJS
activar configuraciones globales
levantar servidor
```

No es una palabra obligatoria de JavaScript. Se llama `bootstrap` por convención; podrías ponerle otro nombre, pero en NestJS casi siempre se deja así porque significa "iniciar" o "poner en marcha" la aplicación.

Cuando NestJS crea el proyecto, `src/main.ts` normalmente viene así:

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

// bootstrap es la función que arranca la aplicación.
async function bootstrap() {
  // Crea la aplicación NestJS usando AppModule como módulo principal.
  const app = await NestFactory.create(AppModule);

  // Levanta el servidor en el puerto definido por la variable PORT o en 3000.
  await app.listen(process.env.PORT ?? 3000);
}

// Ejecuta la función de arranque.
bootstrap();
```

En este punto también vamos a reemplazar completo el contenido de `src/main.ts` por el siguiente código.

La diferencia es que ahora vamos a:

- Leer el puerto usando `ConfigService`.
- Agregar el prefijo global `api/v1`.
- Activar validaciones globales con `ValidationPipe`.
- Rechazar campos no permitidos en los DTOs.
- Transformar datos cuando NestJS pueda hacerlo de forma segura.

```ts
import { ValidationPipe } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

// Función principal de arranque de NestJS.
// Aquí configuramos todo lo que debe aplicar a la API completa.
async function bootstrap() {
  // Crea la aplicación tomando AppModule como punto de entrada.
  const app = await NestFactory.create(AppModule);

  // Obtiene ConfigService para leer variables ya validadas desde .env.
  const config = app.get(ConfigService);

  // Todas las rutas comenzarán con /api/v1. Puedes cambiarlo a /api o /v1 si prefieres.
  app.setGlobalPrefix('api/v1');

  // Este pipe hace que los DTOs realmente validen lo que llega por HTTP.
  app.useGlobalPipes(
    new ValidationPipe({
      // Elimina campos que no estén definidos en el DTO.
      whitelist: true,

      // En lugar de ignorar campos extra, lanza error si el cliente envía algo no permitido.
      forbidNonWhitelisted: true,

      // Permite transformar datos cuando NestJS pueda hacerlo de forma segura.
      transform: true,
    }),
  );

  // Lee PORT desde variables de entorno. getOrThrow falla rápido si no existe.
  const port = config.getOrThrow<number>('PORT');
  await app.listen(port);
}

bootstrap();
```

## Paso 7: inicializar Prisma

```bash
npx prisma init --datasource-provider postgresql
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea estructura base de Prisma |
| Qué genera | Carpeta `prisma` y archivos de configuración |
| Qué archivos crea | `prisma/schema.prisma` y `prisma.config.ts` |
| Por qué existe | Prisma necesita un schema para generar cliente y migraciones |
| Cuándo usarlo | Una vez al iniciar persistencia |
| Error común | Ejecutarlo fuera de la raíz del proyecto |

Ahora edita `prisma.config.ts`.

Cuando Prisma genera este archivo, normalmente queda parecido a esto:

```ts
// This file was generated by Prisma, and assumes you have installed the following:
// npm install --save-dev prisma dotenv
import "dotenv/config";
import { defineConfig } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: process.env["DATABASE_URL"],
  },
});
```

En este punto vamos a reemplazar completo el contenido de `prisma.config.ts` por el siguiente código.

La diferencia es que ahora vamos a:

- Importar `env` desde `prisma/config`.
- Leer `DATABASE_URL` con `env('DATABASE_URL')`.
- Agregar el comando de seed: `tsx prisma/seed.ts`.

```ts
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  // Ruta del schema principal de Prisma. Normalmente no necesitas cambiarla.
  schema: 'prisma/schema.prisma',

  // Prisma guardará aquí las migraciones y también sabrá cómo ejecutar el seed.
  migrations: {
    path: 'prisma/migrations',
    seed: 'tsx prisma/seed.ts',
  },

  // DATABASE_URL viene del archivo .env. Es la conexión real a PostgreSQL.
  datasource: {
    url: env('DATABASE_URL'),
  },
});
```

## Paso 8: crear schema de usuarios y refresh tokens

Reemplaza `prisma/schema.prisma`:

```prisma
generator client {
  // Genera Prisma Client, que luego importaremos desde NestJS.
  provider     = "prisma-client"

  // Aquí quedará el código generado. Si cambias esta ruta, debes cambiar los imports.
  output       = "../src/generated/prisma"

  // Usamos CommonJS porque encaja bien con la configuración inicial de este proyecto.
  moduleFormat = "cjs"
}

datasource db {
  // Motor de base de datos. En este tutorial usaremos PostgreSQL.
  provider = "postgresql"
}

// Roles permitidos dentro del sistema. Puedes agregar más si tu negocio lo necesita.
enum Role {
  ADMIN
  USER
  SUPERVISOR
}

model User {
  // Datos principales del usuario.
  id            String         @id @default(uuid())
  email         String         @unique
  name          String

  // Nunca guardamos el password original, solo su hash.
  passwordHash  String

  // Si no se envía un rol, el usuario queda como USER.
  role          Role           @default(USER)

  // Permite desactivar usuarios sin borrarlos físicamente.
  isActive      Boolean        @default(true)

  // Relación: un usuario puede tener muchos refresh tokens.
  refreshTokens RefreshToken[]

  // Fechas automáticas de auditoría básica.
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  // Índices para consultas frecuentes por rol o estado.
  @@index([role])
  @@index([isActive])
}

model RefreshToken {
  // Cada refresh token tendrá un id propio para poder revocarlo.
  id        String    @id @default(uuid())

  // Guardamos hash del refresh token, no el token plano.
  tokenHash String    @unique

  // Relación con User. Si se borra el usuario, se borran sus refresh tokens.
  userId    String
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  // Control de expiración y revocación.
  expiresAt DateTime
  revokedAt DateTime?
  createdAt DateTime  @default(now())

  // Índices útiles para buscar tokens por usuario o por expiración.
  @@index([userId])
  @@index([expiresAt])
}
```

Explicación rápida:

- `User` guarda usuarios.
- `passwordHash` almacena el hash, nunca el password original.
- `role` permite autorización por rol.
- `RefreshToken` permite sesiones revocables.
- `revokedAt` indica si un refresh token fue invalidado.

## Paso 9: migrar y generar Prisma Client

```bash
npx prisma migrate dev --name init
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea y aplica la migración inicial |
| Qué genera | SQL versionado |
| Qué archivos crea | Carpeta dentro de `prisma/migrations` |
| Por qué existe | La estructura de DB debe ser reproducible |
| Cuándo usarlo | Cada vez que cambies el schema en desarrollo |
| Error común | PostgreSQL apagado o `DATABASE_URL` incorrecta |

Ahora genera Prisma Client:

```bash
npx prisma generate
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Lee `prisma/schema.prisma` y genera el cliente TypeScript que usará NestJS para consultar la base de datos |
| Qué genera | Código TypeScript/JavaScript con métodos como `prisma.user.findMany()`, `prisma.user.create()` y `prisma.refreshToken.findUnique()` |
| Qué archivos crea | Archivos generados dentro de `src/generated/prisma`, porque así lo configuramos en el bloque `generator client` |
| Por qué existe | Prisma necesita convertir el schema en código utilizable por la aplicación; sin este paso, `PrismaClient` no existe o queda desactualizado |
| Cuándo usarlo | Después de crear o modificar modelos, campos, enums o relaciones en `schema.prisma` |
| Error común | Cambias el schema pero olvidas regenerar el cliente; TypeScript no encuentra modelos nuevos o sigue mostrando tipos antiguos |

Piensa en la diferencia así:

| Comando | Qué actualiza |
| --- | --- |
| `npx prisma migrate dev --name init` | Actualiza la base de datos y crea una migración |
| `npx prisma generate` | Actualiza el cliente TypeScript que usa tu código NestJS |

Ejemplo: si agregas un modelo `Product` en `schema.prisma`, primero migras la base y luego generas el cliente. Después de eso tu código podrá usar:

```ts
await prisma.product.findMany();
```

## Paso 10: crear PrismaModule

```bash
nest generate module prisma
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea un módulo NestJS llamado `PrismaModule` |
| Qué genera | Una carpeta `src/prisma` si no existe y un archivo `prisma.module.ts` |
| Qué archivos crea | `src/prisma/prisma.module.ts` |
| Por qué existe | Necesitamos un módulo que registre y exporte `PrismaService` para poder inyectarlo en otros módulos |
| Cuándo usarlo | Antes de crear repositories o services que consulten la base de datos |
| Error común | Crear `PrismaService` pero no exportarlo desde `PrismaModule`; luego NestJS no puede inyectarlo en otros módulos |

Un módulo en NestJS sirve para agrupar piezas relacionadas. En este caso, `PrismaModule` será el lugar donde registramos la conexión a la base de datos.

Después de ejecutar el comando, el archivo generado se verá parecido a esto:

```ts
import { Module } from '@nestjs/common';

@Module({})
export class PrismaModule {}
```

Ese archivo todavía está vacío. En los siguientes pasos vamos a crear `PrismaService` y luego modificaremos `prisma.module.ts` para registrar y exportar ese servicio.

Crea `src/prisma/prisma.service.ts`:

Nota de capa: `PrismaService` es un service compartido. No contiene reglas de negocio de usuarios o autenticación; su responsabilidad es abrir y cerrar la conexión con PostgreSQL y entregar Prisma Client a las demás capas.

```ts
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PrismaPg } from '@prisma/adapter-pg';
import { PrismaClient } from '../generated/prisma/client';

@Injectable()
export class PrismaService
  extends PrismaClient
  implements OnModuleInit, OnModuleDestroy
{
  constructor(config: ConfigService) {
    super({
      // Adapter oficial para conectar Prisma con PostgreSQL.
      adapter: new PrismaPg({
        // Puedes cambiar DATABASE_URL en .env sin tocar este archivo.
        connectionString: config.getOrThrow<string>('DATABASE_URL'),
      }),

      // En desarrollo mostramos queries para aprender y depurar.
      // En producción evitamos tanto ruido y dejamos advertencias/errores.
      log:
        config.get<string>('NODE_ENV') === 'development'
          ? ['query', 'warn', 'error']
          : ['warn', 'error'],
    });
  }

  // NestJS llama este método cuando el módulo se inicializa.
  async onModuleInit() {
    await this.$connect();
  }

  // NestJS llama este método al apagar la aplicación.
  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

Edita `src/prisma/prisma.module.ts`:

Nota de capa: `PrismaModule` es el module que agrupa y exporta `PrismaService`. Cuando otro módulo importa `PrismaModule`, puede inyectar `PrismaService` sin crear una conexión nueva manualmente.

```ts
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  // PrismaService queda disponible dentro de este módulo.
  providers: [PrismaService],

  // Exportarlo permite inyectarlo desde otros módulos, como UsersModule o AuthModule.
  exports: [PrismaService],
})
export class PrismaModule {}
```

## Paso 11: crear seed inicial

Crea `prisma/seed.ts`:

```ts
import 'dotenv/config';
import { PrismaPg } from '@prisma/adapter-pg';
import * as bcrypt from 'bcrypt';
import { PrismaClient } from '../src/generated/prisma/client';

// El seed también necesita conectarse a PostgreSQL usando la misma DATABASE_URL.
const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const prisma = new PrismaClient({ adapter });

async function main() {
  // Usuario inicial para entrar al sistema. Puedes cambiar correo, nombre y password.
  const passwordHash = await bcrypt.hash('Admin123456!', 12);

  // upsert evita duplicar el admin si ejecutas el seed varias veces.
  await prisma.user.upsert({
    where: { email: 'admin@example.com' },
    update: {},
    create: {
      email: 'admin@example.com',
      name: 'Administrador',
      passwordHash,
      role: 'ADMIN',
    },
  });
}

main()
  .then(async () => {
    // Cierra la conexión cuando el seed termina correctamente.
    await prisma.$disconnect();
  })
  .catch(async (error) => {
    console.error(error);
    // También cerramos la conexión si ocurre un error.
    await prisma.$disconnect();
    process.exit(1);
  });
```

Ejecuta:

```bash
npx prisma db seed
```

Abre Prisma Studio:

```bash
npx prisma studio
```

## Paso 12: crear CRUD de usuarios

```bash
nest generate module users
nest generate controller users --no-spec
nest generate service users --no-spec
```

Estos tres comandos crean la estructura inicial del módulo de usuarios.

Importante: estos comandos no crean tablas en PostgreSQL. La tabla `User` ya fue definida en `prisma/schema.prisma` y creada en la base de datos cuando ejecutamos la migración. Aquí estamos creando la capa de NestJS que expondrá endpoints y usará esa tabla.

### Comando: `nest generate module users`

```bash
nest generate module users
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea un módulo NestJS llamado `UsersModule` |
| Qué genera | Una carpeta `src/users` y un archivo de módulo |
| Qué archivos crea | `src/users/users.module.ts` |
| Por qué existe | Un módulo agrupa todo lo relacionado con usuarios: controller, service, repository y DTOs |
| Cuándo usarlo | Cuando empiezas una nueva funcionalidad o dominio de la API |
| Error común | Pensar que el módulo ya tiene lógica; al inicio solo es una clase vacía con `@Module()` |

El archivo generado se parece a esto:

```ts
import { Module } from '@nestjs/common';

@Module({})
export class UsersModule {}
```

Dependiendo de la versión del CLI, NestJS puede actualizar automáticamente `src/app.module.ts` para importar `UsersModule`. Si lo hace, está bien. Más adelante revisaremos cómo debe quedar `AppModule` con `UsersModule` registrado.

### Comando: `nest generate controller users --no-spec`

```bash
nest generate controller users --no-spec
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea el controller HTTP de usuarios |
| Qué genera | Una clase `UsersController` decorada con `@Controller('users')` |
| Qué archivos crea | `src/users/users.controller.ts` |
| Por qué existe | El controller recibirá peticiones como `GET /users`, `POST /users` y `PATCH /users/:id` |
| Cuándo usarlo | Cuando necesitas exponer endpoints HTTP para un módulo |
| Error común | Poner consultas de base de datos directamente en el controller; eso lo haremos en repository/service |

El flag `--no-spec` evita que NestJS cree un archivo de prueba como `users.controller.spec.ts`. Para una clase inicial puede ayudar a mantener menos archivos. En un proyecto real con pruebas, puedes quitar `--no-spec`.

El archivo generado se parece a esto:

```ts
import { Controller } from '@nestjs/common';

@Controller('users')
export class UsersController {}
```

### Comando: `nest generate service users --no-spec`

```bash
nest generate service users --no-spec
```

| Punto | Explicación |
| --- | --- |
| Para qué sirve | Crea el service de usuarios |
| Qué genera | Una clase `UsersService` decorada con `@Injectable()` |
| Qué archivos crea | `src/users/users.service.ts` |
| Por qué existe | El service contendrá la lógica de aplicación: crear, listar, buscar, actualizar y desactivar usuarios |
| Cuándo usarlo | Cuando el controller necesita delegar operaciones a una capa de lógica |
| Error común | Dejar toda la lógica en el controller y no usar el service |

El archivo generado se parece a esto:

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {}
```

Después de ejecutar los tres comandos, la carpeta `src/users` tendrá una base similar a esta:

```text
src/users/
  users.controller.ts
  users.module.ts
  users.service.ts
```

Ahora agregaremos manualmente los DTOs y el repository.

Importante: Nest CLI sí generó `users.module.ts`, `users.controller.ts` y `users.service.ts`, pero no generó `users.repository.ts`. Ese archivo lo crearemos nosotros porque es una capa que decidimos usar para separar las consultas a base de datos.

Al final queremos llegar a esta estructura:

```text
src/users/
  dto/
    create-user.dto.ts
    update-user.dto.ts
  users.repository.ts
```

Crea la carpeta de DTOs:

```bash
mkdir src/users/dto
```

Crea los archivos manuales en PowerShell:

```bash
New-Item -ItemType File -Path src/users/dto/create-user.dto.ts
New-Item -ItemType File -Path src/users/dto/update-user.dto.ts
New-Item -ItemType File -Path src/users/users.repository.ts
```

Si estás usando macOS, Linux o Git Bash, puedes usar:

```bash
touch src/users/dto/create-user.dto.ts
touch src/users/dto/update-user.dto.ts
touch src/users/users.repository.ts
```

Luego copiaremos el contenido correspondiente en cada archivo.

Nota importante sobre los decoradores de DTOs: los decoradores como `@IsEmail()`, `@IsString()` o `@MinLength()` vienen de `class-validator`. Esas validaciones se ejecutan porque antes activamos `ValidationPipe` globalmente en `src/main.ts`.

### `src/users/dto/create-user.dto.ts`

Nota de capa: la capa `dto` sirve para definir y validar los datos que llegan desde el frontend, Postman o cualquier cliente HTTP. Aquí decidimos qué campos acepta la API antes de que el controller y el service trabajen con esos datos.

```ts
import { IsEmail, IsIn, IsOptional, IsString, MinLength } from 'class-validator';

// Lista de roles permitidos desde la API.
// Puedes agregar más roles aquí, pero también debes agregarlos en el enum Role de Prisma.
export const USER_ROLES = ['ADMIN', 'USER', 'SUPERVISOR'] as const;
export type UserRoleDto = (typeof USER_ROLES)[number];

// DTO usado para crear usuarios desde el endpoint POST /users.
export class CreateUserDto {
  // class-validator revisa que el valor tenga formato de correo.
  @IsEmail()
  email!: string;

  // Nombre obligatorio con mínimo de caracteres.
  @IsString()
  @MinLength(2)
  name!: string;

  // Password plano recibido desde el cliente.
  // Más adelante el service lo convertirá en passwordHash.
  @IsString()
  @MinLength(8)
  password!: string;

  // El rol es opcional. Si no se envía, Prisma usará USER por defecto.
  @IsOptional()
  @IsIn(USER_ROLES)
  role?: UserRoleDto;
}
```

Lectura de los decoradores usados:

| Decorador | Qué significa | En este DTO |
| --- | --- | --- |
| `@IsEmail()` | El valor debe tener formato de correo electrónico | Valida `email` |
| `@IsString()` | El valor debe ser texto | Valida `name` y `password` |
| `@MinLength(2)` | El texto debe tener mínimo 2 caracteres | Evita nombres demasiado cortos |
| `@MinLength(8)` | El texto debe tener mínimo 8 caracteres | Exige un password mínimo |
| `@IsOptional()` | El campo puede omitirse | Permite crear usuario sin enviar `role` |
| `@IsIn(USER_ROLES)` | El valor debe estar dentro de una lista permitida | Evita roles inválidos como `ROOT` o `CLIENTE` |

Qué podrías modificar aquí:

- Agregar más campos obligatorios, por ejemplo `phone` o `documentNumber`.
- Cambiar el mínimo del password, por ejemplo `@MinLength(10)`.
- Quitar `role` si no quieres que el endpoint permita elegir rol al crear usuarios.
- Agregar validaciones más específicas, como `@IsUUID()`, `@IsDateString()` o `@Matches()`.

### `src/users/dto/update-user.dto.ts`

Nota de capa: este también es un `dto`, pero para actualización. Como se usa con `PATCH`, sus campos son opcionales: el cliente puede enviar solo lo que quiere modificar.

```ts
import { IsBoolean, IsEmail, IsIn, IsOptional, IsString, MinLength } from 'class-validator';
import { USER_ROLES } from './create-user.dto';
import type { UserRoleDto } from './create-user.dto';

// DTO usado para actualizar usuarios.
// Todos los campos son opcionales porque en PATCH se permite enviar solo lo que cambia.
export class UpdateUserDto {
  @IsOptional()
  @IsEmail()
  email?: string;

  @IsOptional()
  @IsString()
  @MinLength(2)
  name?: string;

  @IsOptional()
  @IsString()
  @MinLength(8)
  password?: string;

  @IsOptional()
  @IsIn(USER_ROLES)
  role?: UserRoleDto;

  @IsOptional()
  @IsBoolean()
  isActive?: boolean;
}
```

Lectura de los decoradores usados:

| Decorador | Qué significa | En este DTO |
| --- | --- | --- |
| `@IsOptional()` | El campo puede no venir en el body | Permite actualizar solo `name`, solo `role`, solo `isActive`, etc. |
| `@IsEmail()` | Si llega `email`, debe ser correo válido | Evita actualizar a un correo con formato incorrecto |
| `@IsString()` | Si llega el campo, debe ser texto | Valida `name` y `password` |
| `@MinLength(2)` | Si llega `name`, debe tener mínimo 2 caracteres | Evita nombres vacíos o demasiado cortos |
| `@MinLength(8)` | Si llega `password`, debe tener mínimo 8 caracteres | Mantiene una regla mínima de seguridad |
| `@IsIn(USER_ROLES)` | Si llega `role`, debe estar en la lista permitida | Evita roles inventados |
| `@IsBoolean()` | Si llega `isActive`, debe ser `true` o `false` | Permite activar o desactivar usuarios desde PATCH |

Punto clave: `@IsOptional()` no significa "acepta cualquier cosa". Significa "si el campo no viene, no lo valides; pero si viene, valida los decoradores que siguen".

Qué podrías modificar aquí:

- Quitar `password` si no quieres permitir cambio de contraseña desde este CRUD.
- Quitar `role` si solo un módulo administrativo debería cambiar roles.
- Quitar `isActive` si la activación/desactivación debe manejarse solo con endpoints específicos.

### `src/users/users.repository.ts`

Nota de capa: la capa `repository` concentra las consultas a la base de datos. Si mañana cambia una consulta de Prisma, normalmente se cambia aquí y no en el controller.

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

// Campos públicos que se devolverán al cliente.
// Importante: passwordHash no aparece aquí, así evitamos exponerlo por accidente.
const publicUserSelect = {
  id: true,
  email: true,
  name: true,
  role: true,
  isActive: true,
  createdAt: true,
  updatedAt: true,
};

@Injectable()
export class UsersRepository {
  // El repository habla directamente con Prisma.
  // Si mañana cambias detalles de consulta, normalmente los cambias aquí.
  constructor(private readonly prisma: PrismaService) {}

  // Lista usuarios ordenados del más reciente al más antiguo.
  findMany() {
    return this.prisma.user.findMany({
      select: publicUserSelect,
      orderBy: { createdAt: 'desc' },
    });
  }

  // Busca por id y devuelve solo campos públicos.
  findById(id: string) {
    return this.prisma.user.findUnique({
      where: { id },
      select: publicUserSelect,
    });
  }

  // Este método sí trae passwordHash porque autenticación necesita comparar passwords.
  // No lo uses para responder directamente al cliente.
  findByEmailWithPassword(email: string) {
    return this.prisma.user.findUnique({
      where: { email },
    });
  }

  // Crea el usuario en base de datos.
  // Recibe passwordHash, no password plano.
  create(data: {
    email: string;
    name: string;
    passwordHash: string;
    role?: 'ADMIN' | 'USER' | 'SUPERVISOR';
  }) {
    return this.prisma.user.create({
      data,
      select: publicUserSelect,
    });
  }

  // Actualiza solo los campos recibidos.
  // Partial permite enviar un objeto con una parte de los campos.
  update(
    id: string,
    data: Partial<{
      email: string;
      name: string;
      passwordHash: string;
      role: 'ADMIN' | 'USER' | 'SUPERVISOR';
      isActive: boolean;
    }>,
  ) {
    return this.prisma.user.update({
      where: { id },
      data,
      select: publicUserSelect,
    });
  }

  // En este tutorial no borramos físicamente el usuario.
  // Lo marcamos como inactivo para conservar historial.
  deactivate(id: string) {
    return this.prisma.user.update({
      where: { id },
      data: { isActive: false },
      select: publicUserSelect,
    });
  }
}
```

### `src/users/users.service.ts`

Nota de capa: la capa `service` contiene reglas de negocio. Aquí decidimos cosas como "no permitir correos duplicados", "hashear el password" o "desactivar en vez de borrar".

```ts
import { ConflictException, Injectable, NotFoundException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as bcrypt from 'bcrypt';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersRepository } from './users.repository';

@Injectable()
export class UsersService {
  constructor(
    // El service usa el repository para acceder a la base de datos.
    private readonly usersRepository: UsersRepository,

    // ConfigService permite leer variables como BCRYPT_SALT_ROUNDS.
    private readonly config: ConfigService,
  ) {}

  // Caso de uso: listar usuarios.
  findMany() {
    return this.usersRepository.findMany();
  }

  // Caso de uso: buscar un usuario y lanzar error si no existe.
  async findOne(id: string) {
    const user = await this.usersRepository.findById(id);

    if (!user) {
      throw new NotFoundException('Usuario no encontrado');
    }

    return user;
  }

  // Método usado por autenticación.
  // Devuelve passwordHash porque login necesita compararlo con bcrypt.
  findByEmailWithPassword(email: string) {
    return this.usersRepository.findByEmailWithPassword(email);
  }

  // Caso de uso: crear usuario.
  // Aquí validamos reglas de negocio, como no repetir correos.
  async create(dto: CreateUserDto) {
    const existingUser = await this.usersRepository.findByEmailWithPassword(dto.email);

    if (existingUser) {
      throw new ConflictException('El correo ya está registrado');
    }

    const passwordHash = await this.hashPassword(dto.password);

    // Guardamos passwordHash, nunca dto.password.
    return this.usersRepository.create({
      email: dto.email,
      name: dto.name,
      passwordHash,
      role: dto.role,
    });
  }

  // Caso de uso: actualizar usuario.
  // Si viene password, lo convertimos a hash antes de guardar.
  async update(id: string, dto: UpdateUserDto) {
    await this.findOne(id);

    const passwordHash = dto.password ? await this.hashPassword(dto.password) : undefined;

    return this.usersRepository.update(id, {
      email: dto.email,
      name: dto.name,
      passwordHash,
      role: dto.role,
      isActive: dto.isActive,
    });
  }

  // Caso de uso: "eliminar" usuario.
  // Realmente lo desactivamos para no perder información histórica.
  async remove(id: string) {
    await this.findOne(id);
    return this.usersRepository.deactivate(id);
  }

  // Helper privado: solo este service necesita saber cómo hashear passwords.
  private hashPassword(password: string) {
    const saltRounds = this.config.getOrThrow<number>('BCRYPT_SALT_ROUNDS');
    return bcrypt.hash(password, saltRounds);
  }
}
```

### `src/users/users.controller.ts`

Nota de capa: la capa `controller` recibe peticiones HTTP y las conecta con el service. Aquí viven rutas como `GET`, `POST`, `PATCH` y `DELETE`, pero no debería vivir la lógica pesada del negocio.

```ts
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

// Todas las rutas de este controller comienzan con /users.
// Como en main.ts agregamos api/v1, la ruta final será /api/v1/users.
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  // POST /api/v1/users
  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  // GET /api/v1/users
  @Get()
  findMany() {
    return this.usersService.findMany();
  }

  // GET /api/v1/users/:id
  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.usersService.findOne(id);
  }

  // PATCH /api/v1/users/:id
  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateUserDto) {
    return this.usersService.update(id, dto);
  }

  // DELETE /api/v1/users/:id
  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.usersService.remove(id);
  }
}
```

### `src/users/users.module.ts`

Nota de capa: la capa `module` agrupa las piezas relacionadas. En este caso `UsersModule` reúne controller, service, repository y la conexión con `PrismaModule`.

```ts
import { Module } from '@nestjs/common';
import { PrismaModule } from '../prisma/prisma.module';
import { UsersController } from './users.controller';
import { UsersRepository } from './users.repository';
import { UsersService } from './users.service';

@Module({
  // Importamos PrismaModule porque UsersRepository necesita PrismaService.
  imports: [PrismaModule],

  // Controllers exponen endpoints HTTP.
  controllers: [UsersController],

  // Providers son clases que NestJS puede inyectar en otras clases.
  providers: [UsersService, UsersRepository],

  // Exportamos UsersService para que AuthModule pueda usarlo en registro y login.
  exports: [UsersService],
})
export class UsersModule {}
```

Registra `UsersModule` en `src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { envValidationSchema } from './config/env.validation';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      cache: true,
      validationSchema: envValidationSchema,
    }),
    // Registramos el módulo de usuarios dentro de la aplicación principal.
    UsersModule,
  ],
})
export class AppModule {}
```

## Paso 12.1: probar CRUD de usuarios antes de autenticación

Antes de crear la autenticación, hagamos una pausa práctica.

En este punto ya tenemos:

- Base de datos conectada.
- Migraciones ejecutadas.
- Prisma Client generado.
- `PrismaService` funcionando.
- CRUD de usuarios creado.
- `UsersModule` registrado en `AppModule`.
- Validaciones globales activas con `ValidationPipe`.

Todavía no hemos creado el guard global de JWT. Eso significa que por ahora podemos probar los endpoints de usuarios desde Postman sin enviar token.

Esto es útil para comprobar que el flujo completo funciona:

```text
Postman -> Controller -> Service -> Repository -> Prisma -> PostgreSQL
```

Más adelante, cuando agreguemos autenticación, estas mismas rutas quedarán protegidas.

Nota importante: en este paso las rutas de usuarios todavía son públicas. La protección no se agregará dentro de `UsersController`; se activará después, cuando registremos un guard global en `AuthModule`.

### Levantar el proyecto

Ejecuta:

```bash
npm run start:dev
```

Si todo está bien, NestJS levantará la API en:

```text
http://localhost:3000
```

Como en `main.ts` configuramos:

```ts
app.setGlobalPrefix('api/v1');
```

Entonces todos los endpoints empiezan con:

```text
http://localhost:3000/api/v1
```

### Probar listar usuarios

En Postman crea una petición:

```http
GET http://localhost:3000/api/v1/users
```

No necesitas body.

Si ejecutaste el seed, deberías ver al menos el usuario administrador:

```json
[
  {
    "id": "uuid-del-usuario",
    "email": "admin@example.com",
    "name": "Administrador",
    "role": "ADMIN",
    "isActive": true,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z"
  }
]
```

Observa algo importante: la respuesta no incluye `passwordHash`. Eso pasa porque en `UsersRepository` usamos `publicUserSelect`.

### Probar crear usuario

En Postman crea una petición:

```http
POST http://localhost:3000/api/v1/users
```

En la pestaña `Body`, selecciona `raw` y `JSON`.

Envía:

```json
{
  "email": "ana@example.com",
  "name": "Ana",
  "password": "Secret123",
  "role": "USER"
}
```

Resultado esperado:

```json
{
  "id": "uuid-del-usuario",
  "email": "ana@example.com",
  "name": "Ana",
  "role": "USER",
  "isActive": true,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

Copia el valor de `id`, porque lo usaremos en las siguientes pruebas.

### Probar buscar usuario por id

Reemplaza `ID_DEL_USUARIO` por el `id` real que copiaste.

```http
GET http://localhost:3000/api/v1/users/ID_DEL_USUARIO
```

Resultado esperado:

```json
{
  "id": "ID_DEL_USUARIO",
  "email": "ana@example.com",
  "name": "Ana",
  "role": "USER",
  "isActive": true,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

### Probar actualizar usuario

```http
PATCH http://localhost:3000/api/v1/users/ID_DEL_USUARIO
```

Body:

```json
{
  "name": "Ana María",
  "role": "SUPERVISOR"
}
```

Resultado esperado:

```json
{
  "id": "ID_DEL_USUARIO",
  "email": "ana@example.com",
  "name": "Ana María",
  "role": "SUPERVISOR",
  "isActive": true,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

Como usamos `UpdateUserDto`, puedes enviar solo los campos que quieres modificar.

### Probar desactivar usuario

```http
DELETE http://localhost:3000/api/v1/users/ID_DEL_USUARIO
```

Resultado esperado:

```json
{
  "id": "ID_DEL_USUARIO",
  "email": "ana@example.com",
  "name": "Ana María",
  "role": "SUPERVISOR",
  "isActive": false,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

En este tutorial `DELETE` no borra físicamente el registro. Lo marca como inactivo con `isActive: false`.

### Probar validación de campos extra

Ahora intenta crear un usuario enviando un campo que el DTO no permite:

```http
POST http://localhost:3000/api/v1/users
```

Body:

```json
{
  "email": "carlos@example.com",
  "name": "Carlos",
  "password": "Secret123",
  "role": "USER",
  "isAdmin": true
}
```

Resultado esperado:

```json
{
  "message": [
    "property isAdmin should not exist"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

Esto ocurre por esta configuración en `main.ts`:

```ts
new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
  transform: true,
})
```

### Probar correo duplicado

Intenta crear otra vez el mismo usuario:

```json
{
  "email": "ana@example.com",
  "name": "Ana Repetida",
  "password": "Secret123",
  "role": "USER"
}
```

Resultado esperado:

```json
{
  "message": "El correo ya está registrado",
  "error": "Conflict",
  "statusCode": 409
}
```

Esto ocurre porque `UsersService.create()` revisa primero si ya existe un usuario con ese correo.

### Qué comprobamos con esta pausa

Con estas pruebas ya vimos funcionando:

- Rutas HTTP en el controller.
- Validación de DTOs.
- Reglas de negocio en el service.
- Consultas desde repository.
- Conexión real a PostgreSQL usando Prisma.
- Inserción, consulta, actualización y desactivación de usuarios.

Ahora sí tiene más sentido agregar autenticación, porque ya sabemos que el CRUD funciona sin mezclarlo todavía con tokens.

## Paso 13: crear autenticación

Primero vamos a pedirle a Nest CLI que genere la base del módulo de autenticación:

```bash
nest generate module auth
nest generate controller auth --no-spec
nest generate service auth --no-spec
```

Estos tres comandos generan:

```text
src/auth/
  auth.controller.ts
  auth.module.ts
  auth.service.ts
```

Importante: Nest CLI solo genera el módulo, controller y service. Los DTOs, guards, strategies, decorators, types y repository los vamos a crear manualmente.

Crea las carpetas manuales:

```bash
mkdir src/auth/dto
mkdir src/auth/guards
mkdir src/auth/strategies
mkdir src/auth/decorators
mkdir src/auth/types
mkdir src/common
mkdir src/common/decorators
```

Ahora crea los archivos manuales.

En PowerShell:

```bash
New-Item -ItemType File -Force -Path src/auth/types/authenticated-user.type.ts
New-Item -ItemType File -Force -Path src/auth/dto/register.dto.ts
New-Item -ItemType File -Force -Path src/auth/dto/login.dto.ts
New-Item -ItemType File -Force -Path src/auth/dto/refresh-token.dto.ts
New-Item -ItemType File -Force -Path src/common/decorators/public.decorator.ts
New-Item -ItemType File -Force -Path src/auth/decorators/current-user.decorator.ts
New-Item -ItemType File -Force -Path src/auth/auth.repository.ts
New-Item -ItemType File -Force -Path src/auth/strategies/local.strategy.ts
New-Item -ItemType File -Force -Path src/auth/guards/local-auth.guard.ts
New-Item -ItemType File -Force -Path src/auth/strategies/jwt.strategy.ts
New-Item -ItemType File -Force -Path src/auth/guards/jwt-auth.guard.ts
```

Si estás usando macOS, Linux o Git Bash:

```bash
touch src/auth/types/authenticated-user.type.ts
touch src/auth/dto/register.dto.ts
touch src/auth/dto/login.dto.ts
touch src/auth/dto/refresh-token.dto.ts
touch src/common/decorators/public.decorator.ts
touch src/auth/decorators/current-user.decorator.ts
touch src/auth/auth.repository.ts
touch src/auth/strategies/local.strategy.ts
touch src/auth/guards/local-auth.guard.ts
touch src/auth/strategies/jwt.strategy.ts
touch src/auth/guards/jwt-auth.guard.ts
```

Al final de este paso vamos a trabajar con esta estructura:

```text
src/auth/
  auth.controller.ts
  auth.module.ts
  auth.repository.ts
  auth.service.ts
  decorators/
    current-user.decorator.ts
  dto/
    login.dto.ts
    refresh-token.dto.ts
    register.dto.ts
  guards/
    jwt-auth.guard.ts
    local-auth.guard.ts
  strategies/
    jwt.strategy.ts
    local.strategy.ts
  types/
    authenticated-user.type.ts

src/common/
  decorators/
    public.decorator.ts
```

Luego copiaremos el contenido correspondiente en cada archivo.

### Mapa del módulo de autenticación

Antes de copiar código, mira qué papel cumple cada archivo.

| Archivo | Tipo de pieza | Para qué sirve |
| --- | --- | --- |
| `authenticated-user.type.ts` | Type | Define la forma mínima del usuario autenticado |
| `register.dto.ts` | DTO | Define y valida los datos para registrar usuario |
| `login.dto.ts` | DTO | Define y valida los datos para iniciar sesión |
| `refresh-token.dto.ts` | DTO | Define y valida el refresh token recibido |
| `public.decorator.ts` | Decorator | Marca endpoints que no necesitan JWT |
| `current-user.decorator.ts` | Decorator | Permite leer el usuario autenticado desde `request.user` |
| `auth.repository.ts` | Repository | Consulta y actualiza refresh tokens en base de datos |
| `local.strategy.ts` | Passport strategy | Valida email y password durante login |
| `local-auth.guard.ts` | Guard | Ejecuta `LocalStrategy` en `POST /auth/login` |
| `jwt.strategy.ts` | Passport strategy | Valida el access token enviado como Bearer token |
| `jwt-auth.guard.ts` | Guard | Protege rutas privadas usando `JwtStrategy` |
| `auth.service.ts` | Service | Contiene la lógica de registro, login, refresh y logout |
| `auth.controller.ts` | Controller | Expone los endpoints HTTP de autenticación |
| `auth.module.ts` | Module | Registra services, strategies, guards y controller de auth |

Flujo mental:

```text
Registro -> AuthController -> AuthService -> UsersService -> Tokens
Login -> LocalAuthGuard -> LocalStrategy -> AuthService.validateUser() -> Tokens
Ruta privada -> JwtAuthGuard -> JwtStrategy -> request.user
Refresh -> AuthService.refresh() -> AuthRepository -> Tokens nuevos
Logout -> AuthService.logout() -> AuthRepository revoca tokens
```

Orden recomendado para copiar y entender:

| Orden | Archivo | Por qué primero |
| --- | --- | --- |
| 1 | Types y DTOs | Definen la forma de los datos |
| 2 | Decorators | Permiten marcar rutas públicas y leer usuario actual |
| 3 | Repository | Prepara acceso a refresh tokens |
| 4 | Strategies | Definen cómo autenticar con password o JWT |
| 5 | Guards | Aplican las strategies en endpoints |
| 6 | Service | Une usuarios, tokens, bcrypt y refresh tokens |
| 7 | Controller | Expone rutas HTTP |
| 8 | Module | Registra todo en NestJS |
| 9 | AppModule | Conecta `AuthModule` con la aplicación |

### `src/auth/types/authenticated-user.type.ts`

Nota de capa: un `type` no crea comportamiento en la aplicación. Sirve para que TypeScript entienda la forma de un dato y nos ayude a evitar errores mientras programamos.

Este archivo no ejecuta lógica. Solo define un tipo TypeScript.

Lo usamos para que varias piezas hablen del "usuario autenticado" con la misma forma: `id`, `email` y `role`.

No incluimos `passwordHash` porque ese dato nunca debe circular como usuario autenticado.

```ts
// Forma mínima del usuario autenticado que guardaremos en request.user.
// No incluimos passwordHash ni datos sensibles.
export type AuthenticatedUser = {
  id: string;
  email: string;
  role: 'ADMIN' | 'USER' | 'SUPERVISOR';
};
```

### `src/auth/dto/register.dto.ts`

Nota de capa: la capa `dto` verifica campos y datos enviados desde el frontend, Postman o cualquier cliente. Si el body no cumple estas reglas, NestJS responde `400 Bad Request` antes de llegar al service.

Este DTO define qué datos acepta el endpoint de registro.

El cliente enviará `email`, `name` y `password`. NestJS valida esos datos antes de llamar al service.

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

// DTO para POST /auth/register.
// Si quieres pedir más datos al registrarse, agrégalos aquí y en AuthService.register().
export class RegisterDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(2)
  name!: string;

  @IsString()
  @MinLength(8)
  password!: string;
}
```

Lectura de los decoradores usados:

| Decorador | Qué significa | En este DTO |
| --- | --- | --- |
| `@IsEmail()` | El valor debe tener formato de correo electrónico | Valida el correo con el que se registrará el usuario |
| `@IsString()` | El valor debe ser texto | Valida `name` y `password` |
| `@MinLength(2)` | El texto debe tener mínimo 2 caracteres | Evita nombres demasiado cortos |
| `@MinLength(8)` | El texto debe tener mínimo 8 caracteres | Exige una longitud mínima para el password |

Este DTO no incluye `role` a propósito. En un registro público normalmente no queremos que cualquier persona pueda registrarse como `ADMIN`.

Qué podrías modificar aquí:

- Agregar `phone`, `lastName` o `documentNumber`.
- Agregar `@Matches()` para exigir una regla más fuerte de password.
- Agregar `@IsOptional()` en campos que no sean obligatorios.

### `src/auth/dto/login.dto.ts`

Nota de capa: este `dto` representa el body del login. Aunque el frontend también valide, el backend siempre debe validar otra vez porque cualquier cliente puede llamar la API.

Este DTO define qué datos acepta el endpoint de login.

Aquí solo pedimos credenciales. No pedimos `name` porque iniciar sesión no crea ni edita el usuario.

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

// DTO para POST /auth/login.
// LocalStrategy usará estos campos para validar credenciales.
export class LoginDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(8)
  password!: string;
}
```

Lectura de los decoradores usados:

| Decorador | Qué significa | En este DTO |
| --- | --- | --- |
| `@IsEmail()` | El valor debe tener formato de correo electrónico | Valida el `email` usado para iniciar sesión |
| `@IsString()` | El valor debe ser texto | Valida que `password` llegue como texto |
| `@MinLength(8)` | El texto debe tener mínimo 8 caracteres | Evita procesar passwords demasiado cortos |

Este DTO solo pide credenciales. No necesita `name`, `role` ni `isActive` porque login no crea ni actualiza usuarios; solo valida acceso.

Qué podrías modificar aquí:

- Cambiar `email` por `username` si tu sistema inicia sesión con nombre de usuario.
- Agregar un campo como `tenantId` si tu aplicación maneja varias empresas o sedes.

### `src/auth/dto/refresh-token.dto.ts`

Nota de capa: este `dto` valida la entrada mínima para renovar sesión. La validación fuerte del token ocurre después en el service.

Este DTO define el body de `/auth/refresh`.

El cliente enviará un `refreshToken`, y después `AuthService.refresh()` verificará firma, expiración, revocación y hash.

```ts
import { IsString } from 'class-validator';

// DTO para pedir nuevos tokens usando un refresh token vigente.
export class RefreshTokenDto {
  @IsString()
  refreshToken!: string;
}
```

Lectura de los decoradores usados:

| Decorador | Qué significa | En este DTO |
| --- | --- | --- |
| `@IsString()` | El valor debe ser texto | Valida que `refreshToken` llegue como string |

Este DTO es pequeño porque el endpoint `/auth/refresh` solo necesita recibir el refresh token. La validación fuerte no está en el DTO, sino en `AuthService.refresh()`, donde se verifica firma, expiración, revocación y hash del token.

Qué podrías modificar aquí:

- Agregar `@MinLength(10)` si quieres rechazar tokens demasiado cortos antes de llegar al service.
- Agregar más campos solo si tu estrategia de refresh lo necesita.

### `src/common/decorators/public.decorator.ts`

Nota de capa: un `decorator` agrega metadata o información extra a clases, métodos o parámetros. Aquí lo usamos para marcar rutas públicas.

Este decorador sirve para marcar rutas públicas.

Como más adelante haremos que `JwtAuthGuard` sea global, todas las rutas quedarán protegidas por defecto. Entonces necesitamos una forma de decir: "esta ruta sí puede entrar sin token".

`SetMetadata` es una función de NestJS que permite guardar una marca interna en una clase o método. Esa marca no se ve en la URL ni en el JSON; queda guardada como metadata para que otra pieza de NestJS pueda leerla después.

En este caso guardamos:

```text
isPublic = true
```

Luego `JwtAuthGuard` leerá esa marca con `Reflector`. Si la encuentra, deja pasar la ruta sin token.

Ejemplos de rutas públicas:

- `POST /auth/register`.
- `POST /auth/login`.
- `POST /auth/refresh`.

```ts
// SetMetadata permite guardar información interna en controllers o métodos.
// Esa información después puede ser leída por guards, interceptors u otras piezas de NestJS.
import { SetMetadata } from '@nestjs/common';

// Llave interna que usará JwtAuthGuard para buscar la metadata.
// La dejamos en constante para no escribir el string 'isPublic' en varios archivos.
export const IS_PUBLIC_KEY = 'isPublic';

// Decorador para marcar endpoints que no requieren access token.
// Ejemplo: @Public() en login, register y refresh.
// Internamente esto significa: guarda isPublic = true en este método o controller.
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

### `src/auth/decorators/current-user.decorator.ts`

Nota de capa: este `decorator` ayuda a leer datos de la petición sin repetir código. Convierte una lectura repetitiva de `request.user` en algo más limpio: `@CurrentUser()`.

Este decorador evita repetir código en los controllers.

Cuando `JwtStrategy` valida un token, Passport guarda el usuario en `request.user`. Con `@CurrentUser()` podemos leer ese usuario directamente en el método del controller.

Sin este decorador tendríamos que acceder manualmente al request cada vez.

```ts
// createParamDecorator permite crear un decorador para parámetros de métodos.
// Ejemplo de uso: me(@CurrentUser() user: AuthenticatedUser)
// ExecutionContext permite acceder al contexto de ejecución de NestJS.
// En una API HTTP, desde ese contexto podemos llegar al request.
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import type { AuthenticatedUser } from '../types/authenticated-user.type';

// Decorador para leer request.user sin repetir código en cada controller.
// request.user lo llena Passport después de validar el JWT.
export const CurrentUser = createParamDecorator(
  // _data queda disponible si algún día usamos @CurrentUser('email').
  // En este tutorial no lo usamos, por eso lo dejamos como unknown.
  (_data: unknown, context: ExecutionContext): AuthenticatedUser => {
    // Cambiamos del contexto general de NestJS al contexto HTTP.
    // Desde ahí obtenemos el request real de Express.
    const request = context.switchToHttp().getRequest();

    // Passport guarda aquí el usuario autenticado.
    // Ese usuario viene desde JwtStrategy.validate().
    return request.user;
  },
);
```

### `src/auth/auth.repository.ts`

Nota de capa: la capa `repository` se comunica con la base de datos. En auth la usamos para guardar, buscar y revocar refresh tokens usando Prisma.

Este repository se encarga de las consultas relacionadas con refresh tokens.

Lo separamos del service para que `AuthService` se concentre en reglas de autenticación y no en detalles de Prisma.

Aquí guardamos refresh tokens, buscamos tokens y los revocamos.

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class AuthRepository {
  // Repository dedicado a operaciones de refresh tokens.
  constructor(private readonly prisma: PrismaService) {}

  // Guarda el hash del refresh token, no el token original.
  createRefreshToken(data: {
    id: string;
    userId: string;
    tokenHash: string;
    expiresAt: Date;
  }) {
    return this.prisma.refreshToken.create({ data });
  }

  // Busca un refresh token por id e incluye su usuario para poder emitir nuevos tokens.
  findRefreshTokenById(id: string) {
    return this.prisma.refreshToken.findUnique({
      where: { id },
      include: { user: true },
    });
  }

  // Revoca un token específico. Esto se usa durante refresh para rotar el token.
  revokeRefreshToken(id: string) {
    return this.prisma.refreshToken.update({
      where: { id },
      data: { revokedAt: new Date() },
    });
  }

  // Revoca todos los tokens activos de un usuario.
  // Útil para logout o para cerrar sesiones abiertas.
  revokeActiveTokensByUser(userId: string) {
    return this.prisma.refreshToken.updateMany({
      where: {
        userId,
        revokedAt: null,
        expiresAt: { gt: new Date() },
      },
      data: { revokedAt: new Date() },
    });
  }
}
```

### `src/auth/strategies/local.strategy.ts`

Nota de capa: una `strategy` define una forma concreta de autenticar. `LocalStrategy` autentica con email y password.

Esta strategy se usa solo en login.

Su trabajo es recibir `email` y `password`, llamar a `AuthService.validateUser()` y decidir si esas credenciales son válidas.

Si son válidas, Passport coloca el usuario en `request.user`. Si no son válidas, responde `401 Unauthorized`.

```ts
// Injectable permite que NestJS pueda crear esta clase e inyectarle dependencias.
import { Injectable, UnauthorizedException } from '@nestjs/common';

// PassportStrategy conecta una strategy de Passport con el sistema de NestJS.
import { PassportStrategy } from '@nestjs/passport';

// Strategy viene de passport-local y sabe leer credenciales tipo usuario/password.
import { Strategy } from 'passport-local';
import { AuthService } from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy, 'local') {
  constructor(private readonly authService: AuthService) {
    super({
      // passport-local por defecto espera username/password.
      // Aquí le decimos que nuestro campo de usuario se llama email.
      usernameField: 'email',
      passwordField: 'password',
    });
  }

  // Si retorna un usuario, Passport lo guardará temporalmente en request.user.
  // Si lanza UnauthorizedException, NestJS responde 401.
  async validate(email: string, password: string) {
    const user = await this.authService.validateUser(email, password);

    if (!user) {
      throw new UnauthorizedException('Credenciales inválidas');
    }

    return user;
  }
}
```

### `src/auth/guards/local-auth.guard.ts`

Nota de capa: un `guard` decide si una petición puede continuar. `LocalAuthGuard` ejecuta la strategy local antes del método `login()`.

Este guard activa la strategy `local`.

Lo usaremos solo en `POST /auth/login`. Antes de que el método `login()` del controller se ejecute, este guard valida email y password.

```ts
// Injectable registra este guard como una clase manejada por NestJS.
import { Injectable } from '@nestjs/common';

// AuthGuard viene de @nestjs/passport.
// Al pasarle 'local', NestJS ejecuta LocalStrategy.
import { AuthGuard } from '@nestjs/passport';

// Usa la estrategia local.strategy.ts para validar email y password.
// No escribimos lógica aquí porque AuthGuard('local') ya sabe llamar a LocalStrategy.validate().
@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

### `src/auth/strategies/jwt.strategy.ts`

Nota de capa: esta `strategy` define cómo validar un JWT. Es la pieza que interpreta el access token enviado por el cliente.

Esta strategy se usa en rutas protegidas.

Su trabajo es leer el access token desde el header `Authorization: Bearer TOKEN`, verificarlo con `JWT_ACCESS_SECRET` y convertir el payload en un usuario autenticado.

Lo que retorna `validate()` queda disponible como `request.user`.

```ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

// PassportStrategy adapta passport-jwt al estilo de NestJS.
import { PassportStrategy } from '@nestjs/passport';

// ExtractJwt sabe extraer el token desde headers HTTP.
// Strategy es la estrategia JWT real de Passport.
import { ExtractJwt, Strategy } from 'passport-jwt';
import type { AuthenticatedUser } from '../types/authenticated-user.type';

type JwtPayload = {
  // sub normalmente representa el id del usuario dentro de un JWT.
  sub: string;
  email: string;
  role: 'ADMIN' | 'USER' | 'SUPERVISOR';
};

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
  constructor(config: ConfigService) {
    super({
      // Extrae el token desde el header Authorization: Bearer TOKEN.
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),

      // false significa que Passport rechazará tokens vencidos.
      ignoreExpiration: false,

      // Debe ser el mismo secreto usado al crear accessToken.
      secretOrKey: config.getOrThrow<string>('JWT_ACCESS_SECRET'),
    });
  }

  // Lo que retorna validate queda disponible como request.user.
  // Importante: aquí no consultamos la base de datos.
  // Confiamos en el payload porque el token ya fue verificado con JWT_ACCESS_SECRET.
  validate(payload: JwtPayload): AuthenticatedUser {
    return {
      id: payload.sub,
      email: payload.email,
      role: payload.role,
    };
  }
}
```

### `src/auth/guards/jwt-auth.guard.ts`

Nota de capa: este `guard` protege rutas privadas. Si no hay token válido, corta la petición antes de que llegue al controller.

Este guard protege rutas usando la strategy `jwt`.

En este tutorial será un guard global: por defecto protege todos los endpoints. Si un endpoint tiene `@Public()`, el guard lo deja pasar sin token.

```ts
import { ExecutionContext, Injectable } from '@nestjs/common';

// Reflector permite leer metadata creada con SetMetadata.
// En este tutorial lo usamos para detectar si una ruta tiene @Public().
import { Reflector } from '@nestjs/core';

// AuthGuard('jwt') sabe ejecutar JwtStrategy.
import { AuthGuard } from '@nestjs/passport';

// Importamos la misma llave que usó @Public().
// Así el guard sabe exactamente qué metadata debe buscar.
import { IS_PUBLIC_KEY } from '../../common/decorators/public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  // Reflector es inyectado por NestJS.
  // Lo necesitamos para leer metadata del método o controller actual.
  constructor(private readonly reflector: Reflector) {
    super();
  }

  // Este guard se ejecuta antes de los endpoints protegidos.
  canActivate(context: ExecutionContext) {
    // context.getHandler() representa el método del controller.
    // Ejemplo: login(), register(), findAll().
    //
    // context.getClass() representa la clase controller completa.
    // Ejemplo: AuthController o UsersController.
    //
    // getAllAndOverride busca metadata primero en el método y luego en la clase.
    // Si encuentra @Public(), isPublic será true.
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      // Si la ruta tiene @Public(), no pedimos JWT.
      // Esto permite entrar a login/register/refresh sin token.
      return true;
    }

    // Si no es público, delegamos la validación a passport-jwt.
    // Passport ejecutará JwtStrategy, revisará el Bearer token y llenará request.user.
    return super.canActivate(context);
  }
}
```

### `src/auth/auth.service.ts`

Nota de capa: la capa `service` contiene la lógica de negocio. En autenticación, aquí viven decisiones como validar password, emitir tokens, rotar refresh tokens y cerrar sesión.

Este es el corazón de la autenticación.

Aquí viven las reglas principales:

- Registrar usuario.
- Validar credenciales.
- Crear access token.
- Crear refresh token.
- Guardar hash del refresh token.
- Renovar sesión.
- Revocar tokens al cerrar sesión.

`AuthService` no expone endpoints directamente. Eso lo hace `AuthController`. El service solo contiene la lógica.

Métodos principales:

| Método | Quién lo llama | Qué hace |
| --- | --- | --- |
| `register()` | `AuthController.register()` | Crea usuario y devuelve tokens |
| `validateUser()` | `LocalStrategy.validate()` | Verifica email, usuario activo y password |
| `login()` | `AuthController.login()` y `register()` | Crea access token, refresh token y guarda hash |
| `refresh()` | `AuthController.refresh()` | Valida refresh token, revoca el anterior y emite nuevos tokens |
| `logout()` | `AuthController.logout()` | Revoca refresh tokens activos del usuario |
| `calculateRefreshExpiration()` | `login()` | Calcula fecha de expiración del refresh token |

```ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { JwtService } from '@nestjs/jwt';
import type { JwtSignOptions } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import { randomUUID } from 'node:crypto';
import { UsersService } from '../users/users.service';
import { AuthRepository } from './auth.repository';
import { RegisterDto } from './dto/register.dto';
import type { AuthenticatedUser } from './types/authenticated-user.type';

@Injectable()
export class AuthService {
  constructor(
    // Reutilizamos UsersService para crear usuarios y validar credenciales.
    private readonly usersService: UsersService,

    // AuthRepository maneja persistencia de refresh tokens.
    private readonly authRepository: AuthRepository,

    // JwtService firma y verifica tokens.
    private readonly jwtService: JwtService,

    // ConfigService lee secretos y tiempos desde .env.
    private readonly config: ConfigService,
  ) {}

  // Registro: crea usuario y devuelve tokens de una vez.
  async register(dto: RegisterDto) {
    const user = await this.usersService.create({
      email: dto.email,
      name: dto.name,
      password: dto.password,
    });

    return this.login({
      id: user.id,
      email: user.email,
      role: user.role,
    });
  }

  // Validación usada por LocalStrategy durante login.
  // Retorna null si las credenciales no son válidas.
  async validateUser(email: string, password: string): Promise<AuthenticatedUser | null> {
    const user = await this.usersService.findByEmailWithPassword(email);

    if (!user || !user.isActive) {
      return null;
    }

    const passwordMatches = await bcrypt.compare(password, user.passwordHash);

    if (!passwordMatches) {
      return null;
    }

    return {
      id: user.id,
      email: user.email,
      role: user.role,
    };
  }

  // Login: emite access token corto y refresh token más largo.
  async login(user: AuthenticatedUser) {
    // jti identifica este refresh token en base de datos.
    const refreshTokenId = randomUUID();
    const accessTokenExpiresIn =
      this.config.getOrThrow<JwtSignOptions['expiresIn']>('JWT_ACCESS_EXPIRES_IN');
    const refreshTokenExpiresIn =
      this.config.getOrThrow<JwtSignOptions['expiresIn']>('JWT_REFRESH_EXPIRES_IN');

    const accessToken = await this.jwtService.signAsync(
      {
        // sub guarda el id del usuario según convención JWT.
        sub: user.id,
        email: user.email,
        role: user.role,
      },
      {
        secret: this.config.getOrThrow<string>('JWT_ACCESS_SECRET'),
        expiresIn: accessTokenExpiresIn,
      },
    );

    const refreshToken = await this.jwtService.signAsync(
      {
        sub: user.id,
        // jti permite revocar este refresh token específico.
        jti: refreshTokenId,
      },
      {
        secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
        expiresIn: refreshTokenExpiresIn,
      },
    );

    // Guardamos hash del refresh token para que si la DB se filtra no exponga tokens usables.
    const tokenHash = await bcrypt.hash(
      refreshToken,
      this.config.getOrThrow<number>('BCRYPT_SALT_ROUNDS'),
    );

    await this.authRepository.createRefreshToken({
      id: refreshTokenId,
      userId: user.id,
      tokenHash,
      expiresAt: this.calculateRefreshExpiration(),
    });

    // Respuesta estándar para que el cliente use accessToken como Bearer token.
    return {
      accessToken,
      refreshToken,
      tokenType: 'Bearer',
    };
  }

  // Refresh: valida refreshToken, lo revoca y entrega un par nuevo.
  // Esta rotación reduce el daño si un refresh token viejo se filtra.
  async refresh(refreshToken: string) {
    try {
      const payload = await this.jwtService.verifyAsync<{ sub: string; jti: string }>(
        refreshToken,
        {
          secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
        },
      );

      const storedToken = await this.authRepository.findRefreshTokenById(payload.jti);

      // Validaciones mínimas: existe, no está revocado, no expiró y pertenece al usuario correcto.
      if (
        !storedToken ||
        storedToken.revokedAt ||
        storedToken.expiresAt <= new Date() ||
        storedToken.userId !== payload.sub
      ) {
        throw new UnauthorizedException('Refresh token inválido');
      }

      // Compara el token recibido contra el hash guardado.
      const matches = await bcrypt.compare(refreshToken, storedToken.tokenHash);

      if (!matches) {
        throw new UnauthorizedException('Refresh token inválido');
      }

      // Rotación: el refresh token anterior deja de servir.
      await this.authRepository.revokeRefreshToken(storedToken.id);

      return this.login({
        id: storedToken.user.id,
        email: storedToken.user.email,
        role: storedToken.user.role,
      });
    } catch {
      throw new UnauthorizedException('Refresh token inválido');
    }
  }

  // Logout: revoca todos los refresh tokens activos del usuario.
  logout(user: AuthenticatedUser) {
    return this.authRepository.revokeActiveTokensByUser(user.id);
  }

  // Convierte valores como 15m, 2h o 7d en una fecha de expiración.
  private calculateRefreshExpiration() {
    const expiresIn = this.config.getOrThrow<string>('JWT_REFRESH_EXPIRES_IN');
    const match = /^(\d+)([mhd])$/.exec(expiresIn);

    if (!match) {
      // Valor por defecto si la variable no cumple el formato esperado.
      return new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
    }

    const value = Number(match[1]);
    const unit = match[2];
    const multiplier =
      unit === 'm'
        ? 60 * 1000
        : unit === 'h'
          ? 60 * 60 * 1000
          : 24 * 60 * 60 * 1000;

    return new Date(Date.now() + value * multiplier);
  }
}
```

### `src/auth/auth.controller.ts`

Nota de capa: la capa `controller` expone endpoints HTTP. Su trabajo es recibir requests, llamar al service y devolver respuestas.

Este controller expone las rutas HTTP de autenticación.

Aquí conectamos endpoints con métodos del service:

| Endpoint | Método | Qué hace |
| --- | --- | --- |
| `POST /auth/register` | `register()` | Crea usuario y devuelve tokens |
| `POST /auth/login` | `login()` | Valida credenciales y devuelve tokens |
| `POST /auth/refresh` | `refresh()` | Renueva access token usando refresh token |
| `POST /auth/logout` | `logout()` | Revoca tokens activos del usuario |
| `GET /auth/me` | `me()` | Devuelve usuario autenticado actual |

Recuerda que en `main.ts` agregamos el prefijo global `api/v1`. Por eso en Postman las rutas reales serán:

```text
POST /api/v1/auth/login
GET /api/v1/auth/me
```

```ts
import { Body, Controller, Get, HttpCode, HttpStatus, Post, UseGuards } from '@nestjs/common';
import { Public } from '../common/decorators/public.decorator';
import { AuthService } from './auth.service';
import { CurrentUser } from './decorators/current-user.decorator';
import { LoginDto } from './dto/login.dto';
import { RefreshTokenDto } from './dto/refresh-token.dto';
import { RegisterDto } from './dto/register.dto';
import { LocalAuthGuard } from './guards/local-auth.guard';
import type { AuthenticatedUser } from './types/authenticated-user.type';

// Todas las rutas de este controller comienzan con /auth.
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  // Público: permite crear cuenta sin estar autenticado.
  @Public()
  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  // Público, pero protegido por LocalAuthGuard.
  // El guard valida email/password antes de ejecutar el método.
  @Public()
  @UseGuards(LocalAuthGuard)
  @HttpCode(HttpStatus.OK)
  @Post('login')
  login(@Body() _dto: LoginDto, @CurrentUser() user: AuthenticatedUser) {
    // _dto existe para que ValidationPipe valide el body, aunque usamos user desde @CurrentUser().
    return this.authService.login(user);
  }

  // Público: no necesita access token, pero sí un refresh token válido.
  @Public()
  @HttpCode(HttpStatus.OK)
  @Post('refresh')
  refresh(@Body() dto: RefreshTokenDto) {
    return this.authService.refresh(dto.refreshToken);
  }

  // Protegido por JwtAuthGuard global. Necesita Authorization: Bearer accessToken.
  @Post('logout')
  @HttpCode(HttpStatus.OK)
  logout(@CurrentUser() user: AuthenticatedUser) {
    return this.authService.logout(user);
  }

  // Protegido. Devuelve el usuario que viene dentro del access token.
  @Get('me')
  me(@CurrentUser() user: AuthenticatedUser) {
    return user;
  }
}
```

### `src/auth/auth.module.ts`

Nota de capa: la capa `module` registra y conecta piezas relacionadas. `AuthModule` le dice a NestJS qué controller, service, guards y strategies pertenecen a autenticación.

Este módulo registra todo lo que pertenece a autenticación.

Aquí NestJS aprende:

- Qué controller maneja `/auth`.
- Qué service contiene la lógica.
- Qué repository consulta refresh tokens.
- Qué strategies usará Passport.
- Qué guard global protegerá los endpoints.

La parte más importante es `APP_GUARD`, porque hace que `JwtAuthGuard` se aplique globalmente.

Esto significa algo muy importante: cuando registremos este guard global, también quedarán protegidas las rutas de `UsersController`, aunque no escribamos `@UseGuards()` dentro de `users.controller.ts`.

En otras palabras, aquí es donde protegemos las rutas de usuarios:

```text
AuthModule registra APP_GUARD
        ↓
JwtAuthGuard se vuelve global
        ↓
Todas las rutas piden token por defecto
        ↓
UsersController queda protegido automáticamente
```

La única forma de dejar una ruta pública será marcarla con `@Public()`, como hicimos en `register`, `login` y `refresh`.

```ts
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { PrismaModule } from '../prisma/prisma.module';
import { UsersModule } from '../users/users.module';
import { AuthController } from './auth.controller';
import { AuthRepository } from './auth.repository';
import { AuthService } from './auth.service';
import { JwtAuthGuard } from './guards/jwt-auth.guard';
import { LocalStrategy } from './strategies/local.strategy';
import { JwtStrategy } from './strategies/jwt.strategy';

@Module({
  // Importamos UsersModule porque AuthService usa UsersService.
  // JwtModule.register({}) se deja vacío porque los secretos se pasan al firmar/verificar.
  imports: [UsersModule, PrismaModule, PassportModule, JwtModule.register({})],

  // Endpoints de autenticación.
  controllers: [AuthController],

  // Strategies, services y guards que pertenecen a autenticación.
  providers: [
    AuthService,
    AuthRepository,
    LocalStrategy,
    JwtStrategy,
    {
      // APP_GUARD hace que JwtAuthGuard sea global.
      // Así todos los endpoints quedan protegidos salvo los que tengan @Public().
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AuthModule {}
```

Registra `AuthModule` en `src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AuthModule } from './auth/auth.module';
import { envValidationSchema } from './config/env.validation';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      cache: true,
      validationSchema: envValidationSchema,
    }),
    UsersModule,
    // AuthModule agrega endpoints de login, registro, refresh y logout.
    // También activa el JwtAuthGuard global definido dentro de AuthModule.
    // Desde este momento, las rutas de usuarios quedan protegidas y piden Bearer token.
    AuthModule,
  ],
})
export class AppModule {}
```

## Paso 14: probar la API con Postman

Arranca:

```bash
npm run start:dev
```

Todas las pruebas de este paso se harán desde Postman.

Configuración base:

| Dato | Valor |
| --- | --- |
| Base URL | `http://localhost:3000/api/v1` |
| Body | `raw` -> `JSON` |
| Header para JSON | `Content-Type: application/json` |
| Header para rutas protegidas | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

Nota: cuando un endpoint devuelva `accessToken` y `refreshToken`, cópialos temporalmente en un bloc de notas o en variables de Postman. Los usaremos en las siguientes peticiones.

### Registrar usuario

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/auth/register` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "email": "ana@example.com",
  "name": "Ana",
  "password": "Secret123"
}
```

Respuesta esperada:

- `accessToken`
- `refreshToken`
- `tokenType`

Guarda `accessToken` y `refreshToken`.

### Login

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/auth/login` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "email": "ana@example.com",
  "password": "Secret123"
}
```

Respuesta esperada: otro par de tokens. Puedes usar el nuevo `accessToken` para las rutas protegidas.

### Usuario actual

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `GET` |
| URL | `http://localhost:3000/api/v1/auth/me` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

No lleva body.

Respuesta esperada: el usuario autenticado que viene dentro del token.

### Listar usuarios

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `GET` |
| URL | `http://localhost:3000/api/v1/users` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

No lleva body.

Respuesta esperada: un arreglo JSON con los usuarios.

Nota: esta ruta ahora está protegida porque en el Paso 13 registramos `JwtAuthGuard` como guard global usando `APP_GUARD`. Si intentas llamar esta URL sin el header `Authorization`, NestJS debe responder `401 Unauthorized`.

### Crear usuario desde endpoint protegido

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/users` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "email": "user2@example.com",
  "name": "Usuario 2",
  "password": "Secret123"
}
```

Respuesta esperada: el usuario creado, sin `passwordHash`.

Nota: este endpoint también está protegido por el guard global. Aunque `users.controller.ts` no tenga `@UseGuards()`, la protección viene desde `AuthModule`.

### Refresh token

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/auth/refresh` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "refreshToken": "REFRESH_TOKEN_AQUI"
}
```

Respuesta esperada: un nuevo `accessToken` y un nuevo `refreshToken`.

Nota: después de usar refresh, el refresh token anterior queda revocado. Usa el nuevo en las siguientes pruebas.

### Logout

En Postman crea una petición:

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/auth/logout` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

No lleva body.

Respuesta esperada: resultado de la revocación de tokens activos del usuario.

Después de logout, intenta llamar de nuevo `POST /auth/refresh` con el refresh token anterior. Debería responder `401 Unauthorized`.

## Paso 15: comandos útiles del día a día

```bash
npm run start:dev
```

Levanta el servidor con recarga automática.

```bash
npx prisma migrate dev --name nombre_de_migracion
```

Crea y aplica una migración en desarrollo.

```bash
npx prisma generate
```

Regenera Prisma Client después de cambiar `prisma/schema.prisma`. Úsalo cuando agregues modelos, campos, enums o relaciones, para que TypeScript conozca esos cambios.

```bash
npx prisma studio
```

Abre interfaz visual para inspeccionar datos.

```bash
npx prisma db seed
```

Ejecuta datos iniciales.

## Paso 16: flujo recomendado para crear un nuevo CRUD

Cuando necesites un CRUD nuevo, por ejemplo `products`, sigue este orden:

1. Agrega modelo en `prisma/schema.prisma`.
2. Ejecuta migración.
3. Ejecuta `prisma generate`.
4. Genera módulo, controller y service.
5. Crea DTOs.
6. Crea repository.
7. Implementa service.
8. Implementa controller.
9. Registra módulo en `AppModule`.
10. Prueba endpoints desde Postman.

Ejemplo de comandos:

```bash
nest generate module products
nest generate controller products --no-spec
nest generate service products --no-spec
mkdir src/products/dto
npx prisma migrate dev --name add_products
npx prisma generate
```

## Problemas frecuentes

| Problema | Causa probable | Solución |
| --- | --- | --- |
| `Nest can't resolve dependencies` | Provider no registrado o módulo no importado | Revisa `providers`, `imports` y `exports` |
| `PrismaClient is not generated` | No ejecutaste `npx prisma generate` | Genera el cliente |
| `DATABASE_URL` inválida | `.env` incorrecto | Revisa usuario, password, host, puerto y DB |
| DTO acepta campos extra | Falta `whitelist` | Activa `ValidationPipe` global |
| Login devuelve 401 siempre | Strategy local mal configurada | Usa `usernameField: 'email'` |
| Refresh token no funciona | Token revocado o expirado | Inicia sesión nuevamente |
| No conecta a PostgreSQL | Servicio apagado, puerto incorrecto o credenciales inválidas | Verifica que PostgreSQL esté iniciado y revisa `DATABASE_URL` |

## Checklist final

- Proyecto creado.
- PostgreSQL 18 instalado, ejecutándose y con la base `api_nestjs_auth` creada.
- `.env` creado.
- Configuración validada.
- Prisma inicializado.
- Schema definido.
- Migración aplicada.
- Prisma Client generado.
- Seed ejecutado.
- CRUD de usuarios funcionando.
- Registro funcionando.
- Login funcionando.
- Refresh token funcionando.
- Logout funcionando.
- Rutas protegidas funcionando.

## Siguiente mejora recomendada

Después de completar este tutorial, lo natural es agregar:

- Roles con `@Roles()` y `RolesGuard`.
- Swagger con `@nestjs/swagger`.
- Paginación en usuarios.
- Exception filter global.
- Interceptor de respuesta.
- Tests unitarios de `UsersService`.
- Tests E2E de login y refresh.
