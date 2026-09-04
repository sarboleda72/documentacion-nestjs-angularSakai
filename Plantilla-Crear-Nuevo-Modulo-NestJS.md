# Plantilla: crear un nuevo módulo en NestJS

Esta plantilla sirve para crear una segunda entidad o módulo después de haber terminado el tutorial principal de NestJS.

La idea no es copiar un módulo existente sin pensar, sino seguir un orden lógico:

```text
Base de datos -> Prisma -> DTOs -> Repository -> Service -> Controller -> Module -> AppModule -> Postman
```

Con esta plantilla se puede construir un CRUD completo:

| Operación | Endpoint | Qué hace |
| --- | --- | --- |
| Crear | `POST /api/v1/name_entities` | Inserta un nuevo registro |
| Listar | `GET /api/v1/name_entities` | Consulta registros activos |
| Buscar por id | `GET /api/v1/name_entities/:id` | Consulta un registro específico |
| Actualizar | `PATCH /api/v1/name_entities/:id` | Modifica uno o varios campos |
| Desactivar | `DELETE /api/v1/name_entities/:id` | Cambia `isActive` a `false`; no borra físicamente |

Usa los nombres genéricos como guía y reemplázalos por los nombres reales de tu módulo.

## Convenciones de nombres

| Placeholder | Qué representa | Ejemplo de formato |
| --- | --- | --- |
| `NameEntity` | Nombre de la entidad en PascalCase | Primera letra en mayúscula |
| `name_entity` | Nombre de archivo o carpeta en minúsculas | Separado por guion o sin guion según el proyecto |
| `name_entities` | Nombre plural para rutas o carpetas | Se usa normalmente en endpoints |
| `attribute_1` | Primer campo de la entidad | Campo de texto, número, fecha, etc. |
| `attribute_2` | Segundo campo de la entidad | Campo opcional u obligatorio |
| `attribute_3` | Tercer campo de la entidad | Relación, estado, categoría, etc. |

Antes de programar, define estos datos:

| Pregunta | Respuesta del equipo |
| --- | --- |
| ¿Cómo se llama la entidad? | `NameEntity` |
| ¿Cuál será la ruta principal? | `/name_entities` |
| ¿Qué campos tendrá? | `attribute_1`, `attribute_2`, `attribute_3` |
| ¿Qué campos son obligatorios? | Definir antes de crear DTOs |
| ¿Qué campos son opcionales? | Definir antes de crear DTOs |
| ¿Tiene relación con otra entidad? | Sí / No |
| ¿Se elimina físicamente o se desactiva? | Definir regla de negocio |

## Paso 1: definir la entidad en Prisma

Abre:

```text
prisma/schema.prisma
```

Agrega un nuevo modelo usando nombres reales en lugar de los placeholders:

