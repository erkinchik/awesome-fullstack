> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 NestJS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# NestJS Interview Prep

> A comprehensive study guide covering core NestJS concepts with code examples, interview tips, and follow-up questions.

---

## Table of Contents

| # | Topic | Difficulty |
|---|-------|-----------|
| — | [[#NestJS Request Lifecycle]] | — |
| 1 | [[#1. Controllers 🟢\|Controllers]] | 🟢 Easy |
| 2 | [[#2. Providers 🟢\|Providers]] | 🟢 Easy |
| 3 | [[#3. Modules 🟢\|Modules]] | 🟢 Easy |
| 4 | [[#4. Middlewares 🟢\|Middlewares]] | 🟢 Easy |
| 5 | [[#5. Exception Filters 🔴\|Exception Filters]] | 🔴 High priority |
| 6 | [[#6. Interceptors 🔴\|Interceptors]] | 🔴 High priority |
| 7 | [[#7. Pipes 🔴\|Pipes]] | 🔴 High priority |
| 8 | [[#8. Guards 🔴\|Guards]] | 🔴 High priority |
| 9 | [[#9. Dependency Injection 🔴\|Dependency Injection]] | 🔴 High priority |
| 10 | [[#10. Injection Scopes 🟡\|Injection Scopes]] | 🟡 Medium |
| 11 | [[#11. Circular Dependency 🟡\|Circular Dependency]] | 🟡 Medium |
| 12 | [[#12. Module Reference 🟢\|Module Reference]] | 🟢 Easy |
| 13 | [[#13. Lifecycle Events 🟡\|Lifecycle Events]] | 🟡 Medium |
| 14 | [[#14. Serialization 🟡\|Serialization]] | 🟡 Medium |
| 15 | [[#15. Versioning 🟢\|Versioning]] | 🟢 Easy |
| 16 | [[#16. Caching with Redis 🟢\|Caching with Redis]] | 🟢 Easy |
| 17 | [[#17. RxJS Observables & HttpService 🔴\|RxJS Observables & HttpService]] | 🔴 High priority |

---

## NestJS Request Lifecycle

> [!important]
> This is one of the most common interview questions. Memorise this order and be able to explain what happens at each stage.

When an HTTP request arrives at a NestJS application, it passes through the following pipeline **in order**:

```
Incoming Request
       │
       ▼
  1. Middleware          (runs before routing; has access to req/res/next)
       │
       ▼
  2. Guards              (authorization check; returns true/false)
       │
       ▼
  3. Interceptors        (before handler — transform request, add context)
       │
       ▼
  4. Pipes               (validate & transform route parameters/body)
       │
       ▼
  5. Controller Handler  (the actual route method)
       │
       ▼
  6. Interceptors        (after handler — transform response, logging)
       │
       ▼
  Outgoing Response

  7. Exception Filters   (not a final step: catch exceptions thrown at ANY stage —
                          middleware, guards, interceptors, pipes, handler —
                          and format the error response)
```

### Key points per stage

| Stage | Purpose | Can short-circuit? | Has access to ExecutionContext? |
|---|---|---|---|
| Middleware | Cross-cutting concerns (logging, CORS, body parsing) | Yes (by not calling `next()`) | No |
| Guards | Auth/authorization | Yes (return `false`) | Yes |
| Interceptors (pre) | Request transformation, timing, caching | Yes (return early) | Yes |
| Pipes | Validation & transformation of inputs | Yes (throw exception) | No (only argument) |
| Controller | Business logic entry point | — | — |
| Interceptors (post) | Response transformation, error mapping | Yes | Yes |
| Exception Filters | Error handling, formatting error responses | — | Yes |

> [!tip]
> A common follow-up: "Where would you put authentication?" → Guard. "Where would you log every request?" → Middleware or Interceptor. "Where would you validate a DTO?" → Pipe.

---

## 1. Controllers 🟢

**Docs:** https://docs.nestjs.com/controllers | **Difficulty:** Easy

### What is a Controller?

Controllers are responsible for **handling incoming HTTP requests** and **returning responses** to the client. They are the entry point of your application's request-handling logic.

A controller is a class decorated with `@Controller()`. Route handlers inside a controller are methods decorated with HTTP method decorators such as `@Get()`, `@Post()`, `@Put()`, `@Patch()`, `@Delete()`, etc.

### Basic Example

```typescript
import { Controller, Get, Post, Body, Param, Query, HttpCode, Header } from '@nestjs/common';
import { CreateCatDto } from './dto/create-cat.dto';
import { CatsService } from './cats.service';

@Controller('cats')  // route prefix: /cats
export class CatsController {
  constructor(private readonly catsService: CatsService) {}

  @Get()
  findAll(@Query('limit') limit: number) {
    return this.catsService.findAll(limit);
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.catsService.findOne(+id);
  }

  @Post()
  @HttpCode(201)
  @Header('Cache-Control', 'none')
  create(@Body() createCatDto: CreateCatDto) {
    return this.catsService.create(createCatDto);
  }
}
```

### Key Decorators

| Decorator | Purpose |
|---|---|
| `@Controller('prefix')` | Defines a controller with optional route prefix |
| `@Get()`, `@Post()`, `@Put()`, `@Patch()`, `@Delete()` | HTTP method handlers |
| `@Param('id')` | Extracts a route parameter |
| `@Query('key')` | Extracts a query string parameter |
| `@Body()` | Extracts the request body |
| `@Headers('key')` | Extracts a request header |
| `@Ip()` | Extracts the client IP |
| `@HostParam()` | Extracts host parameters (subdomain routing) |
| `@HttpCode(201)` | Sets the response status code |
| `@Header('key', 'value')` | Sets a response header |
| `@Redirect('url', 301)` | Redirects to a URL |
| `@Req()` / `@Res()` | Injects the raw Express/Fastify request/response objects |

### Standard vs Library-Specific Responses

NestJS has two approaches:
- **Standard (recommended):** Return a value from the handler. NestJS serialises it to JSON automatically. Status code defaults to `200` (or `201` for POST).
- **Library-specific:** Inject `@Res()` and use `res.json(...)` directly. This gives full control but loses NestJS's built-in response handling (interceptors may not work).

> [!warning]
> Mixing `@Res()` with standard response mode can break interceptors. If you must use `@Res()`, use `@Res({ passthrough: true })` to keep NestJS response handling active.

### Route Wildcards

```typescript
@Get('ab*cd')  // matches abcd, ab_cd, abecd, etc.
findAll() { ... }
```

### Async Handlers

Controllers fully support `async/await` and RxJS `Observable` returns:

```typescript
@Get()
async findAll(): Promise<Cat[]> {
  return this.catsService.findAll();
}

@Get()
findAllObservable(): Observable<Cat[]> {
  return this.catsService.findAll$();
}
```

### How to Answer in an Interview

"A Controller in NestJS handles routing — it maps incoming HTTP requests to handler methods. You decorate the class with `@Controller()` and individual methods with `@Get()`, `@Post()` etc. Controllers should stay thin — they delegate actual business logic to Services (Providers). They also have access to route params via `@Param()`, query strings via `@Query()`, and the request body via `@Body()`."

**Common follow-up questions:**
- What is the difference between `@Res()` and the standard response approach?
- How do you handle file uploads in a controller?
- How does subdomain routing work with `@HostParam()`?

---

## 2. Providers 🟢

**Docs:** https://docs.nestjs.com/providers | **Difficulty:** Easy

### What is a Provider?

Providers are the fundamental building blocks in NestJS for **business logic, data access, and any injectable service**. The main idea is that providers can be **injected** as dependencies — NestJS's IoC (Inversion of Control) container manages instantiation and wiring.

A class becomes a provider by decorating it with `@Injectable()`.

### Service Example

```typescript
import { Injectable } from '@nestjs/common';
import { Cat } from './interfaces/cat.interface';

@Injectable()
export class CatsService {
  private readonly cats: Cat[] = [];

  create(cat: Cat) {
    this.cats.push(cat);
  }

  findAll(): Cat[] {
    return this.cats;
  }
}
```

### Provider Registration

Providers must be registered in a module:

```typescript
@Module({
  providers: [CatsService],  // shorthand for { provide: CatsService, useClass: CatsService }
})
export class CatsModule {}
```

### Types of Providers

**1. Class providers (standard)**
```typescript
{ provide: CatsService, useClass: CatsService }
// or simply:
CatsService
```

**2. Value providers**
```typescript
const mockCatsService = { findAll: () => [] };

{ provide: CatsService, useValue: mockCatsService }
```
Useful for testing (mocks) or injecting config objects.

**3. Factory providers**
```typescript
{
  provide: 'CONNECTION',
  useFactory: async (optionsProvider: OptionsProvider) => {
    const options = await optionsProvider.get();
    return new DatabaseConnection(options);
  },
  inject: [OptionsProvider],
}
```
Useful when the provider instance depends on runtime values or other providers.

**4. Alias providers**
```typescript
{ provide: 'AliasedService', useExisting: CatsService }
```

**5. Non-class-based tokens (string/symbol)**
```typescript
// Registration
{ provide: 'API_KEY', useValue: 'my-secret-key' }

// Injection
constructor(@Inject('API_KEY') private apiKey: string) {}
```

### Optional Providers

```typescript
constructor(@Optional() @Inject('HTTP_OPTIONS') private httpOptions?: HttpOptions) {}
```

### How to Answer in an Interview

"Providers are injectable classes (or values/factories) managed by NestJS's DI container. The most common provider is a Service — you mark it `@Injectable()`, register it in a module's `providers` array, and inject it via constructor injection. NestJS also supports value providers, factory providers, and non-class tokens for more advanced cases."

**Common follow-up questions:**
- What is the difference between `useClass`, `useValue`, `useFactory`, and `useExisting`?
- How would you inject a string or configuration value?
- How do you mock a provider in unit tests?

---

## 3. Modules 🟢

**Docs:** https://docs.nestjs.com/modules | **Difficulty:** Easy

### What is a Module?

A Module is a class decorated with `@Module()` that organises related code — controllers, providers, and imports — into a **cohesive unit**. Every NestJS app has at least one module: the **root module** (`AppModule`), which is the starting point for building the application graph.

### Module Decorator Properties

```typescript
@Module({
  imports: [],      // other modules whose exported providers are needed here
  controllers: [],  // controllers declared in this module
  providers: [],    // providers (services) available within this module
  exports: [],      // providers to make available to modules that import this module
})
```

### Feature Module Example

```typescript
// cats.module.ts
@Module({
  imports: [TypeOrmModule.forFeature([Cat])],
  controllers: [CatsController],
  providers: [CatsService],
  exports: [CatsService],  // CatsService is now available to any module that imports CatsModule
})
export class CatsModule {}

// app.module.ts
@Module({
  imports: [CatsModule],
})
export class AppModule {}
```

### Shared Modules

In NestJS, modules are **singletons by default** — the same instance of a provider is shared across all modules that import it. To share a provider, you `export` it from its module.

### Global Modules

```typescript
@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

`@Global()` makes a module available everywhere without needing to import it explicitly. Use sparingly — it breaks encapsulation.

### Dynamic Modules

Dynamic modules allow you to create customisable modules:

```typescript
@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        { provide: 'DB_OPTIONS', useValue: options },
        DatabaseService,
      ],
      exports: [DatabaseService],
      global: true,
    };
  }

  // forFeature pattern for per-feature config (e.g., TypeORM repositories)
  static forFeature(entities: EntityClassOrSchema[]): DynamicModule {
    return {
      module: DatabaseModule,
      providers: entities.map(entity => ({
        provide: getRepositoryToken(entity),
        useFactory: (ds: DataSource) => ds.getRepository(entity),
        inject: [DataSource],
      })),
      exports: [...],
    };
  }
}
```

> [!tip]
> The `forRoot` / `forFeature` pattern (used by TypeORM, ConfigModule, etc.) is a standard NestJS convention for dynamic modules. Know it well.

### Module Re-exporting

```typescript
@Module({
  imports: [CommonModule],
  exports: [CommonModule],  // re-export so importers also get CommonModule's providers
})
export class CoreModule {}
```

### How to Answer in an Interview

"Modules are the organisational unit of a NestJS app. They group related controllers and providers together. You control what a module exposes via `exports` — only exported providers can be injected in other modules. The root AppModule ties everything together. Dynamic modules (like `TypeOrmModule.forRoot()`) are a powerful pattern for configurable, reusable modules."

**Common follow-up questions:**
- What is the difference between `imports` and `providers`?
- When would you use `@Global()`?
- How does `forRoot` / `forFeature` work?
- How does module encapsulation affect provider visibility?

---

## 4. Middlewares 🟢

**Docs:** https://docs.nestjs.com/middleware | **Difficulty:** Easy

### What is Middleware?

Middleware is a function called **before the route handler**. It has access to the `request`, `response`, and `next()` function (Express-compatible). Middleware can:
- Execute any code
- Modify the request/response objects
- End the request-response cycle
- Call `next()` to pass control to the next middleware

NestJS middleware is equivalent to Express middleware.

### Class-based Middleware

```typescript
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
    next();
  }
}
```

### Functional Middleware

For simple cases with no dependencies:

```typescript
export function logger(req: Request, res: Response, next: NextFunction) {
  console.log(`Request...`);
  next();
}
```

### Applying Middleware

Middleware is applied in the module via `configure()` — the module must implement `NestModule`:

```typescript
import { Module, NestModule, MiddlewareConsumer, RequestMethod } from '@nestjs/common';

@Module({ controllers: [CatsController] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes(CatsController);                          // apply to whole controller

    consumer
      .apply(LoggerMiddleware)
      .forRoutes({ path: 'cats', method: RequestMethod.GET }); // apply to specific route

    consumer
      .apply(cors(), helmet(), LoggerMiddleware)           // multiple middleware in order
      .exclude({ path: 'cats', method: RequestMethod.GET })
      .forRoutes(CatsController);
  }
}
```

### Global Middleware

```typescript
const app = await NestFactory.create(AppModule);
app.use(helmet());  // applies to all routes
```

> [!tip]
> **Middleware vs Guards:** Middleware runs before Guards. Middleware doesn't have access to `ExecutionContext` (no knowledge of which handler will process the request). Use Guards for authentication/authorisation, use Middleware for generic request transformation or third-party Express middleware (like `helmet`, `cors`, `morgan`).

### How to Answer in an Interview

"Middleware in NestJS works exactly like Express middleware — it runs before the route handler and has access to `req`, `res`, and `next()`. It's registered via the `configure()` method in a module. Middleware is great for logging, CORS, body parsing, or attaching data to requests. Unlike Guards, Middleware doesn't know which controller/handler will handle the request."

**Common follow-up questions:**
- What is the difference between Middleware and Guards?
- Can middleware be async?
- How do you apply middleware to specific routes only?
- How do you use third-party Express middleware in NestJS?

---

## 5. Exception Filters 🔴

**Docs:** https://docs.nestjs.com/exception-filters | **Difficulty:** High priority

### What are Exception Filters?

Exception Filters are responsible for **catching unhandled exceptions** across the application and transforming them into appropriate HTTP responses. NestJS has a built-in **global exception filter** that handles `HttpException` and its subclasses. Any exception not caught elsewhere propagates to the exception filter layer.

### Built-in HTTP Exceptions

NestJS ships with a set of standard exceptions that extend `HttpException`:

```typescript
throw new BadRequestException('Validation failed');         // 400
throw new UnauthorizedException('Not authenticated');       // 401
throw new ForbiddenException('Access denied');              // 403
throw new NotFoundException(`Cat #${id} not found`);        // 404
throw new ConflictException('Email already exists');        // 409
throw new UnprocessableEntityException('Invalid payload');  // 422
throw new InternalServerErrorException();                   // 500
```

Base usage:
```typescript
throw new HttpException('Forbidden', HttpStatus.FORBIDDEN);
// Response: { "statusCode": 403, "message": "Forbidden" }

throw new HttpException({ status: 403, error: 'This is a custom message' }, HttpStatus.FORBIDDEN);
```

### Custom Exception Filter

```typescript
import {
  ExceptionFilter, Catch, ArgumentsHost,
  HttpException, HttpStatus,
} from '@nestjs/common';
import { Request, Response } from 'express';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    const status = exception.getStatus();
    const exceptionResponse = exception.getResponse();

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message:
        typeof exceptionResponse === 'string'
          ? exceptionResponse
          : (exceptionResponse as any).message,
    });
  }
}
```

**Catch everything (including non-HTTP errors):**

```typescript
@Catch()  // no argument = catch all exceptions
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
    });
  }
}
```

### Applying Exception Filters

**Method-scoped:**
```typescript
@Post()
@UseFilters(HttpExceptionFilter)
async create(@Body() createCatDto: CreateCatDto) { ... }
```

**Controller-scoped:**
```typescript
@UseFilters(HttpExceptionFilter)
@Controller('cats')
export class CatsController { ... }
```

**Global (recommended for most cases):**
```typescript
// main.ts
app.useGlobalFilters(new HttpExceptionFilter());

// OR via module (allows DI):
@Module({
  providers: [
    { provide: APP_FILTER, useClass: HttpExceptionFilter },
  ],
})
export class AppModule {}
```

> [!important]
> Filters registered via `APP_FILTER` token support dependency injection, while filters registered with `app.useGlobalFilters()` do not (they are outside the DI context).

### ArgumentsHost

`ArgumentsHost` is a utility object that provides methods to retrieve the arguments being passed to a handler. It is context-agnostic (works for HTTP, WebSockets, microservices):

```typescript
// HTTP context
const ctx = host.switchToHttp();
const req = ctx.getRequest();
const res = ctx.getResponse();

// WebSocket context
const ctx = host.switchToWs();
const client = ctx.getClient();
const data = ctx.getData();

// RPC context
const ctx = host.switchToRpc();
```

### How to Answer in an Interview

"Exception Filters are not a sequential pipeline step — they catch exceptions thrown anywhere in the application and format the error response. NestJS has a built-in filter for `HttpException` subclasses. You implement `ExceptionFilter`, use `@Catch()` to declare which exception types to catch (or catch all with `@Catch()`), and apply the filter at method, controller, or global scope. For global filters that need DI, use `APP_FILTER`."

**Common follow-up questions:**
- What happens if an exception is thrown in an interceptor vs. in a controller?
- How does `ArgumentsHost` work and why is it needed?
- How would you log every exception to an external service?
- What is the order: does the exception filter run before or after the interceptor's `catchError`?

> [!tip]
> Exception filters also catch errors from RxJS `throwError()` observable streams. For interceptors using `catchError`, the error either gets re-thrown (passing to exception filter) or transformed into a response.

---

## 6. Interceptors 🔴

**Docs:** https://docs.nestjs.com/interceptors | **Difficulty:** High priority

### What are Interceptors?

Interceptors are classes decorated with `@Injectable()` that implement `NestInterceptor`. They have access to `ExecutionContext` and a `CallHandler` (which wraps the route handler). Interceptors can:

- Execute logic **before** the route handler
- Execute logic **after** the route handler (transform the result)
- Transform exceptions thrown by the handler
- Extend/override handler behaviour
- Cache responses

They are inspired by AOP (Aspect-Oriented Programming) and work with RxJS Observables.

### Interface

```typescript
export interface NestInterceptor<T = any, R = any> {
  intercept(context: ExecutionContext, next: CallHandler<T>): Observable<R> | Promise<Observable<R>>;
}
```

`next.handle()` returns an `Observable` of the response value. Using RxJS operators on this observable is how you transform the response.

### Logging Interceptor Example

```typescript
import {
  Injectable, NestInterceptor, ExecutionContext, CallHandler,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const now = Date.now();
    const req = context.switchToHttp().getRequest();
    console.log(`Before: ${req.method} ${req.url}`);

    return next.handle().pipe(
      tap(() => console.log(`After: ${Date.now() - now}ms`)),
    );
  }
}
```

### Response Transform Interceptor

A very common pattern — wrapping all responses in a `{ data: ... }` envelope:

```typescript
import { map } from 'rxjs/operators';

export interface Response<T> {
  data: T;
}

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, Response<T>> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<Response<T>> {
    return next.handle().pipe(map(data => ({ data })));
  }
}
```

### Cache Interceptor (short-circuit example)

```typescript
@Injectable()
export class CacheInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const isCached = true; // check cache
    if (isCached) {
      return of(cachedData);  // short-circuit, never calls handler
    }
    return next.handle();
  }
}
```

### Error Mapping Interceptor

```typescript
import { catchError } from 'rxjs/operators';
import { throwError } from 'rxjs';

@Injectable()
export class ErrorsInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      catchError(err => throwError(() => new BadGatewayException())),
    );
  }
}
```

### Applying Interceptors

```typescript
// Method-scoped
@UseInterceptors(LoggingInterceptor)
@Get()
findAll() { ... }

// Controller-scoped
@UseInterceptors(LoggingInterceptor)
@Controller('cats')
export class CatsController { ... }

// Global
app.useGlobalInterceptors(new LoggingInterceptor());

// Global with DI support
{ provide: APP_INTERCEPTOR, useClass: LoggingInterceptor }
```

### ExecutionContext

`ExecutionContext` extends `ArgumentsHost` and adds handler metadata:

```typescript
const handler = context.getHandler();    // the route method reference
const controller = context.getClass();   // the controller class
const type = context.getType();          // 'http' | 'ws' | 'rpc'
```

This allows reading custom metadata set by `@SetMetadata()` decorators.

> [!important]
> **Key difference from Middleware:** Interceptors run after Guards and have access to the `ExecutionContext` (which handler/controller is involved). They also run symmetrically — both before AND after the handler via the Observable chain.

### How to Answer in an Interview

"Interceptors are AOP-inspired classes that wrap route handlers. They use RxJS Observables: `next.handle()` executes the handler and returns an Observable of the result. By using RxJS operators like `tap`, `map`, `catchError`, you can add logic before the handler runs, transform/log the response, or handle errors. Common use cases: logging execution time, response envelope transformation, caching, and error mapping."

**Common follow-up questions:**
- What RxJS operators have you used in interceptors?
- How would you implement a timeout interceptor?
- What is the difference between an Interceptor and Middleware for logging?
- How do interceptors interact with exception filters?

---

## 7. Pipes 🔴

**Docs:** https://docs.nestjs.com/pipes | **Difficulty:** High priority

### What are Pipes?

Pipes are classes decorated with `@Injectable()` that implement `PipeTransform`. They operate on the **arguments** being processed by a route handler. Pipes have two typical use cases:

1. **Transformation** — convert input data (e.g., string `"123"` → number `123`)
2. **Validation** — evaluate input and throw an exception if invalid

Pipes run **after** guards and interceptors (pre-handler), just before the controller method is called.

### Built-in Pipes

NestJS ships with several pipes out of the box:

| Pipe | Purpose |
|---|---|
| `ValidationPipe` | Validate DTOs using `class-validator` decorators |
| `ParseIntPipe` | Parse string to integer |
| `ParseFloatPipe` | Parse string to float |
| `ParseBoolPipe` | Parse string to boolean |
| `ParseArrayPipe` | Parse array of values |
| `ParseUUIDPipe` | Parse and validate UUID strings |
| `ParseEnumPipe` | Parse string to enum value |
| `DefaultValuePipe` | Provide a default if value is `undefined` |
| `ParseFilePipe` | Validate uploaded files |

### Usage Examples

```typescript
// Parameter-level pipe
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  // id is guaranteed to be a number here
  return this.catsService.findOne(id);
}

// With options
@Get(':id')
findOne(
  @Param('id', new ParseIntPipe({ errorHttpStatusCode: HttpStatus.NOT_ACCEPTABLE }))
  id: number,
) { ... }

// Default value
@Get()
findAll(
  @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number,
) { ... }
```

### ValidationPipe with class-validator

This is the most powerful and commonly used pattern:

```typescript
// main.ts — global validation
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,        // strip properties not in DTO
  forbidNonWhitelisted: true, // throw if unknown properties present
  transform: true,        // auto-transform payloads to DTO instances
  transformOptions: {
    enableImplicitConversion: true, // convert query params based on TS types
  },
}));
```

```typescript
// create-cat.dto.ts
import { IsString, IsInt, IsEmail, Min, Max, IsOptional } from 'class-validator';
import { Transform } from 'class-transformer';

export class CreateCatDto {
  @IsString()
  name: string;

  @IsInt()
  @Min(0)
  @Max(30)
  age: number;

  @IsEmail()
  email: string;

  @IsOptional()
  @IsString()
  breed?: string;
}
```

### Custom Pipe

```typescript
import { PipeTransform, Injectable, ArgumentMetadata, BadRequestException } from '@nestjs/common';

@Injectable()
export class ParsePositiveIntPipe implements PipeTransform<string, number> {
  transform(value: string, metadata: ArgumentMetadata): number {
    const val = parseInt(value, 10);
    if (isNaN(val) || val <= 0) {
      throw new BadRequestException(`${metadata.data} must be a positive integer`);
    }
    return val;
  }
}
```

`ArgumentMetadata` contains:
- `type`: `'body' | 'query' | 'param' | 'custom'`
- `metatype`: the TS type of the parameter
- `data`: the string passed to the decorator (e.g., `'id'` in `@Param('id')`)

### Global Pipe Registration

```typescript
// Without DI (main.ts)
app.useGlobalPipes(new ValidationPipe());

// With DI support (module)
{ provide: APP_PIPE, useClass: ValidationPipe }
```

> [!important]
> `ValidationPipe` requires `class-validator` and `class-transformer` packages:
> ```
> npm install class-validator class-transformer
> ```
> Without `transform: true`, `@Body()` is a plain object, not a DTO class instance, so class-transformer decorators like `@Exclude()` won't work.

### How to Answer in an Interview

"Pipes in NestJS operate on handler arguments — they either validate and throw if something is invalid, or transform the value before it reaches the handler. The most common pattern is using `ValidationPipe` globally with DTOs decorated via `class-validator`. Custom pipes implement `PipeTransform` and can be applied at the parameter, method, controller, or global level."

**Common follow-up questions:**
- What is `whitelist: true` in `ValidationPipe`?
- How does `transform: true` change behavior?
- How would you validate a nested DTO?
- What is the difference between a Pipe and a Middleware for input validation?

---

## 8. Guards 🔴

**Docs:** https://docs.nestjs.com/guards | **Difficulty:** High priority

### What are Guards?

Guards are classes decorated with `@Injectable()` that implement `CanActivate`. They have a **single responsibility**: determine whether a request should be handled by the route handler or not (return `true` or `false`).

Guards run **after Middleware** and **before Interceptors** in the request lifecycle.

> [!important]
> Guards have access to `ExecutionContext`, which means they know which controller and handler method will process the request. This is what makes them superior to Middleware for authorization — Middleware is "blind" to the route.

### Basic Guard

```typescript
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Observable } from 'rxjs';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean> {
    const request = context.switchToHttp().getRequest();
    return this.validateRequest(request);
  }

  private validateRequest(request: Request): boolean {
    // e.g., check if Authorization header exists
    return !!request.headers['authorization'];
  }
}
```

### Role-based Authorization Guard with Metadata

A real-world pattern using `@SetMetadata` and `Reflector`:

```typescript
// roles.decorator.ts
import { SetMetadata } from '@nestjs/common';
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

// roles.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),  // check method-level metadata first
      context.getClass(),    // then controller-level metadata
    ]);

    if (!requiredRoles) return true; // no roles required = open route

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some(role => user?.roles?.includes(role));
  }
}

// Usage in controller
@Roles('admin')
@UseGuards(RolesGuard)
@Delete(':id')
remove(@Param('id') id: string) { ... }
```

### JWT Auth Guard (common pattern)

```typescript
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private jwtService: JwtService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = this.extractToken(request);

    if (!token) throw new UnauthorizedException();

    try {
      const payload = this.jwtService.verify(token);
      request.user = payload; // attach user to request for controllers
      return true;
    } catch {
      throw new UnauthorizedException('Invalid token');
    }
  }

  private extractToken(request: Request): string | null {
    const [type, token] = request.headers['authorization']?.split(' ') ?? [];
    return type === 'Bearer' ? token : null;
  }
}
```

### Applying Guards

```typescript
// Method-scoped
@UseGuards(AuthGuard)
@Get('profile')
getProfile() { ... }

// Controller-scoped
@UseGuards(AuthGuard, RolesGuard)
@Controller('admin')
export class AdminController { ... }

// Global
app.useGlobalGuards(new AuthGuard());

// Global with DI support
{ provide: APP_GUARD, useClass: JwtAuthGuard }
```

### Public Routes Decorator Pattern

When a global auth guard is applied, you need a way to mark certain routes as public:

```typescript
// public.decorator.ts
export const Public = () => SetMetadata('isPublic', true);

// jwt-auth.guard.ts
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const isPublic = this.reflector.getAllAndOverride<boolean>('isPublic', [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;
    // ...JWT validation logic
  }
}

// Usage
@Public()
@Post('login')
login(@Body() loginDto: LoginDto) { ... }
```

### How to Answer in an Interview

"Guards implement `CanActivate` and return a boolean (or a Promise/Observable of boolean). They run before interceptors and after middleware. The key advantage over middleware is that Guards have access to `ExecutionContext` — they know the exact route handler. Combined with `Reflector` to read custom metadata (`@SetMetadata`), guards enable elegant role-based access control. If a guard returns `false`, NestJS throws a `ForbiddenException`."

**Common follow-up questions:**
- What exception is thrown when a guard returns `false`?
- How does `Reflector.getAllAndOverride` differ from `Reflector.get`?
- How do you mark routes as public when using a global auth guard?
- Can a guard modify the request object?

---

## 9. Dependency Injection 🔴

**Docs:** https://docs.nestjs.com/providers#dependency-injection + https://docs.nestjs.com/fundamentals/injection-scopes | **Difficulty:** High priority

### What is Dependency Injection?

Dependency Injection (DI) is a design pattern where objects receive their dependencies from an external source rather than creating them themselves. NestJS implements DI using an **IoC (Inversion of Control) container** that manages the instantiation and wiring of providers.

### How NestJS DI Works

1. You decorate a class with `@Injectable()` — this marks it as a managed provider
2. You declare it in a module's `providers` array
3. NestJS reads TypeScript metadata (via `reflect-metadata`) to determine constructor parameter types
4. When a class needs a provider, the IoC container resolves and injects it

```typescript
@Injectable()
export class CatsService {
  constructor(
    // NestJS resolves DogsService automatically based on type
    private readonly dogsService: DogsService,
    // For non-class tokens, use @Inject()
    @Inject('CONFIG') private readonly config: AppConfig,
  ) {}
}
```

> [!important]
> For DI to work, you **must** have `emitDecoratorMetadata: true` and `experimentalDecorators: true` in your `tsconfig.json`. These allow NestJS to read type information at runtime via `reflect-metadata`.

### Constructor Injection vs Property Injection

**Constructor injection (recommended):**
```typescript
@Injectable()
export class CatsService {
  constructor(private readonly dogsService: DogsService) {}
}
```

**Property injection (use sparingly):**
```typescript
@Injectable()
export class CatsService {
  @Inject(DogsService)
  private readonly dogsService: DogsService;
}
```

Property injection is sometimes needed to break circular dependencies, but constructor injection is preferred as it makes dependencies explicit and testable.

### Custom Provider Tokens

```typescript
// String token
{ provide: 'DATABASE_URL', useValue: process.env.DATABASE_URL }

// Symbol token (avoids naming collisions)
export const CONFIG_TOKEN = Symbol('CONFIG_TOKEN');
{ provide: CONFIG_TOKEN, useValue: config }

// Injection
constructor(@Inject('DATABASE_URL') private dbUrl: string) {}
constructor(@Inject(CONFIG_TOKEN) private config: Config) {}
```

### Factory Providers with Async Initialisation

```typescript
{
  provide: TypeOrmModule,
  useFactory: async (configService: ConfigService): Promise<TypeOrmModuleOptions> => ({
    type: 'postgres',
    host: configService.get('DB_HOST'),
    port: configService.get<number>('DB_PORT'),
    // ...
  }),
  inject: [ConfigService],
}
```

### DI in Tests

A core benefit of NestJS DI is easy testing — you can replace any provider with a mock:

```typescript
const module = await Test.createTestingModule({
  providers: [
    CatsController,
    {
      provide: CatsService,
      useValue: {
        findAll: jest.fn().mockResolvedValue([]),
        create: jest.fn(),
      },
    },
  ],
}).compile();
```

### How to Answer in an Interview

"NestJS's DI system works via an IoC container. You mark a class as injectable with `@Injectable()`, declare it in a module's `providers` array, and request it as a constructor parameter. The container reads TypeScript type metadata to resolve dependencies automatically. For non-class tokens (strings, symbols, values), you use `@Inject()` explicitly. The key benefit is loose coupling and testability — in tests you swap real services for mocks."

**Common follow-up questions:**
- How does NestJS know what to inject without explicit configuration?
- What is the `@Inject()` decorator used for?
- How does DI work across module boundaries?
- How would you inject an async-initialised provider (e.g., a database connection)?

---

## 10. Injection Scopes 🟡

**Docs:** https://docs.nestjs.com/fundamentals/injection-scopes | **Difficulty:** Medium

### What are Injection Scopes?

By default, every provider in NestJS is a **singleton** — created once and shared across the entire application. Injection scopes let you control the **lifetime of a provider instance**.

### The Three Scopes

```typescript
import { Injectable, Scope } from '@nestjs/common';

// DEFAULT (Singleton) — one instance for the entire app lifetime
@Injectable({ scope: Scope.DEFAULT })
export class CatsService {}

// REQUEST — a new instance created for each incoming request
@Injectable({ scope: Scope.REQUEST })
export class CatsService {}

// TRANSIENT — a new instance created each time it is injected
@Injectable({ scope: Scope.TRANSIENT })
export class CatsService {}
```

| Scope | Instance lifetime | Use case |
|---|---|---|
| `DEFAULT` (Singleton) | App lifetime | Stateless services, shared resources (DB connections, config) |
| `REQUEST` | Per HTTP request | Services that need request context (user, tenant isolation) |
| `TRANSIENT` | Per injection | Services with mutable state that should not be shared |

### Scope Bubbling

> [!important]
> **Scope bubbling** is a critical concept. When a `REQUEST`-scoped provider is injected into a `DEFAULT`-scoped provider, the `DEFAULT` provider is automatically promoted to `REQUEST` scope. Scope bubbles **up** the dependency tree.

```
RequestScopedService (REQUEST)
    ↑ injected into
SingletonService (DEFAULT → becomes REQUEST)
    ↑ injected into
Controller (DEFAULT → becomes REQUEST)
```

This can have **significant performance implications** — if a request-scoped provider is injected into a controller, a new controller instance is created for every request.

### REQUEST Scope Provider — Accessing the Request Object

```typescript
import { Injectable, Scope, Inject } from '@nestjs/common';
import { REQUEST } from '@nestjs/core';
import { Request } from 'express';

@Injectable({ scope: Scope.REQUEST })
export class CatsService {
  constructor(@Inject(REQUEST) private request: Request) {}

  findAll() {
    const user = this.request.user; // access request data
    return this.catsRepository.findByUser(user.id);
  }
}
```

### Durable Providers (NestJS v9+)

For multi-tenant applications, `Durable` providers create one instance per tenant (not per request), reducing overhead while maintaining tenant isolation:

```typescript
@Injectable({ scope: Scope.REQUEST, durable: true })
export class TenantService {}
```

### How to Answer in an Interview

"NestJS providers are singletons by default, which is the most performant option. `REQUEST` scope creates a new provider instance per HTTP request, which is useful when the provider needs access to the request object (e.g., for multi-tenancy or per-user state). `TRANSIENT` scope creates a new instance every time the provider is injected. The important concept is scope bubbling — if a request-scoped provider is used anywhere in the dependency chain, all providers in that chain get promoted to request scope."

**Common follow-up questions:**
- What is the performance impact of REQUEST scope?
- How do you access the request object in a REQUEST-scoped provider?
- What are durable providers?
- How does scope bubbling work?

---

## 11. Circular Dependency 🟡

**Docs:** https://docs.nestjs.com/fundamentals/circular-dependency | **Difficulty:** Medium

### What is a Circular Dependency?

A circular dependency occurs when two providers (or modules) depend on each other:

```
ServiceA → depends on → ServiceB
ServiceB → depends on → ServiceA  ← CIRCULAR!
```

NestJS cannot resolve this naturally because it needs to instantiate one before the other.

### Resolving with `forwardRef()`

`forwardRef()` tells NestJS to defer the resolution of the reference — it uses a lazy proxy:

**Between providers:**
```typescript
// cats.service.ts
@Injectable()
export class CatsService {
  constructor(
    @Inject(forwardRef(() => DogsService))
    private dogsService: DogsService,
  ) {}
}

// dogs.service.ts
@Injectable()
export class DogsService {
  constructor(
    @Inject(forwardRef(() => CatsService))
    private catsService: CatsService,
  ) {}
}
```

**Between modules:**
```typescript
// cats.module.ts
@Module({
  imports: [forwardRef(() => DogsModule)],
})
export class CatsModule {}

// dogs.module.ts
@Module({
  imports: [forwardRef(() => CatsModule)],
})
export class DogsModule {}
```

### ModuleRef as an Alternative

Instead of `forwardRef()`, you can lazily retrieve a provider using `ModuleRef`:

```typescript
@Injectable()
export class CatsService implements OnModuleInit {
  private dogsService: DogsService;

  constructor(private moduleRef: ModuleRef) {}

  onModuleInit() {
    // Resolve AFTER the module has been fully initialised
    this.dogsService = this.moduleRef.get(DogsService, { strict: false });
  }
}
```

> [!warning]
> Circular dependencies are a code smell — they often indicate that responsibilities should be reorganised. Consider extracting shared logic into a third service that both depend on, rather than having them depend on each other.

### How to Answer in an Interview

"Circular dependencies happen when two providers or modules depend on each other. NestJS resolves this with `forwardRef()`, which creates a lazy reference resolved after both classes exist. Both sides of the circular dependency need `forwardRef()`. A better architectural solution is to extract shared functionality into a third shared service to eliminate the cycle entirely."

**Common follow-up questions:**
- When would `forwardRef()` be necessary?
- What are the risks of using `forwardRef()`?
- How would you refactor to avoid a circular dependency?

---

## 12. Module Reference 🟢

**Docs:** https://docs.nestjs.com/fundamentals/module-ref | **Difficulty:** Easy

### What is ModuleRef?

`ModuleRef` is a reference to the internal provider container (the module's DI context). It allows you to:
- Retrieve providers dynamically at runtime (without constructor injection)
- Create instances of non-injectable (transient) classes
- Access providers from other modules

### Basic Usage

```typescript
import { Injectable, OnModuleInit } from '@nestjs/common';
import { ModuleRef } from '@nestjs/core';

@Injectable()
export class CatsService implements OnModuleInit {
  private catsRepository: CatsRepository;

  constructor(private moduleRef: ModuleRef) {}

  onModuleInit() {
    this.catsRepository = this.moduleRef.get(CatsRepository);
    // For providers not in the current module context (global):
    this.catsRepository = this.moduleRef.get(CatsRepository, { strict: false });
  }
}
```

### Resolving Scoped Providers

`moduleRef.get()` only works for singleton providers. For request/transient scoped providers, use `resolve()`:

```typescript
const transientService = await this.moduleRef.resolve(TransientService);
```

Each `resolve()` call returns a new instance (different DI container sub-tree). To get the same instance within a lifecycle, use a `contextId`:

```typescript
import { ContextIdFactory } from '@nestjs/core';

const contextId = ContextIdFactory.create();
const s1 = await this.moduleRef.resolve(TransientService, contextId);
const s2 = await this.moduleRef.resolve(TransientService, contextId);
// s1 === s2 — same instance within this contextId
```

### Creating Instances Dynamically

```typescript
// For classes that are NOT registered as providers
const someClass = await this.moduleRef.create(SomeClass);
```

### How to Answer in an Interview

"`ModuleRef` gives you programmatic access to the DI container at runtime. Use `get()` for singletons and `resolve()` for scoped providers. It's useful in scenarios where you can't use constructor injection — like lazy loading, dynamic service resolution based on runtime conditions, or breaking circular dependencies."

---

## 13. Lifecycle Events 🟡

**Docs:** https://docs.nestjs.com/fundamentals/lifecycle-events | **Difficulty:** Medium

### What are Lifecycle Events?

NestJS provides lifecycle hooks that let you tap into key moments in the application's life. Both modules and injectable providers/controllers can implement these hooks.

### Lifecycle Sequence

```
Application Bootstrap:
┌─────────────────────────────────────────────┐
│  1. OnModuleInit       (providers & modules) │
│  2. OnApplicationBootstrap                   │
│  [app starts listening for connections]       │
└─────────────────────────────────────────────┘

Application Shutdown:
┌─────────────────────────────────────────────┐
│  1. OnModuleDestroy    (providers & modules) │
│  2. BeforeApplicationShutdown               │
│  [connections closed]                        │
│  3. OnApplicationShutdown                   │
└─────────────────────────────────────────────┘
```

### Hook Interfaces

| Hook | Interface | When |
|---|---|---|
| `onModuleInit()` | `OnModuleInit` | After the module's providers are initialised |
| `onApplicationBootstrap()` | `OnApplicationBootstrap` | After all modules initialised, before listening |
| `onModuleDestroy()` | `OnModuleDestroy` | After receiving a termination signal |
| `beforeApplicationShutdown()` | `BeforeApplicationShutdown` | After `onModuleDestroy`, before connections close |
| `onApplicationShutdown()` | `OnApplicationShutdown` | After connections are closed |

### Example

```typescript
import { Injectable, OnModuleInit, OnModuleDestroy, OnApplicationBootstrap } from '@nestjs/common';

@Injectable()
export class DatabaseService implements OnModuleInit, OnApplicationBootstrap, OnModuleDestroy {
  private connection: DatabaseConnection;

  async onModuleInit() {
    // Called once when the module initialises
    this.connection = await DatabaseConnection.create();
    console.log('Database connected');
  }

  onApplicationBootstrap() {
    // All modules are ready; safe to call other services
    console.log('App is bootstrapped and ready');
  }

  async onModuleDestroy() {
    // Clean up resources
    await this.connection.close();
    console.log('Database connection closed');
  }
}
```

### Enabling Shutdown Hooks

Shutdown hooks (`onModuleDestroy`, `beforeApplicationShutdown`, `onApplicationShutdown`) require explicit opt-in:

```typescript
// main.ts
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks(); // listen for SIGTERM, SIGINT
await app.listen(3000);
```

> [!tip]
> `onModuleInit` is perfect for async initialisation that must complete before the app starts (DB connections, loading config). `onApplicationBootstrap` is useful when you need all modules to be ready (e.g., sending a startup notification that requires multiple services).

### Asynchronous Hooks

All lifecycle methods can be async — NestJS awaits them:

```typescript
async onModuleInit(): Promise<void> {
  await this.loadConfig();
  await this.warmCache();
}
```

### How to Answer in an Interview

"NestJS lifecycle hooks let you run code at specific moments in the app's startup and shutdown. `onModuleInit` is the most commonly used — it runs after all providers in the module are wired up, making it ideal for async initialisation like establishing DB connections. For graceful shutdown (closing connections, flushing queues), you implement `onModuleDestroy` and enable shutdown hooks with `app.enableShutdownHooks()`."

**Common follow-up questions:**
- What is the difference between `onModuleInit` and `onApplicationBootstrap`?
- Why do you need to call `enableShutdownHooks()`?
- How would you implement graceful shutdown in a Kubernetes environment?

---

## 14. Serialization 🟡

**Docs:** https://docs.nestjs.com/techniques/serialization | **Difficulty:** Medium

### What is Serialization?

Serialization is the process of transforming objects before sending them as HTTP responses. NestJS integrates with `class-transformer` to handle:
- **Excluding** sensitive fields (e.g., passwords)
- **Exposing** only specific fields
- **Transforming** values (e.g., dates to ISO strings)

### ClassSerializerInterceptor

NestJS provides `ClassSerializerInterceptor` which uses `class-transformer` under the hood:

```typescript
// Apply globally (recommended)
{ provide: APP_INTERCEPTOR, useClass: ClassSerializerInterceptor }

// Or per controller/method
@UseInterceptors(ClassSerializerInterceptor)
```

### Entity/DTO Decorators

```typescript
import { Exclude, Expose, Transform } from 'class-transformer';

export class UserEntity {
  id: number;
  name: string;
  email: string;

  @Exclude()  // never sent in response
  password: string;

  @Exclude()
  refreshToken: string;

  @Transform(({ value }) => value.toUpperCase())
  role: string;

  constructor(partial: Partial<UserEntity>) {
    Object.assign(this, partial);
  }
}
```

The controller must return an **instance of the class**, not a plain object:

```typescript
@Get(':id')
async findOne(@Param('id') id: string): Promise<UserEntity> {
  const user = await this.usersService.findOne(+id);
  return new UserEntity(user);  // must return class instance for @Exclude to work
}
```

### @SerializeOptions

Fine-tune serialisation behaviour per route:

```typescript
@SerializeOptions({
  strategy: 'excludeAll',  // only @Expose() fields are included
  excludePrefixes: ['_'],  // exclude fields starting with _
  groups: ['admin'],       // only include fields with @Expose({ groups: ['admin'] })
})
@Get('admin/:id')
findOneAdmin(@Param('id') id: string) { ... }
```

### Expose Strategy

```typescript
export class UserEntity {
  @Expose()
  id: number;

  @Expose()
  name: string;

  // password is NOT exposed because strategy is 'excludeAll'
  password: string;
}
```

### Nested Object Serialization

```typescript
export class UserEntity {
  @Expose()
  id: number;

  @Expose()
  @Type(() => ProfileEntity)
  profile: ProfileEntity;

  @Exclude()
  password: string;
}
```

> [!tip]
> A common interview question: "How do you hide the password field from API responses?" — The answer is `ClassSerializerInterceptor` + `@Exclude()` on the password property of the response entity.

### How to Answer in an Interview

"NestJS uses the `ClassSerializerInterceptor` combined with `class-transformer` decorators to control what gets sent in responses. You decorate entity/response class properties with `@Exclude()` to hide sensitive data or `@Expose()` when using exclude-all strategy. The key requirement is that the controller must return an actual class instance (not a plain object) for the decorators to take effect."

**Common follow-up questions:**
- Why must you return a class instance, not a plain object?
- What is the `excludeAll` strategy?
- How do you handle serialisation for nested objects?
- How does `@Transform()` work?

---

## 15. Versioning 🟢

**Docs:** https://docs.nestjs.com/techniques/versioning | **Difficulty:** Easy

### What is API Versioning?

API versioning allows you to maintain multiple versions of your API simultaneously, enabling backward-compatible evolution.

### Versioning Types

NestJS supports four versioning strategies:

| Type | Example | How |
|---|---|---|
| `URI` | `/v1/cats` | Version in the URL path |
| `HEADER` | `X-API-Version: 1` | Custom request header |
| `MEDIA_TYPE` | `Accept: application/json;v=1` | Accept header content negotiation |
| `CUSTOM` | Any custom extractor | Custom function to extract version |

### Setup

```typescript
// main.ts
import { VersioningType } from '@nestjs/common';

const app = await NestFactory.create(AppModule);

// URI versioning (most common)
app.enableVersioning({
  type: VersioningType.URI,
  // optional: prefix: 'v' (default) → /v1/cats, /v2/cats
  // defaultVersion: '1' — version to use when none specified
});

await app.listen(3000);
```

### Usage

**Controller-level versioning:**
```typescript
@Controller({ path: 'cats', version: '1' })  // /v1/cats
export class CatsControllerV1 {
  @Get()
  findAll() { return 'cats v1'; }
}

@Controller({ path: 'cats', version: '2' })  // /v2/cats
export class CatsControllerV2 {
  @Get()
  findAll() { return 'cats v2 - paginated'; }
}
```

**Route-level versioning:**
```typescript
@Controller('cats')
export class CatsController {
  @Version('1')
  @Get()
  findAllV1() { return 'v1 cats'; }

  @Version('2')
  @Get()
  findAllV2() { return 'v2 cats with pagination'; }
}
```

**Multiple versions on one route:**
```typescript
@Version(['1', '2'])
@Get()
findAll() { return 'works for v1 and v2'; }
```

**Version-neutral routes (no version required):**
```typescript
import { VERSION_NEUTRAL } from '@nestjs/common';

@Version(VERSION_NEUTRAL)
@Get('health')
healthCheck() { return 'OK'; }
```

### How to Answer in an Interview

"NestJS has built-in versioning support with four strategies — URI versioning is the most common. You enable it once in `main.ts` and then apply versions at the controller or route level with `version: '1'` or `@Version('1')`. This lets you run multiple API versions side by side."

**Common follow-up questions:**
- When would you use HEADER versioning over URI versioning?
- How do you set a default version for routes that don't specify one?
- How would you deprecate an old API version?

---

## 16. Caching with Redis 🟢

**Docs:** https://docs.nestjs.com/techniques/caching | **Difficulty:** Easy

### Overview

NestJS provides built-in caching via `@nestjs/cache-manager`, which wraps the `cache-manager` library. By default it uses an in-memory store; for production, you connect Redis.

### Installation

```bash
npm install @nestjs/cache-manager cache-manager
# For Redis:
npm install cache-manager-ioredis-yet ioredis
# OR (newer):
npm install @keyv/redis
```

### Basic In-Memory Cache Setup

```typescript
// app.module.ts
import { CacheModule } from '@nestjs/cache-manager';

@Module({
  imports: [
    CacheModule.register({
      ttl: 5000,   // default TTL in milliseconds
      max: 100,    // max number of items in cache
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

### Redis Cache Setup

```typescript
import { CacheModule } from '@nestjs/cache-manager';
import { createKeyv } from '@keyv/redis';

@Module({
  imports: [
    CacheModule.registerAsync({
      isGlobal: true,
      useFactory: (configService: ConfigService) => ({
        stores: [
          createKeyv(`redis://${configService.get('REDIS_HOST')}:${configService.get('REDIS_PORT')}`),
        ],
        ttl: 60000, // 60 seconds
      }),
      inject: [ConfigService],
    }),
  ],
})
export class AppModule {}
```

### Automatic Response Caching with CacheInterceptor

```typescript
// Cache all GET responses automatically
@Controller('cats')
@UseInterceptors(CacheInterceptor)
export class CatsController {
  @Get()
  findAll() {
    return this.catsService.findAll(); // cached for default TTL
  }

