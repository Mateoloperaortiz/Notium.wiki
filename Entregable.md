# Entregable

En esta página documentamos los puntos 1 a 4 de las instrucciones para el arquitecto, los ajustes
que hicimos a partir de la retroalimentación de la Entrega 1 y la forma en que el proyecto cumple
los requisitos globales.

### Logo equipo

<img width="523" height="286" alt="image" src="https://github.com/user-attachments/assets/d0975dc8-db2b-4fe7-abd9-916d86c8aa33" />

### Modelo verbal definitivo

El proyecto consiste en desarrollar un dashboard web para que los estudiantes puedan visualizar y hacer seguimiento a su proceso académico llamado Notium. Permitirá registrar semestres, materias, notas, porcentajes y calcular promedios.

El alcance inicial incluye la gestión de usuarios, semestres, materias y calificaciones. El actor principal será el estudiante, mientras que un administrador podrá gestionar la plataforma. Más adelante podrían incluirse profesores.

El beneficio principal es centralizar la información académica en una herramienta visual y sencilla, permitiendo identificar dificultades, revisar el rendimiento y tomar mejores decisiones durante el semestre.

### Diagrama de clases

<img width="1384" height="544" alt="image" src="https://github.com/user-attachments/assets/6b380edd-5b03-4405-8240-e1a4a8d7ce3d" />

### Diagrama de arquitectura

Redibujamos el diagrama en draw.io a partir de las carpetas y archivos que existen hoy en el
código, siguiendo la estructura de la plantilla vista en clase. Cada caja de archivo corresponde a
un archivo real del repositorio.

![Diagrama de arquitectura de Notium](images/arquitectura.png)

El diagrama se lee de la siguiente manera:

1. **Cliente y servidor.** El navegador del estudiante, en el celular o en el computador, hace la
   petición HTTP (_Request_) y recibe la aplicación (_Response_). La navegación entre páginas la
   resuelve `src/router/`: `index.ts` declara las rutas y `accessControl.ts` define los guards que
   verifican la sesión y el rol.
2. **Vistas y componentes.** Cada ruta carga una vista de `src/views/` (VM / V). Las vistas usan
   los componentes reutilizables de `src/components/` (V) y se comunican con ellos mediante props y
   emits.
3. **Modelo.** Las vistas y los componentes solo hablan con `src/services/` (M). Además usan los
   contratos de `src/dtos/` y `src/interfaces/` (M), y las utilidades de `src/utils/` para cálculos
   y formatos.
4. **Estado.** Los servicios son la única capa que lee y escribe los stores de `src/stores/`.
5. **Arranque y persistencia.** En `src/`, `main.ts` monta `App.vue`, instala Pinia y el router, y
   registra Chart.js y DataTables. `PiniaConfig.ts` carga los datos de `src/seeders/` en los stores la primera vez y
   guarda el estado en el `localStorage` del navegador, con la clave `piniaStateV2`.

## 1. Repositorio público en GitHub

- URL: <https://github.com/Mateoloperaortiz/Notium>
- Visibilidad: público
- Rama principal: `main`
- Documentación base: `README.md` (ejecución y despliegue) y `AGENTS.md` (reglas del proyecto) en
  la raíz del repositorio

## 2. Creación del proyecto Vue 3 y primer push

El repositorio se clonó localmente y sobre él se creó el proyecto con `create-vue`, la herramienta
oficial de Vue 3, seleccionando TypeScript, Vue Router, Pinia, ESLint y Prettier:

```bash
git clone https://github.com/Mateoloperaortiz/Notium.git
cd Notium
npm create vue@latest .
npm install
git add .
git commit -m "chore: crear el proyecto Vue 3 con TypeScript"
git push -u origin main
```

Sobre esa base agregamos las librerías visuales y las pruebas:

```bash
npm install chart.js vue-chartjs datatables.net-vue3 datatables.net-dt
npm install -D vitest
```

Dependencias actuales del proyecto (`package.json`):

