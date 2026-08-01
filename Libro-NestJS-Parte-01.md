# Portada

# NestJS Profesional

## Construcción de una API profesional con NestJS, Prisma, PostgreSQL, JWT, Swagger y Docker

**Edición de trabajo:** 31 de julio de 2026  
**Perfil del lector:** desarrollador backend que quiere construir APIs profesionales con NestJS desde cero  
**Proyecto final:** API de comercio operativo con autenticación, usuarios, clientes, productos, categorías, pedidos, roles, refresh tokens, documentación, Docker, pruebas y preparación para producción

### Stack utilizado

| Tecnología | Versión o línea recomendada al 31 de julio de 2026 | Uso en el libro |
| --- | --- | --- |
| Node.js | 24 LTS para producción, 22 LTS todavía soportado | Runtime de la API |
| npm | Incluido con Node.js | Instalación de dependencias y scripts |
| NestJS | Línea estable 11 | Framework backend |
| TypeScript | Línea 5 | Lenguaje principal |
| Prisma ORM | Línea estable 7 | ORM y migraciones |
| PostgreSQL | Línea estable 18 | Base de datos relacional |
| Passport | Estrategias de autenticación | Login y JWT |
| JWT | Access tokens y refresh tokens | Seguridad de API |
| bcrypt | Hash de contraseñas y refresh tokens | Seguridad de credenciales |
| Swagger/OpenAPI | Documentación automática | Contrato HTTP |
| Docker | Contenedores | Desarrollo y producción |

### Fuentes oficiales verificadas

Este libro usa comandos con `@latest` cuando conviene para mantener la plantilla viva, pero las explicaciones están alineadas con documentación oficial consultada el 31 de julio de 2026:

- NestJS Documentation: https://docs.nestjs.com
- NestJS OpenAPI: https://docs.nestjs.com/openapi/introduction
- NestJS Authentication: https://docs.nestjs.com/security/authentication
- NestJS Passport Recipe: https://docs.nestjs.com/recipes/passport
- NestJS Configuration: https://docs.nestjs.com/techniques/configuration
- npm `@nestjs/core`: https://www.npmjs.com/package/@nestjs/core
- npm `@nestjs/cli`: https://www.npmjs.com/package/@nestjs/cli
- Prisma ORM Documentation: https://www.prisma.io/docs
- Prisma ORM v7 Upgrade Guide: https://www.prisma.io/docs/guides/upgrade-prisma-orm/v7
- Prisma Generators: https://www.prisma.io/docs/orm/prisma-schema/overview/generators
- Prisma PostgreSQL connector: https://www.prisma.io/docs/orm/core-concepts/supported-databases/postgresql
- PostgreSQL versioning: https://www.postgresql.org/support/versioning/
- Node.js release schedule: https://github.com/nodejs/release

> Nota: cuando una herramienta evoluciona rápido, la decisión profesional no es memorizar una versión exacta, sino entender el contrato estable, leer changelogs y bloquear versiones en proyectos reales. En este libro aprenderás ambas cosas: cómo arrancar con versiones actuales y cómo convertir ese arranque en una plantilla reproducible.

# Prefacio

## Qué aprenderá el lector

Al terminar este libro habrás construido mental y prácticamente una API profesional con NestJS. No será una colección de snippets desconectados. Será una plantilla pensada para proyectos reales, con capas claras, responsabilidades separadas y decisiones técnicas explicadas.

Aprenderás a crear un proyecto NestJS desde cero, instalar dependencias, entender la estructura generada por el CLI, configurar variables de entorno, conectar PostgreSQL con Prisma ORM, modelar relaciones, generar migraciones, crear CRUDs, validar entradas, organizar una arquitectura limpia, autenticar usuarios, usar access tokens y refresh tokens, proteger rutas con roles, documentar con Swagger, contenerizar con Docker, escribir pruebas y preparar un despliegue básico con PM2, Nginx, HTTPS y logs.

El foco no es solo que el código funcione. El foco es que entiendas por qué existe cada pieza. NestJS propone una arquitectura explícita, modular, tipada y orientada a inyección de dependencias. Esa estructura ayuda a que una API pueda crecer sin convertirse en una colección de archivos difíciles de mantener.

## Requisitos

Antes de empezar conviene que tengas:

- Experiencia básica construyendo APIs HTTP.
- Conocimiento general de rutas, controladores, validación, bases de datos relacionales y autenticación.
- Conocimientos básicos de HTTP, JSON, SQL y APIs REST.
- Node.js instalado, preferiblemente en una línea LTS activa.
- Docker Desktop o Docker Engine instalado.
- PostgreSQL local o mediante Docker.
- Editor recomendado: Visual Studio Code.

No se asumirá conocimiento previo de NestJS. Cuando aparezca un concepto como `Module`, `Provider`, `Guard`, `Pipe` o `Interceptor`, lo explicaremos desde cero y con ejemplos prácticos.

## Cómo usar el libro

Lee los capítulos en orden. NestJS recompensa entender la arquitectura antes de copiar código. Aunque el CLI ayuda a generar estructura, la separación entre módulo, proveedor, servicio, controlador, guard, pipe e interceptor debe comprenderse con calma.

La recomendación práctica es:

1. Leer primero la explicación conceptual.
2. Entender el propósito de cada pieza antes de copiarla.
3. Ejecutar los comandos.
4. Copiar el código archivo por archivo.
5. Probar cada endpoint antes de avanzar.
6. Volver a los errores comunes si algo falla.
7. Hacer los ejercicios del capítulo.