  @CacheTTL(30000)  // override TTL for this route (30 seconds)
  @Get('popular')
  findPopular() { ... }

  @CacheKey('all_cats')  // custom cache key
  @Get('all')
  findAllCustomKey() { ... }
}

// Apply globally
{ provide: APP_INTERCEPTOR, useClass: CacheInterceptor }
```

### Manual Cache Management

For fine-grained control, inject `CACHE_MANAGER`:

```typescript
import { Inject, Injectable } from '@nestjs/common';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import { Cache } from 'cache-manager';

@Injectable()
export class CatsService {
  constructor(@Inject(CACHE_MANAGER) private cacheManager: Cache) {}

  async findOne(id: number): Promise<Cat> {
    const cacheKey = `cat_${id}`;

    // Try cache first
    const cached = await this.cacheManager.get<Cat>(cacheKey);
    if (cached) return cached;

    // Cache miss — fetch and store
    const cat = await this.catsRepository.findOne(id);
    await this.cacheManager.set(cacheKey, cat, 60000); // 60s TTL
    return cat;
  }

  async invalidate(id: number) {
    await this.cacheManager.del(`cat_${id}`);
  }

  async clearAll() {
    await this.cacheManager.reset();
  }
}
```

### Cache Key Tracking / Invalidation Strategy

> [!tip]
> Cache invalidation is hard. Common strategies:
> - **TTL-based expiration** — simplest, data may be stale up to TTL
> - **Event-based invalidation** — delete cache keys when data changes (in update/delete handlers)
> - **Cache-aside (lazy loading)** — check cache, if miss load from DB and populate cache
> - **Write-through** — update cache on every write

```typescript
// Invalidate on update
async update(id: number, dto: UpdateCatDto): Promise<Cat> {
  const cat = await this.catsRepository.update(id, dto);
  await this.cacheManager.del(`cat_${id}`);  // invalidate
  return cat;
}
```

### How to Answer in an Interview

"NestJS caching uses `@nestjs/cache-manager` which wraps `cache-manager`. For development, in-memory store is fine; for production, you configure a Redis store. The `CacheInterceptor` can automatically cache GET responses. For more control, inject `CACHE_MANAGER` directly to `get`, `set`, and `del` cache entries. Cache invalidation is the tricky part — you need to delete entries when underlying data changes."

**Common follow-up questions:**
- How do you handle cache invalidation in NestJS?
- What is the difference between `CacheModule.register()` and `registerAsync()`?
- How would you implement distributed caching across multiple instances?
- What are the pitfalls of using the automatic `CacheInterceptor`?

---

## Quick Reference: All Decorators

```typescript
// Core
@Module(), @Injectable(), @Controller(), @Global(), @Optional()

