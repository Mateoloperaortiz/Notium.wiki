# Guia de estilo de programacion

El estilo de Notium **no se negocia en las revisiones de codigo**: lo aplica un linter y un
formateador. Si `npm run lint` y `npm run format:check` pasan, el estilo es correcto.

## Herramientas

| Herramienta    | Archivo de configuracion | Que decide                                                       |
| -------------- | ------------------------ | ---------------------------------------------------------------- |
| **ESLint 10**  | `eslint.config.ts`       | Reglas de correccion y de estilo semantico (tipos, Vue, imports) |
| **Prettier 3** | `.prettierrc.json`       | Formato: comillas, comas, ancho de linea, sangrias               |
| **vue-tsc**    | `tsconfig.app.json`      | Verificacion estricta de tipos                                   |

Prettier y ESLint no compiten: `eslint-config-prettier` desactiva todas las reglas de formato de
ESLint, de modo que **el formato lo decide Prettier y la semantica la decide ESLint**.

## Comandos

```bash
npm run lint          # revisa todo el proyecto; falla ante cualquier advertencia
npm run lint:fix      # corrige lo que ESLint pueda arreglar solo
npm run format        # aplica Prettier a ts, vue, css, json y md
npm run format:check  # verifica el formato sin escribir archivos
npm run type-check    # verificacion de tipos con vue-tsc
```

Antes de abrir un pull request se deben ejecutar, en este orden:

```bash
npm run format && npm run lint && npm run type-check && npm run test
```

## Formato acordado (Prettier)

| Opcion          | Valor    | Ejemplo                         |
| --------------- | -------- | ------------------------------- |
| `semi`          | `false`  | `const total = 4`               |
| `singleQuote`   | `true`   | `import { ref } from 'vue'`     |
| `printWidth`    | `100`    | Maximo 100 caracteres por linea |
| `tabWidth`      | `2`      | Dos espacios de sangria         |
| `trailingComma` | `all`    | Coma final en listas multilinea |
| `arrowParens`   | `always` | `(value) => value * 2`          |
| `endOfLine`     | `lf`     | Fin de linea Unix               |

## Reglas de ESLint activadas de forma explicita

| Regla                                               | Motivo                                                                  |
| --------------------------------------------------- | ----------------------------------------------------------------------- |
| `@typescript-eslint/explicit-module-boundary-types` | Toda funcion exportada declara los tipos de sus parametros y su retorno |
| `@typescript-eslint/no-explicit-any`                | Prohibido `any`: si no se conoce el tipo, se modela                     |
| `@typescript-eslint/consistent-type-imports`        | Los tipos se importan con `import type`                                 |
| `@typescript-eslint/no-unused-vars`                 | Sin codigo muerto; los descartes se nombran con `_`                     |
| `vue/multi-word-component-names`                    | Nombres de componente en PascalCase y de dos palabras o mas             |
| `vue/component-api-style`                           | Solo `<script setup lang="ts">`                                         |
| `vue/define-macros-order`                           | `defineProps` antes de `defineEmits`, ambos al inicio del script        |
| `eqeqeq`                                            | Comparaciones estrictas (`===`)                                         |
| `no-console`                                        | Solo `console.warn` y `console.error` en el codigo de la aplicacion     |

## Convenciones de nombres

| Elemento              | Convencion                | Ejemplo                  |
| --------------------- | ------------------------- | ------------------------ |
| Componentes           | `PascalCase.vue`          | `SubjectFormModal.vue`   |
| Vistas                | `PascalCase` + `View.vue` | `SemesterDetailView.vue` |
| Composables           | `useAlgo.ts`              | `useFilters.ts`          |
| Servicios             | `nombre.service.ts`       | `academic.service.ts`    |
| Repositorios          | `nombre.repository.ts`    | `grade.repository.ts`    |
| Stores                | `nombre.store.ts`         | `semester.store.ts`      |
| Modelos               | `nombre.model.ts`         | `subject.model.ts`       |
| Utilidades            | `nombre.util.ts`          | `format.util.ts`         |
| Constantes de modulo  | `MAYUSCULAS_CON_GUION`    | `GRADE_TYPE_OPTIONS`     |
| Variables y funciones | `camelCase`               | `coveredPercentage`      |

## Estilo dentro de los componentes

1. Orden de bloques: `<script setup lang="ts">`, luego `<template>`, luego `<style scoped>`.
2. Orden dentro del script: imports, `defineProps`, `defineEmits`, `defineModel`, estado,
   propiedades computadas, funciones, ciclo de vida y observadores.
3. Los imports se agrupan: primero librerias externas, luego imports del proyecto con el alias
   `@/`. Nunca se usan imports dentro de funciones.
4. Las clases de Tailwind se escriben completas; nunca se construyen concatenando cadenas, porque
   el compilador no las detectaria.

## Comentarios

Se comenta **el porque**, no el que. Un comentario que repite lo que ya dice el codigo se elimina
en la revision. Los comentarios estan en espanol, sin tildes, para evitar problemas de
codificacion entre equipos.
