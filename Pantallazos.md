# Pantallazos

Capturas de las tres secciones mas importantes de Notium, tomadas con los datos ficticios que la
aplicacion genera en la primera carga (cuenta `mateo@notium.dev` para las vistas de estudiante y
`admin@notium.dev` para las de administrador).

Las imagenes se generan y actualizan de forma automatica con `npm run screenshots`, que recorre la
aplicacion con Playwright, verifica que no haya errores de consola y guarda los archivos en
`docs/wiki/images/`. El script `./scripts/publish-wiki.sh` copia esa carpeta al wiki, asi que los
enlaces relativos funcionan tanto aqui como en el repositorio.

## 1. Panel general del estudiante

Es la pantalla de entrada despues de iniciar sesion. Resume el promedio acumulado de la carrera,
los creditos registrados y las materias en riesgo, y combina dos graficos de Chart.js: la evolucion
del promedio ponderado por semestre y la distribucion de las materias segun su estado. Abajo se
listan las materias que necesitan atencion con la nota que hace falta en el porcentaje pendiente.

<img width="1177" height="792" alt="image" src="https://github.com/user-attachments/assets/a30236a0-1d22-4199-9547-186551ddd274" />


## 2. Detalle de materia y CRUD de notas

Concentra el trabajo diario del estudiante: muestra la nota acumulada, la proyectada, el porcentaje
pendiente y cuanto necesita para aprobar. La tabla de evaluaciones (DataTables) permite crear,
editar y eliminar notas, y el grafico de dona muestra como se reparte el 100 % de la materia entre
las evaluaciones registradas y lo que aun falta por evaluar.

<img width="977" height="672" alt="image" src="https://github.com/user-attachments/assets/2943a150-c6d4-4f38-83ba-60601e7e3be6" />


## 3. Reportes de la plataforma (solo administrador)

Vista exclusiva del rol administrador. Cruza la informacion de todas las cuentas: totales de la
plataforma, selectores por rol y por rendimiento, dos graficos comparativos (promedio acumulado por
usuario y contenido registrado) y una tabla de detalle por usuario.

<img width="970" height="848" alt="image" src="https://github.com/user-attachments/assets/14300a79-dffe-4764-8a85-f0994c2b1d8d" />

## Otras vistas

<details>
<summary>Home publica</summary>

<img width="918" height="619" alt="image" src="https://github.com/user-attachments/assets/ae610c87-9762-4123-8b8d-7f51583bd1c9" />


</details>

<details>
<summary>Listado de semestres (selectores + tabla + grafico)</summary>

<img width="946" height="479" alt="image" src="https://github.com/user-attachments/assets/bd5e112a-8809-407d-8650-e0a788c9f332" />

</details>

<details>
<summary>Listado de materias</summary>

<img width="984" height="743" alt="image" src="https://github.com/user-attachments/assets/038a8024-10f9-4694-a75a-9f48237ead0b" />


</details>

<details>
<summary>Analiticas comparativas</summary>

<img width="924" height="727" alt="image" src="https://github.com/user-attachments/assets/60c13313-442e-441e-a462-b8064a70e2b6" />

</details>

<details>
<summary>Gestion de usuarios (solo administrador)</summary>

<img width="1036" height="580" alt="image" src="https://github.com/user-attachments/assets/2e44544c-4ac8-43f9-b65b-7712fae49697" />


</details>

---

[Volver a la pagina principal](Home)
