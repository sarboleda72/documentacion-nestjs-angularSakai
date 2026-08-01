# Capítulo 4

## Variables de entorno

### Explicación conceptual

Una variable de entorno es una configuración externa al código. Permite que una misma aplicación se ejecute en desarrollo, pruebas, staging y producción sin cambiar archivos fuente.

En NestJS, la forma profesional de manejar configuración es centralizarla con `@nestjs/config`, validarla al arranque y leerla desde providers mediante `ConfigService`. Una API no debería arrancar si faltan valores críticos como `DATABASE_URL`, `JWT_ACCESS_SECRET` o `JWT_REFRESH_SECRET`.

Fallar al inicio es sano. Fallar en medio de una petición real suele ser más costoso, más difícil de diagnosticar y más peligroso.

## `.env`

### Práctica

Usaremos dos archivos:

- `.env`: valores locales reales.
- `.env.example`: plantilla versionable sin secretos reales.

Ejemplo de `.env.example`:

```dotenv
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/api_profesional?schema=public

JWT_ACCESS_SECRET=change-me-access-secret-with-at-least-32-characters
JWT_REFRESH_SECRET=change-me-refresh-secret-with-at-least-32-characters
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

BCRYPT_SALT_ROUNDS=12
UPLOAD_DIR=uploads
LOG_LEVEL=debug
```

Explicación:

- `NODE_ENV` define el ambiente.
- `PORT` define el puerto HTTP.
- `APP_URL` representa la URL pública o local de la API.
- `DATABASE_URL` contiene la conexión PostgreSQL.
- `JWT_ACCESS_SECRET` firma access tokens.
- `JWT_REFRESH_SECRET` firma refresh tokens.
- `JWT_ACCESS_EXPIRES_IN` define la vida del access token.
- `JWT_REFRESH_EXPIRES_IN` define la vida del refresh token.
- `BCRYPT_SALT_ROUNDS` controla el costo de hash.
- `UPLOAD_DIR` define dónde guardar archivos subidos.
- `LOG_LEVEL` ajusta la verbosidad de logs.

## ConfigModule

### Comando: instalar configuración

```bash
npm install @nestjs/config joi
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala el módulo oficial de configuración de NestJS y Joi para validar variables |
| Qué genera | Dependencias nuevas en `package.json` y `package-lock.json` |
| Qué archivos crea | No crea archivos de código automáticamente |
| Por qué existe | Permite cargar `.env` y validar configuración antes de levantar la API |
| Cuándo usarlo | Al inicio del proyecto, antes de conectar base de datos o autenticación |
| Errores comunes | Variable faltante, `.env` mal ubicado, secreto demasiado corto |

### Archivo: `src/config/env.validation.ts`

```ts
import * as Joi from 'joi';

export const envValidationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid('development', 'test', 'staging', 'production')
    .default('development'),
  PORT: Joi.number().port().default(3000),
  APP_URL: Joi.string().uri().required(),
  DATABASE_URL: Joi.string().uri({ scheme: ['postgresql', 'postgres'] }).required(),
  JWT_ACCESS_SECRET: Joi.string().min(32).required(),
  JWT_REFRESH_SECRET: Joi.string().min(32).required(),
  JWT_ACCESS_EXPIRES_IN: Joi.string().default('15m'),
  JWT_REFRESH_EXPIRES_IN: Joi.string().default('7d'),
  BCRYPT_SALT_ROUNDS: Joi.number().integer().min(10).max(15).default(12),
  UPLOAD_DIR: Joi.string().default('uploads'),
  LOG_LEVEL: Joi.string()
    .valid('error', 'warn', 'log', 'debug', 'verbose')
    .default('log'),
});
```

Explicación:

- `Joi.object` define el contrato de configuración.
- `required()` obliga a que exista una variable.
- `default()` define un valor por defecto.
- `min(32)` fuerza secretos largos.
- `port()` evita puertos inválidos.

### Archivo: `src/app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { envValidationSchema } from './config/env.validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      cache: true,
      validationSchema: envValidationSchema,
    }),
  ],
})
export class AppModule {}
```

Explicación:

- `isGlobal: true` permite inyectar `ConfigService` sin importar `ConfigModule` en cada módulo.
- `cache: true` optimiza lecturas repetidas.
- `validationSchema` impide arrancar con configuración incompleta.

### Archivo: `src/main.ts`

```ts
import { ValidationPipe } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const config = app.get(ConfigService);

  app.setGlobalPrefix('api/v1');
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  const port = config.getOrThrow<number>('PORT');
  await app.listen(port);
}

