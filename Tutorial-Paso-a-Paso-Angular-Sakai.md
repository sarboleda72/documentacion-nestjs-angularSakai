# Tutorial paso a paso: Angular con Sakai consumiendo API NestJS

## Objetivo

Este tutorial te guía para construir el frontend de WEB II usando Angular y la plantilla Sakai.

La idea principal es implementar una interfaz real que use el backend NestJS creado en el tutorial anterior. Es decir, no haremos pantallas sueltas ni datos quemados: cada acción importante del frontend debe comunicarse con la API NestJS.

Este tutorial conecta directamente con:

```text
Tutorial-Paso-a-Paso-NestJS-API.md
```

La aplicación Angular consumirá esa API NestJS y tendrá:

- Proyecto Angular basado en Sakai.
- Conexión con la API NestJS.
- Login desde frontend.
- Registro desde frontend.
- Almacenamiento de tokens.
- Interceptor HTTP para enviar JWT.
- Guard para proteger rutas.
- Menú de navegación en Sakai.
- CRUD visual de usuarios.
- Mensajes tipo toast.
- Manejo básico de errores.

Se da por entendido que ya tienes:

- Node.js instalado.
- Git instalado.
- Backend NestJS funcionando.
- PostgreSQL funcionando.
- API NestJS disponible en `http://localhost:3000/api/v1`.
- Usuario administrador creado por seed:

```text
email: admin@example.com
password: Admin123456!
```

## Qué vamos a integrar

El backend NestJS ya expone endpoints para autenticación y usuarios. En este tutorial construiremos el frontend que los consume.

| Necesidad en el frontend | Endpoint de NestJS que usaremos |
| --- | --- |
| Iniciar sesión | `POST /api/v1/auth/login` |
| Registrar usuario | `POST /api/v1/auth/register` |
| Consultar usuario autenticado | `GET /api/v1/auth/me` |
| Cerrar sesión | `POST /api/v1/auth/logout` |
| Listar usuarios | `GET /api/v1/users` |
| Crear usuario | `POST /api/v1/users` |
| Actualizar usuario | `PATCH /api/v1/users/:id` |
| Desactivar usuario | `DELETE /api/v1/users/:id` |

La meta es que al final puedas abrir Sakai en el navegador, iniciar sesión contra NestJS y administrar usuarios reales guardados en PostgreSQL.

## Resultado final esperado

Al terminar el tutorial, Sakai no quedará como una plantilla de demostración, sino como un frontend conectado al backend de NestJS.

El flujo final será:

```text
Login Angular -> AuthService -> API NestJS -> JWT -> Dashboard Sakai
Usuarios Angular -> UsersService -> API NestJS -> Prisma -> PostgreSQL
```

En términos prácticos, podrás:

- Entrar a `/auth/login`.
- Iniciar sesión con el usuario creado por seed.
- Guardar los tokens recibidos desde NestJS.
- Entrar a rutas protegidas del frontend.
- Enviar el JWT automáticamente en cada petición privada.
- Listar usuarios reales desde PostgreSQL.
- Crear usuarios desde una pantalla Sakai.
- Editar usuarios desde una pantalla Sakai.
- Desactivar usuarios desde una pantalla Sakai.
- Ver mensajes de error reales enviados por NestJS.

## Contrato frontend-backend

Antes de escribir código Angular, debemos entender el contrato entre ambos proyectos.

| Backend NestJS | Frontend Angular |
| --- | --- |
| DTO de NestJS | Formulario reactivo de Angular |
| Endpoint NestJS | Método en un service Angular |
| Respuesta JSON | Modelo TypeScript |
| Error HTTP | Toast o mensaje visual |
| JWT generado por NestJS | Token guardado y enviado por Angular |
| Guard JWT del backend | Guard de rutas del frontend |
| `ValidationPipe` | `Validators` en formularios |

Ejemplo con login:

| Paso | Backend NestJS | Frontend Angular |
| --- | --- | --- |
| 1 | Espera `email` y `password` en `LoginDto` | Captura `email` y `password` en un formulario |
| 2 | Expone `POST /api/v1/auth/login` | Llama `AuthService.login()` |
| 3 | Devuelve `accessToken` y `refreshToken` | Guarda tokens en `TokenStorageService` |
| 4 | Protege rutas privadas con JWT | Envía `Authorization: Bearer TOKEN` con el interceptor |

## Antes de empezar: qué papel cumple Angular

Angular será el frontend de la aplicación. Es decir, la parte visual con la que interactúa el usuario.

NestJS se encarga de reglas, seguridad y base de datos. Angular se encarga de pantallas, formularios, navegación y consumo de endpoints.

```mermaid
flowchart LR
  Usuario["Usuario"]
  Angular["Angular + Sakai<br/>Pantallas, formularios y menú"]
  Interceptor["HTTP Interceptor<br/>Agrega token JWT"]
  API["API NestJS<br/>Endpoints y reglas de negocio"]
  DB["PostgreSQL<br/>Datos"]

  Usuario --> Angular
  Angular --> Interceptor
  Interceptor --> API
  API --> DB
  DB --> API
  API --> Angular
  Angular --> Usuario
```

La idea general:

| Parte | Responsabilidad |
| --- | --- |
| Angular | Muestra pantallas y captura acciones del usuario |
| Sakai | Proporciona layout, menú, estilos y componentes base |
| Service Angular | Hace peticiones HTTP a NestJS |
| Interceptor | Agrega el token JWT automáticamente |
| Guard Angular | Evita entrar a rutas privadas sin login |
| API NestJS | Valida, autentica, ejecuta reglas y consulta PostgreSQL |

## Flujo de datos frontend-backend

Cuando un usuario inicia sesión, el flujo será:

```mermaid
sequenceDiagram
  participant U as Usuario
  participant A as Angular Login
  participant S as AuthService
  participant N as API NestJS
  participant T as TokenStorage

  U->>A: Escribe email y password
  A->>S: login(dto)
  S->>N: POST /api/v1/auth/login
  N-->>S: accessToken y refreshToken
  S->>T: Guarda tokens
  S-->>A: Login exitoso
  A-->>U: Redirige al dashboard
```

Cuando Angular consulta usuarios:

```mermaid
sequenceDiagram
  participant P as Página Usuarios
  participant US as UsersService
  participant I as Auth Interceptor
  participant N as API NestJS

  P->>US: findMany()
  US->>I: GET /api/v1/users
  I->>N: Agrega Authorization: Bearer TOKEN
  N-->>US: Lista de usuarios
  US-->>P: User[]
```

## Glosario rápido

| Término | Qué significa | Ejemplo |
| --- | --- | --- |
| Component | Pieza visual de Angular | Login, Dashboard, UsersPage |
| Service | Clase para lógica compartida o consumo HTTP | `AuthService`, `UsersService` |
| Interface | Tipo TypeScript que describe datos | `User`, `LoginRequest` |
| Route | Ruta del frontend | `/auth/login`, `/users` |
| Guard | Regla que decide si una ruta se puede abrir | `authGuard` |
| Interceptor | Función que intercepta peticiones HTTP | Agregar JWT al header |
| Reactive Form | Formulario manejado desde TypeScript | `FormGroup`, `Validators` |
| Toast | Mensaje visual corto | "Usuario creado correctamente" |
| Environment/config | Lugar para guardar URLs o valores por entorno | `API_URL` |
| LocalStorage | Almacenamiento del navegador | Guardar access token |

## Nota de seguridad sobre tokens

En este tutorial guardaremos tokens en `localStorage` porque es simple para clase y permite entender el flujo.

En proyectos productivos se debe analizar con más cuidado:

- Riesgo de XSS.
- Cookies `HttpOnly`.
- Duración corta de access tokens.
- Rotación de refresh tokens.
- Logout real en servidor.
- Protección CSRF si se usan cookies.

Para WEB II está bien empezar con `localStorage`, siempre aclarando que es una decisión didáctica.

## Paso 0: comprobar que el backend responde

Antes de tocar Angular, verifica que el backend NestJS esté funcionando.

En el proyecto NestJS ejecuta:

```bash
npm run start:dev
```

Luego abre Postman y prueba:

```http
POST http://localhost:3000/api/v1/auth/login
```

Body:

```json
{
  "email": "admin@example.com",
  "password": "Admin123456!"
}
```

Resultado esperado:

```json
{
  "accessToken": "TOKEN_LARGO",
  "refreshToken": "TOKEN_LARGO",
  "tokenType": "Bearer"
}
```

Después copia el `accessToken` y prueba:

```http
GET http://localhost:3000/api/v1/users
```

Header:

```text
Authorization: Bearer TOKEN_LARGO
```

Resultado esperado:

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

Si esto no funciona en Postman, Angular tampoco podrá consumir la API. Primero corrige el backend y luego continúa con este tutorial.

