# Notium

**Notium** es una aplicación web de una sola página (SPA) para el seguimiento del proceso académico
de los estudiantes. En ella cada estudiante registra sus semestres, las materias de cada semestre y
las notas de cada materia con su porcentaje, y consulta su rendimiento mediante gráficas y tablas:
promedio por semestre y por materia, créditos por semestre, notas por tipo de evaluación y
porcentaje evaluado de cada materia.

El objetivo es centralizar la información académica en una herramienta visual y sencilla, de modo
que el estudiante identifique a tiempo sus dificultades y tome mejores decisiones durante el
semestre. La aplicación tiene dos actores: el **estudiante**, que gestiona su propia información, y
el **administrador**, que gestiona las cuentas de la plataforma y consulta sus reportes.

La aplicación está construida con **Vue 3, TypeScript y Vite**, usa **Vue Router** para la
navegación y **Pinia** para el estado. En esta etapa no tiene backend: los datos se guardan en el
`localStorage` del navegador (clave `piniaStateV2`) y se siembran con datos ficticios en la primera
carga.

## Integrantes

| Nombre                  | Usuario de GitHub                                         | Rol en el equipo | Aportes principales                                                     |
| ----------------------- | --------------------------------------------------------- | ---------------- | ----------------------------------------------------------------------- |
| Mateo Lopera Ortiz      | [`Mateoloperaortiz`](https://github.com/Mateoloperaortiz) | Arquitecto       | Base del proyecto, convenciones, despliegue y ajustes de la Entrega 1   |
| Samuel Martínez Arteaga | [`SamuelMarti22`](https://github.com/SamuelMarti22)       | Desarrollador    | CRUD de semestres, materias y notas, gráficas del panel, CI/CD y Docker |
| Samuel Llano Madrigal   | [`Llano0`](https://github.com/Llano0)                     | Desarrollador    | Analíticas, administración de usuarios y reportes de la plataforma      |

Cada integrante trabaja en su propia rama y entrega mediante un
[pull request](https://github.com/Mateoloperaortiz/Notium/pulls?q=is%3Apr) hacia `main`.

## Estado del proyecto

La Entrega 1, Parte 1, ya fue evaluada. A partir de las observaciones que recibimos rehicimos el
diagrama de arquitectura, la guía de estilo y las reglas de programación, y ajustamos el código en
el [pull request #17](https://github.com/Mateoloperaortiz/Notium/pull/17). El detalle de cada
ajuste está en la sección 6 de la página [Entregable](Entregable).

## Páginas de la wiki

- [Entregable](Entregable): logo, modelo verbal, diagramas de clases y de arquitectura,
  repositorio, reparto de funcionalidades, ajustes tras la retroalimentación y cumplimiento de los
  requisitos.
- [Guía de estilo de programación](Guia-de-estilo-de-programacion): qué hace cada herramienta de
  estilo, cómo se ejecuta, dónde se configura y cuándo se usa.
- [Reglas de programación](Reglas-de-programacion): reglas obligatorias del proyecto, organizadas
  por capa.
- [Pantallazos](Pantallazos): capturas de todas las páginas de la aplicación.

## Usuarios de prueba

Los datos sembrados incluyen tres cuentas, definidas en `src/seeders/userseeder.ts`:

| Correo              | Contraseña       | Rol           |
| ------------------- | ---------------- | ------------- |
| `mateo@example.com` | `mateo-password` | Estudiante    |
| `lucia@example.com` | `lucia-password` | Estudiante    |
| `admin@example.com` | `admin-password` | Administrador |

## Enlaces útiles

- Repositorio: <https://github.com/Mateoloperaortiz/Notium>
- Instrucciones de ejecución: [README del repositorio](https://github.com/Mateoloperaortiz/Notium/blob/main/README.md)
- Reglas completas del proyecto: [AGENTS.md](https://github.com/Mateoloperaortiz/Notium/blob/main/AGENTS.md)
- Despliegue en la máquina virtual de GCP: <http://136.111.90.7/>
- Despliegue en GitHub Pages: <https://mateoloperaortiz.github.io/Notium/>
- Tablero de tareas: [Notium - Seguimiento académico](https://github.com/users/Mateoloperaortiz/projects/9)
  (también visible en la pestaña **Projects** del repositorio)
