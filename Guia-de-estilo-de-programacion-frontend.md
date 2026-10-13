# Guía de estilo de programación

En Notium el estilo del código no depende de la revisión manual: lo verifican herramientas
automáticas que se ejecutan en el computador de cada integrante y en el pipeline de GitHub Actions.
Si `npm run check` pasa, el código cumple la guía de estilo.

Siguiendo la retroalimentación de la Entrega 1, para cada herramienta explicamos **qué** hace,
**cómo** se ejecuta, **dónde** se configura y **cuándo** la usamos.

## Resumen

| Herramienta     | Qué hace                                                 | Cómo se ejecuta                            | Dónde se configura                                         | Cuándo se usa                        |
| --------------- | -------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------- | ------------------------------------ |
| EditorConfig    | Unifica codificación, sangría y finales de línea         | Lo aplica el editor automáticamente        | `.editorconfig`                                            | Mientras escribimos                  |
| Prettier        | Formatea el código; no corrige lógica                    | `npm run format` · `npm run format:check`  | `.prettierrc.json`, `.prettierignore`                      | Antes de cada commit y en CI         |
| ESLint          | Detecta errores y malas prácticas sin ejecutar el código | `npm run lint` · `npm run lint:fix`        | `eslint.config.ts`                                         | Antes de cada commit y en CI         |
| vue-tsc         | Verifica los tipos de los archivos `.ts` y `.vue`        | `npm run type-check` (incluido en `build`) | `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | Antes de cada commit y en cada build |
| `npm run check` | Ejecuta ESLint, Prettier y el build en un solo paso      | `npm run check`                            | `package.json`                                             | Antes de cada push y en CI           |
| GitHub Actions  | Corre las pruebas y `npm run check` en el servidor       | Automático en push y pull request a `main` | `.github/workflows/cicd.yml`                               | En cada push y pull request          |

<!--
## 1. EditorConfig

- **Qué hace.** Le indica al editor cómo guardar los archivos, para que todos los integrantes
  escriban con la misma codificación, sangría y finales de línea sin importar el editor o el
  sistema operativo.
- **Cómo se ejecuta.** No tiene comando: lo aplica el editor al abrir y guardar cada archivo
  (WebStorm lo soporta de forma nativa y VS Code con la extensión _EditorConfig for VS Code_).
- **Dónde se configura.** En `.editorconfig`, para los archivos de código (`.ts`, `.vue`, `.js`
  y `.css`, entre otros):
  codificación `utf-8`, sangría de 2 espacios, fin de línea `lf`, línea final obligatoria, sin
  espacios al final de las líneas y un máximo de 100 caracteres por línea.
- **Cuándo se usa.** Todo el tiempo, mientras escribimos código.

## 2. Prettier

- **Qué hace.** Formatea el código: comillas, punto y coma, saltos de línea y sangrías. Decide la
  forma del código, no su lógica; por eso no reemplaza a ESLint.
- **Cómo se ejecuta.**

  ```bash
  npm run format        # aplica el formato a todo el proyecto
  npm run format:check  # verifica el formato sin modificar archivos
  ```

- **Dónde se configura.** En `.prettierrc.json`. Las opciones que no aparecen en el archivo toman
  el valor por defecto de Prettier 3. `.prettierignore` excluye la carpeta `dist/` y el archivo
  `AGENTS.md`.

  | Opción          | Valor                  | Ejemplo                          |
  | --------------- | ---------------------- | -------------------------------- |
  | `semi`          | `true`                 | `const total = 4;`               |
  | `singleQuote`   | `true`                 | `import { ref } from 'vue';`     |
  | `printWidth`    | `100`                  | Máximo 100 caracteres por línea  |
  | `tabWidth`      | `2` (por defecto)      | Dos espacios de sangría          |
  | `trailingComma` | `all` (por defecto)    | Coma final en listas multilínea  |
  | `arrowParens`   | `always` (por defecto) | `(value: number): number => ...` |
  | `endOfLine`     | `lf` (por defecto)     | Fin de línea Unix                |

- **Cuándo se usa.** Antes de cada commit. `npm run format:check` también corre dentro de
  `npm run check` y en el pipeline de CI.

## 3. ESLint

- **Qué hace.** Analiza el código sin ejecutarlo y detecta errores, malas prácticas e
  incumplimientos de las convenciones del curso. Los mensajes de las restricciones propias del
  proyecto citan la sección de `AGENTS.md` que explica la regla.
- **Cómo se ejecuta.**

  ```bash
  npm run lint      # revisa todo el proyecto; falla ante cualquier advertencia (--max-warnings 0)
  npm run lint:fix  # corrige automáticamente lo que ESLint puede arreglar solo
  ```

- **Dónde se configura.** En `eslint.config.ts`. Parte de la configuración `essential` de
  `eslint-plugin-vue` y de la `recommended` de `@vue/eslint-config-typescript`, y al final aplica `eslint-config-prettier`,
  que desactiva las reglas de formato para que no choquen con Prettier: **el formato lo decide
  Prettier y la semántica la decide ESLint**. Sobre esa base activamos estas reglas:

  | Regla                                              | Archivos       | Qué exige                                                                                                |
  | -------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------- |
  | `@typescript-eslint/explicit-function-return-type` | `.ts`, `.vue`  | Toda función declara su tipo de retorno                                                                  |
  | `no-restricted-syntax` (tipos explícitos)          | `.ts`, `.vue`  | Todo parámetro, incluidos los de los callbacks, y todo atributo declaran su tipo                         |
  | `@typescript-eslint/explicit-member-accessibility` | `.ts`, `.vue`  | Los miembros de clase declaran `public` o `private`                                                      |
  | `@typescript-eslint/consistent-type-definitions`   | `.ts`, `.vue`  | Los objetos se modelan con `interface`, no con `type`                                                    |
  | `@typescript-eslint/no-explicit-any`               | `.ts`, `.vue`  | Prohibido `any`                                                                                          |
  | `course/alphabetical-imports` (regla propia)       | `.ts`, `.vue`  | Los imports se ordenan alfabéticamente por ruta                                                          |
  | `sort-imports`                                     | `.ts`, `.vue`  | Los miembros de cada import se ordenan alfabéticamente                                                   |
  | `no-restricted-globals`                            | `src/**/*.vue` | Vistas y componentes no usan `localStorage`, `sessionStorage`, `indexedDB`, `fetch` ni `XMLHttpRequest`  |
  | `vue/block-lang` y `vue/component-api-style`       | `src/**/*.vue` | `lang="ts"` en el script y Composition API; prohibida la Options API                                     |
  | `no-restricted-imports`                            | `src/**/*.vue` | Vistas y componentes no importan módulos de datos ni de infraestructura; acceden a ellos por un servicio |
  | `vue/no-restricted-syntax`                         | `src/**/*.vue` | Prohibido `<a href>` para rutas internas; se usa `RouterLink`                                            |
  | `no-restricted-syntax` (Setup Stores)              | `src/stores/`  | `defineStore` recibe un id y una función (Setup Store)                                                   |
  | `no-restricted-imports`                            | `src/utils/`   | Las utilidades no importan `vue`                                                                         |

- **Cuándo se usa.** Antes de cada commit. También corre dentro de `npm run check` y en el
  pipeline de CI.

## 4. vue-tsc

- **Qué hace.** Verifica los tipos de TypeScript en los archivos `.ts` y en los bloques
  `<script setup lang="ts">` de los `.vue`. Detecta, por ejemplo, que se pase un `string` donde un
  servicio espera un `number`.
- **Cómo se ejecuta.** Con `npm run type-check`. También se ejecuta al inicio de `npm run build`,
  así que un error de tipos impide compilar la aplicación.
- **Dónde se configura.** `tsconfig.json` referencia dos configuraciones: `tsconfig.app.json`, para
  el código de `src/`, sin las pruebas (modo estricto de `@vue/tsconfig`, `noUncheckedIndexedAccess` y el alias
  `@/` hacia `src/`), y `tsconfig.node.json`, para los archivos de configuración como
  `vite.config.ts` y `eslint.config.ts`.
- **Cuándo se usa.** Antes de cada commit y en cada build, local o del pipeline.

## 5. `npm run check` y GitHub Actions

`npm run check` agrupa las verificaciones anteriores: ejecuta `npm run lint`,
`npm run format:check` y `npm run build`, que a su vez corre `vue-tsc` y la compilación de Vite.
Antes de cada push ejecutamos, en este orden:

```bash
npm run format
npm test
npm run check
```

El workflow `.github/workflows/cicd.yml` repite estas verificaciones en el servidor. En cada push y
en cada pull request hacia `main` instala las dependencias con `npm ci`, ejecuta `npm test` y
`npm run check`, y compila el sitio. Solo cuando todo pasa y el cambio llega a `main`, publica el
sitio en GitHub Pages.

## 6. Convenciones de nombres

Los identificadores se escriben en inglés y los textos que ve el usuario, en español.

| Elemento                                | Convención                                                                     | Ejemplo                                         |
| --------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------- |
| Vistas de un recurso                    | `views/<dominio>/<Entidad><Acción>View.vue`                                    | `views/semester/SemesterIndexView.vue`          |
| Vistas generales                        | `views/<Nombre>View.vue`, en la raíz de `views/`                               | `views/DashboardView.vue`                       |
| Componentes                             | `components/<dominio>/<Nombre>.vue`, PascalCase                                | `components/grade/GradeForm.vue`                |
| Servicios                               | `<Entidad>Service.ts`, clase con métodos estáticos                             | `GradeService.ts`                               |
| Stores                                  | `<Entidad>Store.ts`, función `use<Entidad>Store`                               | `SubjectStore.ts` y `useSubjectStore`           |
| Interfaces                              | `<Entidad>Interface.ts`                                                        | `GradeInterface.ts`                             |
| DTOs                                    | `<Entidad>DTOs.ts`                                                             | `SemesterDTOs.ts`                               |
| Utilidades                              | `<Tema>Util.ts`                                                                | `DateFormatUtil.ts`                             |
| Seeders                                 | `<entidad>seeder.ts`                                                           | `gradeseeder.ts`                                |
| Nombres y paths de rutas                | `recurso-accion` y path en plural; las páginas generales usan un nombre simple | `semester-show` y `/semesters/:id`; `dashboard` |
| Métodos de servicio                     | `get`, `create`, `update`, `delete` + entidad                                  | `getGradesBySubjectId(subjectId)`               |
| Variables, funciones y propiedades      | camelCase                                                                      | `loggedUserId`                                  |
| Clases, interfaces, tipos y componentes | PascalCase                                                                     | `SemesterService`, `SemesterInterface`          |

## 7. Estilo dentro de los componentes

1. Todo componente usa `<script setup lang="ts">` y sus bloques van en este orden:
   `<script setup>`, `<template>` y `<style scoped>`.
2. El script se divide con comentarios de sección, siempre en inglés, con este vocabulario y en
   este orden: `// Internal imports`, `// External imports`, `// Props`, `// Emits`, `// State`,
   `// Computed`, `// Functions`, `// Watchers` y `// Lifecycle`. Solo se escriben las secciones que
   existen, y cada una va precedida por una línea en blanco.