## Paso 1: obtener Sakai

Sakai es una plantilla Angular basada en PrimeNG. Ya trae layout, menú, estilos y páginas de ejemplo.

No vamos a crear Angular desde cero con `ng new`, porque Sakai ya es un proyecto Angular CLI listo para ejecutar.

Para descargar Sakai con `git clone`, necesitas tener Git instalado.

Puedes verificarlo con:

```bash
git --version
```

Si el comando muestra una versión, Git está instalado.

Si no lo tienes instalado, descárgalo desde:

[https://git-scm.com/downloads](https://git-scm.com/downloads)

Si quieres tener Angular CLI disponible globalmente:

```bash
npm install -g @angular/cli
ng version
```

Esto es opcional para levantar Sakai con `npm start`, pero ayuda si quieres usar comandos como `ng serve` o `ng generate`.

Ubícate en la carpeta donde quieres tener el frontend y ejecuta:

```bash
git clone --recurse-submodules https://github.com/primefaces/sakai-ng.git web-ii-angular
cd web-ii-angular
npm install
```

Qué hace cada comando:

| Comando | Explicación |
| --- | --- |
| `git clone --recurse-submodules ... web-ii-angular` | Descarga Sakai y también descarga sus submódulos, incluyendo los assets de estilos |
| `cd web-ii-angular` | Entra a la carpeta del frontend |
| `npm install` | Instala las dependencias del proyecto Angular |

Nota importante sobre `src/assets`: Sakai usa un submódulo Git para traer archivos como `styles.scss` y `tailwind.css`. Si clonas sin submódulos, `npm start` puede fallar con errores como:

```text
Could not resolve "src/assets/styles.scss"
Could not resolve "src/assets/tailwind.css"
```

Si ya clonaste el proyecto y te aparece ese error, entra a la carpeta de Sakai y ejecuta:

```bash
git submodule update --init --recursive
```

Luego vuelve a iniciar:

```bash
npm run start
```

Si no vas a usar `git`, también puedes descargar el ZIP desde el repositorio oficial de Sakai, descomprimirlo y luego ejecutar `npm install` dentro de la carpeta. Sin embargo, para este tutorial se recomienda usar `git clone --recurse-submodules` porque evita problemas con los assets.

Levanta el proyecto:

```bash
npm start
```

También puedes usar:

```bash
npx ng serve
```

Nota: si `ng serve` muestra `ng: command not found`, usa `npx ng serve` o instala Angular CLI globalmente con `npm install -g @angular/cli`.

Después de `npm install`, es posible que npm muestre advertencias de vulnerabilidades. Para este tutorial no ejecutes de entrada `npm audit fix --force`, porque puede actualizar dependencias mayores y romper la plantilla. Primero valida que Sakai levante correctamente.

Abre:

```text
http://localhost:4200
```

Si ves el dashboard de Sakai, el frontend está funcionando.

## Paso 2: entender la estructura inicial de Sakai

Sakai trae varias carpetas. Las más importantes para este tutorial son:

```text
src/
  app.config.ts
  app.routes.ts
  app/
    layout/
      component/
        app.menu.ts
    pages/
      auth/
      dashboard/
```

| Archivo o carpeta | Para qué sirve |
| --- | --- |
| `src/app.routes.ts` | Define las rutas principales del frontend |
| `src/app.config.ts` | Configura providers globales de Angular |
| `src/app/layout/component/app.menu.ts` | Define los ítems del menú lateral |
| `src/app/pages/auth` | Contiene pantallas de autenticación |
| `src/app/pages/dashboard` | Contiene el dashboard inicial |
| `src/app/pages` | Aquí agregaremos nuevas páginas como usuarios |

En este tutorial vamos a conservar la base visual de Sakai y agregar nuestra lógica.

### Qué conviene reciclar de Sakai

Sakai trae varias pantallas y componentes de ejemplo. No tenemos que empezar desde una pantalla en blanco.

La regla práctica será:

```text
Reciclar estructura visual y componentes.
Reemplazar datos de ejemplo y lógica demo por lógica real de nuestra API.
```

| Elemento de Sakai | Qué haremos | Por qué |
| --- | --- | --- |
| Layout principal | Lo conservamos | Ya trae estructura, menú, topbar y estilos |
| Menú lateral | Lo ajustamos | Quitamos o reducimos opciones demo y agregamos opciones del proyecto |
| Login existente | Lo reciclamos visualmente | Ya tiene una base de pantalla de autenticación |
| Dashboard | Lo conservamos al inicio | Sirve como pantalla inicial después del login |
| Vista CRUD/demo | Reciclamos el patrón visual | Nos sirve como referencia para tabla, modal, botones y formularios |
| Datos demo | Los quitamos | Nuestro sistema debe consumir datos reales desde NestJS |
| Services demo | Los reemplazamos | Usaremos `AuthService` y `UsersService` conectados a nuestra API |
| Rutas demo que no sirven | Las podemos eliminar más adelante | Para clase primero es mejor avanzar funcionalmente y luego limpiar |

Ejemplo: si Sakai ya trae una vista de login, no tiene sentido diseñar una desde cero. Podemos tomar su estructura visual, pero conectarla a `POST /api/v1/auth/login`.

Ejemplo con CRUD: si Sakai trae una vista tipo productos, clientes o tabla editable, podemos copiar el patrón visual, pero el módulo real será `users`, consumiendo `GET /api/v1/users`, `POST /api/v1/users`, `PATCH /api/v1/users/:id` y `DELETE /api/v1/users/:id`.

## Paso 3: habilitar CORS en el backend NestJS

Antes de conectar Angular con NestJS, el backend debe permitir peticiones desde `http://localhost:4200`.

En el proyecto NestJS, abre `src/main.ts`.

Importante: **no reemplaces todo el archivo `main.ts`**. En este paso solo vamos a agregar CORS.

Dentro de la función `bootstrap()`, después de crear `app` y leer `config`, agrega únicamente este bloque:

```ts
// Para la clase permitimos peticiones desde cualquier origen.
app.enableCors({
  origin: '*',
});
```

Esto permite consumir la API desde Angular, Postman, otro puerto local o incluso otra máquina en la red, siempre que pueda llegar al backend.

Importante: `origin: '*'` está bien para clase y desarrollo local. En producción normalmente se restringen los dominios permitidos, por ejemplo `https://mi-frontend.com`.

Para ubicarlo mejor, tu `main.ts` debería quedar parecido a esto:

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const config = app.get(ConfigService);

  // Este es el único bloque nuevo de este paso.
  // Para la clase permitimos peticiones desde cualquier origen.
  app.enableCors({
    origin: '*',
  });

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
```

Si no haces esto, el navegador puede mostrar un error de CORS aunque Postman funcione correctamente.

## Paso 4: crear estructura core en Angular

Ahora volvemos al proyecto Angular/Sakai.

Vamos a crear una carpeta `core` para código compartido:

- Configuración de API.
- Modelos.
- Services.
- Guards.
- Interceptors.

En PowerShell:

```bash
New-Item -ItemType Directory -Force -Path src/app/core/config
New-Item -ItemType Directory -Force -Path src/app/core/models
New-Item -ItemType Directory -Force -Path src/app/core/services
New-Item -ItemType Directory -Force -Path src/app/core/guards
New-Item -ItemType Directory -Force -Path src/app/core/interceptors
```

Si estás usando macOS, Linux o Git Bash:

```bash
mkdir -p src/app/core/config
mkdir -p src/app/core/models
mkdir -p src/app/core/services
mkdir -p src/app/core/guards
mkdir -p src/app/core/interceptors
```

Crea los archivos:

```bash
New-Item -ItemType File -Force -Path src/app/core/config/api.config.ts
New-Item -ItemType File -Force -Path src/app/core/models/auth.models.ts
New-Item -ItemType File -Force -Path src/app/core/models/user.models.ts
New-Item -ItemType File -Force -Path src/app/core/services/token-storage.service.ts
New-Item -ItemType File -Force -Path src/app/core/services/api-error.service.ts
New-Item -ItemType File -Force -Path src/app/core/services/auth.service.ts
New-Item -ItemType File -Force -Path src/app/core/services/users.service.ts
New-Item -ItemType File -Force -Path src/app/core/interceptors/auth.interceptor.ts
New-Item -ItemType File -Force -Path src/app/core/guards/auth.guard.ts
```

En macOS, Linux o Git Bash:

```bash
touch src/app/core/config/api.config.ts
touch src/app/core/models/auth.models.ts
touch src/app/core/models/user.models.ts
touch src/app/core/services/token-storage.service.ts
touch src/app/core/services/api-error.service.ts
touch src/app/core/services/auth.service.ts
touch src/app/core/services/users.service.ts
touch src/app/core/interceptors/auth.interceptor.ts
touch src/app/core/guards/auth.guard.ts
```

La estructura que acabamos de crear representa las capas técnicas del frontend:

| Archivo o carpeta | Responsabilidad en Angular | Relación con NestJS |
| --- | --- | --- |
| `config/api.config.ts` | Guarda la URL base de la API | Apunta a `http://localhost:3000/api/v1` |
| `models/*.ts` | Describe la forma de requests y responses | Refleja DTOs y respuestas del backend |
| `services/auth.service.ts` | Consume endpoints de autenticación | Usa `/auth/login`, `/auth/register`, `/auth/me`, `/auth/logout` |
| `services/users.service.ts` | Consume endpoints de usuarios | Usa `/users` |
| `services/token-storage.service.ts` | Guarda tokens en el navegador | Almacena JWT emitidos por NestJS |
| `services/api-error.service.ts` | Traduce errores HTTP a mensajes | Lee errores enviados por NestJS |
| `interceptors/auth.interceptor.ts` | Agrega `Authorization` a peticiones | Permite pasar el `JwtAuthGuard` del backend |
| `guards/auth.guard.ts` | Protege rutas del frontend | Complementa, pero no reemplaza, la seguridad del backend |

Una forma simple de verlo:

```text
Component -> Angular Service -> Interceptor -> API NestJS
```

## Paso 5: configurar URL de la API

### `src/app/core/config/api.config.ts`

```ts
// URL base del backend NestJS.
// Si cambias el puerto o el prefijo global en NestJS, actualiza este valor.
export const API_URL = 'http://localhost:3000/api/v1';
```

Por ahora usaremos un archivo simple. Más adelante podrías mover esto a `environment.ts` si manejas varios entornos.

Esta constante será usada por todos los services:

| Service | Usa `API_URL` para llamar |
| --- | --- |
| `AuthService` | Endpoints `/auth/*` |
| `UsersService` | Endpoints `/users` |
| `authInterceptor` | Saber si la petición va hacia nuestra API antes de agregar JWT |

Si `API_URL` queda mal, Angular puede estar perfecto visualmente, pero no logrará hablar con NestJS.

## Paso 6: crear modelos TypeScript

Los modelos ayudan a que Angular sepa qué forma tienen los datos que vienen del backend.

Estos modelos deben coincidir con lo que ya construimos en NestJS:

| Modelo Angular | Se relaciona con | Para qué sirve |
| --- | --- | --- |
| `LoginRequest` | `LoginDto` de NestJS | Body de `POST /api/v1/auth/login` |
| `RegisterRequest` | `RegisterDto` de NestJS | Body de `POST /api/v1/auth/register` |
| `AuthResponse` | Respuesta de `AuthService.login()` en NestJS | Guardar tokens |
| `AuthenticatedUser` | `AuthenticatedUser` del backend | Mostrar o validar usuario actual |
| `User` | `publicUserSelect` del repository NestJS | Mostrar usuarios sin `passwordHash` |
| `CreateUserRequest` | `CreateUserDto` de NestJS | Body de `POST /api/v1/users` |
| `UpdateUserRequest` | `UpdateUserDto` de NestJS | Body de `PATCH /api/v1/users/:id` |

### `src/app/core/models/auth.models.ts`

```ts
// Datos que enviamos al endpoint POST /api/v1/auth/login.
export type LoginRequest = {
  email: string;
  password: string;
};

// Datos que enviamos al endpoint POST /api/v1/auth/register.
export type RegisterRequest = {
  email: string;
  name: string;
  password: string;
};

// Respuesta que devuelve el backend al hacer login o registro.
export type AuthResponse = {
  accessToken: string;
  refreshToken: string;
  tokenType: 'Bearer';
};

// Usuario que devuelve GET /api/v1/auth/me.
export type AuthenticatedUser = {
  id: string;
  email: string;
  role: 'ADMIN' | 'USER' | 'SUPERVISOR';
};
```

Qué podrías modificar aquí:

- Agregar más campos si el backend devuelve más información del usuario.
- Cambiar los roles si en Prisma agregaste roles diferentes.
- Cambiar `tokenType` si tu API usa otro formato.

### `src/app/core/models/user.models.ts`

```ts
export type UserRole = 'ADMIN' | 'USER' | 'SUPERVISOR';

// Usuario público que devuelve el backend.
// No contiene passwordHash porque ese dato no debe llegar al frontend.
export type User = {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  isActive: boolean;
  createdAt: string;
  updatedAt: string;
};

// Datos para crear usuarios desde Angular.
export type CreateUserRequest = {
  email: string;
  name: string;
  password: string;
  role?: UserRole;
};

// Datos para actualizar usuarios.
// Partial lo manejaremos desde el formulario: no siempre se envían todos los campos.
export type UpdateUserRequest = {
  email?: string;
  name?: string;
  password?: string;
  role?: UserRole;
  isActive?: boolean;
};
```

Punto clave: estos tipos no validan por sí solos en runtime. Sirven para que TypeScript ayude mientras programamos. La validación real del backend sigue estando en los DTOs de NestJS.

Por eso tendremos dos niveles:

| Nivel | Dónde ocurre | Ejemplo |
| --- | --- | --- |
| Validación visual | Angular | `Validators.email` evita enviar un correo mal escrito |
| Validación final | NestJS | `@IsEmail()` rechaza el request aunque venga desde otro cliente |

## Paso 7: crear servicio para guardar tokens

### `src/app/core/services/token-storage.service.ts`

```ts
import { Injectable } from '@angular/core';

const ACCESS_TOKEN_KEY = 'web_ii_access_token';
const REFRESH_TOKEN_KEY = 'web_ii_refresh_token';

@Injectable({
  providedIn: 'root',
})
export class TokenStorageService {
  // Guarda ambos tokens después de login o registro.
  setTokens(accessToken: string, refreshToken: string) {
    localStorage.setItem(ACCESS_TOKEN_KEY, accessToken);
    localStorage.setItem(REFRESH_TOKEN_KEY, refreshToken);
  }

  // Devuelve el access token usado para consumir rutas protegidas.
  getAccessToken() {
    return localStorage.getItem(ACCESS_TOKEN_KEY);
  }

  // Devuelve el refresh token usado para renovar sesión.
  getRefreshToken() {
    return localStorage.getItem(REFRESH_TOKEN_KEY);
  }

  // Indica si hay un access token guardado.
  isAuthenticated() {
    return Boolean(this.getAccessToken());
  }

  // Limpia sesión local.
  clear() {
    localStorage.removeItem(ACCESS_TOKEN_KEY);
    localStorage.removeItem(REFRESH_TOKEN_KEY);
  }
}
```

Qué podrías modificar aquí:

- Cambiar los nombres de las llaves de `localStorage`.
- Usar `sessionStorage` si quieres que la sesión se pierda al cerrar la pestaña.
- Reemplazar esta estrategia por cookies `HttpOnly` en un proyecto productivo.

## Paso 8: crear servicio para errores de API

Este servicio convierte errores HTTP en mensajes amigables para mostrar en toast.

### `src/app/core/services/api-error.service.ts`

```ts
import { HttpErrorResponse } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class ApiErrorService {
  getMessage(error: unknown) {
    if (!(error instanceof HttpErrorResponse)) {
      return 'Ocurrió un error inesperado';
    }

    // NestJS a veces devuelve message como arreglo, por ejemplo en errores de DTO.
    if (Array.isArray(error.error?.message)) {
      return error.error.message.join(', ');
    }

    // En errores como ConflictException o UnauthorizedException suele venir como string.
    if (typeof error.error?.message === 'string') {
      return error.error.message;
    }

    if (error.status === 0) {
      return 'No se pudo conectar con el backend';
    }

    return 'No se pudo completar la operación';
  }
}
```

Esto nos permite hacer en un componente:

```ts
this.messageService.add({
  severity: 'error',
  summary: 'Error',
  detail: this.apiErrorService.getMessage(error),
});
```

## Paso 9: crear AuthService

### `src/app/core/services/auth.service.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { finalize, tap } from 'rxjs';
import { API_URL } from '../config/api.config';
import type {
  AuthResponse,
  AuthenticatedUser,
  LoginRequest,
  RegisterRequest,
} from '../models/auth.models';
import { TokenStorageService } from './token-storage.service';

@Injectable({
  providedIn: 'root',
})
export class AuthService {
  private readonly http = inject(HttpClient);
  private readonly tokenStorage = inject(TokenStorageService);

  // Envía email/password al backend.
  // Si el login es correcto, guarda accessToken y refreshToken.
  login(dto: LoginRequest) {
    return this.http.post<AuthResponse>(`${API_URL}/auth/login`, dto).pipe(
      tap((response) => {
        this.tokenStorage.setTokens(response.accessToken, response.refreshToken);
      }),
    );
  }

  // Registra usuario y guarda tokens porque el backend devuelve sesión iniciada.
  register(dto: RegisterRequest) {
    return this.http.post<AuthResponse>(`${API_URL}/auth/register`, dto).pipe(
      tap((response) => {
        this.tokenStorage.setTokens(response.accessToken, response.refreshToken);
      }),
    );
  }

  // Consulta el usuario autenticado usando el access token.
  me() {
    return this.http.get<AuthenticatedUser>(`${API_URL}/auth/me`);
  }

  // Pide al backend cerrar sesión y luego limpia tokens locales.
  logout() {
    return this.http.post(`${API_URL}/auth/logout`, {}).pipe(
      finalize(() => {
        this.tokenStorage.clear();
      }),
    );
  }

  // Limpia tokens sin llamar al backend.
  // Es útil si el token expiró o el backend no responde.
  logoutLocal() {
    this.tokenStorage.clear();
  }
}
```

Relación entre métodos de Angular y endpoints de NestJS:

| Método Angular | Endpoint NestJS | Qué hace |
| --- | --- | --- |
| `login(dto)` | `POST /api/v1/auth/login` | Envía credenciales y guarda tokens |
| `register(dto)` | `POST /api/v1/auth/register` | Crea usuario y guarda tokens |
| `me()` | `GET /api/v1/auth/me` | Consulta usuario actual usando JWT |
| `logout()` | `POST /api/v1/auth/logout` | Revoca tokens activos en backend y limpia sesión local |
| `logoutLocal()` | No llama backend | Limpia tokens del navegador |

Flujo interno de `login()`:

```text
Formulario Login -> AuthService.login() -> POST /api/v1/auth/login -> TokenStorageService -> Dashboard
```

Qué podrías modificar aquí:

- Agregar refresh automático cuando el backend devuelva `401`.
- Guardar datos del usuario autenticado en un estado global.
- Enviar métricas o logs cuando falle login.

## Paso 10: crear UsersService

### `src/app/core/services/users.service.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { API_URL } from '../config/api.config';
import type { CreateUserRequest, UpdateUserRequest, User } from '../models/user.models';

@Injectable({
  providedIn: 'root',
})
export class UsersService {
  private readonly http = inject(HttpClient);

  // GET /api/v1/users
  findMany() {
    return this.http.get<User[]>(`${API_URL}/users`);
  }

  // GET /api/v1/users/:id
  findOne(id: string) {
    return this.http.get<User>(`${API_URL}/users/${id}`);
  }

  // POST /api/v1/users
  create(dto: CreateUserRequest) {
    return this.http.post<User>(`${API_URL}/users`, dto);
  }

  // PATCH /api/v1/users/:id
  update(id: string, dto: UpdateUserRequest) {
    return this.http.patch<User>(`${API_URL}/users/${id}`, dto);
  }

  // DELETE /api/v1/users/:id
  // En el backend este endpoint desactiva, no borra físicamente.
  deactivate(id: string) {
    return this.http.delete<User>(`${API_URL}/users/${id}`);
  }
}
```

Este service no sabe nada de botones ni tablas. Solo sabe hablar con la API.

Relación entre métodos de Angular y endpoints de NestJS:

| Método Angular | Endpoint NestJS | Qué hace |
| --- | --- | --- |
| `findMany()` | `GET /api/v1/users` | Lista usuarios |
| `findOne(id)` | `GET /api/v1/users/:id` | Busca un usuario por id |
| `create(dto)` | `POST /api/v1/users` | Crea un usuario |
| `update(id, dto)` | `PATCH /api/v1/users/:id` | Actualiza datos de un usuario |
| `deactivate(id)` | `DELETE /api/v1/users/:id` | Desactiva el usuario |

Flujo interno de la pantalla de usuarios:

```text
UsersPage -> UsersService -> Interceptor JWT -> API NestJS -> PostgreSQL
```

## Paso 11: crear interceptor para enviar token

El interceptor se ejecuta antes de cada petición HTTP. Lo usaremos para agregar:

```text
Authorization: Bearer ACCESS_TOKEN
```

Esto es necesario porque en el backend NestJS protegimos rutas con `JwtAuthGuard`. Si Angular no envía el token, endpoints como `GET /api/v1/users` responderán `401 Unauthorized`.

### `src/app/core/interceptors/auth.interceptor.ts`

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { API_URL } from '../config/api.config';
import { TokenStorageService } from '../services/token-storage.service';

export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const tokenStorage = inject(TokenStorageService);
  const accessToken = tokenStorage.getAccessToken();

  // Solo agregamos token a peticiones que van hacia nuestra API.
  const isApiRequest = request.url.startsWith(API_URL);

  if (!accessToken || !isApiRequest) {
    return next(request);
  }

  // clone crea una copia de la petición con headers adicionales.
  const authenticatedRequest = request.clone({
    setHeaders: {
      Authorization: `Bearer ${accessToken}`,
    },
  });

  return next(authenticatedRequest);
};
```

Qué pasa cuando Angular consulta `/users`:

| Momento | Qué ocurre |
| --- | --- |
| `UsersService.findMany()` | Crea petición `GET http://localhost:3000/api/v1/users` |
| `authInterceptor` | Lee `accessToken` desde `TokenStorageService` |
| `request.clone()` | Agrega header `Authorization` |
| NestJS | Valida el JWT con `JwtStrategy` |
| Respuesta | Si el token sirve, NestJS devuelve usuarios; si no, responde `401` |

Qué podrías modificar aquí:

- Agregar lógica para renovar token automáticamente.
- Evitar enviar token a endpoints públicos.
- Registrar errores globales de API.

## Paso 12: registrar HttpClient e interceptor

Abre `src/app.config.ts`.

Sakai normalmente ya trae configuración global. No reemplaces todo el archivo sin mirar lo que tiene.

Busca si existe algo como:

```ts
provideHttpClient(withFetch()),
```

Si existe, reemplázalo por:

```ts
provideHttpClient(withFetch(), withInterceptors([authInterceptor])),
```

Y agrega estos imports:

```ts
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './app/core/interceptors/auth.interceptor';
```

En Sakai 21 recién clonado, el archivo original se ve parecido a esto:

```ts
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { ApplicationConfig, provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withEnabledBlockingInitialNavigation, withInMemoryScrolling } from '@angular/router';
import Aura from '@primeuix/themes/aura';
import { providePrimeNG } from 'primeng/config';
import { authInterceptor } from './app/core/interceptors/auth.interceptor';
import { appRoutes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(
      appRoutes,
      withInMemoryScrolling({
        anchorScrolling: 'enabled',
        scrollPositionRestoration: 'enabled',
      }),
      withEnabledBlockingInitialNavigation(),
    ),

    // HttpClient permite usar this.http.get(), this.http.post(), etc.
    // withInterceptors registra nuestro interceptor de JWT.
    provideHttpClient(withFetch(), withInterceptors([authInterceptor])),

    // Sakai 21 viene configurado para Angular zoneless.
    // Conserva esta línea si ya existe en tu proyecto.
    provideZonelessChangeDetection(),

    // Configuración visual de PrimeNG/Sakai.
    providePrimeNG({
      theme: {
        preset: Aura,
        options: {
          darkModeSelector: '.app-dark',
        },
      },
    }),
  ],
};
```

Importante: si tu archivo original tiene más providers, consérvalos. En este paso no buscamos simplificar Sakai ni borrar su configuración visual. Solo asegúrate de agregar `withInterceptors([authInterceptor])` dentro de `provideHttpClient(...)`.

Qué estamos habilitando aquí:

| Configuración | Por qué importa para consumir NestJS |
| --- | --- |
| `provideHttpClient(...)` | Permite usar `HttpClient` en `AuthService` y `UsersService` |
| `withInterceptors([authInterceptor])` | Hace que el JWT se agregue a peticiones privadas |
| `provideZonelessChangeDetection()` | Configuración de Angular 21 que ya trae Sakai |
| `provideRouter(...)` | Permite navegar entre login, dashboard y usuarios |

## Paso 13: crear guard de autenticación

El guard evita que el usuario entre a rutas privadas si no tiene token.

Este guard mejora la experiencia del usuario en Angular. Sin embargo, no reemplaza al guard del backend. Aunque alguien modifique el frontend y salte este guard, NestJS seguirá protegiendo sus endpoints.

En el Paso 4 ya habíamos dejado creado este archivo:

```text
src/app/core/guards/auth.guard.ts
```

Si el archivo ya existe, simplemente ábrelo.

Si el archivo no existe, créalo con estos comandos.

En PowerShell:

```bash
New-Item -ItemType Directory -Force -Path src/app/core/guards
New-Item -ItemType File -Force -Path src/app/core/guards/auth.guard.ts
```

En macOS, Linux o Git Bash:

```bash
mkdir -p src/app/core/guards
touch src/app/core/guards/auth.guard.ts
```

Luego copia el siguiente contenido dentro de `auth.guard.ts`.

### `src/app/core/guards/auth.guard.ts`

```ts
import { CanActivateChildFn, Router } from '@angular/router';
import { inject } from '@angular/core';
import { TokenStorageService } from '../services/token-storage.service';

export const authGuard: CanActivateChildFn = () => {
  const tokenStorage = inject(TokenStorageService);
  const router = inject(Router);

  if (tokenStorage.isAuthenticated()) {
    return true;
  }

  // Si no hay token, Angular redirige al login.
  return router.createUrlTree(['/auth/login']);
};
```

Este guard revisa presencia del token. La validación fuerte sigue en el backend, porque el frontend nunca debe ser la única capa de seguridad.

Comparación rápida:

| Guard | Dónde vive | Qué protege |
| --- | --- | --- |
| `authGuard` | Angular | Evita navegar a pantallas privadas sin token |
| `JwtAuthGuard` | NestJS | Evita consumir endpoints privados sin JWT válido |

## Paso 14: proteger rutas principales

Abre `src/app.routes.ts`.

En Sakai, las rutas pueden verse parecido a esto:

```ts
import { Routes } from '@angular/router';
import { AppLayout } from './app/layout/component/app.layout';
import { Dashboard } from './app/pages/dashboard/dashboard';
import { Documentation } from './app/pages/documentation/documentation';
import { Landing } from './app/pages/landing/landing';
import { Notfound } from './app/pages/notfound/notfound';

export const appRoutes: Routes = [
  {
    path: '',
    component: AppLayout,
    children: [
      { path: '', component: Dashboard },
      { path: 'uikit', loadChildren: () => import('./app/pages/uikit/uikit.routes') },
      { path: 'documentation', component: Documentation },
      { path: 'pages', loadChildren: () => import('./app/pages/pages.routes') },
    ],
  },
  { path: 'landing', component: Landing },
  { path: 'notfound', component: Notfound },
  { path: 'auth', loadChildren: () => import('./app/pages/auth/auth.routes') },
  { path: '**', redirectTo: '/notfound' },
];
```

La idea es agregar tres cosas:

- Importar `authGuard`.
- Agregar `canActivateChild: [authGuard]` al bloque principal del layout.
- Agregar la ruta `/users` dentro de las rutas hijas protegidas.

Ejemplo:

```ts
import { Routes } from '@angular/router';
import { AppLayout } from './app/layout/component/app.layout';
import { Dashboard } from './app/pages/dashboard/dashboard';
import { Documentation } from './app/pages/documentation/documentation';
import { Landing } from './app/pages/landing/landing';
import { Notfound } from './app/pages/notfound/notfound';
import { authGuard } from './app/core/guards/auth.guard';

export const appRoutes: Routes = [
  {
    path: '',
    component: AppLayout,

    // Protege todas las rutas hijas del layout principal.
    canActivateChild: [authGuard],
    children: [
      // Dashboard de Sakai.
      {
        path: '',
        component: Dashboard,
      },

      // Nueva pantalla conectada a NestJS.
      {
        path: 'users',
        loadComponent: () => import('./app/pages/users/users').then((m) => m.UsersPage),
      },

      // Rutas demo de Sakai. Puedes conservarlas para clase.
      {
        path: 'uikit',
        loadChildren: () => import('./app/pages/uikit/uikit.routes'),
      },
      {
        path: 'documentation',
        component: Documentation,
      },
      {
        path: 'pages',
        loadChildren: () => import('./app/pages/pages.routes'),
      },
    ],
  },
  {
    path: 'landing',
    component: Landing,
  },
  {
    path: 'notfound',
    component: Notfound,
  },
  {
    path: 'auth',
    loadChildren: () => import('./app/pages/auth/auth.routes'),
  },
  {
    path: '**',
    redirectTo: '/notfound',
  },
];
```

Importante: no protejas `/auth/login` ni `/auth/register`. Esas rutas deben seguir públicas.

Relación entre rutas frontend y backend:

| Ruta Angular | Pantalla | Consume backend |
| --- | --- | --- |
| `/auth/login` | Login | `POST /api/v1/auth/login` |
| `/auth/register` | Registro | `POST /api/v1/auth/register` |
| `/` | Dashboard | Puede usar `GET /api/v1/auth/me` si quieres mostrar usuario |
| `/users` | Administración de usuarios | `GET`, `POST`, `PATCH`, `DELETE /api/v1/users` |

La ruta Angular no es igual al endpoint NestJS. La ruta Angular muestra una pantalla; esa pantalla usa services para llamar endpoints del backend.

## Paso 15: adaptar rutas de autenticación

Sakai normalmente ya trae una ruta de login. Vamos a agregar también registro.

Abre `src/app/pages/auth/auth.routes.ts`.

Déjalo así:

```ts
import { Routes } from '@angular/router';
import { Access } from './access';
import { Error } from './error';
import { Login } from './login';

export default [
  {
    path: 'login',
    component: Login,
  },
  {
    path: 'register',
    loadComponent: () => import('./register').then((m) => m.Register),
  },
  {
    path: 'access',
    component: Access,
  },
  {
    path: 'error',
    component: Error,
  },
] as Routes;
```

En el Sakai recién clonado ya existen `login`, `access` y `error`. En este paso solo estamos agregando `register`.

Lo importante para este tutorial es tener:

- `/auth/login`.
- `/auth/register`.

## Paso 16: crear pantalla de login

Abre el archivo de login de Sakai. Normalmente está en:

```text
src/app/pages/auth/login.ts
```

En este punto vamos a reciclar la pantalla de login de Sakai.

Puedes conservar la estructura visual, clases y componentes que ya trae la plantilla. Lo importante es reemplazar la lógica demo por un formulario real conectado a nuestra API.

El siguiente ejemplo muestra una versión completa del login ya conectado a NestJS. Puedes usarlo completo o adaptar tu vista existente de Sakai con la misma lógica.

### `src/app/pages/auth/login.ts`

```ts
// Component permite declarar una pantalla standalone de Angular.
// inject permite pedir servicios sin usar constructor.
import { Component, inject } from '@angular/core';

// FormBuilder ayuda a crear formularios reactivos.
// ReactiveFormsModule habilita [formGroup] y formControlName en el template.
// Validators permite validar campos antes de llamar al backend.
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

// Router se usa para navegar al dashboard después del login.
// RouterModule permite usar routerLink en el HTML.
import { Router, RouterModule } from '@angular/router';

// Módulos visuales de PrimeNG/Sakai.
import { ButtonModule } from 'primeng/button';
import { InputTextModule } from 'primeng/inputtext';
import { MessageService } from 'primeng/api';
import { PasswordModule } from 'primeng/password';
import { ToastModule } from 'primeng/toast';

// ApiErrorService convierte errores HTTP del backend en mensajes legibles.
import { ApiErrorService } from '../../core/services/api-error.service';

// AuthService contiene la llamada real a POST /api/v1/auth/login.
// También guarda los tokens cuando el backend responde correctamente.
import { AuthService } from '../../core/services/auth.service';

@Component({
  selector: 'app-login',
  standalone: true,

  // Estos imports son necesarios porque el componente es standalone.
  // Si usas p-button, p-password, formGroup o routerLink en el template,
  // el módulo correspondiente debe estar aquí.
  imports: [ButtonModule, InputTextModule, PasswordModule, ReactiveFormsModule, RouterModule, ToastModule],

  // MessageService permite mostrar mensajes tipo toast en esta pantalla.
  providers: [MessageService],
  template: `
    <!-- Contenedor donde PrimeNG mostrará los mensajes toast. -->
    <p-toast />

    <!-- Estructura visual del login. Puedes conservar aquí estilos de Sakai. -->
    <div class="flex min-h-screen items-center justify-center bg-surface-100 px-4">
      <div class="w-full max-w-md rounded-xl bg-surface-0 p-8 shadow">
        <div class="mb-6 text-center">
          <h1 class="text-3xl font-bold text-surface-900">WEB II</h1>
          <p class="mt-2 text-surface-600">Inicia sesión para continuar</p>
        </div>

        <!--
          [formGroup]="form" conecta el HTML con el formulario creado en TypeScript.
          (ngSubmit)="submit()" ejecuta el método submit() al enviar.
        -->
        <form class="flex flex-col gap-4" [formGroup]="form" (ngSubmit)="submit()">
          <div>
            <label class="mb-2 block font-medium" for="email">Correo</label>

            <!-- formControlName conecta este input con form.controls.email. -->
            <input id="email" pInputText class="w-full" formControlName="email" />

            <!-- Mensaje visual de validación antes de llamar a NestJS. -->
            @if (form.controls.email.invalid && form.controls.email.touched) {
              <small class="text-red-500">Ingresa un correo válido.</small>
            }
          </div>

          <div>
            <label class="mb-2 block font-medium" for="password">Contraseña</label>
            <!-- Conecta el password visual de PrimeNG con form.controls.password. -->
            <p-password
              inputId="password"
              styleClass="w-full"
              inputStyleClass="w-full"
              formControlName="password"
              [feedback]="false"
              [toggleMask]="true"
            />
            @if (form.controls.password.invalid && form.controls.password.touched) {
              <small class="text-red-500">La contraseña debe tener mínimo 8 caracteres.</small>
            }
          </div>

          <!-- Mientras loading sea true, el botón muestra estado de carga. -->
          <button
            pButton
            type="submit"
            label="Ingresar"
            icon="pi pi-sign-in"
            [loading]="loading"
          ></button>
        </form>

        <div class="mt-6 text-center">
          <!-- Navegación interna de Angular hacia la pantalla de registro. -->
          <a routerLink="/auth/register" class="text-primary">Crear una cuenta</a>
        </div>
      </div>
    </div>
  `,
})
export class Login {
  // formBuilder crea el formulario reactivo.
  private readonly formBuilder = inject(FormBuilder);

  // authService conecta esta pantalla con los endpoints de autenticación de NestJS.
  private readonly authService = inject(AuthService);

  // apiErrorService toma errores de NestJS y devuelve un texto amigable.
  private readonly apiErrorService = inject(ApiErrorService);

  // messageService muestra el toast de error en pantalla.
  private readonly messageService = inject(MessageService);

  // router permite navegar al dashboard cuando el login sale bien.
  private readonly router = inject(Router);

  // Controla el estado visual de carga del botón.
  loading = false;

  // Formulario reactivo: Angular valida antes de llamar a la API.
  // Estos nombres deben coincidir con LoginDto del backend: email y password.
  form = this.formBuilder.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  // Se ejecuta cuando el usuario envía el formulario.
  submit() {
    // Si el formulario no cumple validaciones, no llamamos a NestJS.
    if (this.form.invalid) {
      // Marca los campos como tocados para mostrar los mensajes de error.
      this.form.markAllAsTouched();
      return;
    }

    this.loading = true;

    // Llama AuthService.login(), que internamente hace:
    // POST http://localhost:3000/api/v1/auth/login
    this.authService.login(this.form.getRawValue()).subscribe({
      next: () => {
        // Si el login fue correcto, AuthService ya guardó accessToken y refreshToken.
        // Ahora enviamos al usuario al dashboard protegido.
        this.router.navigateByUrl('/');
      },
      error: (error) => {
        // Si NestJS responde 401, 400 u otro error, quitamos loading.
        this.loading = false;

        // Mostramos el mensaje del backend en un toast amigable.
        this.messageService.add({
          severity: 'error',
          summary: 'No se pudo iniciar sesión',
          detail: this.apiErrorService.getMessage(error),
        });
      },
    });
  }
}
```

Puntos clave:

| Pieza | Para qué sirve |
| --- | --- |
| `ReactiveFormsModule` | Permite manejar el formulario desde TypeScript |
| `Validators.email` | Valida formato de correo antes de llamar al backend |
| `AuthService.login()` | Envía credenciales a NestJS |
| `MessageService` | Muestra errores como toast |
| `router.navigateByUrl('/')` | Lleva al dashboard después del login |

Qué conecta esta pantalla con el backend:

| En Angular | En NestJS |
| --- | --- |
| `form.controls.email` | `LoginDto.email` |
| `form.controls.password` | `LoginDto.password` |
| `AuthService.login()` | `POST /api/v1/auth/login` |
| `TokenStorageService.setTokens()` | Respuesta con `accessToken` y `refreshToken` |
| Toast de error | Errores como `401 Unauthorized` o `400 Bad Request` |

### Pausa técnica: probar `GET /api/v1/auth/me` desde Angular

Después del login, una buena prueba es llamar al endpoint que devuelve el usuario autenticado.

Ese endpoint confirma tres cosas:

- Angular guardó el token.
- El interceptor está enviando `Authorization: Bearer TOKEN`.
- NestJS está validando el JWT correctamente.

Puedes probarlo desde cualquier componente protegido, por ejemplo el dashboard.

Ejemplo de lógica:

```ts
import { Component, OnInit, inject, signal } from '@angular/core';
import { AuthService } from '../../core/services/auth.service';
import type { AuthenticatedUser } from '../../core/models/auth.models';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  template: `
    @if (user()) {
      <div class="card">
        <h2 class="m-0">Bienvenido</h2>
        <p class="mb-0">{{ user()?.email }} - {{ user()?.role }}</p>
      </div>
    }
  `,
})
export class Dashboard implements OnInit {
  private readonly authService = inject(AuthService);

  user = signal<AuthenticatedUser | null>(null);

  ngOnInit() {
    this.authService.me().subscribe({
      next: (user) => {
        this.user.set(user);
      },
    });
  }
}
```

No es obligatorio reemplazar todo el dashboard de Sakai. Puedes agregar esta idea dentro de la vista existente.

## Paso 17: crear pantalla de registro

Crea el archivo:

```bash
New-Item -ItemType File -Force -Path src/app/pages/auth/register.ts
```

En macOS, Linux o Git Bash:

```bash
touch src/app/pages/auth/register.ts
```

### `src/app/pages/auth/register.ts`

```ts
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router, RouterModule } from '@angular/router';
import { ButtonModule } from 'primeng/button';
import { InputTextModule } from 'primeng/inputtext';
import { MessageService } from 'primeng/api';
import { PasswordModule } from 'primeng/password';
import { ToastModule } from 'primeng/toast';
import { ApiErrorService } from '../../core/services/api-error.service';
import { AuthService } from '../../core/services/auth.service';

@Component({
  selector: 'app-register',
  standalone: true,
  imports: [ButtonModule, InputTextModule, PasswordModule, ReactiveFormsModule, RouterModule, ToastModule],
  providers: [MessageService],
  template: `
    <p-toast />

    <div class="flex min-h-screen items-center justify-center bg-surface-100 px-4">
      <div class="w-full max-w-md rounded-xl bg-surface-0 p-8 shadow">
        <div class="mb-6 text-center">
          <h1 class="text-3xl font-bold text-surface-900">WEB II</h1>
          <p class="mt-2 text-surface-600">Crea tu cuenta</p>
        </div>

        <form class="flex flex-col gap-4" [formGroup]="form" (ngSubmit)="submit()">
          <div>
            <label class="mb-2 block font-medium" for="name">Nombre</label>
            <input id="name" pInputText class="w-full" formControlName="name" />
            @if (form.controls.name.invalid && form.controls.name.touched) {
              <small class="text-red-500">El nombre debe tener mínimo 2 caracteres.</small>
            }
          </div>

          <div>
            <label class="mb-2 block font-medium" for="email">Correo</label>
            <input id="email" pInputText class="w-full" formControlName="email" />
            @if (form.controls.email.invalid && form.controls.email.touched) {
              <small class="text-red-500">Ingresa un correo válido.</small>
            }
          </div>

          <div>
            <label class="mb-2 block font-medium" for="password">Contraseña</label>
            <p-password
              inputId="password"
              styleClass="w-full"
              inputStyleClass="w-full"
              formControlName="password"
              [feedback]="false"
              [toggleMask]="true"
            />
            @if (form.controls.password.invalid && form.controls.password.touched) {
              <small class="text-red-500">La contraseña debe tener mínimo 8 caracteres.</small>
            }
          </div>

          <button
            pButton
            type="submit"
            label="Registrarme"
            icon="pi pi-user-plus"
            [loading]="loading"
          ></button>
        </form>

        <div class="mt-6 text-center">
          <a routerLink="/auth/login" class="text-primary">Ya tengo cuenta</a>
        </div>
      </div>
    </div>
  `,
})
export class Register {
  private readonly formBuilder = inject(FormBuilder);
  private readonly authService = inject(AuthService);
  private readonly apiErrorService = inject(ApiErrorService);
  private readonly messageService = inject(MessageService);
  private readonly router = inject(Router);

  loading = false;

  form = this.formBuilder.nonNullable.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    this.loading = true;

    this.authService.register(this.form.getRawValue()).subscribe({
      next: () => {
        this.router.navigateByUrl('/');
      },
      error: (error) => {
        this.loading = false;
        this.messageService.add({
          severity: 'error',
          summary: 'No se pudo crear la cuenta',
          detail: this.apiErrorService.getMessage(error),
        });
      },
    });
  }
}
```

Nota: este registro no permite elegir rol. El backend crea el usuario como `USER` por defecto.

Qué conecta esta pantalla con el backend:

| En Angular | En NestJS |
| --- | --- |
| `form.controls.name` | `RegisterDto.name` |
| `form.controls.email` | `RegisterDto.email` |
| `form.controls.password` | `RegisterDto.password` |
| `AuthService.register()` | `POST /api/v1/auth/register` |
| No enviamos `role` | Prisma asigna `USER` por defecto |
| Toast de error | Errores de DTO o correo duplicado |

## Paso 18: crear página de usuarios

Sakai suele traer vistas demo con tablas, botones, diálogos y formularios. Puedes usarlas como referencia visual para este módulo.

Lo que no conviene es depender directamente de los datos o services demo, porque normalmente están pensados para productos, clientes u otros ejemplos internos de la plantilla.

Para usuarios haremos esto:

| De Sakai reutilizamos | De nuestro proyecto agregamos |
| --- | --- |
| `p-table` para listar datos | `UsersService.findMany()` |
| `p-dialog` para formulario modal | `UsersService.create()` y `UsersService.update()` |
| `p-toolbar` para acciones superiores | Ruta `/users` |
| `p-tag` para estados visuales | Datos reales desde NestJS |
| `p-toast` para mensajes | Errores reales del backend |

Crea la carpeta y el archivo:

```bash
New-Item -ItemType Directory -Force -Path src/app/pages/users
New-Item -ItemType File -Force -Path src/app/pages/users/users.ts
```

En macOS, Linux o Git Bash:

```bash
mkdir -p src/app/pages/users
touch src/app/pages/users/users.ts
```

### `src/app/pages/users/users.ts`

```ts
import { DatePipe } from '@angular/common';
import { Component, OnInit, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { ButtonModule } from 'primeng/button';
import { DialogModule } from 'primeng/dialog';
import { InputTextModule } from 'primeng/inputtext';
import { MessageService } from 'primeng/api';
import { PasswordModule } from 'primeng/password';
import { SelectModule } from 'primeng/select';
import { TableModule } from 'primeng/table';
import { TagModule } from 'primeng/tag';
import { ToastModule } from 'primeng/toast';
import { ToolbarModule } from 'primeng/toolbar';
import { ApiErrorService } from '../../core/services/api-error.service';
import { UsersService } from '../../core/services/users.service';
import type { User, UserRole } from '../../core/models/user.models';

@Component({
  selector: 'app-users-page',
  standalone: true,
  imports: [
    ButtonModule,
    DatePipe,
    DialogModule,
    InputTextModule,
    PasswordModule,
    ReactiveFormsModule,
    SelectModule,
    TableModule,
    TagModule,
    ToastModule,
    ToolbarModule,
  ],
  providers: [MessageService],
  template: `
    <p-toast />

    <div class="card">
      <p-toolbar styleClass="mb-4">
        <ng-template #start>
          <div>
            <h2 class="m-0 text-2xl font-semibold">Usuarios</h2>
            <p class="m-0 text-surface-500">Administración básica de usuarios</p>
          </div>
        </ng-template>

        <ng-template #end>
          <button pButton label="Nuevo" icon="pi pi-plus" (click)="openCreate()"></button>
        </ng-template>
      </p-toolbar>

      <p-table
        [value]="users()"
        [loading]="loading()"
        [paginator]="true"
        [rows]="10"
        [rowHover]="true"
        dataKey="id"
        responsiveLayout="scroll"
      >
        <ng-template #header>
          <tr>
            <th>Nombre</th>
            <th>Correo</th>
            <th>Rol</th>
            <th>Estado</th>
            <th>Creado</th>
            <th style="width: 12rem">Acciones</th>
          </tr>
        </ng-template>

        <ng-template #body let-user>
          <tr>
            <td>{{ user.name }}</td>
            <td>{{ user.email }}</td>
            <td>
              <p-tag [value]="user.role" severity="info" />
            </td>
            <td>
              <p-tag
                [value]="user.isActive ? 'Activo' : 'Inactivo'"
                [severity]="user.isActive ? 'success' : 'danger'"
              />
            </td>
            <td>{{ user.createdAt | date: 'short' }}</td>
            <td>
              <div class="flex gap-2">
                <button
                  pButton
                  icon="pi pi-pencil"
                  severity="secondary"
                  rounded
                  text
                  (click)="openEdit(user)"
                ></button>

                <button
                  pButton
                  icon="pi pi-ban"
                  severity="danger"
                  rounded
                  text
                  [disabled]="!user.isActive"
                  (click)="deactivate(user)"
                ></button>
              </div>
            </td>
          </tr>
        </ng-template>
      </p-table>
    </div>

    <p-dialog
      [(visible)]="dialogVisible"
      [modal]="true"
      [style]="{ width: '32rem' }"
      [header]="editingUserId ? 'Editar usuario' : 'Crear usuario'"
    >
      <form class="flex flex-col gap-4" [formGroup]="form" (ngSubmit)="save()">
        <div>
          <label class="mb-2 block font-medium" for="name">Nombre</label>
          <input id="name" pInputText class="w-full" formControlName="name" />
        </div>

        <div>
          <label class="mb-2 block font-medium" for="email">Correo</label>
          <input id="email" pInputText class="w-full" formControlName="email" />
        </div>

        @if (!editingUserId) {
          <div>
            <label class="mb-2 block font-medium" for="password">Contraseña</label>
            <p-password
              inputId="password"
              styleClass="w-full"
              inputStyleClass="w-full"
              formControlName="password"
              [feedback]="false"
              [toggleMask]="true"
            />
          </div>
        }

        <div>
          <label class="mb-2 block font-medium" for="role">Rol</label>
          <p-select
            inputId="role"
            styleClass="w-full"
            formControlName="role"
            [options]="roles"
          />
        </div>

        <div class="flex justify-end gap-2">
          <button
            pButton
            type="button"
            label="Cancelar"
            severity="secondary"
            (click)="dialogVisible = false"
          ></button>
          <button pButton type="submit" label="Guardar" [loading]="saving"></button>
        </div>
      </form>
    </p-dialog>
  `,
})
export class UsersPage implements OnInit {
  private readonly usersService = inject(UsersService);
  private readonly formBuilder = inject(FormBuilder);
  private readonly messageService = inject(MessageService);
  private readonly apiErrorService = inject(ApiErrorService);

  users = signal<User[]>([]);
  loading = signal(false);
  dialogVisible = false;
  saving = false;
  editingUserId: string | null = null;

  roles: UserRole[] = ['ADMIN', 'USER', 'SUPERVISOR'];

  // Formulario compartido para crear y editar.
  form = this.formBuilder.nonNullable.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.minLength(8)]],
    role: ['USER' as UserRole, [Validators.required]],
  });

  ngOnInit() {
    this.loadUsers();
  }

  loadUsers() {
    this.loading.set(true);

    this.usersService.findMany().subscribe({
      next: (users) => {
        this.users.set(users);
        this.loading.set(false);
      },
      error: (error) => {
        this.loading.set(false);
        this.showError(error);
      },
    });
  }

  openCreate() {
    this.editingUserId = null;
    this.form.reset({
      name: '',
      email: '',
      password: '',
      role: 'USER',
    });
    this.form.controls.password.setValidators([Validators.required, Validators.minLength(8)]);
    this.form.controls.password.updateValueAndValidity();
    this.dialogVisible = true;
  }

  openEdit(user: User) {
    this.editingUserId = user.id;
    this.form.reset({
      name: user.name,
      email: user.email,
      password: '',
      role: user.role,
    });
    this.form.controls.password.clearValidators();
    this.form.controls.password.updateValueAndValidity();
    this.dialogVisible = true;
  }

  save() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    this.saving = true;
    const value = this.form.getRawValue();

    if (this.editingUserId) {
      this.usersService
        .update(this.editingUserId, {
          name: value.name,
          email: value.email,
          role: value.role,
        })
        .subscribe({
          next: () => this.afterSave('Usuario actualizado correctamente'),
          error: (error) => this.afterError(error),
        });

      return;
    }

    this.usersService
      .create({
        name: value.name,
        email: value.email,
        password: value.password,
        role: value.role,
      })
      .subscribe({
        next: () => this.afterSave('Usuario creado correctamente'),
        error: (error) => this.afterError(error),
      });
  }

  deactivate(user: User) {
    this.usersService.deactivate(user.id).subscribe({
      next: () => this.afterSave('Usuario desactivado correctamente'),
      error: (error) => this.showError(error),
    });
  }

  private afterSave(message: string) {
    this.saving = false;
    this.dialogVisible = false;
    this.messageService.add({
      severity: 'success',
      summary: 'Operación exitosa',
      detail: message,
    });
    this.loadUsers();
  }

  private afterError(error: unknown) {
    this.saving = false;
    this.showError(error);
  }

  private showError(error: unknown) {
    this.messageService.add({
      severity: 'error',
      summary: 'Error',
      detail: this.apiErrorService.getMessage(error),
    });
  }
}
```

Puntos clave:

| Pieza | Para qué sirve |
| --- | --- |
| `signal<User[]>([])` | Guarda la lista de usuarios y actualiza la vista cuando cambia |
| `p-table` | Muestra usuarios en tabla Sakai/PrimeNG |
| `p-dialog` | Muestra formulario en modal |
| `UsersService` | Consume endpoints de usuarios |
| `MessageService` | Muestra toasts de éxito o error |
| `editingUserId` | Permite saber si estamos creando o editando |

Qué conecta esta pantalla con el backend:

| Acción visual | Método Angular | Endpoint NestJS |
| --- | --- | --- |
| Cargar tabla | `loadUsers()` -> `UsersService.findMany()` | `GET /api/v1/users` |
| Nuevo usuario | `save()` -> `UsersService.create()` | `POST /api/v1/users` |
| Editar usuario | `save()` -> `UsersService.update()` | `PATCH /api/v1/users/:id` |
| Desactivar usuario | `deactivate()` -> `UsersService.deactivate()` | `DELETE /api/v1/users/:id` |
| Mostrar error | `showError()` -> `ApiErrorService.getMessage()` | Errores HTTP de NestJS |

Por qué usamos una página y un service separados:

| Pieza | Responsabilidad |
| --- | --- |
| `UsersPage` | Maneja tabla, formulario, modal y eventos visuales |
| `UsersService` | Hace peticiones HTTP al backend |
| `ApiErrorService` | Convierte errores HTTP en mensajes |
| `authInterceptor` | Envía JWT automáticamente |
| NestJS | Valida, autoriza y guarda datos |

Si `SelectModule` no existe en tu versión de PrimeNG, revisa si tu plantilla usa `DropdownModule` desde `primeng/dropdown`. Sakai actual usa componentes modernos de PrimeNG, pero algunos proyectos antiguos pueden variar.

## Paso 19: agregar usuarios al menú de Sakai

Abre:

```text
src/app/layout/component/app.menu.ts
```

Busca el arreglo del modelo del menú. Normalmente se llama `model`.

Agrega un ítem similar a este:

```ts
{
  label: 'Administración',
  items: [
    {
      label: 'Usuarios',
      icon: 'pi pi-users',
      routerLink: ['/users'],
    },
  ],
}
```

No necesariamente tienes que borrar los menús demo de Sakai al inicio. Para clase puedes dejarlos mientras pruebas. Más adelante puedes limpiar el menú y dejar solo las opciones del proyecto.

## Paso 20: probar login desde Angular

Verifica que el backend esté levantado:

```bash
npm run start:dev
```

Verifica que Angular esté levantado:

```bash
npm start
```

Abre:

```text
http://localhost:4200/auth/login
```

Ingresa:

```text
email: admin@example.com
password: Admin123456!
```

Resultado esperado:

- Angular llama a `POST /api/v1/auth/login`.
- El backend devuelve tokens.
- Angular guarda los tokens en `localStorage`.
- Angular redirige al dashboard.

Puedes revisar tokens en el navegador:

```text
DevTools -> Application -> Local Storage
```

Deberías ver:

- `web_ii_access_token`.
- `web_ii_refresh_token`.

## Paso 21: probar ruta protegida

Después de iniciar sesión, abre:

```text
http://localhost:4200/users
```

Resultado esperado:

- Se abre la pantalla de usuarios.
- Angular consulta `GET /api/v1/users`.
- El interceptor agrega el token.
- NestJS permite la petición.
- La tabla muestra usuarios.

Ahora limpia tokens desde DevTools o cierra sesión localmente y vuelve a entrar a:

```text
http://localhost:4200/users
```

Resultado esperado:

- El guard detecta que no hay token.
- Angular redirige a `/auth/login`.

## Paso 22: probar CRUD de usuarios desde Angular

Desde la pantalla `/users`, prueba:

1. Crear usuario.
2. Editar nombre y rol.
3. Desactivar usuario.
4. Crear usuario con correo duplicado.
5. Crear usuario con email inválido.

Qué deberías observar:

| Prueba | Resultado esperado |
| --- | --- |
| Crear usuario válido | Toast de éxito y tabla actualizada |
| Editar usuario | Toast de éxito y datos actualizados |
| Desactivar usuario | Estado cambia a `Inactivo` |
| Correo duplicado | Toast con error `El correo ya está registrado` |
| Email inválido | El formulario o el backend bloquea la operación |

## Paso 23: cerrar sesión

Puedes agregar un botón de logout en el layout de Sakai o en el dashboard.

Ejemplo de método TypeScript:

```ts
logout() {
  this.authService.logout().subscribe({
    next: () => {
      this.router.navigateByUrl('/auth/login');
    },
    error: () => {
      this.authService.logoutLocal();
      this.router.navigateByUrl('/auth/login');
    },
  });
}
```

Qué hace:

- Intenta cerrar sesión en el backend.
- Limpia tokens locales.
- Redirige al login.
- Si el backend falla, igual limpia la sesión del navegador.

## Paso 24: checklist final

Al terminar este tutorial deberías tener:

- Sakai levantando en `http://localhost:4200`.
- API NestJS levantando en `http://localhost:3000`.
- Login conectado con backend.
- Registro conectado con backend.
- Tokens guardados.
- Interceptor enviando JWT.
- Guard protegiendo rutas privadas.
- Menú con opción de usuarios.
- Tabla de usuarios conectada con PostgreSQL.
- Formulario de creación y edición.
- Toasts de éxito y error.

Checklist de integración por capas:

| Capa | Qué debe estar funcionando |
| --- | --- |
| Backend NestJS | Endpoints de auth y users responden en Postman |
| CORS | Angular puede llamar la API desde el navegador usando CORS abierto para clase |
| Config Angular | `API_URL` apunta a `http://localhost:3000/api/v1` |
| Models | Tipos TypeScript coinciden con DTOs/respuestas de NestJS |
| AuthService | Login, registro, usuario actual y logout llaman la API |
| TokenStorageService | Tokens quedan guardados después del login |
| Interceptor | Peticiones privadas llevan `Authorization: Bearer TOKEN` |
| Guard Angular | Rutas privadas redirigen al login si no hay token |
| UsersService | CRUD de usuarios consume endpoints reales |
| UsersPage | Tabla, formulario y botones muestran datos reales de PostgreSQL |

## Problemas frecuentes

| Problema | Causa probable | Solución |
| --- | --- | --- |
| Error de CORS | NestJS no tiene CORS habilitado | Agrega `app.enableCors({ origin: '*' })` |
| `401 Unauthorized` en `/users` | No se está enviando token | Revisa interceptor y `localStorage` |
| Login funciona en Postman pero no en Angular | URL incorrecta o CORS | Revisa `API_URL` y consola del navegador |
| No aparece el menú de usuarios | No se modificó `app.menu.ts` | Agrega `routerLink: ['/users']` |
| Ruta `/users` no existe | No se agregó en `app.routes.ts` | Agrega la ruta con `loadComponent` |
| Toast no aparece | Falta `ToastModule`, `p-toast` o `MessageService` | Revisa imports y providers |
| `p-select` no compila | Versión de PrimeNG diferente | Usa el componente equivalente de tu versión, por ejemplo dropdown |
| La tabla no muestra datos | Backend apagado o token inválido | Revisa Network en DevTools |

## Flujo recomendado para un nuevo módulo frontend

Cuando agregues otro módulo, por ejemplo productos, puedes seguir este flujo:

1. Crear modelo TypeScript en `core/models`.
2. Crear service HTTP en `core/services`.
3. Crear página en `src/app/pages`.
4. Crear ruta en `app.routes.ts`.
5. Agregar opción al menú de Sakai.
6. Crear tabla.
7. Crear formulario.
8. Conectar create, update y delete.
9. Mostrar toasts.
10. Probar con backend y Postman.

## Referencias consultadas

- [Angular CLI](https://angular.dev/tools/cli)
- [Angular HTTP client](https://angular.dev/guide/http)
- [Angular routing guards](https://angular.dev/guide/routing/route-guards)
- [Angular reactive forms](https://angular.dev/guide/forms/reactive-forms)
- [PrimeNG Sakai template](https://primeng.org/templates/sakai)
- [Repositorio oficial de Sakai](https://github.com/primefaces/sakai-ng)
