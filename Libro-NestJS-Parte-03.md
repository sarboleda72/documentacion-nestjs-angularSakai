# Capítulo 9

## Autenticación

### Explicación conceptual

Autenticación responde a la pregunta: ¿quién eres? Autorización responde a otra pregunta: ¿qué puedes hacer?

En una API profesional no basta con crear un endpoint `/login`. Necesitamos un sistema completo:

- Registro de usuarios.
- Contraseñas guardadas como hash.
- Verificación de credenciales.
- Access tokens de vida corta.
- Refresh tokens de vida mayor.
- Refresh tokens revocables.
- Rutas protegidas.
- Usuario actual disponible en endpoints.
- Roles para autorización.

En este proyecto usaremos Passport, JWT y bcrypt.

## bcrypt

### Explicación conceptual

bcrypt es una función de hash adaptativa diseñada para contraseñas. No cifra la contraseña: la transforma en un hash no reversible.

| Concepto | Significado |
| --- | --- |
| Hash | Resultado no reversible |
| Salt | Valor aleatorio que evita hashes idénticos para contraseñas iguales |
| Cost factor | Cantidad de trabajo computacional necesario |
| Verificación | Proceso para comprobar si una contraseña coincide con un hash |

Uso básico:

```ts
const hash = await bcrypt.hash(password, 12);
const matches = await bcrypt.compare(password, hash);
```

Explicación:

- `hash` recibe la contraseña original y un costo.
- `compare` verifica contraseña contra hash.
- El password original nunca se guarda.

## Hash

Un hash seguro de contraseña debe ser:

- No reversible.
- Lento de calcular en ataques masivos.
- Configurable en costo.
- Diferente para contraseñas iguales gracias al salt.

No uses SHA-256 directo para contraseñas. SHA-256 es rápido, y para contraseñas eso es una desventaja. bcrypt existe para dificultar ataques por fuerza bruta.

## Passport

Passport es una librería de autenticación basada en estrategias. Una estrategia define cómo autenticar una petición.

Usaremos:

| Estrategia | Uso |
| --- | --- |
| Local strategy | Validar email y password |
| JWT strategy | Validar token Bearer |

NestJS integra Passport con `@nestjs/passport`, lo que permite convertir estrategias en providers y activarlas con guards.

## JWT

JWT significa JSON Web Token. Un JWT firmado contiene claims que el servidor puede verificar.

Payload típico:

```json
{
  "sub": "user-id",
  "email": "ana@example.com",
  "role": "ADMIN",
  "iat": 123456789,
  "exp": 123456999
}
```

Partes de un JWT:

```text
header.payload.signature
```

El cliente lo envía así:

```http
Authorization: Bearer <token>
```

Advertencia: JWT firmado no significa JWT cifrado. No guardes secretos dentro del payload.

## Access Token

El access token debe vivir poco tiempo. Sirve para autorizar peticiones frecuentes sin consultar una sesión persistida en cada request.

Duraciones habituales:

- 5 minutos.
- 15 minutos.
- 30 minutos.

Usaremos `15m`.

## Refresh Token

El refresh token sirve para obtener un nuevo access token cuando el anterior expira. Debe poder revocarse. Por eso lo persistiremos como hash.

Flujo:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as API
    participant DB as PostgreSQL

    C->>A: POST /auth/login email/password
    A->>DB: Verifica usuario y passwordHash
    A->>DB: Guarda hash del refresh token
    A-->>C: accessToken + refreshToken
    C->>A: GET /orders Authorization Bearer accessToken
    A-->>C: Datos protegidos
    C->>A: POST /auth/refresh refreshToken
    A->>DB: Verifica refresh token no revocado
    A-->>C: Nuevos tokens
    C->>A: POST /auth/logout
    A->>DB: Revoca refresh tokens activos