### Proyecto que construiremos

La API final tendrá estos módulos:

| Módulo | Responsabilidad |
| --- | --- |
| `auth` | Registro, login, logout, refresh token y usuario actual |
| `users` | Administración de usuarios |
| `customers` | Clientes de negocio |
| `categories` | Categorías de productos |
| `products` | Productos y stock |
| `orders` | Pedidos, líneas de pedido y totalización |
| `files` | Upload de archivos |
| `prisma` | Acceso centralizado a base de datos |
| `common` | Decoradores, guards, filters, interceptors, middleware y utilidades compartidas |
| `config` | Validación y lectura de variables de entorno |

### Convención de comandos

Cada comando importante se explicará con esta estructura:

| Pregunta | Respuesta esperada |
| --- | --- |
| Para qué sirve | Qué acción realiza el comando |
| Qué genera | Qué resultado produce |
| Qué archivos crea | Qué archivos nuevos aparecen, si aplica |
| Por qué existe | Qué problema resuelve |
| Cuándo usarlo | En qué momento del desarrollo se ejecuta |
| Errores comunes | Fallos típicos y cómo resolverlos |

Esta disciplina es deliberada. Un desarrollador profesional no ejecuta comandos como rituales mágicos. Ejecuta comandos porque entiende qué modifican, qué contrato introducen y cómo diagnosticar sus efectos.

# Capítulo 1

## ¿Qué es NestJS?

### Explicación conceptual

NestJS es un framework backend para Node.js construido sobre TypeScript. Su objetivo principal es permitir aplicaciones del lado servidor que sean escalables, mantenibles, testeables y organizadas mediante una arquitectura explícita.

NestJS organiza el backend alrededor de módulos, controladores, servicios, providers e inyección de dependencias. La intención es que el proyecto tenga límites claros desde el inicio, incluso antes de que existan muchas funcionalidades.

NestJS usa TypeScript como lenguaje natural. Esto cambia el modo de trabajar: el compilador participa temprano, los contratos se expresan con tipos y los DTOs ayudan a definir con precisión qué datos acepta cada endpoint.

NestJS crea una capa de arquitectura sobre el servidor HTTP subyacente. Lo importante para el desarrollador es que no trabaja solo con handlers sueltos: trabaja con módulos, inyección de dependencias, decoradores, guards, interceptors, pipes, filters y una forma consistente de componer aplicaciones grandes.

### Historia

NestJS fue creado por Kamil Myśliwiec y apareció públicamente en 2017. Nació en un momento donde Node.js ya era muy fuerte para APIs, microservicios y aplicaciones en tiempo real, pero el ecosistema estaba fragmentado en librerías pequeñas y muchos equipos debían definir su propia arquitectura desde cero.

El problema central era la sostenibilidad. En proyectos pequeños, una estructura mínima puede ser suficiente. En proyectos de años, con múltiples equipos, reglas de negocio, seguridad, pruebas, observabilidad y despliegues, la falta de convenciones puede convertirse en inconsistencia.

NestJS tomó ideas conocidas por desarrolladores enterprise:

- Módulos.
- Inyección de dependencias.
- Decoradores.
- Separación entre controlador y servicio.
- Ciclo de vida de petición.
- Pruebas como parte del diseño.
- Integración limpia con librerías externas.

NestJS tomó buenas prácticas ya conocidas en arquitecturas backend grandes y las adaptó al ecosistema Node.js con una estética muy influida por TypeScript, decoradores e inyección de dependencias.

### Filosofía

La filosofía de NestJS se puede resumir en cinco ideas:

| Idea | Explicación |
| --- | --- |
| Arquitectura primero | La estructura del proyecto importa desde el primer día |
| TypeScript como contrato | Los tipos documentan y protegen el código |
| Modularidad | Cada dominio vive en un módulo claro |
| Inyección de dependencias | Las clases no fabrican sus dependencias: las reciben |
| Extensibilidad | Puedes integrar adaptadores HTTP, Prisma, Passport, Swagger, colas, eventos y microservicios |

NestJS adopta una estrategia modular: ofrece una arquitectura base y permite integrar librerías especializadas para persistencia, autenticación, validación, documentación, colas, eventos y microservicios.

Por eso en este libro usaremos Prisma, no TypeORM. NestJS no obliga a un ORM único. Prisma nos dará tipado fuerte, migraciones declarativas y un cliente generado desde el schema.

### ¿Por qué fue creado?

NestJS fue creado para resolver una tensión habitual en Node.js: la facilidad de empezar contra la dificultad de sostener.

Una API puede empezar con pocos endpoints y handlers directos. Ese inicio puede ser válido, pero no responde preguntas de arquitectura:

- ¿Dónde viven las reglas de negocio?
- ¿Cómo se inyecta una dependencia?
- ¿Cómo se testea sin levantar todo el servidor?
- ¿Cómo se protegen rutas?
- ¿Cómo se comparten módulos entre dominios?
- ¿Cómo se evitan dependencias circulares?
- ¿Dónde van los DTO?
- ¿Dónde va la documentación OpenAPI?
- ¿Dónde va el manejo global de errores?

NestJS responde esas preguntas con módulos, providers, decoradores, inyección de dependencias y un ciclo de petición claramente definido.

### Ventajas

NestJS tiene varias ventajas reales para APIs profesionales:

