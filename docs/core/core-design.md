# Core NestJS base: módulos

20 dic 2026 · @Eddy Mamani Bautista

El Core es una aplicación NestJS base de 14 módulos que resuelve una sola vez lo que todo sistema necesita: configuración, contexto de petición, logs, base de datos, caché, cuentas, autenticación, permisos, trabajos en segundo plano, email, archivos, auditoría y salud. Cada sistema nuevo parte de este proyecto y solo escribe su lógica de negocio.

## Principios de diseño

- **Aplicación base.** El Core no se publica como paquete: es el punto de partida de cada sistema. Sus módulos viven en `src/core/` y los de negocio de cada sistema en `src/modules/`, para que estén separados y se puedan traer mejoras del Core a un sistema ya creado.
- **Lo oficial de NestJS primero.** Si NestJS tiene un paquete oficial para algo, se usa ese. Una librería de terceros solo entra cuando no hay paquete oficial y la documentación de Nest la recomienda.
- **Todo módulo del Core es esencial.** No hay módulos opcionales: los 14 están siempre presentes, registrados por `CoreModule` en un orden fijo. Si un sistema de verdad no necesita uno, lo quita de su `CoreModule` como una excepción explícita de ese sistema, no como un mecanismo del Core.
- **Un solo punto de entrada.** El sistema importa `CoreModule.forRoot()` y nada más del Core. Los módulos del Core que ofrecen servicios al negocio (`RequestContext`, caché, colas, notificaciones, almacenamiento, auditoría) son globales: los módulos de negocio los inyectan sin importarlos, porque importar uno por su cuenta crearía otra instancia sin su configuración.
- **Módulos dinámicos.** Cada módulo configurable expone `forRoot()` y `forRootAsync()`, y se llama una sola vez, dentro de `CoreModule`. Las opciones que salen de la configuración se construyen con `forRootAsync({ inject: [ConfigService], useFactory })`, nunca leyendo `process.env` en `forRoot({...})`.
- **Dependencias fijas.** Un módulo que usa otro lo inyecta siempre; no hay ramas "si está presente". Lo que un módulo no necesita saber de otro viaja por eventos internos.
- **Contratos, no implementaciones.** Donde un sistema puede necesitar otra implementación, el Core define una interfaz y un token de inyección (por ejemplo `USER_PROVIDER`) y aporta la implementación por defecto.
- **Sin lógica de negocio.** Si un módulo necesita entidades propias de un sistema (clientes, productos, sucursales), no pertenece al Core.
- **Regla de entrada.** Un módulo entra al Core cuando al menos dos sistemas lo necesitan de la misma forma. Si solo envuelve un paquete sin agregar decisiones propias, todavía no se ganó su lugar.
- **Nombres sin choques.** Un módulo del Core que se llamaría igual que el de un paquete oficial lleva el prefijo `Core` (`CoreConfigModule`, `CoreCacheModule`, `CoreAuthorizationModule`, `CoreStorageModule`), para no tener que renombrar imports.
- **Un solo tenant.** Cada instalación sirve a una sola organización; no hay `tenantId` en el contexto ni en las tablas.

## Stack

NestJS 12, TypeScript, ESM (imports relativos terminados en `.js`), Vitest, PostgreSQL y Redis. Todo sistema necesita PostgreSQL y Redis; en desarrollo y en las pruebas e2e los levanta `docker-compose.yml`, junto con Mailpit para el correo.

| Necesidad                                | Paquete                                                                                                            |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Servidor HTTP                            | `@nestjs/platform-express` (las subidas de archivos usan su `FileInterceptor`)                                     |
| Configuración                            | `@nestjs/config` con esquemas `zod`                                                                                |
| Validación de peticiones                 | `zod` con `StandardSchemaValidationPipe` (`@Body({ schema })`, `@Query({ schema })`, `@Param('id', { schema })`)   |
| Contexto de petición y transacciones     | `nestjs-cls`, `@nestjs-cls/transactional` y su adaptador de TypeORM                                                |
| Logs                                     | `ConsoleLogger` de `@nestjs/common` (JSON y ocultación de campos)                                                  |
| Trazas, errores y métricas en producción | `@nestjs/observe`                                                                                                  |
| Base de datos                            | `typeorm` 1.x, `@nestjs/typeorm` 12, `pg`                                                                          |
| Caché                                    | `@nestjs/cache-manager`, `cache-manager`, `@keyv/redis`                                                            |
| Autenticación, contraseñas y tokens      | `@nestjs/authentication`                                                                                           |
| Autorización                             | `@nestjs/authorization`                                                                                            |
| Límite de peticiones                     | `@nestjs/throttler` con `@nest-lab/throttler-storage-redis` (el almacenamiento en Redis que enlaza la doc de Nest) |
| Documentación OpenAPI                    | `@nestjs/swagger`                                                                                                  |
| Cabeceras de seguridad                   | `helmet`                                                                                                           |
| Eventos internos                         | `@nestjs/event-emitter`                                                                                            |
| Colas y tareas programadas               | `@nestjs/bullmq`, `bullmq`, `@nestjs/schedule`                                                                     |
| Bloqueos distribuidos                    | `@nestjs/locks`                                                                                                    |
| Email                                    | `@nestjs/mail`                                                                                                     |
| Archivos                                 | `@nestjs/storage`                                                                                                  |
| Salud                                    | `@nestjs/terminus`                                                                                                 |

## Convenciones de la API

**Rutas.** Prefijo global `api` y versionado por URI con versión por defecto `1`: `/api/v1/...`. Los endpoints de salud quedan fuera del prefijo y de la versión (`/health/live`, `/health/ready`). Swagger se sirve en `/docs` fuera de producción, o en producción si se activa por configuración.

**Respuesta exitosa.** Todo cuerpo va dentro de `data`; los listados paginados agregan `meta`:

```json
{ "data": { "id": "…", "email": "ana@ejemplo.com" } }
```

```json
{ "data": [ … ], "meta": { "page": 1, "limit": 20, "total": 135, "totalPages": 7 } }
```

- Paginación por offset, porque las pantallas administrativas necesitan el total: `?page=1&limit=20` (por defecto 20, máximo 100). Orden: `?sort=createdAt:desc` (varios campos separados por coma). Un listado sin fin o muy grande (feeds, historiales) usa cursor en su propio endpoint.
- `204 No Content` no lleva cuerpo. Las descargas, las respuestas en stream y SSE no se envuelven.
- Un `POST` que no crea nada (login, acciones, búsquedas) responde `200`, no `201`.
- Las entidades nunca se devuelven tal cual: cada endpoint arma su respuesta con un esquema de salida, y los campos sensibles (hash de contraseña, tokens) llevan `select: false` en la entidad.

