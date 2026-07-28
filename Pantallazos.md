# Pantallazos

Capturas de las tres secciones mas importantes de Notium, tomadas con los datos ficticios que la
aplicacion genera en la primera carga (cuenta `mateo@notium.dev` para las vistas de estudiante y
`admin@notium.dev` para las de administrador).

Las imagenes se generan y actualizan de forma automatica con `npm run screenshots`, que recorre la
aplicacion con Playwright, verifica que no haya errores de consola y guarda los archivos en
`docs/wiki/images/`.

## 1. Panel general del estudiante

Es la pantalla de entrada despues de iniciar sesion. Resume el promedio acumulado de la carrera,
los creditos registrados y las materias en riesgo, y combina dos graficos de Chart.js: la evolucion
del promedio ponderado por semestre y la distribucion de las materias segun su estado. Abajo se
listan las materias que necesitan atencion con la nota que hace falta en el porcentaje pendiente.

![Panel general del estudiante](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/dashboard.png)

## 2. Detalle de materia y CRUD de notas

Concentra el trabajo diario del estudiante: muestra la nota acumulada, la proyectada, el porcentaje
pendiente y cuanto necesita para aprobar. La tabla de evaluaciones (DataTables) permite crear,
editar y eliminar notas, y el grafico de dona muestra como se reparte el 100 % de la materia entre
las evaluaciones registradas y lo que aun falta por evaluar.

![Detalle de materia con el CRUD de notas](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/subject-detail.png)

## 3. Reportes de la plataforma (solo administrador)

Vista exclusiva del rol administrador. Cruza la informacion de todas las cuentas: totales de la
plataforma, selectores por rol y por rendimiento, dos graficos comparativos (promedio acumulado por
usuario y contenido registrado) y una tabla de detalle por usuario.

![Reportes de la plataforma](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/admin-reports.png)

## Otras vistas

<details>
<summary>Home publica</summary>

![Home publica](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/home.png)

</details>

<details>
<summary>Listado de semestres (selectores + tabla + grafico)</summary>

![Listado de semestres](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/semesters.png)

</details>

<details>
<summary>Listado de materias</summary>

![Listado de materias](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/subjects.png)

</details>

<details>
<summary>Analiticas comparativas</summary>

![Analiticas](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/analytics.png)

</details>

<details>
<summary>Gestion de usuarios (solo administrador)</summary>

![Gestion de usuarios](https://raw.githubusercontent.com/Mateoloperaortiz/Notium/main/docs/wiki/images/admin-users.png)

</details>

---

[Volver a la pagina principal](Home)
