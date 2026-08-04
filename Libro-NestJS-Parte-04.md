# Capítulo 14

## Testing

### Explicación conceptual

Testing en una API profesional no es un lujo. Es la forma de proteger reglas de negocio cuando el proyecto crece. NestJS nace con Jest configurado y preparado para pruebas unitarias y end-to-end.

Hay dos niveles que usaremos:

| Tipo | Qué prueba | Uso recomendado |
| --- | --- | --- |
| Unitario | Una clase aislada, como `UsersService` | Validar reglas sin base de datos real |
| Integración/E2E | La API levantada y peticiones HTTP reales | Validar rutas, pipes, guards y módulos integrados |

## Unitarios

### Explicación conceptual

Una prueba unitaria debe aislar la clase bajo prueba. Si probamos `UsersService`, no necesitamos PostgreSQL real. Simulamos `UsersRepository` y `ConfigService`.

### Archivo: `src/users/users.service.spec.ts`

```ts
import { ConflictException, NotFoundException } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import { ConfigService } from '@nestjs/config';
import { UsersRepository } from './users.repository';
import { UsersService } from './users.service';

describe('UsersService', () => {
  let service: UsersService;
  const repository = {
    findMany: jest.fn(),
    findById: jest.fn(),
    findByEmailWithPassword: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
    deactivate: jest.fn(),
  };

  beforeEach(async () => {
    jest.clearAllMocks();

    const moduleRef = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: UsersRepository,
          useValue: repository,
        },
        {
          provide: ConfigService,
          useValue: {
            getOrThrow: jest.fn().mockReturnValue(10),
          },
        },
      ],
    }).compile();

    service = moduleRef.get(UsersService);
  });

  it('lanza NotFoundException cuando el usuario no existe', async () => {
    repository.findById.mockResolvedValue(null);

    await expect(service.findOne('missing-id')).rejects.toBeInstanceOf(
      NotFoundException,
    );
  });

  it('lanza ConflictException cuando el correo ya existe', async () => {
    repository.findByEmailWithPassword.mockResolvedValue({
      id: 'user-1',
      email: 'ana@example.com',
    });

    await expect(
      service.create({
        email: 'ana@example.com',
        name: 'Ana',
        password: 'Secret123',
      }),
    ).rejects.toBeInstanceOf(ConflictException);
  });
});
```

Explicación:

- `Test.createTestingModule` crea un módulo de prueba.
- `UsersRepository` se reemplaza por un mock.
- `ConfigService` se reemplaza por un objeto simple.
- No se toca PostgreSQL.
- Probamos comportamiento, no implementación interna.

### Comando: ejecutar pruebas unitarias

```bash
npm run test
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Ejecuta pruebas Jest |
| Qué genera | Reporte en consola |
| Qué archivos crea | Ninguno salvo caché interna |
| Por qué existe | Verifica unidades de código |
| Cuándo usarlo | Durante desarrollo y en CI |
| Errores comunes | Mocks mal configurados, imports incorrectos, tests acoplados al orden |

## Integración

### Explicación conceptual

Las pruebas de integración verifican que varias piezas funcionen juntas. En NestJS, una prueba E2E levanta la app y hace peticiones HTTP con `supertest`.

Ejemplo NestJS E2E:

```ts
await request(app.getHttpServer())
  .post('/api/v1/auth/login')
  .send({ email: 'ana@example.com', password: 'Secret123' })
  .expect(200);
```

### Archivo: `test/auth.e2e-spec.ts`

```ts
import { INestApplication, ValidationPipe } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Auth E2E', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleRef.createNestApplication();
    app.setGlobalPrefix('api/v1');
    app.useGlobalPipes(
      new ValidationPipe({
        whitelist: true,
        forbidNonWhitelisted: true,
        transform: true,
      }),
    );

    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('rechaza login con email inválido', async () => {
    await request(app.getHttpServer())
      .post('/api/v1/auth/login')
      .send({
        email: 'no-es-email',
        password: 'Secret123',
      })
      .expect(400);
  });
});
```

Explicación:

- Levanta la app en memoria.
- Aplica prefijo y pipes igual que producción.
- Envía una petición HTTP real.
- Verifica status code.

### Comando: ejecutar pruebas E2E

```bash
npm run test:e2e
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Ejecuta pruebas end-to-end |
| Qué genera | Reporte de pruebas de integración |
| Qué archivos crea | Ninguno permanente |
| Por qué existe | Verifica módulos integrados y rutas HTTP |
| Cuándo usarlo | Antes de merge y despliegue |
| Errores comunes | Base de datos no preparada, `.env.test` faltante, datos sucios entre tests |

### Comando: cobertura