3. Los imports se ordenan alfabéticamente por ruta, usan el alias `@/`, `import type` para lo que
   solo es tipo y la extensión `.js` en los módulos TypeScript locales (`.vue` en los componentes).
4. `defineProps` y `defineEmits` se tipan en línea, sin interfaces locales.

Fragmento de `src/views/semester/SemesterIndexView.vue`:

```ts
// Internal imports
import SemesterCard from '@/components/semester/SemesterCard.vue';
import SemesterForm from '@/components/semester/SemesterForm.vue';
import type { CreateSemesterDTO } from '@/dtos/SemesterDTOs.js';
import type { SemesterInterface } from '@/interfaces/SemesterInterface.js';
import { AuthService } from '@/services/AuthService.js';
import { SemesterService } from '@/services/SemesterService.js';

// External imports
import { computed, ref } from 'vue';

// State
const loggedUserId = AuthService.getLoggedUser()?.id ?? 0;
const semesters = ref<SemesterInterface[]>(SemesterService.getSemestersByUserId(loggedUserId));

// Computed
const semesterCountLabel = computed<string>((): string => {
  const count = semesters.value.length;

  return count === 1 ? '1 semestre registrado' : `${count} semestres registrados`;
});

// Functions
function loadSemesters(): void {
  semesters.value = SemesterService.getSemestersByUserId(loggedUserId);
}
```

## 8. Comentarios

Los `.vue` solo llevan los comentarios de sección de la sección anterior. En los `.ts` de `src/`
acordamos como equipo documentar cada clase, interfaz, `type`, `enum`, store, seeder y método con
un comentario TSDoc de una sola línea, en inglés, que diga para qué sirve o por qué existe sin
repetir el nombre. El editor muestra ese comentario al pasar el cursor sobre la pieza, lo que
facilita leer y explicar el código.

En las interfaces solo se comentan las propiedades cuya unidad, rango o formato no es obvio, y
dentro de los métodos no se comenta línea por línea. Un comentario `//` solo se usa para explicar
un porqué que el código no muestra, como el registro único de Chart.js y DataTables en `main.ts`.

Ejemplo tomado de `src/services/SemesterService.ts` y `src/interfaces/GradeInterface.ts`:

```ts
/** Deletes the semester and, in cascade, its subjects and grades. */
public static deleteSemester(id: number): boolean {

/** Weight of this grade in the subject, an integer from 1 to 100. */
percentage: number;
```

---

[Volver a la página principal](Home)
-->