bootstrap();
```

Explicación:

- `NestFactory.create` crea la app.
- `ConfigService` lee variables ya validadas.
- `setGlobalPrefix('api/v1')` versiona la API.
- `ValidationPipe` activa validaciones DTO globales.
- `getOrThrow` falla si falta una variable obligatoria.

## Configuración por ambientes

Una convención útil:

```text
.env
.env.development
.env.test
.env.production
.env.example
```

Configuración dinámica:

```ts
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: [`.env.${process.env.NODE_ENV ?? 'development'}`, '.env'],
  validationSchema: envValidationSchema,
});
```

Buenas prácticas por ambiente:

| Ambiente | Recomendación |
| --- | --- |
| Desarrollo | Logs más verbosos y base local |
| Test | Base aislada y datos desechables |
| Staging | Configuración parecida a producción |
| Producción | Secretos reales, logs controlados y HTTPS |

## Buenas prácticas

- Versiona `.env.example`, no `.env`.
- Valida variables al arranque.
- Usa secretos distintos para access y refresh token.
- Evita leer `process.env` por todo el código.
- Centraliza configuración con `ConfigService`.
- No mezcles variables de build con variables de runtime.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| La app no arranca | Falta una variable obligatoria | Completar `.env` |
| Secretos cortos | Valores copiados del ejemplo | Generar secretos reales |
| Cambios de `.env` no aplican | Proceso ya iniciado | Reiniciar servidor |
| Conexión a DB falla | URL mal formada | Revisar usuario, password, host, puerto y base |

## Ejercicios

1. Agrega `CORS_ORIGIN` al schema Joi.
2. Usa `CORS_ORIGIN` en `main.ts`.
3. Crea `.env.test`.
4. Explica por qué `DATABASE_URL` no debe apuntar a producción desde tu máquina local.

## Conclusiones

La configuración es parte de la arquitectura. Una API profesional debe saber con qué valores arranca, rechazar configuraciones inseguras y separar claramente código de operación.

# Capítulo 5

## Prisma

## Qué es

Prisma ORM es una herramienta de persistencia para Node.js y TypeScript. Se compone de:

| Pieza | Función |
| --- | --- |
| Prisma Schema | Define modelos, relaciones, enums e índices |
| Prisma Migrate | Genera y aplica migraciones |
| Prisma Client | Cliente tipado generado desde el schema |
| Prisma Studio | Interfaz visual para inspeccionar datos |

Prisma trabaja desde un schema declarativo. Defines modelos y relaciones en `schema.prisma`, generas un cliente tipado y luego ejecutas consultas desde TypeScript con métodos como `prisma.user.findMany()` o `prisma.order.create()`.

## Por qué Prisma

Prisma es especialmente útil en una API NestJS porque:

- Genera tipos desde el modelo de datos.
- Hace explícitas las consultas.
- Permite migraciones versionadas.
- Encaja bien con repositories y services.
- Reduce errores de contrato entre aplicación y base de datos.

No usaremos TypeORM. Toda la persistencia del proyecto se hará con Prisma.

## Instalación

### Comando: instalar Prisma CLI

```bash
npm install --save-dev prisma
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala el CLI de Prisma como dependencia de desarrollo |
| Qué genera | Entrada en `devDependencies` |
| Qué archivos crea | Modifica `package.json` y `package-lock.json` |
| Por qué existe | El CLI gestiona init, migraciones, generación y Studio |
| Cuándo usarlo | Antes de inicializar Prisma |
| Errores comunes | Node incompatible, instalación incompleta, error de red |