**Error.** Un solo formato para todos los errores:

```json
{
  "statusCode": 404,
  "code": "NOT_FOUND",
  "message": "Usuario no encontrado",
  "details": [ … ],
  "requestId": "b1f0c6e2-…"
}
```

- `code` es estable y en `UPPER_SNAKE_CASE`: el frontend decide con `code`, no con `message`.
- `details` aparece solo cuando aporta algo; en errores de validación es `[{ "path": "email", "message": "…" }]`.
- Correspondencia: validación → 400 `VALIDATION_ERROR`; sin credenciales válidas → 401 `UNAUTHORIZED`; sin permiso → 403 `FORBIDDEN`; `NotFoundError` → 404 `NOT_FOUND`; `ConflictError` o violación de unicidad de PostgreSQL (`23505`) → 409 `CONFLICT`; `BusinessRuleError` → 422 `BUSINESS_RULE`; límite de peticiones → 429 `TOO_MANY_REQUESTS`; cualquier otro → 500 `INTERNAL_ERROR`, sin detalles internos.
- Los errores de dominio pueden traer su propio `code` (por ejemplo `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED`).
- Como los guards corren antes que los pipes, un cuerpo inválido de un anónimo en una ruta protegida es 401, no 400.

**Request ID.** Se toma de la cabecera `x-request-id` si viene y es válida (hasta 128 caracteres alfanuméricos, `-` o `_`); si no, se genera un UUID. Se devuelve en la cabecera `x-request-id` de toda respuesta, incluidas las que cortan los guards (401, 403, 429), y aparece en cada línea de log y en cada error.

**Idioma.** Los mensajes al usuario del Core están en español. Los permisos usan acciones en español (`leer`, `crear`, `editar`, `eliminar`).

## Resumen de módulos

El número es el orden de desarrollo y también el orden en que `CoreModule` los registra: cada módulo solo depende de los anteriores.

| #   | Módulo                  | Responsabilidad                                            | Depende de                             |
| --- | ----------------------- | ---------------------------------------------------------- | -------------------------------------- |
| 1   | CoreConfigModule        | Variables de entorno validadas y tipadas                   | —                                      |
| 2   | RequestContextModule    | Contexto por petición y request ID                         | —                                      |
| 3   | CoreHttpModule          | Errores, respuestas, validación y límite de peticiones     | CoreConfig, RequestContext             |
| 4   | LoggerModule            | Logs estructurados con request ID                          | CoreConfig, RequestContext             |
| 5   | DatabaseModule          | Conexión, entidad base, transacciones, migraciones         | CoreConfig, RequestContext             |
| 6   | CoreCacheModule         | Caché en Redis                                             | CoreConfig                             |
| 7   | UsersModule             | Cuentas: credenciales, estado, verificación y recuperación | Database                               |
| 8   | AuthModule              | Autenticación con JWT y refresh tokens                     | CoreConfig, Database, Users            |
| 9   | CoreAuthorizationModule | Roles y permisos                                           | Database, CoreCache, Auth              |
| 10  | JobsModule              | Colas y tareas programadas                                 | CoreConfig, RequestContext             |
| 11  | NotificationsModule     | Email con plantillas                                       | CoreConfig, Jobs, Users (eventos)      |
| 12  | CoreStorageModule       | Archivos en disco o nube                                   | CoreConfig, Database                   |
| 13  | AuditModule             | Historial completo de cambios                              | Database, RequestContext, Jobs         |
| 14  | HealthModule            | Liveness y readiness                                       | Database, CoreCache, Jobs, CoreStorage |

Los decoradores de permisos (`@Permissions()`, `@RequirePermissions()`) son metadatos que lee el guard global de CoreAuthorizationModule: usarlos en un controlador no obliga a importar ese módulo, así que no figura como dependencia.

## Carpeta shared/ (no es un módulo)

El código puro que no se inyecta vive en `src/core/shared/`, no depende de ningún módulo y se usa con un `import` normal. Se desarrolla primero:

- `dto/`: esquemas Zod y tipos de paginación (`page`, `limit`), ordenamiento (`sort`) y respuesta paginada (`{ data, meta }`).
- `errors/`: jerarquía de errores de dominio: `DomainError` (con `code` y `details` opcionales), `NotFoundError`, `ConflictError` y `BusinessRuleError`.
- `contracts/`: interfaces y tokens de inyección compartidos entre módulos (por ejemplo `USER_PROVIDER`), para que quien implementa un contrato no tenga que importar el módulo que lo usa.
- `types/` y `utils/`: interfaces, constantes y utilidades.

No existe un `SharedModule` ni un `CommonModule`: lo que no se inyecta va aquí y lo que tiene dependencias va en un módulo pequeño con un propósito.

# Módulos

## 1. CoreConfigModule

Carga y valida la configuración al arrancar: si falta una variable o es inválida, la aplicación no arranca y el error dice cuál. Todos los demás módulos leen su configuración de aquí y nunca de `process.env` directamente.

**Contenido**

- `ConfigModule` de `@nestjs/config`, global, con carga de `.env.<NODE_ENV>.local`, `.env.<NODE_ENV>`, `.env.local` y `.env`, en ese orden de prioridad. Las variables del entorno real ganan siempre.
- Validación con Zod al iniciar, que también convierte tipos (`z.coerce.number()`, `z.stringbool()` para booleanos, listas separadas por comas).
- Configuración agrupada en namespaces con `registerAs`, cada uno con su esquema y su tipo exportado, inyectado tipado (`@Inject(databaseConfig.KEY) config: ConfigType<typeof databaseConfig>`). Este módulo define los namespaces compartidos `app` y `redis`; cada módulo del Core declara el suyo (`database`, `auth`, `throttle`…) en su carpeta, y cada sistema añade los propios con `load`. Todos se validan juntos al arrancar.
- Un `.env.example` con todas las variables documentadas.

**Variables de los namespaces `app` y `redis`**

| Variable          | Namespace | Por defecto                                      |
| ----------------- | --------- | ------------------------------------------------ |
| `NODE_ENV`        | app       | `development`                                    |
| `PORT`            | app       | `3000`                                           |
| `APP_NAME`        | app       | `core` (también prefijo de las claves en Redis)  |
| `CORS_ORIGINS`    | app       | vacío (sin CORS)                                 |
| `TRUST_PROXY`     | app       | `0` (número de proxies delante de la aplicación) |
| `SWAGGER_ENABLED` | app       | `true` fuera de producción                       |
| `LOG_LEVEL`       | app       | `debug` en desarrollo, `log` en producción       |
| `REDIS_URL`       | redis     | obligatorio; lo usan caché, límite y colas       |