```bash
npm run test:cov
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Ejecuta pruebas y mide cobertura |
| Qué genera | Reporte de cobertura |
| Qué archivos crea | Carpeta `coverage` |
| Por qué existe | Ayuda a detectar zonas no probadas |
| Cuándo usarlo | En revisión de calidad |
| Errores comunes | Obsesionarse con porcentaje y olvidar valor real de pruebas |

## Buenas prácticas

- Prueba services con mocks.
- Prueba endpoints críticos con E2E.
- Usa base de datos separada para tests.
- Limpia datos entre pruebas.
- No hagas mocks de todo en E2E.
- Prioriza reglas de negocio y seguridad.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Tests dependen del orden | Datos compartidos | Preparar/limpiar estado |
| Unit tests usan DB real | Mala frontera | Mockear repository |
| E2E sin pipes globales | App de test distinta a real | Configurar igual que `main.ts` |
| Cobertura alta pero sin asserts útiles | Tests superficiales | Probar comportamiento observable |

## Ejercicios

1. Prueba que `UsersService.findOne` retorna usuario existente.
2. Prueba que `POST /auth/login` rechaza password corto.
3. Prueba que `/auth/me` rechaza request sin token.
4. Crea una base `.env.test`.

## Conclusiones

Testing en NestJS se apoya en la misma arquitectura que venimos construyendo. Si controller, service y repository están separados, probar deja de ser una pelea y se convierte en una consecuencia natural del diseño.

# Capítulo 15

## Despliegue

### Explicación conceptual

Desplegar una API NestJS significa llevar un proceso Node.js compilado a un servidor o plataforma. El flujo profesional incluye build TypeScript, proceso Node, variables de entorno, migraciones Prisma, reverse proxy, HTTPS y logs.

## PM2

PM2 administra procesos Node.js en servidores tradicionales. No es obligatorio si usas Docker, Kubernetes, Render, Fly.io, Railway, ECS o plataformas administradas, pero es útil para VPS.

### Comando: compilar

```bash
npm run build
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Compila TypeScript a JavaScript |
| Qué genera | Carpeta `dist` |
| Qué archivos crea | Archivos compilados en `dist` |
| Por qué existe | Producción ejecuta JavaScript compilado |
| Cuándo usarlo | Antes de arrancar en producción |
| Errores comunes | Errores TypeScript, Prisma Client no generado, imports rotos |

### Comando: instalar PM2

```bash
npm install -g pm2
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala administrador de procesos Node |
| Qué genera | Comando global `pm2` |
| Qué archivos crea | Archivos globales npm |
| Por qué existe | Mantiene la API viva y facilita logs/restarts |
| Cuándo usarlo | En VPS sin contenedor orquestado |
| Errores comunes | Permisos globales, PATH, usar PM2 dentro de Docker sin necesidad |

### Archivo: `ecosystem.config.js`

```js
module.exports = {
  apps: [
    {
      name: 'api-profesional-nest',
      script: 'dist/main.js',
      instances: 1,
      exec_mode: 'fork',
      env: {
        NODE_ENV: 'production',
      },
    },
  ],
};
```

### Comando: iniciar con PM2

```bash
pm2 start ecosystem.config.js
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Arranca la API como proceso administrado |
| Qué genera | Proceso registrado en PM2 |
| Qué archivos crea | Estado interno de PM2 |
| Por qué existe | Reinicia proceso si falla y centraliza logs |
| Cuándo usarlo | Después de build y variables configuradas |
| Errores comunes | `dist/main.js` no existe, `.env` no cargado, puerto ocupado |

## Nginx

Nginx actuará como reverse proxy. Recibe tráfico en 80/443 y lo envía a NestJS en 3000.

### Archivo: `/etc/nginx/sites-available/api-profesional`

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Explicación:

- `server_name` apunta al dominio.
- `proxy_pass` redirige a Node local.
- Headers preservan IP y protocolo original.

## HTTPS

HTTPS no es opcional en una API con JWT. Sin HTTPS, tokens pueden exponerse en tránsito.

### Comando: instalar certificado con Certbot