### Comando: instalar cliente y PostgreSQL

```bash
npm install @prisma/client @prisma/adapter-pg pg
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala Prisma Client, adaptador PostgreSQL y driver `pg` |
| Qué genera | Dependencias runtime |
| Qué archivos crea | Modifica `package.json` y lockfile |
| Por qué existe | La aplicación necesita consultar PostgreSQL en ejecución |
| Cuándo usarlo | Antes de crear `PrismaService` |
| Errores comunes | URL inválida, falta de `pg`, cliente no generado |

### Comando: instalar utilidades de seed

```bash
npm install --save-dev tsx @types/pg
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Permite ejecutar seeders TypeScript y agrega tipos de `pg` |
| Qué genera | Dependencias de desarrollo |
| Qué archivos crea | Modifica archivos de npm |
| Por qué existe | El seed se ejecutará con TypeScript |
| Cuándo usarlo | Antes de crear `prisma/seed.ts` |
| Errores comunes | Seed no configurado o imports incorrectos |

### Comando: inicializar Prisma

```bash
npx prisma init --datasource-provider postgresql
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Crea estructura inicial de Prisma |
| Qué genera | `prisma/schema.prisma` y configuración base |
| Qué archivos crea | Carpeta `prisma`, schema y posible archivo de configuración |
| Por qué existe | Prisma necesita un schema y un datasource |
| Cuándo usarlo | Una vez al preparar persistencia |
| Errores comunes | Ejecutar fuera de raíz, archivos existentes, versión vieja |

## Schema

### Archivo: `prisma/schema.prisma`

```prisma
generator client {
  provider     = "prisma-client"
  output       = "../src/generated/prisma"
  moduleFormat = "cjs"
}

datasource db {
  provider = "postgresql"
}

enum Role {
  ADMIN
  USER
  SUPERVISOR
}

enum OrderStatus {
  DRAFT
  CONFIRMED
  CANCELLED
  DELIVERED
}

model User {
  id            String         @id @default(uuid())
  email         String         @unique
  name          String
  passwordHash  String
  role          Role           @default(USER)
  isActive      Boolean        @default(true)
  refreshTokens RefreshToken[]
  orders        Order[]        @relation("OrdersCreatedBy")
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  @@index([role])
  @@index([isActive])
}

model RefreshToken {
  id        String    @id @default(uuid())
  tokenHash String    @unique
  userId    String
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt DateTime
  revokedAt DateTime?
  createdAt DateTime  @default(now())

  @@index([userId])
  @@index([expiresAt])
}