| Ventaja | Impacto práctico |
| --- | --- |
| Estructura modular | Facilita dividir la aplicación por dominios |
| TypeScript nativo | Reduce errores de contrato |
| Inyección de dependencias | Mejora testabilidad y desacoplamiento |
| Decoradores expresivos | Las rutas y reglas se leen cerca del código que afectan |
| Integración con Passport | Permite estrategias de autenticación estándar |
| Integración con Swagger | Genera documentación OpenAPI desde decoradores |
| Pipes | Validación y transformación de datos en el ciclo HTTP |
| Guards | Autorización reutilizable |
| Interceptors | Transformación, logging, cache y medición |
| Exception filters | Respuestas de error consistentes |
| Soporte para microservicios | Posible evolución desde monolito modular |

### Desventajas

También hay costos:

| Desventaja | Cómo manejarla |
| --- | --- |
| Más conceptos al inicio | Aprender el ciclo de petición completo antes de producir mucho código |
| Verbosidad | Usar CLI y patrones consistentes |
| Decoradores pueden parecer mágicos | Entender que son metadata leída por NestJS |
| Elección de librerías externas | Definir plantilla base del equipo |
| Prisma v7 cambió generación y configuración | Fijar convenciones claras para `schema.prisma`, `prisma.config.ts` y cliente generado |

NestJS puede parecer mágico al inicio porque usa metadata, reflection, providers e inyección de dependencias. La forma profesional de trabajar con él es entender qué registra cada decorador y qué resuelve el contenedor.

### Casos de uso

NestJS encaja muy bien en:

- APIs REST para aplicaciones web y móviles.
- Backends empresariales con muchos módulos.
- Monolitos modulares que pueden evolucionar a microservicios.
- Sistemas con autenticación, roles y reglas de autorización.
- APIs documentadas con Swagger/OpenAPI.
- Equipos que ya usan TypeScript en frontend.
- Servicios que requieren pruebas unitarias e integración desde temprano.

No siempre es la mejor opción. Para un script simple o una API de tres endpoints, una herramienta mínima puede ser suficiente. Para un producto con usuarios, roles, pagos, auditoría, colas, integraciones, despliegues y mantenimiento largo, NestJS empieza a brillar.

### Empresas que lo utilizan

La documentación oficial de NestJS mantiene una sección de organizaciones que usan el framework. Además, la página enterprise incluye testimonios públicos de equipos como O2 Czech Republic, Clipboard Health, Munich Re y Plotly.

Esta información debe leerse con criterio profesional. Que una empresa use una tecnología no significa que sea correcta para todos los casos. Lo valioso es la señal: NestJS no es solo una librería experimental; tiene adopción en equipos que necesitan arquitectura mantenible.

### Práctica

En este capítulo no construiremos todavía. La práctica será conceptual: toma una API que quieras construir y describe sus piezas principales:

- Qué controladores HTTP necesitará.
- Qué módulos de dominio tendrá.
- Qué reglas de negocio no deberían vivir en los controladores.
- Qué datos necesitarán validación mediante DTOs.
- Qué rutas deberán estar protegidas con guards.
- Qué tareas transversales podrían resolverse con middleware, interceptors o filters.

Luego dibuja un flujo simple:

```mermaid
flowchart TD
    A["Cliente HTTP"] --> B["Controller"]
    B --> C["Service"]
    C --> D["Repository"]
    D --> E["Prisma"]
    E --> F["PostgreSQL"]
```

### Buenas prácticas

- Aprende primero el ciclo de petición de NestJS.
- No metas Prisma directamente en los controladores.
- No uses entidades de base de datos como DTO de entrada.
- No guardes contraseñas ni refresh tokens en texto plano.
- No uses los controladores como única capa de la aplicación.
- No trates a Prisma como un lugar para esconder reglas de negocio; su responsabilidad principal es persistencia tipada.
- Usa módulos por dominio de negocio, no por tipo técnico únicamente.

### Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Crear controladores gigantes | Venir de CRUDs rápidos sin capas claras | Mover reglas al servicio y consultas al repository |
| Inyectar Prisma en todo lado | Falta de capa de repositorio | Centralizar acceso por dominio |
| Usar `any` en DTOs | No aprovechar TypeScript | Definir clases DTO y validadores |
| Creer que Guard es igual a Middleware | Ambos interceptan petición, pero en momentos y con objetivos distintos | Usar middleware para trabajo genérico HTTP y guards para autorización |
| Copiar estructuras externas sin criterio | Cada framework tiene contratos internos distintos | Entender responsabilidades antes de mover carpetas |

### Ejercicios

1. Dibuja el ciclo de una petición NestJS desde middleware hasta respuesta.
2. Explica por qué un controller no debería contener consultas complejas.
3. Identifica tres casos donde usarías guards, pipes e interceptors.
4. Investiga una librería Node.js que hayas usado y pregúntate cómo la envolverías en un provider de NestJS.

### Conclusiones

NestJS es una respuesta arquitectónica al crecimiento de aplicaciones backend en Node.js. Su valor está en combinar TypeScript, módulos, decoradores, inyección de dependencias y un ciclo de petición extensible.

El resto del libro convertirá estas ideas en una API real.

# Capítulo 2

## Instalación

### Explicación conceptual

Instalar NestJS no significa instalar solo un paquete. Significa preparar un entorno de desarrollo completo para Node.js, TypeScript, npm, el CLI de Nest, editor, extensiones, base de datos y herramientas de diagnóstico.

En NestJS el entorno inicial pasa por Node.js, npm, el CLI de Nest, TypeScript y las herramientas de base de datos. La meta es que el proyecto pueda compilar, ejecutar pruebas, generar código y conectarse a PostgreSQL de forma reproducible.