```bash
sudo certbot --nginx -d api.example.com
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Solicita y configura certificado TLS para Nginx |
| Qué genera | Certificados y configuración HTTPS |
| Qué archivos crea | Archivos bajo `/etc/letsencrypt` |
| Por qué existe | Protege tráfico HTTP |
| Cuándo usarlo | Después de apuntar DNS al servidor |
| Errores comunes | DNS no propagado, puerto 80 bloqueado, dominio incorrecto |

## Variables

En producción:

```dotenv
NODE_ENV=production
PORT=3000
APP_URL=https://api.example.com
DATABASE_URL=postgresql://user:strong-password@db-host:5432/api_profesional?schema=public
JWT_ACCESS_SECRET=un-secreto-largo-real
JWT_REFRESH_SECRET=otro-secreto-largo-real
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
BCRYPT_SALT_ROUNDS=12
UPLOAD_DIR=/var/www/api-profesional/uploads
LOG_LEVEL=log
```

Buenas prácticas:

- Secretos reales generados con herramienta segura.
- Base de datos con usuario de privilegios limitados.
- `.env` fuera del repositorio.
- Rotación planificada.
- Backups de PostgreSQL.

## Logs

### Explicación conceptual

Logs responden: ¿qué pasó, cuándo, para quién y con qué resultado? En producción no basta con `console.log`. NestJS trae `Logger`, y puedes evolucionar a Pino, Winston u observabilidad centralizada.

### Interceptor de logs

Archivo: `src/common/interceptors/request-logging.interceptor.ts`

```ts
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  Logger,
  NestInterceptor,
} from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class RequestLoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(RequestLoggingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const request = context.switchToHttp().getRequest();
    const startedAt = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - startedAt;
        this.logger.log(
          `${request.method} ${request.originalUrl} ${duration}ms requestId=${request.headers['x-request-id'] ?? '-'}`,
        );
      }),
    );
  }
}
```

Registrar en `main.ts`:

```ts
app.useGlobalInterceptors(new RequestLoggingInterceptor());
```

## Buenas prácticas

- No loggear passwords ni tokens.
- Incluir request id.
- Separar logs de aplicación y access logs de Nginx.
- Enviar logs a una plataforma central si hay múltiples instancias.
- Alertar por errores 5xx y latencia alta.

## Errores comunes

| Error | Riesgo | Solución |
| --- | --- | --- |
| Ejecutar TypeScript en producción | Menor reproducibilidad | Ejecutar `dist/main.js` |
| No correr migraciones | App y DB incompatibles | `prisma migrate deploy` |
| Sin HTTPS | Tokens expuestos | Nginx + TLS |
| Logs con secretos | Incidente de seguridad | Enmascarar |
| PM2 y Docker duplicados sin razón | Operación confusa | Elegir modelo de runtime |

## Ejercicios

1. Crea un `ecosystem.config.js`.
2. Documenta tus variables de producción.
3. Configura Nginx para tu dominio.
4. Explica cuándo preferirías Docker sobre PM2.

## Conclusiones

Despliegue no es solo "que prenda". Es construir un camino repetible: build, variables, migraciones, proceso, proxy, HTTPS y logs.

# Capítulo 16

## Proyecto final

### Construir una API completa

En este capítulo conectamos las piezas restantes del proyecto: clientes, categorías, productos, pedidos, upload de archivos, middleware, interceptors y exception filters.

## Generar módulos restantes

### Comando: generar recursos

```bash
nest generate resource customers --no-spec
nest generate resource categories --no-spec
nest generate resource products --no-spec
nest generate resource orders --no-spec
nest generate resource files --no-spec
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Genera estructura REST para módulos de negocio |
| Qué genera | Controllers, services, modules, DTOs y entidades base |
| Qué archivos crea | Carpetas bajo `src/customers`, `src/categories`, `src/products`, `src/orders`, `src/files` |
| Por qué existe | Acelera scaffolding repetitivo |
| Cuándo usarlo | Después de tener Prisma, auth y roles |
| Errores comunes | Dejar entidades generadas sin adaptar, olvidar importar PrismaModule, rutas no protegidas |

## Middleware de request id

Archivo: `src/common/middleware/request-id.middleware.ts`

```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { randomUUID } from 'node:crypto';
import { NextFunction, Request, Response } from 'express';

@Injectable()
export class RequestIdMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const requestId = req.headers['x-request-id']?.toString() ?? randomUUID();
    req.headers['x-request-id'] = requestId;
    res.setHeader('x-request-id', requestId);
    next();
  }
}
```

Registrar en `AppModule`:

```ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { RequestIdMiddleware } from './common/middleware/request-id.middleware';

@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(RequestIdMiddleware).forRoutes('*');
  }
}
```

## Exception Filter global

Archivo: `src/common/filters/global-exception.filter.ts`