`NODE_ENV=production` es obligatorio en producción: además de los valores por defecto, `@nestjs/authentication` se niega a arrancar con stores en memoria.

**Qué no incluye:** parámetros que el usuario final cambia desde la aplicación ni secretos escritos en el código o en un `.env` versionado.

## 2. RequestContextModule

Guarda los datos de cada petición para que cualquier servicio, repositorio, el logger o un trabajo en segundo plano los lea sin recibir `req` como parámetro.

**Contenido**

- `ClsModule` de `nestjs-cls` (basado en `AsyncLocalStorage`), montado como middleware para que esté disponible desde el primer paso de la petición, antes de guards, interceptores y filtros.
- Request ID: lo toma de `x-request-id` o genera un UUID, y lo escribe en la cabecera de la respuesta desde ese mismo middleware, así que también la llevan las respuestas que cortan los guards.
- `RequestContext`, la API del Core: `requestId`, `ip` y `userId`. El usuario lo lee de `AuthenticationContext` de `@nestjs/authentication`, sin duplicarlo.
- `RequestContext.run({ requestId, userId }, fn)` para ejecutar código con contexto fuera de una petición (trabajos, tareas programadas, seeds).

**Qué no incluye:** proveedores con `Scope.REQUEST`; el contexto es un singleton.

## 3. CoreHttpModule

Infraestructura de cada petición HTTP: formato de errores y respuestas, validación, límite de peticiones y la configuración de la aplicación HTTP. Cada sistema llama a `configureApp()` en su `main.ts` y en sus tests e2e.

**Providers globales**

Se registran con `APP_FILTER`, `APP_INTERCEPTOR`, `APP_PIPE` y `APP_GUARD` dentro del módulo, no con `app.useGlobal...()`: así tienen inyección de dependencias y también se aplican en los tests e2e.

- Filtro global de excepciones con el formato de error de la API. Traduce los errores de `shared/errors`, las `HttpException` de Nest (incluidas las de los guards de autenticación, autorización y límite, conservando `WWW-Authenticate` y `Retry-After`), los errores de validación y las violaciones de unicidad. Los errores 500 se registran una vez, con su stack; al cliente solo llega `INTERNAL_ERROR`.
- Interceptor que envuelve las respuestas exitosas en `{ data }`, o en `{ data, meta }` cuando el handler devuelve un resultado paginado. No toca las rutas marcadas con `@RawResponse()` (descargas, streams), las `@Sse()` ni las de salud.
- `StandardSchemaValidationPipe` global. Los esquemas de entrada son estrictos (`z.strictObject`), así que una propiedad desconocida es un 400.
- Límite de peticiones con `@nestjs/throttler` y contadores en Redis, compartidos entre instancias: un límite general por IP y otro por cuenta (`account`, por defecto 5 cada 15 minutos por email e IP) que se aplica con un decorador a login, registro y recuperación de contraseña, según la receta "Rate-limit sign-in" de la documentación de `@nestjs/authentication`. El guard se registra como `ThrottlerGuard` más `{ provide: APP_GUARD, useExisting: ThrottlerGuard }`, para que los tests puedan reemplazarlo.

**Función configureApp()**

Lo que se configura sobre la aplicación y no son providers: `helmet`; CORS con la lista de orígenes de configuración (nunca `origin: true`); `trust proxy` con el número de proxies configurado, para que la IP del cliente sea la real; el logger de la aplicación; prefijo global `api` excluyendo `health`; versionado por URI; Swagger con autenticación Bearer; `enableShutdownHooks()`; y `keepAliveTimeout` mayor que el del balanceador.

**Configuración que recibe**

| Variable                         | Namespace | Por defecto       |
| -------------------------------- | --------- | ----------------- |
| `THROTTLE_TTL`, `THROTTLE_LIMIT` | throttle  | `60000` ms, `100` |

- En `forRoot`: límites general y por cuenta.
- En `configureApp`: Swagger y su ruta, prefijo y versión por defecto (desde el namespace `app`).

**Qué no incluye:** el contexto de petición (RequestContextModule), DTOs ni errores (`shared/`). Si empieza a acumular algo que no es infraestructura HTTP, esa parte merece su propio módulo.

## 4. LoggerModule

Reemplaza el logger por defecto de Nest por uno estructurado, con el mismo formato en todos los sistemas. Cada línea lleva el request ID, así que se puede seguir una petición completa en los logs.

**Contenido**

- `CoreLogger`, que extiende el `ConsoleLogger` de Nest y agrega a cada línea el request ID, el id del usuario, el nombre del sistema y el entorno. Se registra con `app.useLogger()` (la aplicación se crea con `bufferLogs: true` para no perder los logs del arranque). El resto del código usa `new Logger(MiClase.name)` de `@nestjs/common`, nunca `console.log`.
- Salida JSON en producción (`json: true`) y legible con colores en desarrollo, siempre a stdout.
- Ocultación de campos sensibles con la opción `redact`: `password`, `passwordHash`, `token`, `refreshToken`, `authorization`, `cookie` y números de tarjeta, más los que agregue el sistema. `redact` actúa sobre los parámetros, no sobre el texto del mensaje: un secreto nunca se interpola en el mensaje.
- Registro de cada petición (middleware que escribe al terminar la respuesta, cuando ya se conoce al usuario): método, ruta, código, duración en ms, request ID y usuario. Nivel `warn` para 4xx y `error` para 5xx.

**Configuración que recibe**

- Nivel mínimo de log (`LOG_LEVEL`; niveles de Nest: `verbose`, `debug`, `log`, `warn`, `error`, `fatal`).
- Campos adicionales a ocultar.
- Rutas excluidas del registro de peticiones (por defecto las de salud).

**Qué no incluye:** el historial de cambios de negocio (AuditModule) ni las trazas de producción (`@nestjs/observe`, ver "CoreModule y el módulo raíz").

## 5. DatabaseModule

Centraliza la conexión a la base de datos y los patrones de persistencia comunes. Con él, todas las tablas de todos los sistemas tienen los mismos campos de control y el mismo comportamiento de borrado.

TypeORM se eligió por su borrado lógico y la herencia de entidades sobre PostgreSQL.

**Contenido**

