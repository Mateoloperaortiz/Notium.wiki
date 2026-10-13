# Reglas de programación backend
  
  El arquitecto rechaza o revierte cualquier cambio que no las cumpla. Las reglas que se pueden
  verificar de forma automática las revisan Oxlint y el compilador, como explica la guía de estilo:
  si `npm run check` pasa, el código cumple esa parte.
  
  ## Resumen
  
  | # | Área | Regla en una línea |
  | - | ---- | ------------------ |
  | 1 | Simplicidad | La solución correcta es la más simple que cumple el requisito con los patrones del curso; sin capas, abstracciones ni librerías que no pida. |
  | 2 | Un archivo, una clase | Cada archivo define una sola clase (módulo, controlador, servicio o entidad); las funciones auxiliares son métodos `private static`. |
  | 3 | Estructura por recurso | Un módulo por recurso en `src/<recurso>/`: `module`, `controller`, `service`, `entities/`, `dto/` y, si hace falta, `enums/` e `interfaces/`. |
  | 4 | Nombres y archivos | Archivos en kebab-case; clases en PascalCase con su sufijo (`SemestersController`, `CreateSemesterDto`). |
  | 5 | Imports y tipos | Imports relativos con extensión `.js` e `import type` para lo que solo es tipo; prohibido `any` (Oxlint lo rechaza). |
  | 6 | Comentarios | Cada clase, interfaz, enum, DTO y método lleva un comentario TSDoc de una línea en inglés. |
  | 7 | Controlador delgado | El controlador recibe la petición, toma el usuario con `@CurrentUser()`, convierte params con `Number()` y delega; sin lógica ni repositorios. |
  | 8 | Servicio con la lógica | El servicio es `@Injectable()`, contiene la lógica y la validación, y accede a datos con `@InjectRepository`; métodos `async` que devuelven `Promise<T>`. |
  | 9 | Nombres de métodos | `findAllByUserId`, `findOneByUserId`, `create`, `update`, `remove`; los que operan sobre datos de un estudiante reciben su `userId`. |
  | 10 | DTOs sin decoradores | Los DTOs son clases sin decoradores; la validación la hace el servicio y responde `BadRequestException` en español. |
  | 11 | Validación defensiva | La validación no confía en el tipo del DTO: revisa cada campo. Un dato mal formado responde 400, nunca 500. |
  | 12 | Errores con excepciones Nest | 400 `BadRequestException`, 401 `UnauthorizedException`, 403 (`RolesGuard`), 404 `NotFoundException`, 409 `ConflictException`. |
  | 13 | Entidades y relaciones | Relaciones con `Relation<T>`; el hijo usa `@ManyToOne(..., { onDelete: 'CASCADE' })`, `@JoinColumn` y declara la FK como columna. Sin relaciones anidadas en las respuestas. |
  | 14 | Esquema y migraciones | `synchronize: false`; el esquema se maneja con migraciones versionadas. Al cambiar una entidad se genera una migración nueva; la API aplica las pendientes al arrancar. |
  | 15 | Datos de prueba | Los datos iniciales están en la migración `SeedDemoData`; las contraseñas con bcrypt y la columna con `select: false`: ninguna respuesta incluye una contraseña. |
  | 16 | Autenticación global | `AuthGuard` es global: toda ruta exige `Bearer <token>` salvo `@Public()`. Las de administrador usan `@Roles(Role.Admin)` que verifica `RolesGuard`. |
  | 17 | Usuario desde el token | El usuario de una petición sale siempre del token (`@CurrentUser()`), nunca del cuerpo ni de la URL. Un estudiante solo ve y modifica sus propios registros (si no, 404). |
  | 18 | IDs y fechas | Los IDs los asigna la base de datos (`@PrimaryGeneratedColumn()`); `createdAt`/`updatedAt` los asigna TypeORM. El frontend nunca genera IDs. |
  | 19 | Variables de entorno | `PORT`, `SQLITE_PATH`, `CORS_ORIGIN` y `JWT_SECRET` (≥32 caracteres, obligatoria). En local se copian de `.env.example` a `.env`, que no se versiona. |
  | 20 | Contrato de la API | Todas las rutas llevan prefijo `/api` y siguen los verbos REST; el contrato completo está en `AGENTS.md` sección 10.6. |
  
  Luego, el detalle extendido por bloques. Te dejo los que más valor agregan sobre la tabla:
  
  ## Detalle
  
  ### Estructura y nombres (reglas 2–6)
  
  Un módulo por recurso en `src/<recurso>/` con esta forma fija:
  
      semesters/
      ├── semesters.module.ts
      ├── semesters.controller.ts
      ├── semesters.service.ts
      ├── entities/semester.entity.ts
      ├── dto/create-semester.dto.ts
      ├── dto/update-semester.dto.ts
      └── enums/status-semester.enum.ts   (solo si el recurso tiene enums)
  
  `app.module.ts` solo conecta módulos y la base de datos. Archivos en kebab-case; clases en
  PascalCase con su sufijo. Imports relativos con `.js` e `import type` para lo que solo es tipo.
  Modificadores de acceso explícitos en todos los miembros; dependencias inyectadas como
  `private readonly`. Prohibido `any`: si el tipo es desconocido, `unknown` y estrechamiento.
  
  ### Controlador y servicio (reglas 7–9)
  
  El controlador no tiene lógica: toma el usuario con `@CurrentUser()`, convierte los params de ruta
  con `Number()` y delega en el servicio.
  
  ```ts
  @Get(':id')
  public findOneByUserId(@CurrentUser() user: JwtPayload, @Param('id') id: string): Promise<Semester> {
    return this.semestersService.findOneByUserId(Number(id), user.sub);
  }
  
  El servicio es @Injectable(), inyecta el repositorio con @InjectRepository y concentra la lógica
  y la validación. Sus métodos son async y devuelven Promise<T>. Los que trabajan con datos de un
  estudiante reciben su userId para filtrar y responder 404 si el registro es de otro usuario.
  
  Validación y errores (reglas 10–12)
  
  Los DTOs son clases sin decoradores. La validación vive en el servicio como un método
  private static validate(...) que revisa cada campo (no confía en el tipo del DTO, porque el cuerpo
  lo escribe el cliente) y lanza la excepción de Nest adecuada con el mensaje en español. Un cuerpo
  vacío o un campo con otro tipo responde 400, un ID de ruta que no es número responde 404, nunca 500.
  
  Datos, entidades y seguridad (reglas 13–18)
  
  Relaciones con Relation<T> en ambos lados; el hijo declara la FK como columna (@Column() userId)
  y usa onDelete: 'CASCADE', así el borrado baja por User → Semester → Subject → Grade sin código
  manual. synchronize: false: el esquema se maneja solo con migraciones versionadas, y la API corre
  las pendientes al arrancar. Las contraseñas se guardan con bcrypt y nunca salen en una respuesta.
  El usuario de cada petición sale del token, nunca del cuerpo ni de la URL.