```ts
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
} from '@nestjs/common';
import { Prisma } from '../../generated/prisma/client';
import { Response } from 'express';

@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest();

    const status = this.resolveStatus(exception);
    const message = this.resolveMessage(exception);

    response.status(status).json({
      statusCode: status,
      message,
      path: request.originalUrl,
      requestId: request.headers['x-request-id'] ?? null,
      timestamp: new Date().toISOString(),
    });
  }

  private resolveStatus(exception: unknown) {
    if (exception instanceof HttpException) {
      return exception.getStatus();
    }

    if (exception instanceof Prisma.PrismaClientKnownRequestError) {
      if (exception.code === 'P2002') {
        return HttpStatus.CONFLICT;
      }

      if (exception.code === 'P2025') {
        return HttpStatus.NOT_FOUND;
      }
    }

    return HttpStatus.INTERNAL_SERVER_ERROR;
  }

  private resolveMessage(exception: unknown) {
    if (exception instanceof HttpException) {
      const response = exception.getResponse();
      return typeof response === 'string'
        ? response
        : (response as { message?: string | string[] }).message ?? exception.message;
    }

    if (exception instanceof Prisma.PrismaClientKnownRequestError) {
      if (exception.code === 'P2002') {
        return 'Registro duplicado';
      }

      if (exception.code === 'P2025') {
        return 'Registro no encontrado';
      }
    }

    return 'Error interno del servidor';
  }
}
```

Registrar en `main.ts`:

```ts
app.useGlobalFilters(new GlobalExceptionFilter());
```

## Interceptor de respuesta

Archivo: `src/common/interceptors/response.interceptor.ts`

```ts
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  NestInterceptor,
} from '@nestjs/common';
import { map, Observable } from 'rxjs';

@Injectable()
export class ResponseInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const request = context.switchToHttp().getRequest();

    return next.handle().pipe(
      map((data) => ({
        data,
        meta: {
          requestId: request.headers['x-request-id'] ?? null,
          timestamp: new Date().toISOString(),
        },
      })),
    );
  }
}
```

Explicación:

- Estandariza respuestas.
- Agrega metadata sin ensuciar controllers.
- Centraliza la forma de respuesta sin ensuciar controllers ni services.

## Clientes

### DTOs

Archivo: `src/customers/dto/create-customer.dto.ts`

```ts
import { IsEmail, IsOptional, IsString, MinLength } from 'class-validator';

export class CreateCustomerDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsOptional()
  @IsEmail()
  email?: string;

  @IsOptional()
  @IsString()
  phone?: string;

  @IsOptional()
  @IsString()
  document?: string;
}
```

Archivo: `src/customers/dto/update-customer.dto.ts`

```ts
import { IsEmail, IsOptional, IsString, MinLength } from 'class-validator';

export class UpdateCustomerDto {
  @IsOptional()
  @IsString()
  @MinLength(2)
  name?: string;

  @IsOptional()
  @IsEmail()
  email?: string;

  @IsOptional()
  @IsString()
  phone?: string;

  @IsOptional()
  @IsString()
  document?: string;
}
```

### Service

Archivo: `src/customers/customers.service.ts`

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { CreateCustomerDto } from './dto/create-customer.dto';
import { UpdateCustomerDto } from './dto/update-customer.dto';

@Injectable()
export class CustomersService {
  constructor(private readonly prisma: PrismaService) {}

  create(dto: CreateCustomerDto) {
    return this.prisma.customer.create({ data: dto });
  }

  findMany() {
    return this.prisma.customer.findMany({
      orderBy: { createdAt: 'desc' },
    });
  }

  async findOne(id: string) {
    const customer = await this.prisma.customer.findUnique({ where: { id } });

    if (!customer) {
      throw new NotFoundException('Cliente no encontrado');
    }

    return customer;
  }

  async update(id: string, dto: UpdateCustomerDto) {
    await this.findOne(id);
    return this.prisma.customer.update({ where: { id }, data: dto });
  }

  async remove(id: string) {
    await this.findOne(id);
    return this.prisma.customer.delete({ where: { id } });
  }
}
```

## Categorías

### Utilidad slug

Archivo: `src/common/utils/slugify.ts`

```ts
export function slugify(value: string) {
  return value
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '');
}
```

### DTO y service

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { IsString, MinLength } from 'class-validator';
import { slugify } from '../common/utils/slugify';
import { PrismaService } from '../prisma/prisma.service';

export class CreateCategoryDto {
  @IsString()
  @MinLength(2)
  name: string;
}

@Injectable()
export class CategoriesService {
  constructor(private readonly prisma: PrismaService) {}

  create(dto: CreateCategoryDto) {
    return this.prisma.category.create({
      data: {
        name: dto.name,
        slug: slugify(dto.name),
      },
    });
  }

  findMany() {
    return this.prisma.category.findMany({
      orderBy: { name: 'asc' },
    });
  }

  async findOne(id: string) {
    const category = await this.prisma.category.findUnique({ where: { id } });

    if (!category) {
      throw new NotFoundException('Categoría no encontrada');
    }

    return category;
  }
}
```

Explicación:

- El slug se calcula en backend, no se confía al cliente.
- La restricción `@unique` de Prisma protege duplicados.
- El filter global convierte `P2002` en 409.

## Productos