- `TypeOrmModule.forRootAsync()` configurado desde el namespace `database`, con `autoLoadEntities` y `synchronize: false`. Cada módulo registra sus entidades con `TypeOrmModule.forFeature()`.
- Entidad base abstracta `CoreEntity` (no `BaseEntity`, que ya existe en TypeORM) con: `id` (UUID), `createdAt`, `updatedAt`, `deletedAt` (borrado lógico), `createdBy`, `updatedBy`.
- Repositorio base genérico:
  - búsqueda por id (devuelve `null`) y por id obligatoria (lanza `NotFoundError`), y listado paginado con los DTOs de `shared/`;
  - actualización con un solo `UPDATE ... WHERE` que comprueba `affected`, nunca leer y luego `save()` (que reinserta una fila borrada en paralelo);
  - borrado lógico y restauración;
  - relleno de `createdBy` y `updatedBy` con el usuario del contexto (sin usuario, `null`);
  - emisión síncrona de `database.changed` (`create`, `update`, `delete`, `restore`, con valores anteriores y nuevos) para que AuditModule escriba dentro de la misma transacción.
- Transacciones con `@Transactional()` de `@nestjs-cls/transactional`: la transacción se propaga por el contexto, así que los repositorios llamados dentro participan sin recibir el `EntityManager`. Dentro de una transacción no se espera una llamada HTTP ni una cola.
- Nombres de tablas y columnas en `snake_case` con una `NamingStrategy` del Core; tablas en plural (`users`, `role_permissions`).
- Una columna única en una tabla con borrado lógico usa un índice único parcial (`WHERE deleted_at IS NULL`), para que un registro borrado no bloquee el valor.
- Migraciones siempre, `synchronize` nunca. Las del Core viven en `src/core/database/migrations/` y las del sistema en `src/database/migrations/`; un único `data-source.ts` carga ambas carpetas para el CLI de TypeORM. Scripts: `migration:generate`, `migration:create`, `migration:run`, `migration:revert`.

**Configuración que recibe**

| Variable                                                                                | Namespace | Por defecto                         |
| --------------------------------------------------------------------------------------- | --------- | ----------------------------------- |
| `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME` | database  | puerto `5432`; el resto obligatorio |
| `DATABASE_POOL_SIZE`, `DATABASE_LOGGING`                                                | database  | `10`, `false`                       |

- Si las migraciones se ejecutan al arrancar (por defecto no; en producción son un paso del despliegue, no de cada instancia).

**Ejemplo de entidad base**

```ts
export abstract class CoreEntity {
  @PrimaryGeneratedColumn('uuid') id: string;
  @CreateDateColumn({ type: 'timestamptz' }) createdAt: Date;
  @UpdateDateColumn({ type: 'timestamptz' }) updatedAt: Date;
  @DeleteDateColumn({ type: 'timestamptz' }) deletedAt?: Date;
  @Column({ type: 'uuid', nullable: true }) createdBy?: string;
  @Column({ type: 'uuid', nullable: true }) updatedBy?: string;
}
```

**Qué no incluye:** entidades de negocio ni el historial de cambios (AuditModule).

## 6. CoreCacheModule

Guarda resultados costosos en Redis para no recalcularlos en cada petición, y comparte entre instancias los datos que otros módulos del Core necesitan tener al día, como los permisos. Varios sistemas pueden compartir un mismo Redis sin pisarse gracias al prefijo de clave.

**Contenido**

- `CacheModule` de `@nestjs/cache-manager` sobre Redis (`@keyv/redis`). Las pruebas unitarias pueden usar el motor en memoria.
- `CacheService` con prefijo automático por sistema (`APP_NAME`, por ejemplo `facturacion:users:123`).
- Decorador para cachear respuestas de rutas `GET` con un tiempo de vida definido. No se usa en rutas cuya respuesta depende del usuario o de sus permisos, porque `CacheInterceptor` usa la URL como clave.
- Invalidación por clave y por grupo. `cache-manager` solo borra por clave, así que la invalidación por grupo (por ejemplo, todas las claves `users:*`) es propia del Core: un número de versión por grupo dentro de la clave, que se incrementa para invalidar.
- Indicador de salud de Redis.

**Configuración que recibe**

- Motor (`redis` por defecto, `memory` para pruebas); la conexión sale del namespace `redis`.
- Tiempo de vida por defecto.

**Qué no incluye:** colas de trabajo (JobsModule) ni los contadores del límite de peticiones (CoreHttpModule), aunque usen el mismo Redis.

## 7. UsersModule

Gestiona la cuenta de usuario: credenciales, estado y ciclo de vida. Solo guarda los datos de identidad; los datos de negocio de la persona (perfil, empresa, sucursal) pertenecen a cada sistema.

**Contenido**

- Hash y verificación de contraseñas con `PasswordHasher` de `@nestjs/authentication` (scrypt): `verify(password, found?.passwordHash)` se llama siempre, exista o no el usuario, para no revelar qué cuentas existen. El estado de la cuenta (bloqueada, deshabilitada) se informa solo después de una contraseña correcta.
- Política de contraseña configurable, validada al crear o cambiar la contraseña, no al iniciar sesión: longitud mínima (por defecto 8) y complejidad (al menos una letra y un número).
- Verificación de email y recuperación de contraseña con `EmailVerificationService` y `PasswordResetService` de `@nestjs/authentication`, que generan los tokens, guardan solo su hash, los vencen y los invalidan al usarlos. UsersModule implementa sus handlers (`EmailVerificationHandler`, `PasswordResetHandler`): buscar al usuario, marcarlo verificado, actualizar la contraseña (subiendo `token_version`) y "enviar", que emite un evento con el enlace.
- Bloqueo temporal tras varios intentos fallidos (por defecto 5 intentos, 15 minutos), desactivado por defecto: el límite por cuenta de CoreHttpModule ya frena la fuerza bruta, y el bloqueo permite que un tercero bloquee cuentas ajenas. Un login correcto reinicia el contador.
- Implementación por defecto del contrato `UserProvider` (`shared/contracts`) que usa AuthModule.
- Eventos de ciclo de vida con `@nestjs/event-emitter`: `users.created`, `users.email-verification-requested`, `users.email-verified`, `users.password-reset-requested`, `users.password-changed`, `users.locked`. Los que requieren un email llevan el enlace para que NotificationsModule lo envíe; el enlace no se registra en los logs. Los nombres y los tipos de los eventos se exportan desde el módulo.

**Tablas**

- `users`: campos de la entidad base, `email` (único entre los no borrados, en minúsculas), `username` (único, opcional), `password_hash`, `status` (`active`, `locked`, `pending_verification`, `disabled`), `email_verified_at`, `last_login_at`, `failed_login_attempts`, `locked_until`, `token_version` (entero; al subirlo se invalidan todas las sesiones y los access tokens vigentes).

**Endpoints** (bajo `/api/v1`)