model Customer {
  id        String   @id @default(uuid())
  name      String
  email     String?  @unique
  phone     String?
  document  String?  @unique
  orders    Order[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([name])
}

model Category {
  id        String    @id @default(uuid())
  name      String    @unique
  slug      String    @unique
  products  Product[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Product {
  id          String      @id @default(uuid())
  name        String
  slug        String      @unique
  description String?
  price       Decimal     @db.Decimal(12, 2)
  stock       Int         @default(0)
  isActive    Boolean     @default(true)
  categoryId  String
  category    Category    @relation(fields: [categoryId], references: [id])
  orderItems  OrderItem[]
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  @@index([categoryId])
  @@index([isActive])
}

model Order {
  id          String      @id @default(uuid())
  customerId  String
  customer    Customer    @relation(fields: [customerId], references: [id])
  createdById String
  createdBy   User        @relation("OrdersCreatedBy", fields: [createdById], references: [id])
  status      OrderStatus @default(DRAFT)
  total       Decimal     @default(0) @db.Decimal(12, 2)
  items       OrderItem[]
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  @@index([customerId])
  @@index([createdById])
  @@index([status])
}

model OrderItem {
  id        String  @id @default(uuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  unitPrice Decimal @db.Decimal(12, 2)
  subtotal  Decimal @db.Decimal(12, 2)

  @@index([orderId])
  @@index([productId])
}
```

Explicación:

- `User` almacena credenciales seguras mediante `passwordHash`.
- `RefreshToken` permite revocar sesiones.
- `Product.price` usa `Decimal` para dinero.
- `Order` y `OrderItem` modelan pedidos con líneas.
- Los índices optimizan consultas frecuentes.
- Las relaciones preservan integridad entre tablas.

### Archivo: `prisma.config.ts`

```ts
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
    seed: 'tsx prisma/seed.ts',
  },
  datasource: {
    url: env('DATABASE_URL'),
  },
});
```

## Migraciones

### Comando: generar cliente

```bash
npx prisma generate
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Genera Prisma Client desde el schema |
| Qué genera | Código tipado en `src/generated/prisma` |
| Qué archivos crea | Archivos generados del cliente |
| Por qué existe | La API necesita un cliente sincronizado con el schema |
| Cuándo usarlo | Después de cambiar modelos Prisma |
| Errores comunes | Output mal configurado, cliente viejo, schema inválido |

### Comando: crear migración inicial

```bash
npx prisma migrate dev --name init
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Crea y aplica una migración en desarrollo |
| Qué genera | SQL versionado en `prisma/migrations` |
| Qué archivos crea | Carpeta con timestamp y `migration.sql` |
| Por qué existe | La base debe poder reconstruirse de forma reproducible |
| Cuándo usarlo | Al cambiar el modelo de datos durante desarrollo |
| Errores comunes | Base inexistente, credenciales incorrectas, cambios incompatibles |

## Prisma Studio

```bash
npx prisma studio
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Abre una UI local para inspeccionar datos |
| Qué genera | Servidor temporal de Prisma Studio |
| Qué archivos crea | Ninguno permanente |
| Por qué existe | Ayuda a depurar datos durante desarrollo |
| Cuándo usarlo | Después de migrar la base |
| Errores comunes | Conexión inválida, puerto ocupado, migraciones pendientes |

## Seeders

### Archivo: `prisma/seed.ts`

```ts
import 'dotenv/config';
import { PrismaPg } from '@prisma/adapter-pg';
import * as bcrypt from 'bcrypt';
import { PrismaClient } from '../src/generated/prisma/client';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL,
});

const prisma = new PrismaClient({ adapter });

async function main() {
  const passwordHash = await bcrypt.hash('Admin123456!', 12);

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

  const category = await prisma.category.upsert({
    where: { slug: 'general' },
    update: {},
    create: {
      name: 'General',
      slug: 'general',
    },
  });

  await prisma.product.upsert({
    where: { slug: 'producto-demo' },
    update: {},
    create: {
      name: 'Producto demo',
      slug: 'producto-demo',
      description: 'Producto inicial para validar la API',
      price: '19.90',
      stock: 100,
      categoryId: category.id,
    },
  });
}

main()
  .finally(async () => {
    await prisma.$disconnect();
  })
  .catch(async (error) => {
    console.error(error);
    await prisma.$disconnect();
    process.exit(1);
  });
```

### Comando: ejecutar seed

```bash
npx prisma db seed
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Ejecuta el seed configurado |
| Qué genera | Datos iniciales |
| Qué archivos crea | Ninguno |
| Por qué existe | Prepara entornos repetibles |
| Cuándo usarlo | Después de migrar o resetear una base local |
| Errores comunes | Seed no idempotente, `tsx` faltante, conexión caída |

## Relaciones

Consulta con relación:

```ts
const product = await prisma.product.findUnique({
  where: { id },
  include: {
    category: true,
  },
});
```

Prisma usa objetos explícitos para `where`, `include`, `select`, `orderBy` y demás opciones de consulta. Esta explicitud mejora el autocompletado, la revisión de código y la claridad del contrato.

## Buenas prácticas

- Usa `Decimal` para dinero.
- Define índices según consultas reales.
- Usa `upsert` para seeds repetibles.
- Versiona migraciones.
- No edites migraciones ya aplicadas en ambientes compartidos.
- Mantén reglas de negocio en services.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Cliente no generado | No se ejecutó `prisma generate` | Generar cliente |
| Dinero con `Float` | Precisión inadecuada | Usar `Decimal` o centavos enteros |
| Seed duplica datos | Uso de `create` directo | Usar `upsert` |
| Migración falla | Cambio incompatible | Revisar SQL y datos existentes |

## Ejercicios

1. Agrega un campo `sku` único a `Product`.
2. Crea una migración.
3. Ejecuta `prisma generate`.
4. Actualiza el seed.
5. Explica por qué el stock debe ser entero.

## Conclusiones

Prisma aporta schema, migraciones y cliente tipado. En una arquitectura NestJS limpia, Prisma se usa desde repositories o providers de persistencia, mientras los casos de uso viven en services.

# Capítulo 6

## Primer CRUD

## Usuarios

### Explicación conceptual

El primer CRUD será de usuarios porque autenticación, roles y auditoría dependen de ellos. Un CRUD profesional debe validar datos, ocultar campos sensibles, manejar errores y separar responsabilidades.

| Operación | HTTP | Acción |
| --- | --- | --- |
| Create | `POST /users` | Crear usuario |
| Read list | `GET /users` | Listar usuarios |
| Read one | `GET /users/:id` | Ver usuario |
| Update | `PATCH /users/:id` | Actualizar usuario |
| Delete | `DELETE /users/:id` | Desactivar usuario |

## Generar usando CLI

```bash
nest generate resource users --no-spec
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Genera estructura REST para `users` |
| Qué genera | Módulo, controller, service, DTOs y entidad base |
| Qué archivos crea | Archivos bajo `src/users` |
| Por qué existe | Acelera scaffolding con convenciones |
| Cuándo usarlo | Al crear un nuevo recurso HTTP |
| Errores comunes | Dejar archivos generados sin adaptar, olvidar providers |

Estructura final recomendada:

```text
src/users/
  dto/
    create-user.dto.ts
    update-user.dto.ts
  users.controller.ts
  users.module.ts
  users.repository.ts
  users.service.ts
```

## PrismaModule

```bash
nest generate module prisma
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Crea un módulo para exponer `PrismaService` |
| Qué genera | `src/prisma/prisma.module.ts` |
| Qué archivos crea | Archivo de módulo |
| Por qué existe | Centraliza conexión a base de datos |
| Cuándo usarlo | Antes de crear repositories |
| Errores comunes | No exportar `PrismaService` |

### Archivo: `src/prisma/prisma.service.ts`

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
      adapter: new PrismaPg({
        connectionString: config.getOrThrow<string>('DATABASE_URL'),
      }),
      log:
        config.get<string>('NODE_ENV') === 'development'
          ? ['query', 'warn', 'error']
          : ['warn', 'error'],
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

### Archivo: `src/prisma/prisma.module.ts`

```ts
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

## DTOs

### Archivo: `src/users/dto/create-user.dto.ts`

```ts
import { IsEmail, IsEnum, IsOptional, IsString, MinLength } from 'class-validator';

export enum UserRoleDto {
  ADMIN = 'ADMIN',
  USER = 'USER',
  SUPERVISOR = 'SUPERVISOR',
}

export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(2)
  name: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsOptional()
  @IsEnum(UserRoleDto)
  role?: UserRoleDto;
}
```

### Archivo: `src/users/dto/update-user.dto.ts`

```ts
import { IsBoolean, IsEmail, IsEnum, IsOptional, IsString, MinLength } from 'class-validator';
import { UserRoleDto } from './create-user.dto';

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
  @IsEnum(UserRoleDto)
  role?: UserRoleDto;

  @IsOptional()
  @IsBoolean()
  isActive?: boolean;
}
```

## Repository

### Archivo: `src/users/users.repository.ts`

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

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
  constructor(private readonly prisma: PrismaService) {}

  findMany() {
    return this.prisma.user.findMany({
      select: publicUserSelect,
      orderBy: { createdAt: 'desc' },
    });
  }

  findById(id: string) {
    return this.prisma.user.findUnique({
      where: { id },
      select: publicUserSelect,
    });
  }

  findByEmailWithPassword(email: string) {
    return this.prisma.user.findUnique({
      where: { email },
    });
  }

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

  deactivate(id: string) {
    return this.prisma.user.update({
      where: { id },
      data: { isActive: false },
      select: publicUserSelect,
    });
  }
}
```

## Service

### Comando: instalar bcrypt

```bash
npm install bcrypt
npm install --save-dev @types/bcrypt
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala hash seguro de contraseñas y tipos |
| Qué genera | Dependencias runtime y de desarrollo |
| Qué archivos crea | Modifica `package.json` y lockfile |
| Por qué existe | Las contraseñas nunca se guardan en texto plano |
| Cuándo usarlo | Antes de crear usuarios con password |
| Errores comunes | Node incompatible o dependencia nativa fallando |