### DTO

```ts
import { IsBoolean, IsInt, IsNumberString, IsOptional, IsString, Min, MinLength } from 'class-validator';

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

### Service

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { slugify } from '../common/utils/slugify';
import { PrismaService } from '../prisma/prisma.service';
import { CreateProductDto, UpdateProductDto } from './dto/product.dto';

@Injectable()
export class ProductsService {
  constructor(private readonly prisma: PrismaService) {}

  async create(dto: CreateProductDto) {
    const category = await this.prisma.category.findUnique({
      where: { id: dto.categoryId },
    });

    if (!category) {
      throw new NotFoundException('Categoría no encontrada');
    }

    return this.prisma.product.create({
      data: {
        name: dto.name,
        slug: slugify(dto.name),
        description: dto.description,
        price: dto.price,
        stock: dto.stock,
        categoryId: dto.categoryId,
      },
      include: { category: true },
    });
  }

  findMany() {
    return this.prisma.product.findMany({
      where: { isActive: true },
      include: { category: true },
      orderBy: { createdAt: 'desc' },
    });
  }

  async findOne(id: string) {
    const product = await this.prisma.product.findUnique({
      where: { id },
      include: { category: true },
    });

    if (!product) {
      throw new NotFoundException('Producto no encontrado');
    }

    return product;
  }

  async update(id: string, dto: UpdateProductDto) {
    await this.findOne(id);

    return this.prisma.product.update({
      where: { id },
      data: {
        ...dto,
        slug: dto.name ? slugify(dto.name) : undefined,
      },
      include: { category: true },
    });
  }
}
```

## Pedidos

### DTO

```ts
import { Type } from 'class-transformer';
import {
  ArrayMinSize,
  IsArray,
  IsInt,
  IsString,
  Min,
  ValidateNested,
} from 'class-validator';

export class CreateOrderItemDto {
  @IsString()
  productId: string;

  @IsInt()
  @Min(1)
  quantity: number;
}

export class CreateOrderDto {
  @IsString()
  customerId: string;

  @IsArray()
  @ArrayMinSize(1)
  @ValidateNested({ each: true })
  @Type(() => CreateOrderItemDto)
  items: CreateOrderItemDto[];
}
```

### Service

```ts
import { BadRequestException, Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { CreateOrderDto } from './dto/create-order.dto';

@Injectable()
export class OrdersService {
  constructor(private readonly prisma: PrismaService) {}

  create(createdById: string, dto: CreateOrderDto) {
    return this.prisma.$transaction(async (tx) => {
      const customer = await tx.customer.findUnique({
        where: { id: dto.customerId },
      });

      if (!customer) {
        throw new NotFoundException('Cliente no encontrado');
      }

      const productIds = dto.items.map((item) => item.productId);
      const products = await tx.product.findMany({
        where: {
          id: { in: productIds },
          isActive: true,
        },
      });

      if (products.length !== productIds.length) {
        throw new BadRequestException('Uno o más productos no existen');
      }

      let total = 0;
      const itemsToCreate = dto.items.map((item) => {
        const product = products.find((entry) => entry.id === item.productId);

        if (!product) {
          throw new BadRequestException('Producto inválido');
        }

        if (product.stock < item.quantity) {
          throw new BadRequestException(`Stock insuficiente para ${product.name}`);
        }

        const unitPrice = Number(product.price);
        const subtotal = unitPrice * item.quantity;
        total += subtotal;

        return {
          productId: product.id,
          quantity: item.quantity,
          unitPrice: unitPrice.toFixed(2),
          subtotal: subtotal.toFixed(2),
        };
      });

      for (const item of dto.items) {
        await tx.product.update({
          where: { id: item.productId },
          data: {
            stock: {
              decrement: item.quantity,
            },
          },
        });
      }

      return tx.order.create({
        data: {
          customerId: dto.customerId,
          createdById,
          status: 'CONFIRMED',
          total: total.toFixed(2),
          items: {
            create: itemsToCreate,
          },
        },
        include: {
          customer: true,
          createdBy: {
            select: {
              id: true,
              email: true,
              name: true,
            },
          },
          items: {
            include: {
              product: true,
            },
          },
        },
      });
    });
  }
}
```

Explicación:

- La creación de pedido es transaccional.
- El cliente no envía `total`; el backend lo calcula.
- Se valida que el cliente exista.
- Se valida que los productos existan y estén activos.
- Se valida stock.
- Se descuenta stock dentro de la misma transacción.

Nota profesional: para dinero de alta criticidad, usa una librería decimal explícita o almacena centavos como entero. El schema usa `Decimal`; el ejemplo mantiene la implementación sencilla para enseñar el flujo.

### Controller