| Método y ruta                                                      | Acceso                                           | Respuesta                            |
| ------------------------------------------------------------------ | ------------------------------------------------ | ------------------------------------ |
| `POST /account/register`                                           | Público, solo si el registro público está activo | 201 con el usuario                   |
| `POST /account/verify-email` `{ token }`                           | Público                                          | 200; 400 si el enlace es inválido    |
| `POST /account/resend-verification` `{ email }`                    | Público                                          | 202, exista o no la cuenta           |
| `POST /account/forgot-password` `{ email }`                        | Público                                          | 202, exista o no la cuenta           |
| `POST /account/reset-password` `{ token, password }`               | Público                                          | 200; invalida todas las sesiones     |
| `POST /account/change-password` `{ currentPassword, newPassword }` | Cualquier usuario autenticado                    | 200; invalida las demás sesiones     |
| `GET /users`, `GET /users/:id`                                     | Permiso `users:leer`                             | Listado paginado / usuario           |
| `POST /users`                                                      | Permiso `users:crear`                            | 201; alta por un administrador       |
| `PATCH /users/:id`                                                 | Permiso `users:editar`                           | 200; cambia email, username o estado |
| `DELETE /users/:id`                                                | Permiso `users:eliminar`                         | 204; borrado lógico                  |

**Cómo se extiende en cada sistema**

- Opción A (recomendada): una entidad propia del sistema (`Employee`, `Customer`) con relación uno a uno con `users`.
- Opción B: el sistema hereda de la entidad de usuario y le agrega columnas. Es más simple, pero acopla más al Core.

**Configuración que recibe**

- Campo de login (`email` o `username`).
- Política de contraseña; bloqueo por intentos fallidos (activo o no, intentos y duración).
- Duración de los enlaces de verificación (por defecto 24 h) y de recuperación (por defecto 1 h), y las URLs del frontend a las que apuntan.
- Si el registro público está permitido (por defecto no) y si se exige verificar el email para iniciar sesión.

**Qué no incluye:** perfiles, datos personales extendidos ni datos de negocio, ni el envío de los emails (NotificationsModule, al escuchar los eventos). Si se usa un proveedor externo de identidad (Keycloak, Auth0), este módulo no se usa.

## 8. AuthModule

Verifica quién hace cada petición: emite y valida los tokens y deja al usuario autenticado en `AuthenticationContext`. Configura `@nestjs/authentication` y le aporta los providers y stores del Core.

**Contenido**

- `AuthenticationModule.forRootAsync()` con el access token (HS256, secreto de al menos 32 bytes; nunca se rellena ni se deriva un secreto corto) y el refresh token, desde el namespace `auth`. Su guard global exige un token válido en toda ruta salvo las marcadas con `@Public()`.
- Login con credenciales a través de `UserProvider` (implementado por defecto por UsersModule). Credenciales inválidas, cuenta bloqueada o deshabilitada responden 401 con `code` `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED` o `ACCOUNT_DISABLED`.
- `TokenService.issue(userId, { claims: { ver } })`: el payload lleva solo `sub` y `ver` (versión del token). Ni roles, ni permisos, ni datos personales.
- Rotación de refresh tokens del paquete: cada uso emite uno nuevo y reutilizar uno ya usado revoca toda su familia.
- `JwtBearerProvider` del Core, cuyo `validate()` carga al usuario en cada petición y comprueba que esté activo y que `ver` coincida con su `token_version`. El paquete no revoca access tokens ya emitidos; esta comprobación hace que un bloqueo, un cambio de contraseña o un "cerrar todas las sesiones" se apliquen de inmediato.
- Stores en PostgreSQL registrados con `AuthenticationStorage.registerSource({ refreshTokens, emailTokens })`: `RefreshTokenStore` (tabla `refresh_tokens`) y `EmailTokenStore` (tabla `email_tokens`, que usan la verificación de email y la recuperación de contraseña).
- API keys para integraciones entre sistemas con `ApiKeyProvider` (tabla `api_keys`, claves guardadas como SHA-256), desactivadas por defecto. Su gestión (crear, listar, revocar) queda pendiente de definir antes de activarlas.
- Se usan tal cual los decoradores del paquete (`@Public()`, `@CurrentUser()`) y, en servicios, `AuthenticationContext`; el Core no los reimplementa.
- Los eventos de `AuthenticationEvents` (`sign-in`, `refresh-token-reused`…) se registran en el log; un `refresh-token-reused` como `warn`. AuditModule los escucha para el historial.

**Tablas**

- `refresh_tokens`: los campos de `RefreshTokenStore` (`id`, `family_id`, `user_id`, `created_at`, `expires_at`, `family_expires_at`, `used_at`, `revoked`, `claims`).
- `email_tokens`: los campos de `EmailTokenStore` (hash del token, propósito, usuario, vencimiento, uso).
- `api_keys`: `id`, `user_id`, `hash`, `expires_at`, `created_at`.

**Endpoints** (bajo `/api/v1`)

| Método y ruta                            | Acceso                        | Respuesta                                             |
| ---------------------------------------- | ----------------------------- | ----------------------------------------------------- |
| `POST /auth/login` `{ login, password }` | Público, límite por cuenta    | 200 `{ accessToken, refreshToken, expiresIn }`        |
| `POST /auth/refresh` `{ refreshToken }`  | Público                       | 200 con un par nuevo                                  |
| `POST /auth/logout` `{ refreshToken }`   | Cualquier usuario autenticado | 204; revoca esa sesión                                |
| `POST /auth/logout-all`                  | Cualquier usuario autenticado | 204; sube `token_version` y revoca todas las sesiones |
| `GET /auth/me`                           | Cualquier usuario autenticado | 200 con id, email, username y estado                  |

**Contrato que usa** (`shared/contracts/user-provider.ts`)

```ts
export const USER_PROVIDER = Symbol('USER_PROVIDER');

export interface UserProvider {
  validateCredentials(login: string, password: string): Promise<AuthUser>; // lanza el error de login que corresponda
  findById(id: string): Promise<AuthUser | null>;
  incrementTokenVersion(id: string): Promise<void>;
}
```

**Configuración que recibe**

| Variable                                          | Namespace | Por defecto                    |
| ------------------------------------------------- | --------- | ------------------------------ |
| `AUTH_ACCESS_TOKEN_SECRET`                        | auth      | obligatorio, al menos 32 bytes |
| `AUTH_ACCESS_TOKEN_TTL`, `AUTH_REFRESH_TOKEN_TTL` | auth      | `15m`, `30d`                   |

- Si las API keys están activas.
- Implementación de `UserProvider`, si el sistema no usa la de UsersModule.

**Qué no incluye:** decidir qué puede hacer el usuario (CoreAuthorizationModule) ni gestionar la cuenta (UsersModule). Si se usa un proveedor externo de identidad, este módulo queda reducido a validar sus tokens con un `AuthenticationProvider` propio.

## 9. CoreAuthorizationModule