| Dependencia                                 | Para qué se usa                                                 |
| ------------------------------------------- | --------------------------------------------------------------- |
| `vue`                                       | Framework de la interfaz (Composition API con `<script setup>`) |
| `vue-router`                                | Rutas de la SPA y guards de acceso por sesión y rol             |
| `pinia`                                     | Estado global con Setup Stores, persistido en `localStorage`    |
| `chart.js` + `vue-chartjs`                  | Gráficas de barras, líneas y dona (librería obligatoria)        |
| `datatables.net-vue3` + `datatables.net-dt` | Tablas con búsqueda, orden y paginación                         |
| `typescript` + `vue-tsc`                    | Tipado estático y verificación de tipos de los `.ts` y `.vue`   |
| `vite`                                      | Servidor de desarrollo y compilación de producción              |
| `eslint` + `prettier`                       | Guía de estilo automatizada                                     |
| `vitest`                                    | Pruebas unitarias de `SemesterService`                          |

La aplicación no usa Tailwind: los estilos son CSS propio, con variables globales en
`src/assets/main.css` y estilos de cada componente en `<style scoped>`.

## 3. Repositorio compartido con los compañeros

Los integrantes se agregan como colaboradores desde
`Settings > Collaborators and teams > Add people`, o con la CLI de GitHub:

```bash
gh api -X PUT repos/Mateoloperaortiz/Notium/collaborators/<usuario> -f permission=push
```

Cada integrante trabaja en su propia rama (`feat/<modulo>`, `fix/<tema>`, `refactor/<tema>` o `docs/<tema>`) y
abre un pull request hacia `main`. El arquitecto revisa cada pull request y puede revertir los
cambios que no sigan la [guía de estilo](Guia-de-estilo-de-programacion) ni las
[reglas de programación](Reglas-de-programacion). El workflow de GitHub Actions ejecuta las pruebas
y `npm run check` en cada pull request, así que un cambio que rompa el estilo o la compilación no
se puede integrar sin que el equipo lo note.

## 4. Reparto de funcionalidades

| Integrante                      | Módulo                                                      | Pull requests |
| ------------------------------- | ----------------------------------------------------------- | ------------- |
| Mateo Lopera Ortiz (arquitecto) | Base del proyecto, convenciones, despliegue y ajustes de E1 | #11, #17      |
| Samuel Martínez Arteaga         | Capa de datos, sesión, CRUD académico, gráficas y CI/CD     | #13, #14, #15 |
| Samuel Llano Madrigal           | Analíticas, administración de usuarios y reportes           | #16           |

**Mateo Lopera Ortiz.** Creó la base del proyecto y sus convenciones: configuración de Vite,
TypeScript, ESLint, Prettier y EditorConfig, el layout de la aplicación y el documento de reglas.
También preparó el despliegue (Dockerfile multietapa y publicación en GitHub Pages) y aplicó los
ajustes de la retroalimentación de la Entrega 1.

Archivos principales: `eslint.config.ts`, `.prettierrc.json`, `.editorconfig`, `vite.config.ts`,
`src/App.vue`, `src/main.ts`, `src/assets/main.css`, `src/router/index.ts`,
`src/utils/DateFormatUtil.ts`, `src/utils/IdUtil.ts`, `Dockerfile` y `AGENTS.md`.

**Samuel Martínez Arteaga.** Construyó la capa de datos y el núcleo académico: interfaces, DTOs,
seeders, stores y `PiniaConfig`; el inicio de sesión con sus guards; los CRUD de semestres, materias
y notas con sus formularios y tarjetas; las cinco gráficas del panel del estudiante; la tabla de
notas con DataTables; la configuración inicial de Docker con nginx y el pipeline de CI/CD con
Vitest.

Archivos principales: `src/interfaces/`, `src/dtos/`, `src/seeders/`, `src/stores/`,
`src/PiniaConfig.ts`, `src/services/`, `src/router/accessControl.ts`, `src/views/LoginView.vue`,
`src/views/DashboardView.vue`, `src/views/semester/`, `src/views/subject/`, `src/views/grade/`,
`src/components/semester/`, `src/components/subject/`, `src/components/grade/`,
`src/components/graphs/`, `nginx.conf` y `.github/workflows/cicd.yml`.