```

## Buenas prácticas

- Access token corto.
- Refresh token más largo, pero revocable.
- Refresh token guardado como hash.
- Secretos distintos para access y refresh.
- HTTPS obligatorio en producción.
- Payload mínimo: `sub`, `email`, `role`.

## Errores comunes

| Error | Riesgo | Solución |
| --- | --- | --- |
| Guardar password plano | Compromiso total si se filtra DB | bcrypt |
| Refresh token no revocable | No hay logout real | Tabla de refresh tokens |
| Access token demasiado largo | Riesgo si se roba | Vida corta |
| Datos sensibles en JWT | El cliente puede leer payload | Payload mínimo |

## Ejercicios

1. Explica diferencia entre autenticación y autorización.
2. Dibuja el flujo de refresh token.
3. Define expiración para access y refresh token.
4. Explica por qué el refresh token debe tratarse como secreto.

## Conclusiones

La autenticación profesional combina varias capas: bcrypt para credenciales, JWT para autorización stateless, refresh tokens para continuidad de sesión y guards para proteger rutas.

# Capítulo 10

## Login

### Explicación conceptual

Implementaremos:

- Registro.
- Login.
- Logout.
- Refresh.
- Current User.

El login usará Passport local strategy. Las rutas protegidas usarán JWT strategy. Los refresh tokens se guardarán hasheados y podrán revocarse.

## Instalación

### Comando: instalar Passport y JWT

```bash
npm install @nestjs/passport passport passport-local @nestjs/jwt passport-jwt
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala integración de Passport, estrategias local/JWT y utilidades JWT |
| Qué genera | Dependencias runtime |
| Qué archivos crea | Modifica `package.json` y lockfile |
| Por qué existe | Passport ejecuta estrategias y JWT firma/verifica tokens |
| Cuándo usarlo | Antes de crear `AuthModule` |
| Errores comunes | Falta strategy específica, secreto faltante, versiones incompatibles |

### Comando: instalar tipos

```bash
npm install --save-dev @types/passport-local @types/passport-jwt
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Agrega tipos TypeScript para Passport |
| Qué genera | Dependencias de desarrollo |
| Qué archivos crea | Modifica archivos npm |
| Por qué existe | Evita `any` innecesario |
| Cuándo usarlo | Al implementar strategies |
| Errores comunes | Tipos no alineados con versiones mayores |

### Comando: generar módulo, controller y service

```bash
nest generate module auth
nest generate controller auth --no-spec
nest generate service auth --no-spec
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Crea estructura base de autenticación |
| Qué genera | Módulo, controller y service |
| Qué archivos crea | Archivos bajo `src/auth` |
| Por qué existe | Separa endpoints y casos de uso |
| Cuándo usarlo | Al iniciar autenticación |
| Errores comunes | No importar `UsersModule`, no registrar strategies |

## DTOs

### Archivo: `src/auth/dto/register.dto.ts`

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

export class RegisterDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(2)
  name: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

### Archivo: `src/auth/dto/login.dto.ts`

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

### Archivo: `src/auth/dto/refresh-token.dto.ts`

```ts
import { IsString } from 'class-validator';

export class RefreshTokenDto {
  @IsString()
  refreshToken: string;
}
```

## Usuario autenticado

### Archivo: `src/auth/types/authenticated-user.type.ts`

```ts
export type AuthenticatedUser = {
  id: string;
  email: string;
  role: 'ADMIN' | 'USER' | 'SUPERVISOR';
};
```

### Archivo: `src/auth/decorators/current-user.decorator.ts`

```ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import type { AuthenticatedUser } from '../types/authenticated-user.type';

export const CurrentUser = createParamDecorator(
  (_data: unknown, context: ExecutionContext): AuthenticatedUser => {
    const request = context.switchToHttp().getRequest();
    return request.user;
  },
);
```

Este decorador evita repetir acceso manual a `request.user` en cada endpoint.

### Archivo: `src/common/decorators/public.decorator.ts`

```ts
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

`@Public()` marcará rutas que no necesitan JWT, como registro, login y refresh.

## Repository

### Archivo: `src/auth/auth.repository.ts`

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class AuthRepository {
  constructor(private readonly prisma: PrismaService) {}

  createRefreshToken(data: {
    id: string;
    userId: string;
    tokenHash: string;
    expiresAt: Date;
  }) {
    return this.prisma.refreshToken.create({ data });
  }

  findRefreshTokenById(id: string) {
    return this.prisma.refreshToken.findUnique({
      where: { id },
      include: { user: true },
    });
  }

  revokeRefreshToken(id: string) {
    return this.prisma.refreshToken.update({
      where: { id },
      data: { revokedAt: new Date() },
    });
  }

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

## Strategies y Guards

### Archivo: `src/auth/strategies/local.strategy.ts`

```ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-local';
import { AuthService } from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy, 'local') {
  constructor(private readonly authService: AuthService) {
    super({
      usernameField: 'email',
      passwordField: 'password',
    });
  }

  async validate(email: string, password: string) {
    const user = await this.authService.validateUser(email, password);

    if (!user) {
      throw new UnauthorizedException('Credenciales inválidas');
    }

    return user;
  }
}
```

### Archivo: `src/auth/guards/local-auth.guard.ts`

```ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

