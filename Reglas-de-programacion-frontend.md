# Reglas de programación

Estas son las reglas obligatorias de Notium, organizadas por capa. Provienen de lo visto en las
presentaciones y tutoriales del curso y de la retroalimentación de la Entrega 1. Su versión
completa, con el origen de cada regla, está en
[`AGENTS.md`](https://github.com/Mateoloperaortiz/Notium/blob/main/AGENTS.md), en la raíz del
repositorio.

El arquitecto rechaza o revierte cualquier cambio que no las cumpla. Las reglas que se pueden
verificar de forma automática las revisa ESLint, como se explica en la
[guía de estilo](Guia-de-estilo-de-programacion).

## 1. Principios generales

1. **Simplicidad.** La solución correcta es la más simple que cumple el requisito con los patrones
   vistos en clase. No se agregan capas, abstracciones, librerías ni scripts que el requisito no
   pida.
2. **Una clase por archivo, sin código suelto.** Un archivo que define una clase contiene solo esa
   clase. Una función auxiliar es un método `private static`; una constante que usa un solo método
   se declara dentro de ese método.
3. **Consistencia.** Un mismo problema se resuelve siempre igual en todo el repositorio: nombres,
   exports, modificadores de acceso, comentarios y generación de IDs.
4. **Exports nombrados** para servicios, utilidades y stores (`export class GradeService`).
   `export default` solo se usa en `router/index.ts`, `PiniaConfig.ts`, los componentes `.vue` y
   los archivos de configuración de las herramientas, como `vite.config.ts`.
5. No se crean contenedores genéricos como `Helpers`, `Misc` u `OtherService`.
6. Cada clase, interfaz, DTO, store, seeder y método de los `.ts` lleva un comentario TSDoc de una
   línea en inglés que dice para qué sirve. El detalle está en la
   [guía de estilo](Guia-de-estilo-de-programacion#8-comentarios).

## 2. Tipos

1. Todo el código se escribe en TypeScript. Se tipan el dominio (interfaces, DTOs y enums) y las
   firmas de todas las funciones y métodos, parámetros y retorno. ESLint exige tipo explícito
   también en los parámetros de los callbacks.
2. Prohibido `any`. Si el tipo no se conoce, se usa `unknown` y se acota antes de usarlo.
3. `interface` para objetos y contratos; `type` solo para uniones y tipos derivados, como
   `Partial<CreateGradeDTO>`.
4. Los enums de una entidad viven en su archivo de interfaz (`Role` en `UserInterface.ts` y
   `StatusSemester` en `SemesterInterface.ts`).

## 3. Interfaces y seeders

1. Una interfaz describe una entidad plana. Las relaciones son solo IDs (`userId`, `semesterId`,
   `subjectId`), nunca objetos anidados ni arreglos de hijos.
2. Solo se usan tipos que sobreviven a JSON, porque todo termina en `localStorage`: las fechas son
   `string` en formato ISO y las marcas de tiempo son `number`.

   ```ts
   export interface GradeInterface {
     id: number;
     subjectId: number;
     title: string;
     value: number;
     percentage: number;
     type: string;
     date: string;
     createdAt: number;
     updatedAt: number;
   }
   ```

3. Hay un seeder por entidad en `src/seeders/<entidad>seeder.ts`, que exporta un arreglo literal
   tipado con su interfaz. Las relaciones se escriben como IDs literales, sin funciones ni imports
   entre seeders.

## 4. Stores y persistencia

1. Los stores son Setup Stores (`defineStore('grade', () => { ... })`). El id es el nombre de la
   entidad en singular y la colección va en plural: `users`, `semesters`, `subjects` y `grades`.
2. Un store solo guarda estado; la lógica va en los servicios.
3. `AuthStore` guarda únicamente el ID del usuario en sesión (`loggedUserId`).
4. `PiniaConfig.ts` es el único archivo que conoce `localStorage`. En la primera carga llena los
   stores con los seeders y después guarda el estado con `JSON.stringify` en la clave
   `piniaStateV2`.

## 5. Servicios

1. Hay un servicio por entidad y es la única capa que lee y escribe los stores.
2. Mientras el proyecto no tenga backend, los servicios son síncronos: no usan `async`, `await` ni
   `Promise`, porque leen datos que ya están en memoria.
3. Los nombres de los métodos dicen qué entidad devuelven y en qué cantidad: `getGrades()`,
   `getGradeById(id)`, `getGradesBySubjectId(subjectId)`, `createGrade(dto, subjectId)`,
   `updateGrade(id, dto)` y `deleteGrade(id)`.
4. Los servicios no deciden quién puede ver qué: reciben lo que necesitan por parámetro, por
   ejemplo `SemesterService.getSemestersByUserId(userId)`. Los guards del router controlan la
   sesión y el rol, y las vistas de detalle buscan los registros solo dentro de los datos del
   usuario en sesión; si el registro no le pertenece, muestran el estado "no encontrado".
5. `AuthService` expone `login(dto)`, `logout()` y `getLoggedUser()`. Las vistas obtienen el
   usuario en sesión con `AuthService.getLoggedUser()`, nunca importando `AuthStore`.
6. Las dependencias entre servicios van en una sola dirección, de padre a hijo:
   `AuthService` → `UserService` → `SemesterService` → `SubjectService` → `GradeService`.
7. Borrar un registro borra sus hijos: un usuario, sus semestres; un semestre, sus materias; una
   materia, sus notas.
8. La validación de los datos de entrada vive en el servicio (`validateFields`).
9. Una clase que solo calcula sobre datos que ya recibió no es un servicio sino una utilidad. Por
   eso los cálculos de analíticas y reportes están en `AnalyticsUtil` y `PlatformReportUtil`.

```ts
/** Returns the grades of one subject. */
public static getGradesBySubjectId(subjectId: number): GradeInterface[] {
  return GradeService.getGrades().filter(
    (grade: GradeInterface): boolean => grade.subjectId === subjectId,
  );
}
```

## 6. Utilidades

1. Las utilidades son clases con métodos `public static`, sin constructor, sin estado y sin
   dependencia de Vue.
2. Las constantes que usa un método van dentro de ese método, como el mapa de escapes HTML dentro
   de `TableRenderUtil.escapeHtml()`.
3. Los IDs son `number` y se generan con un único mecanismo, `IdUtil.getNextId()`, que devuelve el
   máximo existente más uno. Está prohibido `crypto.randomUUID()` y cualquier API que exija HTTPS.
4. Todo cálculo que se repite en varios componentes, como promedios o formatos de fecha, se mueve a
   una utilidad.

## 7. Vistas y componentes

1. Todo componente usa `<script setup lang="ts">` y sigue el orden de comentarios de sección de la
   [guía de estilo](Guia-de-estilo-de-programacion#7-estilo-dentro-de-los-componentes).
2. El estado se declara con `ref` y los valores derivados con `computed`; no se usa `reactive`.
   `watch` se reserva para efectos secundarios.
3. Las vistas obtienen los datos al declarar su estado, sin `onMounted`, `async` ni estados de
   carga. Después de crear, editar o eliminar, vuelven a pedir los datos al servicio y reasignan el
   `ref`.
4. Vistas y componentes solo hablan con los servicios: nunca importan stores, seeders ni
   `localStorage`.
5. Hay una vista por ruta: las de un recurso en `views/<dominio>/` y las páginas generales (inicio,
   login, dashboard, analíticas y no encontrada) en la raíz de `views/`. Los componentes
   reutilizables viven en
   `components/<dominio>/` y se comunican con la vista mediante props y emits.
6. Chart.js se usa siempre mediante `vue-chartjs` y DataTables mediante `datatables.net-vue3`.
   Ambas librerías se registran una sola vez en `main.ts`.
7. Los estilos son CSS propio: variables y estilos globales en `src/assets/main.css` y estilos de
   cada componente en `<style scoped>`. El proyecto no usa Tailwind.
8. La navegación interna se hace con `<RouterLink :to="{ name: '...' }">`, nunca con `<a href>`.
9. La cabecera muestra el botón **Cerrar sesión** siempre que hay un usuario en sesión.

## 8. Rutas

1. Las vistas se importan de forma estática al inicio de `router/index.ts`. Están prohibidas las
   importaciones dinámicas (`component: () => import(...)`).
2. Los guards de `router/accessControl.ts` son síncronos.
3. Cada ruta declara `path`, `name` y `component`. Las protegidas usan
   `meta: { requiresAuth: true }` y las de administrador agregan `roles: [Role.Admin]`.
4. Los nombres de ruta siguen el patrón `recurso-accion` (`semester-index`, `semester-show`,
   `admin-users`) y los paths van en plural (`/semesters/:id`). Las páginas generales usan un nombre
   simple (`home`, `login`, `dashboard`).
5. Los parámetros de ruta llegan como texto y se convierten con `Number()` antes de pasarlos a un
   servicio.

## 9. Despliegue

1. La aplicación debe funcionar sin HTTPS, porque la máquina virtual de GCP la sirve por HTTP.
   `localhost` cuenta como contexto seguro y oculta este tipo de errores, así que para reproducir
   la máquina virtual servimos el build con `npm run preview -- --host` y lo abrimos por la IP de
   la red.
2. Antes de cerrar un cambio que toque la autenticación o los CRUD, probamos sobre el build: iniciar
   sesión, cerrar sesión, crear, editar y eliminar.
3. La imagen se construye con el `Dockerfile` multietapa y la sirve nginx con _fallback_ de SPA
   (`nginx.conf`). El pipeline publica además en GitHub Pages bajo `/Notium/`.

## 10. Git y commits

1. Una rama por funcionalidad: `feat/<modulo>`, `fix/<tema>`, `refactor/<tema>` o `docs/<tema>`.
2. Mensajes de commit en formato _Conventional Commits_: `feat:`, `fix:`, `refactor:`, `docs:`,
   `build:`, `ci:`, `test:` y `chore:`.
3. Un pull request por tarea del tablero, con la descripción de qué se hizo y cómo probarlo.
4. No se fusiona un pull request si `npm test` o `npm run check` fallan.
5. Al terminar un cambio se resume qué cambió, en qué archivos y qué regla se aplicó, para que
   cualquier integrante pueda explicarlo en la sustentación.

## 11. Herramientas de IA

Cuando usamos asistentes de programación, `AGENTS.md` les entrega estas mismas reglas. Todo código
generado con ayuda de IA debe seguir los patrones del curso y cualquier integrante del equipo debe
poder explicarlo; si no es así, no se integra.

---

[Volver a la página principal](Home)