```ts
import { Body, Controller, Post } from '@nestjs/common';
import { Roles } from '../common/decorators/roles.decorator';
import { CurrentUser } from '../auth/decorators/current-user.decorator';
import type { AuthenticatedUser } from '../auth/types/authenticated-user.type';
import { CreateOrderDto } from './dto/create-order.dto';
import { OrdersService } from './orders.service';

@Controller('orders')
export class OrdersController {
  constructor(private readonly ordersService: OrdersService) {}

  @Roles('ADMIN', 'SUPERVISOR', 'USER')
  @Post()
  create(@CurrentUser() user: AuthenticatedUser, @Body() dto: CreateOrderDto) {
    return this.ordersService.create(user.id, dto);
  }
}
```

## Upload de archivos

### Comando: instalar tipos Multer

```bash
npm install --save-dev @types/multer
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Agrega tipos TypeScript para archivos subidos |
| Qué genera | Dependencia de desarrollo |
| Qué archivos crea | Modifica npm files |
| Por qué existe | Permite usar `Express.Multer.File` con tipado |
| Cuándo usarlo | Antes de tipar endpoints de upload |
| Errores comunes | Falta de carpeta destino, tamaño excesivo, mimetype no validado |

### Controller de archivos

Archivo: `src/files/files.controller.ts`

```ts
import {
  Controller,
  MaxFileSizeValidator,
  ParseFilePipe,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import { diskStorage } from 'multer';
import { extname } from 'node:path';
import { mkdirSync } from 'node:fs';
import { randomUUID } from 'node:crypto';
import { FilesService } from './files.service';

@Controller('files')
export class FilesController {
  constructor(private readonly filesService: FilesService) {}

  @Post('upload')
  @UseInterceptors(
    FileInterceptor('file', {
      storage: diskStorage({
        destination: (_req, _file, callback) => {
          const uploadDir = process.env.UPLOAD_DIR ?? 'uploads';
          mkdirSync(uploadDir, { recursive: true });
          callback(null, uploadDir);
        },
        filename: (_req, file, callback) => {
          const filename = `${randomUUID()}${extname(file.originalname)}`;
          callback(null, filename);
        },
      }),
    }),
  )
  upload(
    @UploadedFile(
      new ParseFilePipe({
        validators: [new MaxFileSizeValidator({ maxSize: 5 * 1024 * 1024 })],
      }),
    )
    file: Express.Multer.File,
  ) {
    return this.filesService.createFromUpload(file);
  }
}
```

### Service de archivos

Archivo: `src/files/files.service.ts`

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class FilesService {
  constructor(private readonly prisma: PrismaService) {}

  createFromUpload(file: Express.Multer.File) {
    return this.prisma.fileAsset.create({
      data: {
        originalName: file.originalname,
        filename: file.filename,
        mimeType: file.mimetype,
        size: file.size,
        path: file.path,
      },
    });
  }
}
```

Explicación:

- El archivo físico se guarda en disco.
- La metadata se guarda en PostgreSQL.
- En producción real podrías cambiar disco local por S3, Azure Blob o Cloudflare R2 encapsulando otro provider.

## Logs de auditoría

Una plantilla profesional suele registrar acciones relevantes.

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class AuditService {
  constructor(private readonly prisma: PrismaService) {}

  record(data: {
    actorId?: string;
    action: string;
    entity: string;
    entityId?: string;
    metadata?: Record<string, unknown>;
  }) {
    return this.prisma.auditLog.create({
      data,
    });
  }
}
```

Esto se puede llamar desde services importantes, por ejemplo al crear pedidos o revocar tokens.

## AppModule final

```ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AuthModule } from './auth/auth.module';
import { CategoriesModule } from './categories/categories.module';
import { CustomersModule } from './customers/customers.module';
import { envValidationSchema } from './config/env.validation';
import { FilesModule } from './files/files.module';
import { OrdersModule } from './orders/orders.module';
import { ProductsModule } from './products/products.module';
import { RequestIdMiddleware } from './common/middleware/request-id.middleware';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      cache: true,
      validationSchema: envValidationSchema,
    }),
    UsersModule,
    AuthModule,
    CustomersModule,
    CategoriesModule,
    ProductsModule,
    OrdersModule,
    FilesModule,
  ],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(RequestIdMiddleware).forRoutes('*');
  }
}
```

## Endpoints finales

| Método | Ruta | Público | Roles |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Sí | Ninguno |
| `POST` | `/api/v1/auth/login` | Sí | Ninguno |
| `POST` | `/api/v1/auth/refresh` | Sí | Ninguno |
| `POST` | `/api/v1/auth/logout` | No | Autenticado |
| `GET` | `/api/v1/auth/me` | No | Autenticado |
| `GET` | `/api/v1/users` | No | `ADMIN` |
| `POST` | `/api/v1/users` | No | `ADMIN` |
| `PATCH` | `/api/v1/users/:id` | No | `ADMIN` |
| `DELETE` | `/api/v1/users/:id` | No | `ADMIN` |
| `GET` | `/api/v1/customers` | No | `ADMIN`, `SUPERVISOR` |
| `POST` | `/api/v1/customers` | No | `ADMIN`, `SUPERVISOR` |
| `GET` | `/api/v1/categories` | No | Autenticado |
| `POST` | `/api/v1/categories` | No | `ADMIN` |
| `GET` | `/api/v1/products` | No | Autenticado |
| `POST` | `/api/v1/products` | No | `ADMIN`, `SUPERVISOR` |
| `POST` | `/api/v1/orders` | No | `ADMIN`, `SUPERVISOR`, `USER` |
| `POST` | `/api/v1/files/upload` | No | Autenticado |

## Buenas prácticas

- Usa transacciones para operaciones multitabla.
- Calcula totales en backend.
- Valida permisos en API.
- Mantén uploads fuera del repositorio.
- Centraliza errores y respuestas.
- Registra auditoría de acciones sensibles.
- No permitas que clientes definan campos internos como `createdById`, `total` o `passwordHash`.

## Errores comunes

| Error | Consecuencia | Solución |
| --- | --- | --- |
| Crear pedido sin transacción | Stock y pedido pueden quedar inconsistentes | Usar `$transaction` |
| Guardar archivos sin validar tamaño | Riesgo operativo | `ParseFilePipe` y validadores |
| Exponer Swagger sin auth en producción | Información sensible | Proteger `/docs` o limitar ambiente |
| Logs sin request id | Difícil rastrear incidentes | Middleware de request id |
| Productos sin índice por categoría | Consultas lentas | `@@index([categoryId])` |

## Ejercicios

1. Agrega endpoint para cambiar estado de pedido.
2. Crea auditoría cuando se confirma un pedido.
3. Cambia upload local por un provider simulado `StorageService`.
4. Agrega paginación a productos.
5. Agrega filtro por categoría.

## Conclusiones

El proyecto final ya contiene las piezas que pediste: login, registro, JWT, refresh token, roles, usuarios, clientes, productos, categorías, pedidos, variables, Prisma, PostgreSQL, Swagger, Docker, validaciones, guards, middleware, interceptors, exception filters, upload de archivos, logs y arquitectura limpia.

No es solo una API. Es una plantilla de decisiones.

# Capítulo 17

## Repaso integral de NestJS

### Explicación conceptual

Este capítulo cierra el libro con una visión integrada de NestJS. Ya no veremos piezas aisladas: veremos cómo se conectan para formar una plantilla profesional de API.

NestJS funciona bien cuando respetas sus fronteras principales: módulos para organizar dominios, controllers para HTTP, services para casos de uso, repositories para persistencia, DTOs para entrada, guards para autorización, pipes para validación, interceptors para comportamiento transversal y filters para errores.

## Mapa completo de conceptos

| Concepto | Responsabilidad | Uso recomendado | Error común |
| --- | --- | --- | --- |
| `main.ts` | Punto de arranque | Configurar prefijo global, pipes, filters, interceptors, Swagger y puerto | Meter reglas de negocio |
| `AppModule` | Módulo raíz | Importar módulos de dominio y configuración global | Convertirlo en archivo gigante |
| Module | Frontera de composición | Agrupar controller, service, repository y providers relacionados | Exportar todo sin criterio |
| Controller | Entrada HTTP | Recibir `Body`, `Param`, `Query` y delegar | Consultar Prisma directamente |
| Service | Caso de uso | Validar reglas, coordinar repositorios y transacciones | Depender de detalles HTTP |
| Repository | Persistencia | Encapsular Prisma y `select/include` seguros | Esconder lógica de negocio |
| DTO | Contrato de entrada | Validar payloads con `class-validator` | Reutilizar modelos de base de datos |
| Pipe | Validación/transformación | Activar `ValidationPipe` global | Creer que los decoradores validan solos |
| Guard | Autenticación/autorización | Proteger rutas JWT y roles | Usarlo para transformar respuestas |
| Decorator | Metadata declarativa | `@Public`, `@Roles`, `@CurrentUser` | Confundir metadata con ejecución |
| Interceptor | Lógica alrededor del handler | Logs, métricas, serialización, respuesta estándar | Poner reglas de negocio |
| Exception Filter | Formato de errores | Convertir excepciones en JSON consistente | Exponer stack traces en producción |
| Middleware | Trabajo HTTP previo | Request id, CORS especial, lectura de headers | Poner autorización compleja |
| PrismaService | Cliente de base de datos | Centralizar conexión a PostgreSQL | Crear múltiples clientes manualmente |
| Prisma Schema | Modelo de datos | Definir tablas, relaciones, enums e índices | Olvidar migraciones |
| Swagger | Contrato OpenAPI | Documentar endpoints, DTOs y auth | Dejar documentación incompleta |
| Docker | Entorno reproducible | API, PostgreSQL, variables y volúmenes | Usar `localhost` entre contenedores |
| Testing | Protección de comportamiento | Unit tests para services y E2E para rutas críticas | Probar solo casos felices |

## Arquitectura final recomendada

```text
src/
  auth/
    decorators/
    dto/
    guards/
    strategies/
    auth.controller.ts
    auth.module.ts
    auth.repository.ts
    auth.service.ts
  common/
    decorators/
    filters/
    guards/
    interceptors/
    middleware/
    utils/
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
  app.module.ts
  main.ts