### Archivo: `src/users/users.service.ts`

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
    private readonly usersRepository: UsersRepository,
    private readonly config: ConfigService,
  ) {}

  findMany() {
    return this.usersRepository.findMany();
  }

  async findOne(id: string) {
    const user = await this.usersRepository.findById(id);

    if (!user) {
      throw new NotFoundException('Usuario no encontrado');
    }

    return user;
  }

  findByEmailWithPassword(email: string) {
    return this.usersRepository.findByEmailWithPassword(email);
  }

  async create(dto: CreateUserDto) {
    const existingUser = await this.usersRepository.findByEmailWithPassword(dto.email);

    if (existingUser) {
      throw new ConflictException('El correo ya está registrado');
    }

    const passwordHash = await this.hashPassword(dto.password);

    return this.usersRepository.create({
      email: dto.email,
      name: dto.name,
      passwordHash,
      role: dto.role,
    });
  }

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

  async remove(id: string) {
    await this.findOne(id);
    return this.usersRepository.deactivate(id);
  }

  private hashPassword(password: string) {
    const saltRounds = this.config.getOrThrow<number>('BCRYPT_SALT_ROUNDS');
    return bcrypt.hash(password, saltRounds);
  }
}
```

## Controller y módulo

### Archivo: `src/users/users.controller.ts`

```ts
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @Get()
  findMany() {
    return this.usersService.findMany();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.usersService.findOne(id);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateUserDto) {
    return this.usersService.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.usersService.remove(id);
  }
}
```

### Archivo: `src/users/users.module.ts`

```ts
import { Module } from '@nestjs/common';
import { PrismaModule } from '../prisma/prisma.module';
import { UsersController } from './users.controller';
import { UsersRepository } from './users.repository';
import { UsersService } from './users.service';

