# Guía de estilo de programación (backend)
  
  En Notium el estilo del código no depende de la revisión manual: lo verifican herramientas
  automáticas que se ejecutan en el computador de cada integrante y en el pipeline de GitHub Actions.
  Si `npm run check` pasa, el código del backend cumple la guía de estilo.
  
  Siguiendo la retroalimentación de la Entrega 1, para cada herramienta explicamos **qué** hace,
  **cómo** se ejecuta, **dónde** se configura y **cuándo** la usamos. Los comandos se ejecutan dentro
  de `backend/`.
  
  ## Resumen
  
  | Herramienta     | Qué hace                                                       | Cómo se ejecuta
  | Dónde se configura                       | Cuándo se usa                           |
  | --------------- | -------------------------------------------------------------- |
  --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
  --------------------------------------- |
  | Prettier        | Formatea el código; no corrige lógica                          | `npm run format` · `npm run format:check`
  | `.prettierrc`                            | Antes de cada commit y en CI            |
  | Oxlint          | Detecta errores y malas prácticas sin ejecutar el código; falla ante cualquier aviso | `npm run lint`
  | `oxlint.json`                            | Antes de cada commit y en CI            |
  | Nest CLI (tsc)  | Compila el proyecto y, al hacerlo, verifica los tipos de los `.ts` | `npm run build` · `npm run start:dev` · `npm run start:prod`
  | `nest-cli.json`, `tsconfig.json`, `tsconfig.build.json` | Desarrollo diario; build antes del push |
  | Vitest          | Corre las pruebas unitarias de servicios y guards              | `npm test` · `npm run test:watch`
  | `vitest.config.ts`, archivos `*.spec.ts` | Al cambiar un servicio y en CI          |
  | TypeORM CLI     | Genera, aplica y revierte migraciones de la base de datos      | `npm run migration:generate -- src/database/migrations/<Nombre>` · `npm run
  migration:run` · `npm run migration:revert` | `src/database/data-source.ts`            | Cada vez que cambia una entidad         |
  | `npm run check` | Ejecuta Oxlint, Prettier y el build en un solo paso            | `npm run check`
  | `package.json`                           | Antes de cada push y en CI              |
  | GitHub Actions  | Corre las pruebas y `npm run check` en el servidor             | Automático en push y pull request a `main`
  | `.github/workflows/cicd.yml`             | En cada push y pull request             |