```

Esta estructura no pretende ser decorativa. Cada carpeta responde a una responsabilidad. Si un archivo no tiene una razón clara para estar en una capa, probablemente está en el lugar equivocado.

## Flujo completo de una petición protegida

```mermaid
flowchart TD
    A["Cliente envía Authorization Bearer token"] --> B["Middleware agrega request id"]
    B --> C["JwtAuthGuard valida token"]
    C --> D["RolesGuard valida rol requerido"]
    D --> E["ValidationPipe valida DTO"]
    E --> F["Controller recibe datos limpios"]
    F --> G["Service ejecuta caso de uso"]
    G --> H["Repository consulta Prisma"]
    H --> I["PostgreSQL persiste datos"]
    I --> J["Interceptor envuelve respuesta"]
    J --> K["Cliente recibe JSON estándar"]
```

Si ocurre un error, el `GlobalExceptionFilter` toma el control y responde con un formato consistente.

## Checklist de producción

Antes de usar la plantilla en un proyecto real, revisa:

- Variables validadas con `ConfigModule` y Joi.
- Secretos JWT largos y distintos para access y refresh.
- `ValidationPipe` global con `whitelist`, `forbidNonWhitelisted` y `transform`.
- Contraseñas y refresh tokens guardados como hash.
- Rutas públicas marcadas explícitamente con `@Public()`.
- Roles aplicados con `@Roles()` y `RolesGuard`.
- Prisma migrations versionadas.
- Seeds idempotentes.
- Swagger configurado y protegido según ambiente.
- Dockerfile y `docker-compose.yml` probados.
- Tests unitarios para services críticos.
- Tests E2E para auth y endpoints sensibles.
- Logs sin passwords ni tokens.
- Request id visible en respuestas y logs.
- HTTPS obligatorio en producción.
- Backups de PostgreSQL planificados.

## Ejercicios finales

1. Agrega paginación a usuarios, clientes y productos.
2. Crea un `PermissionsGuard` para permisos más finos que roles.
3. Agrega auditoría cuando se crea, actualiza o cancela un pedido.
4. Cambia el upload local por un `StorageService` que pueda reemplazarse por S3 o R2.
5. Agrega pruebas E2E para registro, login, refresh y logout.
6. Documenta respuestas de error en Swagger.
7. Agrega un endpoint `/health` para monitoreo.
8. Define un pipeline CI con instalación, lint, tests, build y migraciones de despliegue.

## Conclusiones

NestJS no es solo una forma de escribir endpoints. Es una forma de organizar una aplicación backend para que sus decisiones sean visibles, testeables y sostenibles.

La plantilla resultante tiene una base sólida: autenticación, autorización, validación, persistencia, documentación, contenedores, pruebas, logs, upload de archivos y separación de capas. Desde aquí puedes construir APIs reales con criterio técnico y capacidad de crecimiento.

## Cierre del libro

Has recorrido el camino completo:

- Entendiste qué es NestJS.
- Instalaste entorno y CLI.
- Aprendiste controller, service, module, provider, DI, decorator, middleware, guard, interceptor, exception filter y pipe.
- Configuraste variables de entorno.
- Instalaste Prisma y PostgreSQL.
- Creaste schema, migraciones, seeders y PrismaService.
- Construiste CRUD de usuarios.
- Definiste DTOs y validaciones.
- Separaste controller, service, repository, Prisma y PostgreSQL.
- Implementaste auth con bcrypt, Passport, JWT y refresh tokens.
- Agregaste roles.
- Documentaste con Swagger.
- Preparaste Docker.
- Escribiste pruebas.
- Revisaste despliegue.
- Completaste módulos de negocio y upload de archivos.

La plantilla resultante no es el final de tu aprendizaje. Es el punto desde el cual puedes construir productos reales con criterio.