@Module({
  imports: [PrismaModule],
  controllers: [UsersController],
  providers: [UsersService, UsersRepository],
  exports: [UsersService],
})
export class UsersModule {}
```

## Buenas prácticas

- Hashea contraseñas siempre.
- Nunca retornes `passwordHash`.
- Usa `select` para respuestas públicas.
- Usa borrado lógico cuando necesites conservar historial.
- Mantén controller, service y repository separados.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| `passwordHash` aparece en respuesta | Falta `select` seguro | Usar `publicUserSelect` |
| DTO no valida | Falta `ValidationPipe` | Activarlo globalmente |
| Correo duplicado explota como error interno | Falta manejo semántico | Lanzar `ConflictException` |
| Auth no puede validar password | No existe método con hash | Crear método interno específico |

## Ejercicios

1. Agrega paginación a `findMany`.
2. Agrega búsqueda por email.
3. Crea un usuario supervisor.
4. Cambia `remove` para devolver `{ deleted: true }`.
5. Explica por qué `findByEmailWithPassword` no debe exponerse por HTTP.

## Conclusiones

El CRUD de usuarios establece el patrón base: controller delgado, service con reglas, repository con persistencia, Prisma como cliente tipado y PostgreSQL como fuente de verdad.

# Capítulo 7

## DTO

## Qué son

DTO significa Data Transfer Object. En una API NestJS, un DTO define la forma de los datos que entran o salen por una frontera, especialmente en `POST`, `PATCH` y query params.

Un DTO no es una tabla. No es el modelo de Prisma. No es una entidad completa del dominio. Es un contrato de transporte.

## Por qué existen

Los DTOs existen porque el input externo no debe escribir directamente sobre tus modelos internos. Un usuario en base de datos tiene `id`, `passwordHash`, `role`, `isActive`, `createdAt` y más campos, pero el registro público solo debería aceptar email, nombre y password.

## Validaciones

### Comando: instalar validación

```bash
npm install class-validator class-transformer
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala validadores y transformadores usados por `ValidationPipe` |
| Qué genera | Dependencias runtime |
| Qué archivos crea | Modifica npm files |
| Por qué existe | Los decoradores de DTO necesitan validación en runtime |
| Cuándo usarlo | Antes de activar DTOs validados |
| Errores comunes | Usar interfaces, olvidar `ValidationPipe`, no activar `transform` |