```prisma
// Reemplaza NameEntity por el nombre real de tu entidad.
// Debe estar en PascalCase: primera letra en mayúscula y sin espacios.
model NameEntity {
  // id único del registro.
  // uuid() genera automáticamente un identificador tipo "b3c8...".
  id          String   @id @default(uuid())

  // attribute_1: campo principal de la entidad.
  // Cambia String por Int, Boolean, DateTime, Decimal, etc. si lo necesitas.
  // Si este campo es obligatorio, déjalo sin signo ?.
  attribute_1 String

  // attribute_2: ejemplo de campo opcional.
  // El signo ? significa que puede guardarse como null.
  // Si tu campo debe ser obligatorio, quita el signo ?.
  attribute_2 String?

  // attribute_3: ejemplo de campo numérico o de estado.
  // Cambia Int por el tipo real que necesite tu entidad.
  attribute_3 Int

  // Campo recomendado para saber si el registro está activo.
  // Esto permite "desactivar" registros sin borrarlos de la base de datos.
  // true  = registro activo.
  // false = registro desactivado.
  // Esta es la misma idea usada en el CRUD de usuarios.
  isActive    Boolean  @default(true)

  // Fechas automáticas.
  // createdAt se llena al crear.
  // updatedAt cambia cada vez que el registro se actualiza.
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

Notas:

- Si el campo siempre debe existir, no uses `?`.
- Si el campo puede ser opcional, usa `?`.
- Si necesitas valores fijos, considera crear un `enum`.
- Si la entidad se relaciona con otra, primero define bien la relación antes de migrar.
- Si quieres manejar "eliminación lógica", conserva `isActive Boolean @default(true)`.

## Nota sobre desactivar en vez de borrar

En esta plantilla, `DELETE` no significa borrar físicamente de PostgreSQL.

Significa:

```text
isActive: true  -> registro visible/activo
isActive: false -> registro desactivado
```

Esto es útil porque permite conservar historial y evitar pérdida de información.

Si tu caso realmente necesita borrar registros de la base de datos, tendrías que cambiar el método `deactivate()` del repository por un `delete()`. Para este curso se recomienda trabajar con desactivación lógica.

## Paso 2: crear la migración

Ejecuta:

```bash
npx prisma migrate dev --name create_name_entity
```

Qué debes reemplazar:

| Parte | Reemplazar por |
| --- | --- |
| `create_name_entity` | Nombre corto de la migración |

Después ejecuta:

```bash
npx prisma generate
```

Esto actualiza Prisma Client para que TypeScript conozca el nuevo modelo.

## Paso 3: crear estructura del módulo

Ejecuta los comandos base:

```bash
nest generate module name_entities
nest generate controller name_entities --no-spec
nest generate service name_entities --no-spec
```

Luego crea la carpeta de DTOs y el repository.

En PowerShell:

```bash
New-Item -ItemType Directory -Force -Path src/name_entities/dto
New-Item -ItemType File -Force -Path src/name_entities/dto/create-name_entity.dto.ts
New-Item -ItemType File -Force -Path src/name_entities/dto/update-name_entity.dto.ts
New-Item -ItemType File -Force -Path src/name_entities/name_entities.repository.ts
```

En macOS, Linux o Git Bash:

```bash
mkdir -p src/name_entities/dto
touch src/name_entities/dto/create-name_entity.dto.ts
touch src/name_entities/dto/update-name_entity.dto.ts
touch src/name_entities/name_entities.repository.ts
```

Estructura esperada:

```text
src/name_entities/
  dto/
    create-name_entity.dto.ts
    update-name_entity.dto.ts
  name_entities.controller.ts
  name_entities.module.ts
  name_entities.repository.ts
  name_entities.service.ts
```

## Paso 4: crear DTO de creación

Archivo:

```text
src/name_entities/dto/create-name_entity.dto.ts
```

Plantilla:

```ts
// Importa únicamente los decoradores que realmente uses.
// Si agregas un campo booleano, necesitarás IsBoolean.
// Si agregas fechas, revisa IsDateString.
import { IsInt, IsOptional, IsString, MinLength } from 'class-validator';

// DTO para crear una entidad desde POST /name_entities.
// Aquí defines qué datos acepta el backend desde Postman o Angular.
// Reemplaza CreateNameEntityDto por el nombre real del DTO.
export class CreateNameEntityDto {
  // attribute_1 es obligatorio y debe ser texto.
  // Este nombre debe coincidir con el JSON que enviará Postman o Angular.
  @IsString()
  // MinLength evita textos demasiado cortos.
  // Cambia el número según tu regla.
  @MinLength(2)
  attribute_1!: string;

  // attribute_2 es opcional.
  // Si el cliente no lo envía, no se rechaza la petición.
  // @IsOptional() debe ir antes de las validaciones del campo opcional.
  @IsOptional()
  @IsString()
  attribute_2?: string;