Decide qué puede hacer el usuario ya autenticado. Usa control de acceso por roles y permisos (RBAC) sobre `@nestjs/authorization`; el permiso que exige cada endpoint se deduce de su ruta y su método HTTP.

**Contenido**

- `AuthorizationModule.forRoot()` de `@nestjs/authorization` y su guard global, que deniega por defecto: un endpoint sin `@Can()`, `@Can.Anyone()` o `@Public()` responde 403 y aparece en el log de arranque.
- Permisos con formato `recurso:acción` (por ejemplo `facturas:crear`, `users:leer`).
- `PermissionPolicy`, la política del Core: compara el permiso que exige el endpoint con los permisos del usuario, que obtiene de la caché o, si no están, de la base (usuario → roles → permisos). Su `before()` deja pasar al rol de superadministrador.
- Decoradores, construidos sobre `@Can(PermissionPolicy, …)`:
  - `@RequirePermissions()` en la clase del controlador: activa la deducción del permiso para todos sus endpoints. Todo controlador protegido lo lleva una vez.
  - `@Permissions('facturas:anular')` en un endpoint: permiso explícito, para acciones que no son CRUD o rutas que no encajan en la convención.
  - Para "cualquier usuario autenticado" se usa `@Can.Anyone()` del paquete, sin alias propio.
- Convención para deducir el permiso: el recurso es el último segmento estático de la ruta de `@Controller()`, y la acción sale del método HTTP: `GET` → `leer`, `POST` → `crear`, `PATCH`/`PUT` → `editar`, `DELETE` → `eliminar`. Por ejemplo, `POST /facturas` exige `facturas:crear` y `GET /clientes/:id/facturas` exige `facturas:leer`. Si la ruta del método tiene un segmento estático propio (por ejemplo `POST /facturas/:id/anular`), no se deduce nada: tiene que llevar `@Permissions()`, y si no lo lleva la aplicación no arranca y lista esas rutas. Renombrar la ruta de un controlador cambia el nombre de sus permisos.
- Catálogo de permisos generado al arrancar (`onApplicationBootstrap`): el Core recorre las rutas con el `DiscoveryService` de Nest, deduce todos los permisos (incluidos los de `@Permissions()`) y los sincroniza con la base con inserciones idempotentes (`ON CONFLICT DO NOTHING`), porque varias instancias pueden arrancar a la vez. Los que ya no existen en el código se marcan como obsoletos (`deprecated_at`) en lugar de borrarse.
- Roles iniciales declarados por cada sistema en la configuración: al arrancar se crean los que no existen con sus permisos. Si un rol ya existe, no se le quitan los permisos que un administrador le haya agregado.
- Caché de permisos por usuario en CoreCacheModule, invalidada al cambiar los roles de un usuario o los permisos de un rol. Como vive en Redis, la invalidación llega a todas las instancias.
- Las comprobaciones por registro (por ejemplo, editar solo lo propio) se hacen en el servicio con `AuthorizationService.authorize()` y políticas propias del sistema, sin cambiar estos decoradores.

**Tablas**

- `roles`: entidad base, `name` (único), `description`, `is_system` (los del Core y los iniciales no se pueden borrar).
- `permissions`: `id`, `key` (único, `recurso:acción`), `description`, `deprecated_at`.
- `role_permissions`: `role_id`, `permission_id`.
- `user_roles`: `user_id`, `role_id`. La clave foránea a `users` existe en la migración, pero la entidad no declara la relación, para que UsersModule no conozca los roles.

**Endpoints** (bajo `/api/v1`)

| Método y ruta                                                                          | Acceso                                                                                         |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `GET /me/access`                                                                       | `@Can.Anyone()`: roles y permisos del usuario, para que el frontend muestre u oculte funciones |
| `GET /roles`, `GET /roles/:id`, `POST /roles`, `PATCH /roles/:id`, `DELETE /roles/:id` | Permisos `roles:*`                                                                             |
| `PUT /roles/:id/permissions` `{ permissions: string[] }`                               | `@Permissions('roles:editar')`                                                                 |
| `GET /permissions`                                                                     | Permiso `permissions:leer`                                                                     |
| `PUT /users/:id/roles` `{ roles: string[] }`                                           | `@Permissions('users:asignar-roles')`                                                          |

Ocultar elementos en el frontend no es seguridad: el guard valida cada petición igual.

**Configuración que recibe**

- Roles iniciales del sistema y los permisos de cada uno.
- Nombre del rol de superadministrador (por defecto `superadmin`).
- Tiempo de caché de los permisos (por defecto 5 minutos).

**Qué no incluye:** la autenticación (AuthModule) ni reglas de negocio específicas de un sistema, como límites por monto o aprobaciones.

## 10. JobsModule

Ejecuta trabajos fuera de la petición HTTP: tareas pesadas, diferidas o programadas. Así la API responde rápido y los fallos se reintentan solos.

**Contenido**

- Colas con `@nestjs/bullmq` sobre Redis, con el prefijo del sistema (`APP_NAME`): registro de colas y procesadores.
- Opciones por defecto que BullMQ no trae: reintentos (`attempts`, que por defecto es 1) con espera exponencial, y retención limitada de trabajos completados y fallidos (`removeOnComplete`, `removeOnFail`) para que Redis no crezca sin fin.
- Trabajos idempotentes: un reintento puede ejecutar un trabajo dos veces, así que cada uno se encola con un `jobId` derivado del trabajo (por ejemplo `welcome-email:<userId>`).
- Propagación del request ID y del usuario desde la petición original: el procesador ejecuta el trabajo dentro de `RequestContext.run()` y `AuthenticationContext.run()`.
- Tareas programadas tipo cron con `@nestjs/schedule`, con zona horaria explícita.
- Bloqueo distribuido con `@nestjs/locks` para que una tarea programada no se ejecute en cada instancia.
- Indicador de salud de las colas.

**Configuración que recibe**

- Reintentos y retención por defecto; la conexión sale del namespace `redis`.
- Zona horaria por defecto de las tareas programadas.

**Qué no incluye:** la lógica de cada trabajo; los procesadores concretos los escribe cada sistema (reportes, importaciones, integraciones lentas, limpiezas periódicas).

## 11. NotificationsModule

Envía email con plantillas. El sistema pide "enviar la plantilla X a este destinatario" y el módulo resuelve el formato, la cola y el transporte.

**Contenido**