### Ejemplo de producto

```ts
import {
  IsBoolean,
  IsInt,
  IsNotEmpty,
  IsNumberString,
  IsOptional,
  IsString,
  Min,
  MinLength,
} from 'class-validator';

export class CreateProductDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsOptional()
  @IsString()
  description?: string;

  @IsNumberString()
  price: string;

  @IsInt()
  @Min(0)
  stock: number;

  @IsNotEmpty()
  @IsString()
  categoryId: string;
}

export class UpdateProductDto {
  @IsOptional()
  @IsString()
  @MinLength(2)
  name?: string;

  @IsOptional()
  @IsString()
  description?: string;

  @IsOptional()
  @IsNumberString()
  price?: string;

  @IsOptional()
  @IsInt()
  @Min(0)
  stock?: number;

  @IsOptional()
  @IsBoolean()
  isActive?: boolean;
}
```

## class-validator

`class-validator` lee decoradores en clases. Por eso los DTOs deben ser clases y no interfaces.

Esto no sirve para validación runtime:

```ts
export interface CreateUserDto {
  email: string;
}
```

Esto sí:

```ts
export class CreateUserDto {
  @IsEmail()
  email: string;
}
```

La razón es que las interfaces desaparecen al compilar TypeScript; las clases siguen existiendo en JavaScript.

## Buenas prácticas

- Usa clases DTO.
- Crea DTOs por caso de uso.
- Activa `whitelist` y `forbidNonWhitelisted`.
- No confíes en validación frontend.
- No reutilices modelos Prisma como DTOs de entrada.
- Valida query params con DTOs cuando tengan reglas.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Decoradores no validan | `ValidationPipe` no está activo | Configurarlo en `main.ts` |
| `number` llega como string | HTTP transporta texto | Activar `transform` o usar pipes explícitos |
| DTO gigante | Demasiados casos mezclados | Crear DTOs específicos |
| Campos extra llegan al service | Falta whitelist | Activar `whitelist` y `forbidNonWhitelisted` |

## Ejercicios

1. Crea `CreateCustomerDto`.
2. Valida `email` como opcional pero válido.
3. Crea `CreateOrderDto` con arreglo de items.
4. Valida `quantity` mayor o igual a 1.
5. Explica por qué `total` no debe venir del cliente.

## Conclusiones

Los DTOs son una frontera de seguridad y claridad. En NestJS, `DTO + ValidationPipe` es una de las combinaciones más importantes para proteger la aplicación del input externo.

# Capítulo 8

## Arquitectura limpia

### Explicación conceptual

Usaremos una arquitectura limpia pragmática:

```text
Controller
↓
Service
↓
Repository
↓
Prisma
↓
PostgreSQL
```