  // attribute_3 es obligatorio y debe ser número entero.
  // En JSON debe enviarse como número, no como texto.
  // Correcto: "attribute_3": 10
  // Incorrecto: "attribute_3": "10"
  @IsInt()
  attribute_3!: number;
}
```

Antes de seguir, revisa:

- Que los campos coincidan con el modelo de Prisma.
- Que los obligatorios no tengan `@IsOptional()`.
- Que los opcionales sí tengan `@IsOptional()`.
- Que los tipos coincidan con lo que enviará el frontend.

## Paso 5: crear DTO de actualización

Archivo:

```text
src/name_entities/dto/update-name_entity.dto.ts
```

Plantilla:

```ts
// Importa decoradores según los campos que vas a permitir actualizar.
import { IsBoolean, IsInt, IsOptional, IsString, MinLength } from 'class-validator';

// DTO para actualizar una entidad desde PATCH /name_entities/:id.
// En actualización normalmente todos los campos son opcionales.
// Esto permite enviar solo el campo que se quiere modificar.
export class UpdateNameEntityDto {
  // Campo opcional: si no llega en el body, no se modifica.
  @IsOptional()
  @IsString()
  @MinLength(2)
  attribute_1?: string;

  // Campo opcional de texto.
  @IsOptional()
  @IsString()
  attribute_2?: string;

  // Campo opcional numérico.
  @IsOptional()
  @IsInt()
  attribute_3?: number;

  // Campo opcional para activar/desactivar desde PATCH si el proyecto lo necesita.
  // Si no quieres permitir esto desde actualización, elimina este campo.
  @IsOptional()
  @IsBoolean()
  isActive?: boolean;
}
```

## Paso 6: crear repository

Archivo:

```text
src/name_entities/name_entities.repository.ts
```

Plantilla:

```ts
// Injectable permite que NestJS pueda inyectar esta clase en el service.
import { Injectable } from '@nestjs/common';

// PrismaService es la conexión compartida con PostgreSQL creada en el tutorial principal.
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class NameEntitiesRepository {
  // El repository recibe PrismaService para poder consultar la base de datos.
  constructor(private readonly prisma: PrismaService) {}

  // Lista registros activos.
  // Como usamos desactivación lógica, por defecto ocultamos registros con isActive = false.
  findMany() {
    // Reemplaza nameEntity por el nombre real generado por Prisma.
    // Si tu modelo se llama ProductCategory, normalmente sería productCategory.
    return this.prisma.nameEntity.findMany({
      // Solo muestra registros activos.
      // Si quieres listar también desactivados, elimina esta línea where.
      where: { isActive: true },

      // Ordena los últimos creados primero.
      // Puedes cambiarlo por attribute_1, updatedAt, etc.
      orderBy: { createdAt: 'desc' },
    });
  }

  // Busca un registro por id.
  findById(id: string) {
    // findUnique busca por campos únicos, como id.
    // Este método puede devolver registros activos o desactivados.
    // Si quieres impedir consultar desactivados, usa findFirst con where: { id, isActive: true }.
    return this.prisma.nameEntity.findUnique({
      where: { id },
    });
  }

  // Crea un registro nuevo.
  // Este objeto data debe coincidir con los campos del modelo Prisma.
  create(data: {
    attribute_1: string;
    attribute_2?: string;
    attribute_3: number;
  }) {
    // Prisma inserta el registro en PostgreSQL.
    return this.prisma.nameEntity.create({ data });
  }

  // Actualiza un registro existente.
  // id indica cuál registro se modifica.
  // data contiene solo los campos que vienen desde el service.
  update(
    id: string,
    data: {
      attribute_1?: string;
      attribute_2?: string;
      attribute_3?: number;
      isActive?: boolean;
    },
  ) {
    // Si el id no existe, Prisma puede lanzar error.
    // Por eso el service primero valida existencia con findOne().
    return this.prisma.nameEntity.update({
      where: { id },
      data,
    });
  }

  // Desactiva el registro sin borrarlo físicamente.
  deactivate(id: string) {
    // Cambia isActive a false.
    // Desde este momento ya no aparecerá en findMany(), porque findMany filtra isActive: true.
    // Si tu entidad sí debe borrarse físicamente, aquí usarías delete().
    return this.prisma.nameEntity.update({
      where: { id },
      data: { isActive: false },
    });
  }
}
```

Importante:

- `this.prisma.nameEntity` debe coincidir con el modelo real de Prisma.
- Si Prisma marca error en esa propiedad, ejecuta `npx prisma generate`.
- Si el modelo se llama diferente, cambia `nameEntity` por el nombre generado por Prisma.

## Paso 7: crear service

Archivo:

```text
src/name_entities/name_entities.service.ts
```

Plantilla:

```ts
// Injectable permite que NestJS use este service como provider.
// NotFoundException genera una respuesta HTTP 404.
import { Injectable, NotFoundException } from '@nestjs/common';