- `NotificationsService` con un método para enviar una plantilla a un destinatario.
- Email con `MailModule` de `@nestjs/mail` y sus transportes (SMTP, Amazon SES, etc.).
- Plantillas con el `FileTemplateEngine` de `@nestjs/mail` (sintaxis tipo Handlebars sin helpers): el Core trae las de verificación de email y recuperación de contraseña, y cada sistema puede reemplazarlas o agregar las suyas.
- Todo envío pasa por una cola de JobsModule, con reintentos; nunca se envía dentro de la petición ni del listener de un evento.
- Escucha de los eventos de UsersModule para enviar los emails de cuenta sin código adicional.
- En desarrollo y pruebas envía a Mailpit, o solo registra el mensaje en el log.

**Configuración que recibe**

- Transporte de email y sus credenciales (obligatorias en producción).
- Remitente por defecto.
- Ruta de las plantillas del sistema.

**Qué no incluye:** SMS, push, notificaciones en tiempo real dentro de la aplicación (WebSockets) ni la bandeja de notificaciones del usuario (ver "Módulos que quedan fuera por ahora").

## 12. CoreStorageModule

Guarda y sirve archivos con la misma interfaz, estén en disco local o en la nube. Cambiar de disco a S3 es un cambio de configuración, no de código.

**Contenido**

- `StorageModule` de `@nestjs/storage` y sus discos: local (por defecto), Amazon S3 y compatibles (MinIO, Cloudflare R2), entre otros.
- Subida con `FileInterceptor` de `@nestjs/platform-express` y `uploadToDisk({ disk, contentTypes })`, que escribe el archivo en streaming y valida el tipo real por su contenido (415 si no está permitido) y el tamaño con `limits.fileSize` (413).
- Nombres de archivo generados por el módulo (UUID) y organizados por carpetas; el nombre original se guarda como metadato.
- URLs firmadas con vencimiento: `signedUrl()` para descargas y `signedUpload()` para subidas directas desde el navegador, con `contentType` y `contentLength` fijados en la firma. Una subida directa no pasa por la validación de contenido del servidor, así que el archivo se verifica al registrarlo.
- Entidad de metadatos del archivo (`files`: nombre original, tipo, tamaño, clave, propietario), basada en `CoreEntity`.
- Indicador de salud del almacenamiento.

**Configuración que recibe**

- Disco y credenciales.
- Bucket o carpeta raíz.
- Tipos permitidos y tamaño máximo por defecto.

**Qué no incluye:** procesamiento de archivos (redimensionar imágenes, generar PDF); eso se hace en trabajos de JobsModule o en cada sistema.

## 13. AuditModule

Registra el historial completo de cambios: quién hizo qué, cuándo y sobre qué registro, con el estado anterior y el nuevo. Complementa los campos `createdBy` y `updatedBy` de la entidad base, que solo guardan el último cambio.

**Contenido**

- Tabla `audit_logs`: `id`, `user_id`, `action` (`create`, `update`, `delete`, `restore` o una acción de negocio), `entity`, `entity_id`, `old_values` y `new_values` (JSONB, solo los campos cambiados en `update`), `ip`, `request_id`, `created_at`.
- Captura automática de cambios en las entidades marcadas con `@Auditable()`, escuchando el evento `database.changed` del repositorio base. No usa subscribers del ORM: un `UPDATE` sin `save()` no les entrega los valores anteriores.
- `AuditService.record('facturas:anular', …)` para acciones de negocio que no son un simple cambio de datos; los eventos de inicio de sesión llegan desde `AuthenticationEvents`.
- Exclusión de campos sensibles en los valores guardados (hash de contraseña, tokens), más los que configure el sistema.
- Escritura en la misma transacción (por defecto) o asíncrona, según lo que exija el sistema.
- Consulta paginada del historial por entidad, por registro y por usuario: `GET /audit-logs` con filtros, permiso `audit-logs:leer`.
- Política de retención: tiempo de conservación y limpieza periódica con una tarea programada de JobsModule.

**Configuración que recibe**

- Modo de escritura (transaccional o asíncrona).
- Campos excluidos.
- Tiempo de retención (por defecto, sin límite).

**Qué no incluye:** los logs técnicos de la aplicación (LoggerModule).

## 14. HealthModule

Expone endpoints que indican si la aplicación está viva y lista para recibir tráfico. Docker, Kubernetes y los balanceadores de carga los usan para reiniciar o retirar instancias.

**Contenido**

- `GET /health/live` (liveness): responde si el proceso está en pie. No consulta dependencias externas.
- `GET /health/ready` (readiness): comprueba PostgreSQL (`TypeOrmHealthIndicator`), Redis, las colas y el almacenamiento. Responde 503 si alguno falla.
- Indicadores de los demás módulos: cada uno marca el suyo con un decorador y HealthModule los encuentra con el `DiscoveryService`, así ningún módulo importa HealthModule.
- `TerminusModule.forRoot({ gracefulShutdownTimeoutMs })`: al recibir `SIGTERM`, readiness responde 503 durante ese tiempo antes de cerrar, para que el balanceador deje de enviar tráfico.
- Comprobaciones de memoria (heap) y disco con umbrales configurables, desactivadas por defecto y fuera de readiness: un umbral alcanzado en todas las instancias las retiraría a la vez.
- Endpoints `@Public()` y `@SkipThrottle()`, sin envoltorio `{ data }` (responden el formato de `@nestjs/terminus`).

**Configuración que recibe**

- Ruta base de los endpoints (por defecto `health`).
- Tiempo de apagado ordenado (por defecto 2 s).
- Umbrales de memoria y disco, si se activan.
- Indicadores adicionales del sistema (por ejemplo, una API externa crítica).

**Qué no incluye:** métricas de rendimiento ni paneles de monitoreo (`@nestjs/observe`).

# Organización del proyecto

## Módulos que quedan fuera por ahora

| Módulo                     | Por qué queda fuera                                                                                                        | Cuándo agregarlo                                                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SettingsModule             | No todos los sistemas necesitan parámetros editables desde la aplicación, y un almacén genérico tiende a acumular de todo. | Cuando dos sistemas necesiten parámetros o feature flags que un administrador cambie sin desplegar, de la misma forma.                                                       |
| SMS y push (Notifications) | Ningún sistema los necesita hoy.                                                                                           | Cuando dos sistemas los pidan: se agregan a NotificationsModule como proveedores intercambiables por token (`SMS_PROVIDER`, `PUSH_PROVIDER`).                                |
| EventsModule               | Los eventos internos ya los resuelve `@nestjs/event-emitter` sin envoltorio.                                               | Cuando los sistemas se comuniquen por un broker (RabbitMQ, Kafka) o se necesite el patrón outbox (`@nestjs/outbox`).                                                         |
| HttpClientModule           | `@nestjs/axios` ya existe; el envoltorio solo aporta estandarización.                                                      | Cuando varios sistemas consuman APIs externas (pagos, facturación electrónica) y convenga unificar timeouts, reintentos (`@nestjs/resilience`) y propagación del request ID. |

