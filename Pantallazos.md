# Pantallazos

En esta página presentamos las capturas de las 13 páginas de Notium. Las tomamos sobre el build de
producción servido por HTTP, igual que en la máquina virtual de GCP, con los datos ficticios que la
aplicación siembra en la primera carga. Para las vistas de estudiante usamos la cuenta
`mateo@example.com` y para las de administrador, `admin@example.com`.

En todas las páginas con sesión iniciada, la cabecera muestra el usuario en sesión y el botón
**Cerrar sesión**. El menú del administrador incluye además las opciones **Usuarios** y
**Reportes**.

## Páginas públicas

### Inicio (`/`)

Página de presentación de Notium, con el acceso directo a los semestres del estudiante.

![Página de inicio](images/home.png)

### Iniciar sesión (`/login`)

Formulario de acceso con correo y contraseña. Si el usuario intenta entrar a una ruta protegida sin
sesión, el guard lo redirige a esta página y, después de iniciar sesión, lo devuelve a la ruta que
había pedido.

![Página de inicio de sesión](images/login.png)

### Página no encontrada

Se muestra para cualquier ruta que no existe en la aplicación.

![Página no encontrada](images/not-found.png)

## Páginas del estudiante

### Mi dashboard (`/dashboard`)

Es la pantalla de entrada después de iniciar sesión. Resume los semestres registrados y reúne las
cinco gráficas de Chart.js: promedio por semestre, promedio por materia, créditos por semestre,
notas por tipo de evaluación y porcentaje evaluado de cada materia.

![Dashboard del estudiante](images/dashboard.png)

### Semestres (`/semesters`)

CRUD de semestres. Cada semestre se muestra en una tarjeta con su año y periodo, y desde ella se
puede editar, eliminar o ver el detalle. El botón **Nuevo semestre** abre el formulario de
creación.

![Listado de semestres](images/semester-index.png)

### Detalle de semestre (`/semesters/:id`)

Muestra el semestre con el número de materias y la lista de sus materias, cada una con su profesor,
créditos y número de notas.

![Detalle de semestre](images/semester-show.png)

### Materias (`/subjects`)

CRUD de materias, con un selector para filtrar por semestre. Cada tarjeta muestra el código, el
nombre, el profesor, los créditos y el número de notas de la materia.

![Listado de materias](images/subject-index.png)

### Detalle de materia (`/semesters/:semesterId/subjects/:subjectId`)

Muestra la materia con sus créditos y profesor, y las notas registradas con su tipo, valor,
porcentaje y fecha.

![Detalle de materia](images/subject-show.png)

### Notas (`/grades`)

CRUD de notas en una tabla de DataTables con búsqueda, orden y paginación, y un selector para
filtrar por materia. Desde cada fila se puede editar o eliminar la nota.

![Listado de notas](images/grade-index.png)

### Detalle de nota (`/subjects/:subjectId/grades/:gradeId`)

Muestra la nota con su tipo, materia, valor, porcentaje y fecha.

![Detalle de nota](images/grade-show.png)

### Analíticas (`/analytics`)

Página con selectores, tabla y gráficas. Los selectores filtran por semestre y por tipo de
evaluación; las dos gráficas muestran la evolución de las notas y el promedio por tipo de
evaluación, y la tabla compara los semestres por número de materias, evaluaciones y nota promedio.

![Analíticas académicas](images/analytics.png)

## Páginas del administrador

### Usuarios de la plataforma (`/admin/users`)

Página exclusiva del administrador con el CRUD de usuarios en una tabla de DataTables. El correo de
cada usuario debe ser único.

![Usuarios de la plataforma](images/admin-users.png)

### Reportes de la plataforma (`/admin/reports`)

Página exclusiva del administrador con selectores, tabla y gráficas. Los selectores filtran por año
y periodo; las gráficas muestran los semestres por estado y los usuarios por rol, y la tabla
resume, para cada usuario, sus semestres, materias y nota promedio.

![Reportes de la plataforma](images/admin-reports.png)

---

[Volver a la página principal](Home)