// DTOs: datos validados que vienen del controller.
import { CreateNameEntityDto } from './dto/create-name_entity.dto';
import { UpdateNameEntityDto } from './dto/update-name_entity.dto';

// Repository: capa encargada de hablar con Prisma/PostgreSQL.
import { NameEntitiesRepository } from './name_entities.repository';

@Injectable()
export class NameEntitiesService {
  // El service no consulta Prisma directamente.
  // Usa el repository para mantener separadas las responsabilidades.
  constructor(private readonly repository: NameEntitiesRepository) {}

  // Caso de uso: listar registros.
  findMany() {
    // Si necesitas filtros, paginación o reglas de permisos,
    // normalmente empiezas agregándolos aquí.
    return this.repository.findMany();
  }

  // Caso de uso: buscar uno y responder 404 si no existe.
  async findOne(id: string) {
    // Primero consultamos el repository.
    const record = await this.repository.findById(id);

    // Si no hay registro, el service decide qué error HTTP devolver.
    if (!record) {
      throw new NotFoundException('Registro no encontrado');
    }

    // Si existe, devolvemos el registro al controller.
    return record;
  }

  // Caso de uso: crear registro.
  create(dto: CreateNameEntityDto) {
    // Aquí puedes agregar reglas antes de guardar.
    // Ejemplo: validar duplicados, límites, fechas o relaciones.
    return this.repository.create({
      // Mapeamos explícitamente los campos del DTO hacia la base de datos.
      // Esto evita guardar datos que no deberían pasar.
      attribute_1: dto.attribute_1,
      attribute_2: dto.attribute_2,
      attribute_3: dto.attribute_3,
    });
  }

  // Caso de uso: actualizar registro.
  async update(id: string, dto: UpdateNameEntityDto) {
    // Validamos que exista antes de actualizar.
    // Así podemos devolver 404 claro si el id no existe.
    await this.findOne(id);

    // Enviamos al repository los campos ya validados por el DTO.
    return this.repository.update(id, dto);
  }

  // Caso de uso: desactivar registro.
  async remove(id: string) {
    // Validamos que exista antes de desactivar.
    await this.findOne(id);

    // No borramos físicamente: solo cambiamos isActive a false.
    return this.repository.deactivate(id);
  }
}
```

Aquí se ponen reglas de negocio, por ejemplo:

- Validar que un nombre no se repita.
- Validar que un valor no sea negativo.
- Validar que una fecha inicial no sea mayor que una fecha final.
- Validar que una relación exista antes de guardar.

## Paso 8: crear controller

Archivo:

```text
src/name_entities/name_entities.controller.ts
```

Plantilla:

```ts
// Decoradores HTTP de NestJS.
// Body lee el JSON del request.
// Param lee datos de la URL, por ejemplo :id.
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';

// DTOs usados para validar el body de POST y PATCH.
import { CreateNameEntityDto } from './dto/create-name_entity.dto';
import { UpdateNameEntityDto } from './dto/update-name_entity.dto';