## Estructura de carpetas

```
src/
  core/
    core.module.ts      # CoreModule: el único módulo del Core que importa el sistema
    core.options.ts     # CoreOptions: las decisiones de código de cada sistema
    observe.ts          # createObserveModule(), compartido por CoreModule y main.ts
    shared/             # carpeta sin módulo: código puro
      dto/
      errors/
      contracts/
      types/
      utils/
    config/             # 1. CoreConfigModule
    request-context/    # 2. RequestContextModule
    http/               # 3. CoreHttpModule
      filters/
      interceptors/
      configure-app.ts
    logger/             # 4. LoggerModule
    database/           # 5. DatabaseModule
      migrations/       # migraciones de las tablas del Core
    cache/              # 6. CoreCacheModule
    users/              # 7. UsersModule
    auth/               # 8. AuthModule
    authorization/      # 9. CoreAuthorizationModule
    jobs/               # 10. JobsModule
    notifications/      # 11. NotificationsModule
    storage/            # 12. CoreStorageModule
    audit/              # 13. AuditModule
    health/             # 14. HealthModule
  database/
    data-source.ts      # DataSource para el CLI de TypeORM
    migrations/         # migraciones del sistema
  modules/              # módulos de negocio del sistema, uno por funcionalidad
    clientes/
    facturas/
    catalogo/           # cuando crecen, agrupados por dominio
      productos/
      categorias/
  app.module.ts         # CoreModule + módulos de negocio
  main.ts
test/                   # pruebas e2e
docker-compose.yml      # PostgreSQL, Redis y Mailpit para desarrollo y e2e
.env.example
```

## CoreModule y el módulo raíz

El `AppModule` de cada sistema tiene dos partes: el Core configurado con `CoreModule.forRoot()` y los módulos de negocio, importados directamente. No hay un módulo agregador para el negocio: ahí el orden no importa y no hay configuración común; cuando los módulos crecen se agrupan por dominio.

```ts
// src/app.module.ts
@Module({
  imports: [
    CoreModule.forRoot({
      config: [facturacionConfig],
      logger: { redact: ['rut'] },
      users: { loginField: 'email' },
      authorization: { roles: ROLES_INICIALES },
    }),
    ClientesModule,
    FacturasModule,
  ],
})
export class AppModule {}
```

`CoreModule` registra primero `ObserveModule`, para que registre todo lo demás (y antes que `BullModule`, para reportar los trabajos que siguen corriendo al apagar), después `EventEmitterModule`, y luego los 14 módulos en el orden de la tabla "Resumen de módulos". Ningún sistema puede alterar ese orden.

El orden de importación fija el de los guards globales: límite de peticiones (CoreHttp), autenticación (Auth) y autorización (CoreAuthorization). `@nestjs/authorization` se niega a arrancar si su guard queda antes que el de autenticación. El límite va primero a propósito, para contar también los intentos fallidos; por eso cuenta por IP y por cuenta, no por usuario autenticado.

```ts
// src/core/core.module.ts (resumido)
@Module({})
export class CoreModule {
  static forRoot(options: CoreOptions): DynamicModule {
    return {
      module: CoreModule,
      imports: [
        ObserveModule.forRootAsync(
          /* enabled solo en producción; http.ignore: rutas de salud */
        ),
        EventEmitterModule.forRoot(),
        CoreConfigModule.forRoot({ load: options.config }),
        RequestContextModule.forRoot(),
        CoreHttpModule.forRoot(options.http),
        LoggerModule.forRoot(options.logger),
        DatabaseModule.forRoot(),
        CoreCacheModule.forRoot(options.cache),
        UsersModule.forRoot(options.users),
        AuthModule.forRoot(options.auth),
        CoreAuthorizationModule.forRoot(options.authorization),
        JobsModule.forRoot(options.jobs),
        NotificationsModule.forRoot(options.notifications),
        CoreStorageModule.forRoot(options.storage),
        AuditModule.forRoot(options.audit),
        HealthModule.forRoot(options.health),
      ],
    };
  }
}
```

Cada módulo lee por defecto su namespace de configuración; las opciones de `CoreModule.forRoot()` son solo las decisiones de código del sistema (roles, campo de login, campos a ocultar, entidades auditadas) y todas tienen valores por defecto.

Y en `main.ts`, la configuración que no son providers:

```ts
const app = await NestFactory.create(AppModule, {
  bufferLogs: true,
  instrument: ObserveInstrument,
});
configureApp(app);
await app.listen(app.get(ConfigService).get('app.port'), '0.0.0.0');
```

Observe no envía nada hasta vincular el proyecto con `npx @nestjs/observe link`, que escribe `OBSERVE_APP_KEY` y `OBSERVE_APP_SECRET` en `.env`; en producción la clave sale de los secretos de la plataforma. Adopta el `x-request-id` como id de traza.

## Pruebas

- Unitarias junto al código (`*.spec.ts`) con Vitest; los mocks son `vi.fn()`.
- E2E en `test/` contra la aplicación completa, creada con `Test.createTestingModule({ imports: [AppModule] })` y `configureApp(app)`, con PostgreSQL, Redis y Mailpit reales levantados con `docker-compose.yml`. Vitest ejecuta los archivos en paralelo, así que cada archivo usa su propio esquema de base de datos con las migraciones aplicadas y su propio prefijo en Redis.
- Ayudas comunes: `PasswordHasher` reemplazado por `new PasswordHasher({ logN: 10 })`, usuarios autenticados con `TokenService.issue()` sin pasar por el login, `ThrottlerGuard` reemplazable con `overrideProvider` y `ObserveModule` con `enabled: false`. Una prueba por sistema inicia sesión por la ruta real, para detectar un orden de guards incorrecto.
- Cada módulo se entrega con las pruebas de su comportamiento: unitarias para la lógica y e2e para sus endpoints y su integración con los guards globales.
- `npm test`, `npm run test:e2e` y `npm run lint` en verde antes de dar un módulo por terminado.

## Desarrollo y versionado

- Los módulos se desarrollan en el orden de la tabla "Resumen de módulos", después de `shared/`. `CoreModule` se crea con el primer módulo y suma cada uno al terminarlo, en ese mismo orden.
- Antes de implementar un módulo, su sección de este documento debe estar completa (contenido, tablas, endpoints, configuración). Lo que falte se resuelve y se escribe aquí antes de programar.
- El proyecto base sigue versionado semántico con etiquetas de git y un `CHANGELOG.md` que explica qué cambia en cada versión y cómo llevarlo a un sistema existente.
- Cada sistema nuevo se crea a partir de la última versión del Core y puede traer mejoras posteriores desde su repositorio.