### Node

Node.js es el runtime que ejecuta JavaScript y TypeScript compilado en el servidor. Una aplicación NestJS corre como un proceso Node que escucha peticiones HTTP.

Para producción, al 31 de julio de 2026, la línea Node 24 está en LTS activa. Node 22 sigue en mantenimiento LTS. Prisma ORM 7 exige Node en líneas modernas y declara soporte para Node `^20.19.0`, `^22.12.0` o `^24.0.0`. Para un proyecto nuevo, usaremos Node 24 LTS cuando sea posible.

#### Comando: verificar Node

```bash
node -v
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Muestra la versión de Node.js instalada |
| Qué genera | Imprime algo como `v24.x.x` |
| Qué archivos crea | Ninguno |
| Por qué existe | Permite confirmar que el runtime cumple requisitos |
| Cuándo usarlo | Antes de crear el proyecto y al diagnosticar errores |
| Errores comunes | `node` no se reconoce: Node no está instalado o no está en el `PATH` |

### npm

npm es el gestor de paquetes incluido con Node.js. En NestJS, npm instala librerías como `@nestjs/common`, `@nestjs/config`, `prisma`, `passport`, `bcrypt` y `@nestjs/swagger`, además de ejecutar scripts de desarrollo, pruebas y build.

#### Comando: verificar npm

```bash
npm -v
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Muestra la versión de npm instalada |
| Qué genera | Imprime la versión, por ejemplo `10.x.x` o superior |
| Qué archivos crea | Ninguno |
| Por qué existe | npm instalará dependencias y ejecutará scripts |
| Cuándo usarlo | Antes de instalar Nest CLI |
| Errores comunes | Si npm no aparece, normalmente Node fue instalado de forma incompleta |

### Nest CLI

Nest CLI es la herramienta oficial para crear proyectos y generar piezas de la arquitectura. Permite crear controladores, servicios, módulos, guards, interceptors y resources con una estructura consistente.

Ejemplo:

```bash
nest generate controller users
nest generate service users
```

El CLI no es obligatorio, pero profesionalmente conviene usarlo porque mantiene convenciones y reduce errores repetitivos.

#### Comando: instalar Nest CLI

```bash
npm install -g @nestjs/cli@latest
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Instala globalmente la herramienta `nest` |
| Qué genera | Un ejecutable llamado `nest` disponible en la terminal |
| Qué archivos crea | Archivos internos en la carpeta global de npm |
| Por qué existe | Permite crear proyectos y generar módulos con convenciones oficiales |
| Cuándo usarlo | Una vez por máquina o cuando actualices tooling |
| Errores comunes | Permisos de instalación global, proxy corporativo, Node viejo o caché corrupta |

Si aparece un error de permisos en Linux o macOS, evita usar `sudo` sin pensar. Lo profesional es configurar el directorio global de npm o usar un gestor como `nvm`, `fnm` o `volta`. En Windows, suele bastar instalar Node con permisos de usuario y abrir una nueva terminal.

#### Comando: verificar Nest CLI

```bash
nest --version
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Confirma que el CLI está disponible |
| Qué genera | Imprime la versión del CLI |
| Qué archivos crea | Ninguno |
| Por qué existe | Evita descubrir tarde que la terminal no encuentra `nest` |
| Cuándo usarlo | Después de instalar el CLI |
| Errores comunes | `nest` no se reconoce: cerrar y reabrir terminal, revisar `PATH` |

### VS Code

Puedes usar cualquier editor, pero VS Code es una opción muy práctica para TypeScript y NestJS.

Extensiones recomendadas:

| Extensión | Para qué sirve |
| --- | --- |
| ESLint | Muestra errores de linting en el editor |
| Prettier | Formatea código consistentemente |
| Prisma | Resaltado, autocompletado y formato de `schema.prisma` |
| Docker | Lectura de Dockerfile y compose |
| REST Client o Thunder Client | Probar endpoints sin salir del editor |
| GitLens | Historial y autoría de cambios |

En este proyecto el foco del editor estará en TypeScript, Prisma, Docker, validación, pruebas y autocompletado de imports.

### Crear proyecto

Vamos a crear la API base.

#### Comando: crear proyecto NestJS

```bash
nest new api-profesional-nest --package-manager npm
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Genera un proyecto NestJS nuevo |
| Qué genera | Una aplicación compilable con TypeScript, Jest, ESLint y estructura inicial |
| Qué archivos crea | `package.json`, `src`, `test`, `tsconfig.json`, `nest-cli.json`, archivos de linting y configuración |
| Por qué existe | Evita configurar manualmente compilador, scripts, estructura y dependencias base |
| Cuándo usarlo | Al iniciar un proyecto nuevo |
| Errores comunes | Fallos de red, versión de Node incompatible, permisos de carpeta o conflicto si la carpeta ya existe |

El flag `--package-manager npm` evita que el CLI pregunte interactivamente si quieres usar npm, yarn o pnpm. En equipos reales conviene ser explícito para que todos usen el mismo gestor.

#### Comando: entrar al proyecto

```bash
cd api-profesional-nest
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Cambia la terminal a la carpeta del proyecto |
| Qué genera | No genera salida relevante si funciona |
| Qué archivos crea | Ninguno |
| Por qué existe | Los siguientes comandos deben ejecutarse dentro del proyecto |
| Cuándo usarlo | Inmediatamente después de crear el proyecto |
| Errores comunes | Ruta incorrecta o carpeta no creada por fallo anterior |

#### Comando: iniciar modo desarrollo