// HTTP Methods
@Get(), @Post(), @Put(), @Patch(), @Delete(), @Head(), @Options(), @All()

// Route params
@Param(), @Query(), @Body(), @Headers(), @Ip(), @HostParam()
@Req() / @Request(), @Res() / @Response()

// Response control
@HttpCode(), @Header(), @Redirect()

// Request pipeline
@UseGuards(), @UseInterceptors(), @UseFilters(), @UsePipes()

// Metadata
@SetMetadata(), @SerializeOptions()

// Version
@Version()

// Lifecycle
@Catch() (for Exception Filters)
```

---

## Quick Reference: APP_ Tokens (Global Providers with DI)

```typescript
import { APP_GUARD, APP_INTERCEPTOR, APP_FILTER, APP_PIPE } from '@nestjs/core';

@Module({
  providers: [
    { provide: APP_GUARD,       useClass: JwtAuthGuard },
    { provide: APP_INTERCEPTOR, useClass: LoggingInterceptor },
    { provide: APP_FILTER,      useClass: AllExceptionsFilter },
    { provide: APP_PIPE,        useClass: ValidationPipe },
  ],
})
export class AppModule {}
```

> [!important]
> Always prefer `APP_*` tokens for global registration over `app.useGlobalXxx()` when the class has its own dependencies, because `app.useGlobalXxx()` registers outside the DI context.

---

## 17. RxJS Observables & HttpService 🔴

**The question:** What is an Observable? How does HttpService work in NestJS?

### Observable vs Promise

| | Promise | Observable |
|---|---|---|
| Values emitted | One | Many (stream) |
| Cancellable | No | Yes |
| Lazy | No (starts immediately) | Yes (starts on subscribe) |
| Library | Native JS | RxJS |

**Observable** is a lazy stream of data that can emit multiple values over time. You subscribe to it to receive values. NestJS `HttpService` returns Observables because HTTP is fundamentally a stream.

```typescript
// Promise — one value, fires immediately
const promise = fetch('/api/users'); // starts now

