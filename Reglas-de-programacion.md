# Reglas de programacion

Reglas obligatorias del proyecto, organizadas por categoria. El arquitecto rechaza o revierte
cualquier cambio que las incumpla.

## 1. Tipos

1. Todo el codigo se escribe en **TypeScript**. No se permiten archivos `.js` en `src/`.
2. **Toda funcion exportada declara el tipo de sus parametros y el de su retorno.** Las funciones
   que no devuelven nada declaran `: void`.
   ```ts
   export function formatScore(value: number, decimals = 2): string {
     return value.toFixed(decimals)
   }
   ```
3. Prohibido `any`. Cuando el tipo no se conoce se usa `unknown` y se acota antes de usarlo.
4. Los tipos se importan con `import type` para que desaparezcan al compilar.
5. Los conjuntos cerrados de valores se modelan con un objeto `as const` mas su union derivada,
   nunca con cadenas sueltas:
   ```ts
   export const GradeType = { Partial: 'partial', Quiz: 'quiz' } as const
   export type GradeType = (typeof GradeType)[keyof typeof GradeType]
   ```
6. Todo `switch` sobre una union termina con un `default` que asigna el valor a `never`, para que
   agregar una variante rompa la compilacion hasta que se maneje.

## 2. Rutas

1. **Cada ruta apunta a una vista** dentro de `src/views`, cargada de forma diferida:
   `component: () => import('@/views/SubjectListView.vue')`.
2. Toda ruta declara `name` (tomado de la constante `RouteName`) y `meta.title`.
3. La navegacion se hace siempre por nombre de ruta, nunca escribiendo la URL a mano:
   `router.push({ name: RouteName.SubjectDetail, params: { id } })`.
4. El control de acceso se declara en la ruta (`meta.requiresAuth` y `meta.roles`), no dentro de
   las vistas.
5. El menu lateral se genera a partir de las rutas con `meta.inSidebar`; agregar una pagina no
   obliga a tocar el componente de navegacion.

## 3. Vistas

1. **Toda vista es un Single File Component** con `<script setup lang="ts">`.
2. Los nombres de archivo terminan en `View.vue` y usan PascalCase.
3. Las vistas no acceden a `localStorage` ni a los repositorios: piden los datos a un store o a un
   composable.
4. Las vistas no repiten calculos academicos; los consumen desde `useAcademics` o desde
   `academic.service.ts`.
5. Toda lista muestra un estado vacio (`EmptyState.vue`) cuando no hay datos.

## 4. Componentes

1. Los nombres de componente tienen dos palabras o mas (`BaseCard`, no `Card`).
2. Los componentes de `components/base` son **genericos**: no conocen entidades del dominio.
   Los que si las conocen viven en `components/domain`.
3. Las props se declaran con tipos y con `withDefaults` cuando son opcionales.
4. Un componente nunca modifica sus props: comunica los cambios con `emit` o con `defineModel`.
5. Todo componente que crea recursos externos (graficos, tablas, escuchas del `window`) los
   libera en `onBeforeUnmount`.
6. Antes de crear un componente nuevo se revisa `components/base`: si ya existe algo parecido, se
   extiende con una prop en lugar de duplicarlo.

## 5. Estado (stores de Pinia)

1. Un store por entidad, con la sintaxis de composicion (`defineStore('nombre', () => { ... })`).
2. Los stores son la unica capa que llama a los repositorios.
3. Las eliminaciones en cascada se resuelven en el store dueno de la relacion
   (`semesterStore.removeWithChildren` borra materias y notas).
4. Los stores no contienen logica de presentacion ni cadenas de texto de la interfaz.

## 6. Servicios y repositorios

1. `StorageService` es el **unico** archivo que conoce `localStorage`.
2. Todo repositorio hereda de `BaseRepository<T>` y solo agrega las consultas propias de su
   entidad.
3. Los calculos academicos son funciones puras, sin acceso a stores ni al navegador, y estan
   cubiertos por pruebas en `academic.service.spec.ts`.
4. Las contrasenas nunca se guardan en claro: se almacena su hash SHA-256.

## 7. Variables de entorno

1. Toda configuracion que pueda cambiar entre entornos vive en `.env` con el prefijo `VITE_`.
2. **Solo `src/config/env.ts` lee `import.meta.env`.** El resto del codigo importa el objeto
   `env`.
3. Cada variable nueva se documenta en `.env.example` y en el README.
4. No se suben secretos al repositorio; `.env.local` esta ignorado por Git.

## 8. Principios DRY y ETC

1. Si una logica aparece por segunda vez, se extrae a un composable, un servicio o una utilidad.
   Ejemplos aplicados: `useFilters` (filtros de tres paginas), `useEntityCollection` (CRUD de
   cuatro stores), `SubjectTable` (dos vistas) y `useSubjectActions` (tres vistas).
2. Las decisiones que puedan cambiar se aislan detras de una frontera: la persistencia detras de
   `StorageService`, la escala de notas detras de `env`, las tablas detras de `BaseDataTable`.
3. No se duplican cadenas de texto de dominio: las etiquetas salen de funciones como
   `semesterStatusLabel` o `gradeTypeLabel`.

## 9. Seguridad de la interfaz

1. Las celdas de DataTables se generan con los ayudantes de `table.util.ts`, que escapan el HTML.
   Esta prohibido interpolar datos del usuario dentro de una cadena de HTML sin escapar.
2. No se usa `v-html` con contenido proveniente del usuario.

## 10. Git y commits

1. Una rama por funcionalidad: `feat/<modulo>`, `fix/<modulo>` o `docs/<tema>`.
2. Mensajes de commit en formato _Conventional Commits_: `feat:`, `fix:`, `refactor:`, `docs:`,
   `chore:`, `test:`.
3. Un pull request por tarea del tablero, con descripcion de que se hizo y como probarlo.
4. No se fusiona un pull request si `npm run lint`, `npm run type-check` o `npm run test` fallan.
5. El arquitecto revisa todos los commits y puede revertir los que no cumplan estas reglas.
