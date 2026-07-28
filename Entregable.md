# Entregable

Esta pagina documenta los puntos 1 a 4 de las instrucciones para el arquitecto.

## 1. Repositorio publico en GitHub

- URL: <https://github.com/Mateoloperaortiz/Notium>
- Visibilidad: publico
- Rama principal: `main`
- Licencia y documentacion base: `README.md` en la raiz del repositorio

## 2. Creacion del proyecto Vue 3 y primer push

El repositorio se clono localmente y sobre el se creo el proyecto con la plantilla oficial de
Vue 3 con TypeScript:

```bash
git clone https://github.com/Mateoloperaortiz/Notium.git
cd Notium
npm create vite@latest . -- --template vue-ts
npm install
git add .
git commit -m "chore: scaffold del proyecto Vue 3 con TypeScript"
git push -u origin main
```

Sobre esa base se agregaron las dependencias del proyecto:

| Dependencia           | Para que se usa                                         |
| --------------------- | ------------------------------------------------------- |
| `vue-router`          | Enrutamiento y guardas de acceso por rol                |
| `pinia`               | Estado global (sesion y colecciones de dominio)         |
| `chart.js`            | Graficos de linea, barras y dona (libreria obligatoria) |
| `datatables.net-vue3` | Tablas con busqueda, orden y paginacion                 |
| `tailwindcss`         | Sistema de estilos                                      |
| `eslint` + `prettier` | Guia de estilo automatizada                             |
| `vitest`              | Pruebas de los calculos academicos                      |

## 3. Repositorio compartido con los companeros

Los integrantes se agregan como colaboradores desde
`Settings > Collaborators and teams > Add people`, o con la CLI de GitHub:

```bash
gh api -X PUT repos/Mateoloperaortiz/Notium/collaborators/<usuario> -f permission=push
```

Cada integrante trabaja en su propia rama (`feat/<modulo>`) y abre un pull request hacia `main`.
El arquitecto revisa cada pull request y puede revertir los cambios que no sigan la
[guia de estilo](Guia-de-estilo-de-programacion) ni las
[reglas de programacion](Reglas-de-programacion).

## 4. Reparto de funcionalidades

| Integrante                      | Modulo asignado                                         | Archivos principales                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mateo Lopera Ortiz (arquitecto) | Arquitectura, capa de datos y componentes reutilizables | `src/models`, `src/repositories`, `src/services`, `src/components/base`, `src/router`                                                                        |
| `<INTEGRANTE 2>`                | Autenticacion y CRUD de semestres                       | `src/views/LoginView.vue`, `src/views/SemesterListView.vue`, `src/views/SemesterFormView.vue`, `src/views/SemesterDetailView.vue`                            |
| `<INTEGRANTE 3>`                | CRUD de materias y de calificaciones                    | `src/views/SubjectListView.vue`, `src/views/SubjectDetailView.vue`, `src/components/domain/SubjectFormModal.vue`, `src/components/domain/GradeFormModal.vue` |
| `<INTEGRANTE 4>`                | Analiticas y modulo de administracion                   | `src/views/AnalyticsView.vue`, `src/views/admin/AdminUsersView.vue`, `src/views/admin/AdminReportsView.vue`                                                  |

Reglas del reparto:

1. Nadie modifica archivos de un modulo ajeno sin avisar en el pull request.
2. Los cambios en `src/components/base` y en `src/services` los aprueba el arquitecto.
3. Cada tarea del tablero de **Projects** se mueve a `In progress` antes de empezar y a `Done`
   solo cuando el pull request este fusionado.

## 5. Tablero de tareas y publicacion del wiki

El tablero del equipo es
[Notium - Seguimiento academico](https://github.com/users/Mateoloperaortiz/projects/9), vinculado al
repositorio y con un issue por modulo (etiquetados `modulo:*`) que indica el responsable, las tareas
y el criterio de aceptacion.

Las dos tareas de infraestructura del arquitecto estan automatizadas para que se puedan repetir sin
depender de la interfaz web:

| Script                           | Que hace                                                                                                              |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `./scripts/bootstrap-project.sh` | Crea las etiquetas por modulo, los diez issues con su responsable y el GitHub Project, y agrega cada issue al tablero |
| `./scripts/publish-wiki.sh`      | Copia las paginas de `docs/wiki` al repositorio del wiki de GitHub y las publica                                      |

Los dos necesitan la CLI de GitHub autenticada. El tablero requiere ademas el permiso de projects:

```bash
gh auth refresh -s project
```

El wiki de GitHub solo existe como repositorio despues de guardar la primera pagina desde la web
(<https://github.com/Mateoloperaortiz/Notium/wiki> > _Create the first page_). Hecho eso, el
contenido siempre se edita en `docs/wiki` y se publica con el script, de modo que el wiki queda
versionado junto con el codigo.

## Cumplimiento de las instrucciones globales

| Requisito                                         | Como se cumple                                                                           |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Proyecto web con Vue 3 y datos en LocalStorage    | `src/services/storage.service.ts` y `src/repositories/base.repository.ts`                |
| Datos ficticios en la primera carga               | `src/services/seed.service.ts`, invocado en `src/main.ts`                                |
| Entre 7 y 14 paginas                              | 12 paginas registradas en `src/router/routes.ts`                                         |
| Pagina Home y pagina Login                        | `HomeView.vue` y `LoginView.vue`                                                         |
| Minimo dos paginas solo para administradores      | `/admin/users` y `/admin/reports`, protegidas por `meta.roles`                           |
| Minimo dos paginas con selector, tabla y Chart.js | `/semesters`, `/subjects`, `/analytics` y `/admin/reports`                               |
| Minimo dos componentes reutilizables              | `BaseDataTable.vue`, `ChartCard.vue`, `FilterBar.vue`, `BaseSelect.vue`, `BaseModal.vue` |
| Dos librerias visuales, una de ellas Chart.js     | Chart.js y DataTables                                                                    |
| Minimo dos CRUD                                   | CRUD de Semester, Subject, Grade y User (cuatro en total)                                |
| Todas las clases del diagrama implementadas       | `User`, `Semester`, `Subject` y `Grade` en `src/models`                                  |
| Archivo README.md en la raiz                      | `README.md`                                                                              |