// Observable — lazy, starts only when subscribed
const observable = this.httpService.get('/api/users'); // doesn't fire yet
observable.subscribe(response => console.log(response.data)); // fires now
```

### Converting Observable to Promise with firstValueFrom

In most NestJS service methods you want `async/await`, not subscriptions. Use `firstValueFrom` from RxJS:

```typescript
import { firstValueFrom } from 'rxjs';

async getUser(id: string) {
  const { data } = await firstValueFrom(
    this.httpService.get(`http://user-service/users/${id}`)
  );
  return data;
}
```

`firstValueFrom` takes the first emitted value and returns a Promise. After that the Observable completes.

### The .pipe() operator

`.pipe()` is a pipeline of operators applied to the Observable before the data reaches you. Think of it as a conveyor belt — data passes through each station in order.

```typescript
import { firstValueFrom, catchError, retry } from 'rxjs';

const { data } = await firstValueFrom(
  this.httpService.get(url).pipe(
    retry(3),              // retry up to 3 times on failure
    catchError((err) => { // if still failing — handle it
      this.logger.error(err.message);
      throw new ServiceUnavailableException('User service is down');
    }),
  )
);
```

Common operators:
- `retry(n)` — retry n times on error
- `catchError(fn)` — handle error, transform or rethrow
- `map(fn)` — transform emitted value
- `tap(fn)` — side effect (logging) without changing value
- `timeout(ms)` — throw if no value within ms

### Retry with Exponential Backoff

Plain `retry(3)` hammers the failing service immediately — bad in production. Use `retry` with delay config:

```typescript
import { retry, timer } from 'rxjs';

this.httpService.get(url).pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => timer(2 ** retryCount * 1000), // 2s, 4s, 8s
  }),
)
```

This is **exponential backoff** — each retry waits longer, giving the failing service time to recover instead of hammering it.

> [!important]
> Interview answer: *"Observable is a lazy stream that can emit multiple values, unlike a Promise which resolves once. NestJS HttpService returns Observables. I convert them to Promises with `firstValueFrom`. I use `.pipe()` to add retry logic with backoff and error handling before the data reaches my service method."*

> [!tip]
> In microservices, always add `retry` + `timeout` to inter-service HTTP calls. A service that hangs without a timeout will block your thread pool and cause cascading failures across the system.

*Last updated: March 2026*