```bash
npm run start:dev
```

| Aspecto | Explicación |
| --- | --- |
| Para qué sirve | Levanta la API en modo desarrollo con recarga automática |
| Qué genera | Un proceso HTTP escuchando normalmente en `http://localhost:3000` |
| Qué archivos crea | Puede crear artefactos temporales de compilación según configuración |
| Por qué existe | Permite desarrollar viendo cambios sin reiniciar manualmente |
| Cuándo usarlo | Durante desarrollo local |
| Errores comunes | Puerto ocupado, errores TypeScript, dependencia faltante |

### Explicar cada archivo generado

Un proyecto NestJS inicial suele tener una estructura parecida a esta:

```text
api-profesional-nest/
  src/
    app.controller.spec.ts
    app.controller.ts
    app.module.ts
    app.service.ts
    main.ts
  test/
    app.e2e-spec.ts
    jest-e2e.json
  package.json
  package-lock.json
  nest-cli.json
  tsconfig.json
  tsconfig.build.json
  eslint.config.mjs
  README.md
```

#### `src/main.ts`

Es el punto de entrada de la aplicación. `main.ts` crea la instancia de NestJS con `NestFactory`, configura comportamiento global y abre el puerto HTTP.

Ejemplo inicial:

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

Línea por línea:

- `NestFactory` construye una aplicación Nest.
- `AppModule` es el módulo raíz.
- `bootstrap` es una función asíncrona porque crear y levantar el servidor implica operaciones asíncronas.
- `app.listen` abre el puerto HTTP.
- `process.env.PORT ?? 3000` usa una variable de entorno si existe; si no, usa `3000`.

#### `src/app.module.ts`

Es el módulo raíz. En NestJS todo módulo declara qué importa, qué controladores expone y qué providers registra.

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

La clase `AppModule` está vacía porque la metadata vive en el decorador `@Module`. Los decoradores agregan información que NestJS lee en runtime para construir el grafo de la aplicación.

#### `src/app.controller.ts`

Define rutas HTTP.

```ts
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}
```

En NestJS, la ruta vive en el controlador mediante decoradores. `@Controller()` define el prefijo base y `@Get()` define el método HTTP.

#### `src/app.service.ts`

Contiene lógica que el controlador usa.

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class AppService {
  getHello(): string {
    return 'Hello World!';
  }
}
```

`@Injectable()` marca la clase como provider. Esto significa que Nest puede crearla, administrarla e inyectarla.

#### `src/app.controller.spec.ts`

Es una prueba unitaria del controlador. NestJS integra Jest por defecto para validar clases aisladas y comportamiento de aplicación.

No ignores este archivo. En proyectos profesionales, la testabilidad es una de las razones para usar servicios inyectados.

#### `test/app.e2e-spec.ts`

Es una prueba end-to-end. Levanta la aplicación y prueba rutas como lo haría un cliente HTTP.

En NestJS, se usa Jest y `supertest`.

#### `package.json`

Define dependencias y scripts.

Fragmento típico:

```json
{
  "scripts": {
    "build": "nest build",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "test": "jest",
    "test:e2e": "jest --config ./test/jest-e2e.json"
  }
}
```

Los scripts de npm viven en `package.json`. En un proyecto NestJS normalmente ejecutarás comandos mediante `npm run` o mediante el CLI `nest`.

#### `nest-cli.json`

Configura el CLI de Nest. Le dice dónde está el código fuente, cómo compilar y qué esquemas usar.

#### `tsconfig.json`

Configura TypeScript: reglas del lenguaje, compilación, resolución de módulos y opciones de tipado.

#### `tsconfig.build.json`

Extiende la configuración TypeScript para compilación de producción. Normalmente excluye pruebas.

#### `eslint.config.mjs`

Configura reglas de linting. ESLint no solo busca estilo; detecta patrones problemáticos antes de producción.

### Buenas prácticas

- Usa una versión LTS de Node.
- No mezcles npm, yarn y pnpm en el mismo proyecto.
- Confirma la versión del CLI antes de generar plantillas.
- No borres archivos generados sin entender su rol.
- Activa formato automático en el editor.
- Ejecuta `npm run test` antes de cambios grandes.

### Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| `nest` no se reconoce | CLI no instalado o `PATH` no actualizado | Reinstalar CLI y abrir nueva terminal |
| Puerto 3000 ocupado | Otro proceso usa el puerto | Cambiar `PORT` o cerrar proceso |
| Errores de TypeScript al iniciar | Versión incompatible o código modificado | Revisar consola y compilar |
| Dependencias duplicadas | Se mezclaron gestores | Mantener un solo lockfile |
| Proyecto creado dentro de carpeta incorrecta | Terminal ubicada en otra ruta | Confirmar `pwd` o `Get-Location` |

### Ejercicios

1. Crea un proyecto NestJS nuevo y arráncalo en modo desarrollo.
2. Cambia el texto devuelto por `AppService`.
3. Crea un endpoint `GET /health` que retorne `{ "status": "ok" }`.
4. Identifica qué archivo cumple el rol más parecido a `routes/api.php`.
5. Explica por qué `main.ts` no es equivalente directo a un controlador.

### Conclusiones

La instalación de NestJS prepara más que una app mínima. Prepara un ecosistema TypeScript con scripts, pruebas, compilación, CLI y estructura modular.

# Capítulo 3

## Arquitectura

### Explicación conceptual

La arquitectura de NestJS se entiende mejor observando el ciclo de una petición HTTP.

```mermaid
flowchart TD
    A["Cliente HTTP"] --> B["Middleware"]
    B --> C["Guards"]
    C --> D["Interceptors antes del handler"]
    D --> E["Pipes"]
    E --> F["Controller"]
    F --> G["Service"]
    G --> H["Repository"]
    H --> I["Prisma"]
    I --> J["PostgreSQL"]
    J --> I
    I --> H
    H --> G
    G --> F
    F --> K["Interceptors después del handler"]
    K --> L["Exception Filters si ocurre error"]
    K --> M["Respuesta HTTP"]
    L --> M