// Service que contiene la lógica del módulo.
import { NameEntitiesService } from './name_entities.service';

// Todas las rutas empiezan con /name_entities.
// Si main.ts tiene app.setGlobalPrefix('api/v1'), la ruta final será /api/v1/name_entities.
// Reemplaza 'name_entities' por la ruta real de tu entidad.
@Controller('name_entities')
export class NameEntitiesController {
  // El controller recibe el service para delegar la lógica.
  // Aquí no deberían ir consultas directas a Prisma.
  constructor(private readonly service: NameEntitiesService) {}

  // POST /api/v1/name_entities
  // Crea un registro nuevo.
  @Post()
  create(@Body() dto: CreateNameEntityDto) {
    // @Body() toma el JSON enviado por Postman o Angular.
    // CreateNameEntityDto valida ese JSON antes de entrar al service.
    return this.service.create(dto);
  }

  // GET /api/v1/name_entities
  // Lista registros.
  @Get()
  findMany() {
    return this.service.findMany();
  }

  // GET /api/v1/name_entities/:id
  // Busca un registro específico.
  @Get(':id')
  findOne(@Param('id') id: string) {
    // @Param('id') toma el valor que viene en la URL.
    return this.service.findOne(id);
  }

  // PATCH /api/v1/name_entities/:id
  // Actualiza parcialmente un registro.
  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateNameEntityDto) {
    // UpdateNameEntityDto permite enviar solo los campos que se quieren cambiar.
    return this.service.update(id, dto);
  }

  // DELETE /api/v1/name_entities/:id
  // En esta plantilla no borra físicamente; desactiva.
  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.service.remove(id);
  }
}
```

## Paso 9: registrar el repository en el module

Archivo:

```text
src/name_entities/name_entities.module.ts
```

Plantilla:

```ts
// Module permite agrupar controller, service y providers relacionados.
import { Module } from '@nestjs/common';

// PrismaModule exporta PrismaService.
// Sin este import, el repository no podrá usar la base de datos.
import { PrismaModule } from '../prisma/prisma.module';

// Piezas propias del nuevo módulo.
import { NameEntitiesController } from './name_entities.controller';
import { NameEntitiesRepository } from './name_entities.repository';
import { NameEntitiesService } from './name_entities.service';

@Module({
  // imports trae módulos externos que este módulo necesita.
  imports: [PrismaModule],

  // controllers expone las rutas HTTP de este módulo.
  controllers: [NameEntitiesController],

  // providers registra clases que NestJS puede inyectar.
  // El service usa el repository, y el repository usa PrismaService.
  providers: [NameEntitiesService, NameEntitiesRepository],
})
export class NameEntitiesModule {}
```

Revisa:

- Que `PrismaModule` esté importado.
- Que el controller esté en `controllers`.
- Que service y repository estén en `providers`.

## Paso 10: registrar el módulo en AppModule

Abre:

```text
src/app.module.ts
```

Agrega el módulo nuevo:

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

// Módulos que ya existían en el proyecto.
import { AuthModule } from './auth/auth.module';
import { envValidationSchema } from './config/env.validation';
import { ExistingModule } from './existing/existing.module';

// Nuevo módulo que acabas de crear.
import { NameEntitiesModule } from './name_entities/name_entities.module';

@Module({
  imports: [
    // Configuración global del proyecto.
    ConfigModule.forRoot({
      isGlobal: true,
      cache: true,
      validationSchema: envValidationSchema,
    }),

    // Módulo existente del proyecto.
    // No borres módulos anteriores; solo agrega el nuevo.
    ExistingModule,

    // AuthModule mantiene login, JWT y protección global de rutas.
    AuthModule,

    // Registrar aquí el módulo nuevo hace que NestJS cargue sus rutas.
    // Si no lo agregas, /api/v1/name_entities responderá 404.
    NameEntitiesModule,
  ],
})
export class AppModule {}
```