Cada capa tiene una razón para existir. Si todas las capas hacen todo, la arquitectura no aporta nada.

## Controller

Responsabilidades:

- Declarar rutas HTTP.
- Recibir body, params y query.
- Aplicar decoradores de autorización y documentación.
- Delegar al service.

No debería:

- Consultar Prisma directamente.
- Hashear contraseñas.
- Calcular totales de pedido.
- Conocer detalles de transacciones.

## Service

Responsabilidades:

- Ejecutar casos de uso.
- Validar reglas de negocio.
- Coordinar repositories.
- Lanzar excepciones semánticas.
- Decidir transacciones.

El service debe hablar el lenguaje de la aplicación: crear usuario, confirmar pedido, refrescar sesión, descontar stock.

## Repository

Responsabilidades:

- Encapsular consultas.
- Definir `select` e `include` seguros.
- Aislar detalles Prisma.
- Ofrecer métodos claros para el service.

El repository no decide si un negocio permite una acción. Solo sabe cómo leer y escribir datos.

## Prisma

Responsabilidades:

- Generar cliente tipado.
- Ejecutar consultas.
- Aplicar migraciones mediante CLI.
- Modelar relaciones desde `schema.prisma`.

## PostgreSQL

Responsabilidades:

- Persistir datos.
- Aplicar constraints.
- Ejecutar índices.
- Mantener integridad relacional.

## Diagrama de capas

```mermaid
flowchart LR
    HTTP["HTTP Request"] --> Controller["Controller"]
    Controller --> Service["Service"]
    Service --> Repository["Repository"]
    Repository --> Prisma["Prisma Client"]
    Prisma --> DB["PostgreSQL"]
    DB --> Prisma
    Prisma --> Repository
    Repository --> Service
    Service --> Controller
    Controller --> Response["HTTP Response"]
```

## Ejemplo: crear pedido

| Capa | Qué hace |
| --- | --- |
| Controller | Recibe `CreateOrderDto` y usuario actual |
| Service | Valida cliente, productos, stock y calcula total |
| Repository | Ejecuta consultas y escritura transaccional |
| Prisma | Traduce operaciones al cliente de base |
| PostgreSQL | Guarda filas y relaciones |

## Estructura recomendada

```text
src/
  auth/
  common/
    decorators/
    filters/
    guards/
    interceptors/
    middleware/
  config/
  prisma/
  users/
  customers/
  categories/
  products/
  orders/
  files/
  generated/
    prisma/
  main.ts
  app.module.ts
```

## Buenas prácticas

- Controladores delgados.
- Services con casos de uso claros.
- Repositories con persistencia aislada.
- DTOs por operación.
- Transacciones para operaciones multitabla.
- Módulos por dominio.
- Carpeta `common` solo para piezas realmente compartidas.

## Errores comunes

| Error | Consecuencia | Corrección |
| --- | --- | --- |
| Prisma en controller | Acoplamiento alto | Introducir service y repository |
| Repository con reglas de negocio | Reglas escondidas | Mover decisión al service |
| Service con detalles HTTP | Dificulta reutilización | Recibir datos limpios |
| Módulo compartido enorme | Dependencias invisibles | Dividir por dominio |
| DTO igual al modelo de base | Fuga de campos internos | DTO por caso de uso |

## Ejercicios

1. Dibuja las capas de `ProductsModule`.
2. Decide dónde validarías que una categoría exista.
3. Decide dónde crearías un slug.
4. Decide dónde calcularías el total de un pedido.
5. Explica por qué `createdById` debe venir del usuario autenticado.

## Conclusiones

Arquitectura limpia no significa agregar carpetas por estética. Significa que cada cambio tenga un lugar natural. Si cambia la persistencia, sufren los repositories. Si cambia HTTP, sufren controllers. Si cambia una regla de negocio, debe vivir en services.

La siguiente parte construirá autenticación completa: bcrypt, Passport, JWT, access token, refresh token, login, logout, usuario actual, roles, Swagger y Docker.