```

No todas las peticiones usan todas las piezas, pero este mapa te permite ubicar responsabilidades.

Ambos frameworks procesan peticiones por capas, pero NestJS separa más explícitamente piezas como guard, pipe, interceptor y filter.

## Controller

### Explicación conceptual

Un controller recibe peticiones HTTP y devuelve respuestas. No debería contener reglas de negocio profundas ni consultas complejas. Su trabajo es traducir HTTP hacia llamadas de aplicación.

```ts
import { Controller, Get, Param } from '@nestjs/common';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.usersService.findOne(id);
  }
}
```

Explicación:

- `@Controller('users')` define el prefijo `/users`.
- `constructor(private readonly usersService: UsersService)` pide a Nest que inyecte el servicio.
- `@Get(':id')` define `GET /users/:id`.
- `@Param('id')` extrae el parámetro de ruta.
- El método delega la lógica en `UsersService`.

### Buenas prácticas

- Mantén controladores delgados.
- Usa DTOs para entrada.
- Usa guards para autorización.
- Usa pipes para validación y transformación.
- No escribas SQL ni Prisma directo en el controller.

### Errores comunes

| Error | Problema | Corrección |
| --- | --- | --- |
| Controller con lógica de negocio | Difícil de testear | Mover al service |
| Controller con acceso directo a Prisma | Acoplamiento HTTP-base de datos | Usar service y repository |
| Retornar contraseñas | Fuga de datos sensibles | Seleccionar campos o sanitizar salida |

### Ejercicios

1. Crea mentalmente un `ProductsController`.
2. Define qué métodos HTTP tendría.
3. Decide qué métodos delegaría en `ProductsService`.

### Conclusiones

El controller es la puerta HTTP, no el cerebro de negocio. Esta disciplina mantiene el código testeable y fácil de sostener.

## Service

### Explicación conceptual

Un service contiene casos de uso y reglas de negocio. En NestJS, un service suele ser un provider marcado con `@Injectable()`.

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { UsersRepository } from './users.repository';

@Injectable()
export class UsersService {
  constructor(private readonly usersRepository: UsersRepository) {}

  async findOne(id: string) {
    const user = await this.usersRepository.findById(id);

    if (!user) {
      throw new NotFoundException('Usuario no encontrado');
    }

    return user;
  }
}
```

Explicación:

- `@Injectable()` registra la clase como candidata a inyección.
- El constructor recibe un repository.
- `findOne` expresa una operación del caso de uso.
- Si no encuentra usuario, lanza una excepción HTTP controlada.

### Buenas prácticas

- Un service debe hablar el lenguaje del negocio.
- Evita que el service dependa de `Request` salvo casos muy justificados.
- Inyecta interfaces o clases concretas según el tamaño del proyecto.
- Lanza excepciones semánticas, no errores genéricos.

### Errores comunes

| Error | Problema | Corrección |
| --- | --- | --- |
| Service que solo reenvía llamadas sin valor | Capa ceremonial | Agregar reglas reales o simplificar |
| Service con demasiadas dependencias | Señal de módulo grande | Dividir responsabilidades |
| Service que conoce detalles HTTP | Mezcla de capas | Dejar HTTP en controller/guards/interceptors |

### Ejercicios

1. Escribe tres reglas de negocio para productos.
2. Decide cuáles pertenecen al service y cuáles al repository.
3. Explica por qué validar stock no debería vivir en el controller.

### Conclusiones

El service es donde la aplicación empieza a expresar intención de negocio. Mantenerlo claro evita controladores obesos y reglas duplicadas.

## Module

### Explicación conceptual

Un module agrupa providers, controllers e imports relacionados. NestJS no descubre todo automáticamente por carpetas. Necesita que declares cómo se compone la aplicación.

```ts
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';
import { UsersRepository } from './users.repository';
import { PrismaModule } from '../prisma/prisma.module';

@Module({
  imports: [PrismaModule],
  controllers: [UsersController],
  providers: [UsersService, UsersRepository],
  exports: [UsersService],
})
export class UsersModule {}
```

Explicación:

- `imports` trae otros módulos necesarios.
- `controllers` declara controladores HTTP del módulo.
- `providers` declara clases inyectables internas.
- `exports` indica qué providers pueden usar otros módulos.

### Buenas prácticas

- Crea módulos por dominio: `users`, `orders`, `products`.
- Evita un `SharedModule` gigantesco.
- Exporta solo lo necesario.
- No importes módulos en círculo sin entender el costo.

### Errores comunes

| Error | Mensaje típico | Solución |
| --- | --- | --- |
| Provider no registrado | Nest can't resolve dependencies | Agregar provider al módulo correcto |
| Service no disponible en otro módulo | Provider no exportado | Agregarlo a `exports` |
| Import circular | Dependencias cruzadas | Rediseñar límites o usar `forwardRef` solo si es inevitable |

### Ejercicios