**Samuel Llano Madrigal.** Construyó la capa de análisis y supervisión: la página de analíticas
comparativas, las dos páginas exclusivas del administrador (usuarios y reportes), el formulario de
usuario, el panel reutilizable de gráficas y la restricción de rutas por rol.

Archivos principales: `src/views/AnalyticsView.vue`, `src/views/admin/AdminUsersView.vue`,
`src/views/admin/AdminReportsView.vue`, `src/components/admin/UserForm.vue`,
`src/components/common/ChartPanel.vue`, `src/utils/AnalyticsUtil.ts`,
`src/utils/PlatformReportUtil.ts`, `src/utils/TableRenderUtil.ts`, `src/dtos/AnalyticsDTOs.ts` y
`src/dtos/PlatformReportDTOs.ts`.

Reglas del reparto:

1. Nadie modifica archivos de un módulo ajeno sin avisar en el pull request.
2. Los cambios en `src/services/`, `src/stores/` y en la configuración de las herramientas los
   aprueba el arquitecto.
3. Cada tarea del tablero de **Projects** se mueve a `In progress` antes de empezar y a `Done`
   solo cuando el pull request está fusionado.

## 5. Tablero de tareas

El tablero del equipo es
[Notium - Seguimiento académico](https://github.com/users/Mateoloperaortiz/projects/9), vinculado al
repositorio, con un issue por módulo que indica el responsable, las tareas y el criterio de
aceptación.

## 6. Ajustes tras la retroalimentación de la Entrega 1

Estos son los cambios que hicimos para atender cada observación de la Entrega 1, Parte 1. Todos
están en el [pull request #17](https://github.com/Mateoloperaortiz/Notium/pull/17).

| Observación                                                          | Qué cambiamos                                                                                                                                                                                                                                                                                                                                                |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| El diagrama de arquitectura no mapea la realidad                     | Lo redibujamos en draw.io con las carpetas y archivos reales; el archivo editable y su exportación están en `docs/diagrams/`. El diagrama nuevo ya no muestra `AnalyticsService`, `PlatformReportService` ni `seedData`, y eliminamos del repositorio el generador por script (`docs/diagrams/generador/`) y la auditoría generada (`docs/agents-audit.md`). |
| La guía de estilo debe explicar cada herramienta                     | La [guía de estilo](Guia-de-estilo-de-programacion) describe qué hace, cómo se ejecuta, dónde se configura y cuándo se usa cada herramienta.                                                                                                                                                                                                                 |
| El documento de reglas está en una versión vieja                     | Actualizamos las [reglas de programación](Reglas-de-programacion) y `AGENTS.md` con la estructura actual.                                                                                                                                                                                                                                                    |
| Seeders más simples, uno por archivo y sin jugar a ser ORM           | Un seeder plano por entidad en `src/seeders/`, con relaciones escritas como IDs literales. Eliminamos `src/data/seedData.ts` y la dependencia `flatted`.                                                                                                                                                                                                     |
| La colección del store es `subjects`                                 | Todos los stores guardan su colección en plural: `users`, `semesters`, `subjects` y `grades`.                                                                                                                                                                                                                                                                |
| Las interfaces solo deben tener IDs                                  | Las interfaces son planas y se relacionan solo por `userId`, `semesterId` y `subjectId`.                                                                                                                                                                                                                                                                     |
| Servicios sin `await` y con nombres como `bySubjectId`               | Los servicios son síncronos y usan nombres como `getGradesBySubjectId(subjectId)`.                                                                                                                                                                                                                                                                           |
| Falta `loggedUser`                                                   | `AuthStore` guarda el ID del usuario en sesión y `AuthService.getLoggedUser()` devuelve el usuario completo.                                                                                                                                                                                                                                                 |
| Quitar la verificación de acceso de los servicios                    | Los servicios reciben lo que necesitan por parámetro, por ejemplo `getSemestersByUserId(userId)`. La sesión y el rol se controlan en los guards del router.                                                                                                                                                                                                  |
| Código suelto y `AnalyticsService` por revisar                       | Cada archivo contiene una sola clase. Los cálculos que no acceden a datos pasaron a `AnalyticsUtil` y `PlatformReportUtil`.                                                                                                                                                                                                                                  |
| Utils sin constructor y `htmlEscapes` dentro de la función           | Las utilidades no tienen constructor y el mapa de escapes está dentro de `TableRenderUtil.escapeHtml()`.                                                                                                                                                                                                                                                     |
| Rutas sin importaciones dinámicas ni `async`                         | `router/index.ts` importa las vistas de forma estática y los guards de `accessControl.ts` son síncronos.                                                                                                                                                                                                                                                     |
| Espacio entre comentarios, sin `onMounted` ni promesas               | Las vistas usan el mismo vocabulario de comentarios de sección, con una línea en blanco antes de cada uno, y cargan los datos al declarar su estado.                                                                                                                                                                                                         |
| El UUID dañó la creación de datos en el despliegue                   | Reemplazamos `crypto.randomUUID()`, que no existe cuando el sitio se sirve por HTTP, por `IdUtil.getNextId()` (máximo existente más uno). Además, borrar un registro borra sus hijos, para que un ID reutilizado no herede datos.                                                                                                                            |
| No hay botón de cerrar sesión                                        | La cabecera muestra el botón **Cerrar sesión** siempre que hay un usuario en sesión, también en pantallas pequeñas. Con los ocho enlaces del administrador, el menú pasa a una segunda fila para que la cabecera no se desborde.                                                                                                                             |
| Comentarios consistentes, una clase por archivo, sin sobreingeniería | Unificamos los comentarios de sección, dejamos una sola clase por archivo y retiramos `flatted`, el grafo de `seedData` y las promesas que no hacían falta. El código que se repetía en varias vistas (formato del promedio, etiqueta del rol y mensaje de error) pasó a `TableRenderUtil` y `ErrorUtil`.                                                    |

Antes de integrar el cambio verificamos que `npm test` y `npm run check` pasen, y probamos sobre el
build de producción servido por HTTP, como en la máquina virtual, el inicio y el cierre de sesión y
la creación, edición y eliminación de datos.

## Cumplimiento de las instrucciones globales

| Requisito                                          | Cómo se cumple                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Proyecto web con Vue 3 y datos en `localStorage`   | Stores de Pinia persistidos por `src/PiniaConfig.ts` en la clave `piniaStateV2`                                    |
| Datos ficticios en la primera carga                | Seeders de `src/seeders/`, cargados por `PiniaConfig.init()` cuando no hay estado guardado                         |
| Entre 7 y 14 páginas                               | 13 páginas registradas en `src/router/index.ts`                                                                    |
| Página Home y página Login                         | `HomeView.vue` y `LoginView.vue`                                                                                   |
| Mínimo dos páginas solo para administradores       | `/admin/users` y `/admin/reports`, protegidas con `meta.roles: [Role.Admin]`                                       |
| Mínimo dos páginas con selectores, tabla y gráfica | `/analytics` y `/admin/reports`: dos selectores, una tabla de DataTables y dos gráficas de Chart.js en cada una    |
| Mínimo dos componentes reutilizables               | `ChartPanel.vue` (analíticas y reportes) y `SubjectCard.vue` (detalle de semestre y listado de materias)           |
| Dos librerías visuales, una de ellas Chart.js      | Chart.js mediante `vue-chartjs` y DataTables mediante `datatables.net-vue3`, registradas una sola vez en `main.ts` |
| Mínimo dos CRUD                                    | CRUD de semestres, materias, notas y usuarios (cuatro en total)                                                    |
| Todas las clases del diagrama implementadas        | `UserInterface`, `SemesterInterface`, `SubjectInterface` y `GradeInterface` en `src/interfaces/`                   |
| Archivo `README.md` en la raíz                     | `README.md`                                                                                                        |
| Wiki con pantallazos                               | Página [Pantallazos](Pantallazos)                                                                                  |