Nota: si tu proyecto ya tiene otros módulos, no los borres. Solo agrega el nuevo módulo en `imports`.

## Paso 11: probar desde Postman

Recuerda que, después de autenticación, las rutas quedan protegidas por el guard global. Por eso debes enviar:

```text
Authorization: Bearer ACCESS_TOKEN_AQUI
```

### Crear registro

| Campo | Valor |
| --- | --- |
| Método | `POST` |
| URL | `http://localhost:3000/api/v1/name_entities` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "attribute_1": "valor de ejemplo",
  "attribute_2": "valor opcional",
  "attribute_3": 10
}
```

### Listar registros

| Campo | Valor |
| --- | --- |
| Método | `GET` |
| URL | `http://localhost:3000/api/v1/name_entities` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

### Buscar por id

| Campo | Valor |
| --- | --- |
| Método | `GET` |
| URL | `http://localhost:3000/api/v1/name_entities/ID_DEL_REGISTRO` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

### Actualizar registro

| Campo | Valor |
| --- | --- |
| Método | `PATCH` |
| URL | `http://localhost:3000/api/v1/name_entities/ID_DEL_REGISTRO` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |
| Body | `raw` -> `JSON` |

Body:

```json
{
  "attribute_1": "nuevo valor",
  "attribute_3": 20
}
```

### Desactivar registro

| Campo | Valor |
| --- | --- |
| Método | `DELETE` |
| URL | `http://localhost:3000/api/v1/name_entities/ID_DEL_REGISTRO` |
| Header | `Authorization: Bearer ACCESS_TOKEN_AQUI` |

## Paso 12: conectar con Angular

Después de probar el backend en Postman, crea en Angular:

```text
src/app/core/models/name_entity.models.ts
src/app/core/services/name_entities.service.ts
src/app/pages/name_entities/name_entities.ts
```

La lógica será similar:

```text
Pantalla Angular -> Service Angular -> Interceptor JWT -> Endpoint NestJS -> Service NestJS -> Repository -> PostgreSQL
```

Antes de crear la pantalla, define:

| Pieza Angular | Qué debe coincidir con NestJS |
| --- | --- |
| Modelo TypeScript | Campos que devuelve el backend |
| Create request | Campos del `CreateNameEntityDto` |
| Update request | Campos del `UpdateNameEntityDto` |
| Service Angular | Endpoints `/api/v1/name_entities` |
| Pantalla | Tabla, formulario y botones según el caso de uso |

## Checklist final

- Modelo creado en `prisma/schema.prisma`.
- Migración ejecutada.
- `npx prisma generate` ejecutado.
- Module generado.
- Controller generado.
- Service generado.
- DTO de creación creado.
- DTO de actualización creado.
- Repository creado.
- Repository registrado en module.
- `PrismaModule` importado en module.
- Module nuevo registrado en `AppModule`.
- Endpoints probados en Postman con token.
- Errores `400`, `401` y `404` entendidos.
- Datos visibles en PostgreSQL.
- Listo para conectar con Angular.

## Errores frecuentes

| Error | Causa probable | Solución |
| --- | --- | --- |
| Prisma no reconoce `this.prisma.nameEntity` | No se ejecutó `npx prisma generate` o el nombre no coincide | Ejecuta generate y revisa el nombre del modelo |
| `Nest can't resolve dependencies` | Falta registrar repository o importar `PrismaModule` | Revisa `providers` e `imports` del module |
| `404 Not Found` | Ruta mal escrita o módulo no registrado | Revisa controller y `AppModule` |
| `400 Bad Request` | El body no cumple el DTO | Revisa nombres, tipos y validadores |
| `401 Unauthorized` | Falta token o token vencido | Inicia sesión y copia el access token |
| Campo llega como string pero debería ser número | Postman o Angular está enviando el tipo incorrecto | Envía número real en JSON, sin comillas |