1. Diseña los módulos de una API de pedidos.
2. Decide qué módulo debería exportar `UsersService`.
3. Explica cuándo `OrdersModule` necesita importar `ProductsModule`.

### Conclusiones

El module es una frontera arquitectónica. En NestJS esa frontera es parte del contrato de runtime.

## Provider

### Explicación conceptual

Provider es cualquier clase o valor que Nest puede inyectar. Un service es un provider, pero no todo provider es un service. Repositories, gateways, factories, loggers y clientes externos también pueden ser providers.

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class PasswordHasher {
  async hash(password: string): Promise<string> {
    return password;
  }
}
```

Este ejemplo no es seguro porque no usa bcrypt, pero muestra la idea: encapsular una dependencia o comportamiento para inyectarlo donde haga falta.

### Buenas prácticas

- Encapsula servicios externos como providers.
- Evita `new` manual de dependencias dentro de clases de negocio.
- Usa tokens personalizados cuando necesites cambiar implementación.
- Mantén providers pequeños y testeables.

### Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Instanciar con `new` | Saltas el contenedor | Inyectar por constructor |
| Provider sin `@Injectable()` | Nest no lee metadata correctamente | Agregar decorador |
| Provider registrado en módulo incorrecto | Alcance equivocado | Registrar en el módulo dueño |

### Ejercicios

1. Diseña un provider `SlugGenerator`.
2. Diseña un provider `OrderNumberGenerator`.
3. Explica cómo los probarías sin base de datos.

### Conclusiones

Provider es la unidad de composición de NestJS. Entender providers es entender cómo Nest construye tu aplicación.

## Dependency Injection

### Explicación conceptual

Dependency Injection significa que una clase no crea sus dependencias: las recibe. Esto reduce acoplamiento y facilita pruebas.

Mal:

```ts
export class OrdersService {
  private readonly mailer = new MailerService();
}
```

Mejor:

```ts
import { Injectable } from '@nestjs/common';
import { MailerService } from '../mailer/mailer.service';

@Injectable()
export class OrdersService {
  constructor(private readonly mailer: MailerService) {}
}
```

La segunda versión permite reemplazar `MailerService` por un mock en pruebas.

### Buenas prácticas

- Inyecta dependencias explícitas.
- No uses singletons globales caseros.
- Evita dependencias circulares.
- Usa interfaces/tokens si necesitas reemplazar infraestructura.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| Dependencia circular | Dos servicios se necesitan mutuamente | Extraer una tercera abstracción |
| Demasiadas dependencias | Clase con demasiadas responsabilidades | Dividir service |
| Mock difícil | Dependencia creada con `new` | Inyectar dependencia |

### Ejercicios

1. Toma una clase que cree dependencias con `new` internamente y conviértela mentalmente a DI.
2. Explica cómo probarías `OrdersService` con un repository falso.

### Conclusiones

La inyección de dependencias no es lujo académico. Es la base para que una API sea testeable y mantenible.

## Decorator

### Explicación conceptual

Un decorator añade metadata o comportamiento declarativo a una clase, método, parámetro o propiedad.

```ts
@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(@Param('id') id: string) {
    return { id };
  }
}
```

Aquí los decoradores le dicen a Nest:

- Esta clase es un controller.
- Este método responde a `GET /users/:id`.
- Este parámetro viene de la URL.

### Buenas prácticas

- Usa decoradores para declarar intención, no para esconder lógica compleja.
- Crea decoradores propios para metadata repetida, como roles.
- Mantén nombres claros.

### Errores comunes

| Error | Causa | Solución |
| --- | --- | --- |
| Decorador en lugar incorrecto | Parámetro, método y clase no son lo mismo | Revisar documentación del decorador |
| Orden confuso | Varios decoradores afectan el mismo método | Agrupar y documentar |
| Creer que ejecuta lógica directa | Muchas veces solo registra metadata | Entender qué componente lee esa metadata |

### Ejercicios

1. Define qué metadata pondrías en un decorador `@Roles`.
2. Explica por qué `@Controller('users')` no crea una ruta por sí solo sin métodos HTTP.

### Conclusiones

Los decoradores hacen que NestJS sea declarativo: la configuración relevante vive cerca de la clase, método o parámetro que afecta.

## Middleware

### Explicación conceptual

Middleware ejecuta lógica antes de que la petición llegue al route handler. Sirve para tareas transversales de bajo nivel: logging básico, request id, lectura de headers, normalización o CORS personalizado.

```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { NextFunction, Request, Response } from 'express';

@Injectable()
export class RequestIdMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    req.headers['x-request-id'] ??= crypto.randomUUID();
    next();
  }
}
```

### Buenas prácticas

- Usa middleware para tareas HTTP generales.
- No hagas autorización compleja en middleware si un guard expresa mejor el caso.
- No hagas transformación de respuesta en middleware; usa interceptor.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| Olvidar `next()` | La petición queda colgada | Llamar `next()` |
| Poner lógica de roles | Middleware no tiene el mejor contexto Nest | Usar guard |
| Mutar body sin control | Puede romper validación | Usar pipe para transformación |

### Ejercicios

1. Diseña un middleware de request id.
2. Decide si un rate limit debería ser middleware o guard.

### Conclusiones

Middleware no debe absorber responsabilidades que pertenecen a guards, pipes o interceptors.

## Guard

### Explicación conceptual

Un guard decide si una petición puede continuar. Responde a una pregunta: ¿este usuario o request tiene permiso para ejecutar este handler?

```ts
import { CanActivate, ExecutionContext, Injectable } from '@nestjs/common';