### Archivo: `src/auth/strategies/jwt.strategy.ts`

```ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import type { AuthenticatedUser } from '../types/authenticated-user.type';

type JwtPayload = {
  sub: string;
  email: string;
  role: 'ADMIN' | 'USER' | 'SUPERVISOR';
};

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.getOrThrow<string>('JWT_ACCESS_SECRET'),
    });
  }

  validate(payload: JwtPayload): AuthenticatedUser {
    return {
      id: payload.sub,
      email: payload.email,
      role: payload.role,
    };
  }
}
```

### Archivo: `src/auth/guards/jwt-auth.guard.ts`

```ts
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC_KEY } from '../../common/decorators/public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }
}
```

## AuthService

### Archivo: `src/auth/auth.service.ts`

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
    private readonly usersService: UsersService,
    private readonly authRepository: AuthRepository,
    private readonly jwtService: JwtService,
    private readonly config: ConfigService,
  ) {}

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

  async login(user: AuthenticatedUser) {
    const refreshTokenId = randomUUID();
    const accessTokenExpiresIn =
      this.config.getOrThrow<JwtSignOptions['expiresIn']>('JWT_ACCESS_EXPIRES_IN');
    const refreshTokenExpiresIn =
      this.config.getOrThrow<JwtSignOptions['expiresIn']>('JWT_REFRESH_EXPIRES_IN');

    const accessToken = await this.jwtService.signAsync(
      {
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
        jti: refreshTokenId,
      },
      {
        secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
        expiresIn: refreshTokenExpiresIn,
      },
    );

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

    return {
      accessToken,
      refreshToken,
      tokenType: 'Bearer',
    };
  }

  async refresh(refreshToken: string) {
    try {
      const payload = await this.jwtService.verifyAsync<{ sub: string; jti: string }>(
        refreshToken,
        {
          secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
        },
      );

      const storedToken = await this.authRepository.findRefreshTokenById(payload.jti);

      if (
        !storedToken ||
        storedToken.revokedAt ||
        storedToken.expiresAt <= new Date() ||
        storedToken.userId !== payload.sub
      ) {
        throw new UnauthorizedException('Refresh token inválido');
      }

      const matches = await bcrypt.compare(refreshToken, storedToken.tokenHash);

      if (!matches) {
        throw new UnauthorizedException('Refresh token inválido');
      }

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

  logout(user: AuthenticatedUser) {
    return this.authRepository.revokeActiveTokensByUser(user.id);
  }

  private calculateRefreshExpiration() {
    const expiresIn = this.config.getOrThrow<string>('JWT_REFRESH_EXPIRES_IN');
    const match = /^(\d+)([mhd])$/.exec(expiresIn);

    if (!match) {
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

## AuthController

### Archivo: `src/auth/auth.controller.ts`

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

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Public()
  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  @Public()
  @UseGuards(LocalAuthGuard)
  @HttpCode(HttpStatus.OK)
  @Post('login')
  login(@Body() _dto: LoginDto, @CurrentUser() user: AuthenticatedUser) {
    return this.authService.login(user);
  }

  @Public()
  @HttpCode(HttpStatus.OK)
  @Post('refresh')
  refresh(@Body() dto: RefreshTokenDto) {
    return this.authService.refresh(dto.refreshToken);
  }

  @Post('logout')
  @HttpCode(HttpStatus.OK)
  logout(@CurrentUser() user: AuthenticatedUser) {
    return this.authService.logout(user);
  }

  @Get('me')
  me(@CurrentUser() user: AuthenticatedUser) {
    return user;
  }
}
```

## AuthModule

### Archivo: `src/auth/auth.module.ts`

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
  imports: [UsersModule, PrismaModule, PassportModule, JwtModule.register({})],
  controllers: [AuthController],
  providers: [
    AuthService,
    AuthRepository,
    LocalStrategy,
    JwtStrategy,
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AuthModule {}
```

## Probar login

### Registro

```bash
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"ana@example.com\",\"name\":\"Ana\",\"password\":\"Secret123\"}"
```

### Login

```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"ana@example.com\",\"password\":\"Secret123\"}"
```

### Usuario actual

```bash
curl http://localhost:3000/api/v1/auth/me \
  -H "Authorization: Bearer ACCESS_TOKEN_AQUI"
```

## Buenas prácticas

- Rotar refresh token en cada refresh.
- Revocar tokens al logout.
- Mantener rutas públicas explícitas.
- No devolver hashes.
- No poner secretos en el payload JWT.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Login siempre 401 | `usernameField` no apunta a `email` | Configurar `LocalStrategy` |
| `request.user` vacío | Guard no ejecutado | Revisar `LocalAuthGuard` o JWT guard |
| Refresh reutilizable | No se revoca al usar | Rotar refresh token |
| Tokens no firman | Secretos faltantes | Revisar `.env` |

## Ejercicios

1. Cambia expiración de access token a `5m`.
2. Implementa logout del refresh token actual.
3. Agrega endpoint para revocar todas las sesiones.
4. Explica por qué el refresh token se guarda como hash.

## Conclusiones

La autenticación queda completa: registro, login, refresh, logout y usuario actual. Ahora falta autorización por roles.

# Capítulo 11

## Roles

### Explicación conceptual

Roles definen capacidades generales dentro de la API. En este proyecto usaremos:

- `ADMIN`.
- `USER`.
- `SUPERVISOR`.

Los roles no reemplazan permisos finos, pero son suficientes para proteger muchas rutas administrativas y operativas.

## Administrador

Puede administrar usuarios, categorías, productos y pedidos.

## Usuario

Puede autenticarse, consultar su perfil y ejecutar operaciones permitidas para usuarios normales.

## Supervisor

Puede revisar y operar recursos del negocio sin necesariamente administrar usuarios.

## Decoradores

### Archivo: `src/common/decorators/roles.decorator.ts`

```ts
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: Array<'ADMIN' | 'USER' | 'SUPERVISOR'>) =>
  SetMetadata(ROLES_KEY, roles);
```

El decorador solo declara metadata. La autorización real la hace el guard.

## Guards

### Archivo: `src/common/guards/roles.guard.ts`

```ts
import { CanActivate, ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from '../decorators/roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<
      Array<'ADMIN' | 'USER' | 'SUPERVISOR'>
    >(ROLES_KEY, [context.getHandler(), context.getClass()]);

    if (!requiredRoles?.length) {
      return true;
    }

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    return requiredRoles.includes(user?.role);
  }
}
```

Registrar globalmente:

```ts
{
  provide: APP_GUARD,
  useClass: RolesGuard,
}
```

Ejemplo de controller:

```ts
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';
import { Roles } from '../common/decorators/roles.decorator';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

@Roles('ADMIN')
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

## Buenas prácticas

- Usa roles para permisos amplios.
- Usa servicios de autorización para permisos por recurso.
- No aceptes roles enviados por el cliente como fuente de verdad.
- Mantén access tokens cortos si los roles pueden cambiar.
- Registra auditoría en acciones sensibles.

## Errores comunes

| Error | Riesgo | Solución |
| --- | --- | --- |
| Autorizar solo en frontend | Cualquier cliente puede saltarlo | Autorizar en API |
| Guard de roles antes de JWT | `request.user` no existe | Registrar JWT primero |
| Roles demasiado rígidos | Dificulta reglas finas | Agregar permisos |
| Rutas públicas con roles | Diseño contradictorio | Separar rutas públicas y protegidas |

## Ejercicios

1. Protege productos para `ADMIN` y `SUPERVISOR`.
2. Permite que usuarios autenticados consulten productos.
3. Diseña un permiso `orders:update-status`.
4. Explica cuándo usar rol y cuándo permiso fino.

## Conclusiones

Roles con decorators y guards permiten expresar autorización de forma declarativa. El decorador declara; el guard decide.

# Capítulo 12

## Swagger

### Explicación conceptual

Swagger, basado en OpenAPI, documenta el contrato HTTP de tu API. Permite ver endpoints, probar peticiones, describir DTOs, documentar respuestas y definir autenticación Bearer.

## Instalación

### Comando: instalar Swagger

```bash
npm install @nestjs/swagger swagger-ui-express
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala OpenAPI para NestJS y UI Swagger para Express |
| Qué genera | Dependencias runtime |
| Qué archivos crea | Modifica npm files |
| Por qué existe | Genera documentación desde metadata y DTOs |
| Cuándo usarlo | Desde el inicio de una API pública o interna |
| Errores comunes | No configurar `main.ts`, olvidar BearerAuth, DTO vacío |

## Configuración

### Archivo: `src/main.ts`

```ts
import { ValidationPipe } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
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

  const swaggerConfig = new DocumentBuilder()
    .setTitle('API Profesional NestJS')
    .setDescription('API REST con NestJS, Prisma, PostgreSQL, JWT y roles')
    .setVersion('1.0.0')
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(app, swaggerConfig);
  SwaggerModule.setup('docs', app, document, {
    jsonDocumentUrl: 'docs/json',
  });

  const port = config.getOrThrow<number>('PORT');
  await app.listen(port);
}

bootstrap();
```

## Decoradores

### DTO documentado

```ts
import { ApiProperty } from '@nestjs/swagger';
import { IsEmail, IsString, MinLength } from 'class-validator';

export class LoginDto {
  @ApiProperty({ example: 'ana@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ example: 'Secret123' })
  @IsString()
  @MinLength(8)
  password: string;
}
```

### Controller documentado

```ts
import { Body, Controller, HttpCode, HttpStatus, Post, UseGuards } from '@nestjs/common';
import { ApiOkResponse, ApiTags, ApiUnauthorizedResponse } from '@nestjs/swagger';
import { Public } from '../common/decorators/public.decorator';
import { AuthService } from './auth.service';
import { CurrentUser } from './decorators/current-user.decorator';
import { LoginDto } from './dto/login.dto';
import { LocalAuthGuard } from './guards/local-auth.guard';
import type { AuthenticatedUser } from './types/authenticated-user.type';

@ApiTags('Auth')
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Public()
  @UseGuards(LocalAuthGuard)
  @HttpCode(HttpStatus.OK)
  @ApiOkResponse({ description: 'Login correcto' })
  @ApiUnauthorizedResponse({ description: 'Credenciales inválidas' })
  @Post('login')
  login(@Body() _dto: LoginDto, @CurrentUser() user: AuthenticatedUser) {
    return this.authService.login(user);
  }
}
```

## Documentación automática

Swagger en NestJS lee:

- Decoradores de controller.
- Decoradores HTTP.
- DTOs.
- Metadata de `@nestjs/swagger`.
- Configuración de autenticación.

Swagger documenta; no valida. La validación real ocurre con pipes.

## Buenas prácticas

- Documenta ejemplos reales.
- Declara respuestas de error.
- Usa tags por módulo.
- Protege o deshabilita Swagger en producción si expone información interna.
- Exporta JSON OpenAPI para QA y clientes.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| DTO aparece vacío | Faltan decoradores | Agregar `ApiProperty` |
| No aparece auth Bearer | Falta `addBearerAuth` | Configurar Swagger |
| Documentación desactualizada | Cambios sin metadata | Revisar en cada PR |
| Swagger abierto en producción | Configuración insegura | Proteger `/docs` |

## Ejercicios

1. Agrega `ApiTags` a `UsersController`.
2. Documenta `CreateUserDto`.
3. Agrega respuesta 409 para correo duplicado.
4. Prueba login desde `/docs`.

## Conclusiones

Swagger convierte la API en un contrato explorable. En NestJS, documentación y código pueden vivir cerca gracias a decoradores.

# Capítulo 13

## Docker

### Explicación conceptual

Docker empaqueta una aplicación y sus dependencias en contenedores. En este proyecto lo usaremos para:

- Levantar PostgreSQL.
- Construir la API.
- Definir variables.
- Persistir datos con volúmenes.
- Probar un entorno reproducible.

## Dockerfile

### Archivo: `Dockerfile`

```dockerfile
FROM node:24-bookworm-slim AS deps

WORKDIR /app

COPY package*.json ./
RUN npm ci

FROM node:24-bookworm-slim AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npx prisma generate
RUN npm run build

FROM node:24-bookworm-slim AS runner

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/src/generated ./src/generated
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/prisma.config.ts ./prisma.config.ts

EXPOSE 3000

CMD ["node", "dist/main"]
```

Explicación:

- `deps` instala dependencias completas.
- `builder` genera Prisma Client y compila NestJS.
- `runner` contiene lo necesario para ejecutar.
- `npm ci` respeta el lockfile.
- `EXPOSE 3000` documenta el puerto.
- `CMD` arranca el build compilado.

## docker-compose

### Archivo: `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:18
    container_name: api_profesional_postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: api_profesional
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d api_profesional"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: api_profesional_nest
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      NODE_ENV: production
      PORT: 3000
      APP_URL: http://localhost:3000
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/api_profesional?schema=public
      JWT_ACCESS_SECRET: change-me-access-secret-with-at-least-32-characters
      JWT_REFRESH_SECRET: change-me-refresh-secret-with-at-least-32-characters
      JWT_ACCESS_EXPIRES_IN: 15m
      JWT_REFRESH_EXPIRES_IN: 7d
      BCRYPT_SALT_ROUNDS: 12
      UPLOAD_DIR: uploads
      LOG_LEVEL: log
    ports:
      - "3000:3000"
    volumes:
      - uploads_data:/app/uploads

volumes:
  postgres_data:
  uploads_data:
```

Explicación:

- `postgres` levanta la base.
- `api` levanta NestJS.
- `depends_on` espera healthcheck.
- `DATABASE_URL` usa host `postgres` porque los servicios Docker se comunican por nombre.
- Los volúmenes conservan datos y uploads.

## Variables

En producción no conviene versionar secretos reales. Usa variables del proveedor cloud, secret managers o archivos externos protegidos.

## Producción

### Comando: levantar servicios

```bash
docker compose up --build
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Construye y levanta API + PostgreSQL |
| Qué genera | Contenedores, red, volúmenes e imagen local |
| Qué archivos crea | Volúmenes Docker administrados |
| Por qué existe | Reproduce el entorno completo |
| Cuándo usarlo | Desarrollo integrado o validación |
| Errores comunes | Puerto ocupado, Docker apagado, variables inválidas |

### Comando: aplicar migraciones

```bash
docker compose exec api npx prisma migrate deploy
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Aplica migraciones pendientes |
| Qué genera | Cambios de schema en PostgreSQL |
| Qué archivos crea | Ninguno |
| Por qué existe | Producción debe aplicar migraciones versionadas |
| Cuándo usarlo | Durante despliegue |
| Errores comunes | DB no lista, migraciones no copiadas, credenciales malas |

### Comando: ejecutar seed

```bash
docker compose exec api npx prisma db seed
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Inserta datos iniciales |
| Qué genera | Usuario admin y datos demo |
| Qué archivos crea | Ninguno |
| Por qué existe | Prepara ambiente local o staging |
| Cuándo usarlo | Después de migraciones |
| Errores comunes | Seed no idempotente, datos demo en producción |

### `.dockerignore`

```text
node_modules
dist
.git
.env
coverage
uploads
npm-debug.log
```

## Buenas prácticas

- Usa `migrate deploy` para despliegues.
- No metas secretos reales en `docker-compose.yml`.
- Usa healthchecks.
- Usa volúmenes para PostgreSQL y uploads.
- Genera Prisma Client durante build.
- No uses `localhost` para conectar contenedores entre sí.

## Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| API no conecta a DB | Host incorrecto | Usar `postgres` dentro de Compose |
| Prisma Client falta | No se ejecutó generate | Agregar `npx prisma generate` |
| Datos desaparecen | Sin volumen | Configurar `postgres_data` |
| Secretos en Git | Variables reales versionadas | Usar entorno externo |
| Migraciones no aplican | Comando incorrecto | Usar `migrate deploy` |

## Ejercicios

1. Cambia el puerto externo de PostgreSQL a `5433`.
2. Levanta servicios.
3. Ejecuta migraciones.
4. Ejecuta seed.
5. Abre `/docs`.

## Conclusiones

Docker convierte la API en un entorno reproducible: base de datos, aplicación, variables y volúmenes bajo control.

La siguiente parte cerrará el libro con testing, despliegue, upload de archivos, logs, módulos finales y un repaso integral de NestJS.