@Injectable()
export class AdminGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return request.user?.role === 'ADMIN';
  }
}
```

### Buenas prácticas

- Usa guards para autenticación y autorización.
- Combina guards con decoradores como `@Roles`.
- Mantén el guard enfocado en decidir, no en ejecutar el caso de uso.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| Guard que consulta demasiado | Lentitud y acoplamiento | Cachear o delegar a servicio claro |
| Retornar `false` sin contexto | Respuesta poco útil | Lanzar excepciones cuando necesites mensaje |
| Guard global sin rutas públicas | Bloquea login/registro | Crear decorador `@Public()` |

### Ejercicios

1. Diseña un guard para roles `ADMIN` y `SUPERVISOR`.
2. Explica diferencia entre comprobar token y comprobar permiso.

### Conclusiones

Guard es la pieza de autorización por excelencia en NestJS. Los guards leen contexto y metadata para decidir si una petición puede continuar.

## Interceptor

### Explicación conceptual

Un interceptor envuelve la ejecución del handler. Puede ejecutar lógica antes y después. Sirve para logging, medición, transformación de respuesta, cache, serialización y mapeo.

```ts
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  NestInterceptor,
} from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const startedAt = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - startedAt;
        console.log(`Request completed in ${duration}ms`);
      }),
    );
  }
}
```

### Buenas prácticas

- Usa interceptors para transformar respuestas consistentemente.
- Mide tiempos sin ensuciar services.
- No captures errores si un exception filter es más adecuado.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| No llamar `next.handle()` | Handler nunca se ejecuta | Retornar siempre el observable |
| Hacer lógica de negocio | Mezcla transversal con dominio | Mover al service |
| Loggear datos sensibles | Riesgo de seguridad | Enmascarar tokens y passwords |

### Ejercicios

1. Diseña una respuesta estándar `{ data, meta }`.
2. Decide si esa transformación va en interceptor o controller.

### Conclusiones

Interceptor es una herramienta elegante para comportamiento transversal: logging, transformación de respuesta, medición, cache o serialización.

## Exception Filter

### Explicación conceptual

Un exception filter transforma errores en respuestas HTTP consistentes.

```ts
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
} from '@nestjs/common';
import { Response } from 'express';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    response.status(status).json({
      statusCode: status,
      message:
        exception instanceof Error ? exception.message : 'Unexpected error',
      timestamp: new Date().toISOString(),
    });
  }
}
```

### Buenas prácticas

- No devuelvas stack traces en producción.
- Mapea errores de Prisma a códigos HTTP útiles.
- Loggea errores internos con request id.
- Mantén un formato consistente.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| Exponer detalles internos | Riesgo de seguridad | Ocultar en producción |
| Convertir todo a 500 | Mala experiencia de API | Mapear `NotFound`, `Conflict`, `BadRequest` |
| No loggear | Diagnóstico pobre | Usar logger central |

### Ejercicios

1. Diseña el JSON de error estándar de tu API.
2. Decide qué información debe aparecer solo en desarrollo.

### Conclusiones

Los errores también son parte del contrato de la API. Un cliente profesional necesita respuestas predecibles.

## Pipe

### Explicación conceptual

Un pipe transforma o valida datos antes de que lleguen al controller. El pipe más común es `ValidationPipe`, usado con DTOs y `class-validator`.

```ts
import { IsEmail, IsString, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Luego se activa globalmente:

```ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

Explicación:

- `whitelist` elimina propiedades no declaradas en el DTO.
- `forbidNonWhitelisted` rechaza propiedades desconocidas.
- `transform` convierte tipos cuando corresponde.

### Buenas prácticas

- Activa `ValidationPipe` global.
- Rechaza propiedades desconocidas.
- Usa DTOs por operación: crear, actualizar, filtrar.
- No reutilices modelos Prisma como DTOs.

### Errores comunes

| Error | Problema | Solución |
| --- | --- | --- |
| No activar `ValidationPipe` | Decoradores no validan solos | Configurarlo en `main.ts` |
| Usar interfaces en DTOs | Los decoradores necesitan clases en runtime | Usar `class` |
| Olvidar `transform` | Params llegan como string | Activar transform o usar pipes explícitos |

### Ejercicios

1. Crea un DTO para `CreateProductDto`.
2. Agrega validaciones para precio mayor o igual a cero.
3. Explica por qué un DTO no debe incluir `id` si la base de datos lo genera.

### Conclusiones

Pipe es el equivalente mental más cercano a validación y transformación de entrada. En una API profesional, toda entrada externa debe cruzar por una frontera de validación.

## Conclusión del capítulo

La arquitectura de NestJS no es accidental. Cada pieza existe para separar una responsabilidad:

| Pieza | Pregunta que responde |
| --- | --- |
| Middleware | ¿Qué debe pasar con toda petición antes del framework? |
| Guard | ¿Puede continuar esta petición? |
| Pipe | ¿Los datos son válidos y tienen la forma correcta? |
| Controller | ¿Qué endpoint HTTP fue llamado? |
| Service | ¿Qué caso de uso se ejecuta? |
| Repository | ¿Cómo se accede a la persistencia? |
| Interceptor | ¿Qué ocurre alrededor de la ejecución? |
| Exception Filter | ¿Cómo se convierte un error en respuesta? |
| Module | ¿Cómo se agrupan y conectan las piezas? |

Con esto ya puedes leer un proyecto NestJS sin sentir que son archivos dispersos. En la siguiente parte configuraremos variables de entorno, Prisma, PostgreSQL y el primer CRUD profesional.
