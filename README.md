# Sistema de Gestión Académica

Aplicación de escritorio desarrollada en Python con Tkinter para administrar información académica: estudiantes, cursos y calificaciones. Proyecto #2 del curso Desarrollo de Software II (Informática Empresarial), II ciclo lectivo 2026.

## Integrantes

| Nombre | Carné |
|---|---|
| Ariana Carrillo Azofeifa | C5D753 |
| Michelle Hernández | C4I585 |
| Carlos Alvarado | C30348 |

## Características

- **Gestión de estudiantes:** registrar, consultar por carné (con la edad calculada a partir de la fecha de nacimiento), modificar, eliminar y listar.
- **Gestión de cursos:** registrar, consultar por código, modificar, eliminar y listar.
- **Gestión de calificaciones:** registrar, consultar, modificar, eliminar y listar.
- **Reportes:** listado general de estudiantes, promedio de notas por curso, estudiantes aprobados (nota >= 70), estudiantes reprobados (nota < 70) y cantidad total de cursos.

## Validaciones

- No se permiten carnés ni códigos de curso duplicados.
- No se registran calificaciones de estudiantes o cursos inexistentes.
- La nota debe ser un número entre 0 y 100.
- La fecha de nacimiento debe tener el formato dd/mm/aaaa, existir en el calendario y no ser una fecha futura.
- Los créditos de un curso deben ser un número entero mayor que cero.
- El año de una calificación debe tener 4 dígitos.
- Se informa cuando un registro consultado no existe.
- Se solicita confirmación antes de eliminar un registro.
- Se limpian los campos después de guardar, modificar o eliminar.
- Las ventanas secundarias bloquean la ventana principal mientras están abiertas, para no abrir dos ventanas iguales.

## Arquitectura

El proyecto sigue el patrón Modelo–Vista–Controlador (MVC) y aplica Programación Orientada a Objetos (atributos privados, constructor, getters, setters y `__str__`).

- **modelo/**: clases del dominio (`Estudiante`, `Curso`, `Calificacion`) y clases de registro que administran las listas en memoria, crean los objetos y generan los reportes.
- **vista/**: ventanas de Tkinter (principal, estudiantes, cursos, calificaciones y reportes).
- **controlador/**: coordina la comunicación entre la vista y el modelo, y realiza las validaciones.
- **main.py**: punto de entrada de la aplicación.

```
proyecto2-sistema-gestion-academica/
│
├── modelo/
│   ├── estudiante.py
│   ├── curso.py
│   ├── calificacion.py
│   ├── registro_estudiante.py
│   ├── registro_curso.py
│   └── registro_calificacion.py
│
├── vista/
│   ├── principal.py
│   ├── estudiante_vista.py
│   ├── curso_vista.py
│   ├── calificacion_vista.py
│   └── reportes_vista.py
│
├── controlador/
│   └── app_controlador.py
│
├── main.py
└── README.md
```

## Requisitos

- Python 3.10 o superior (el controlador usa la instrucción `match`).
- Tkinter (incluido en la instalación estándar de Python).

No requiere bases de datos, archivos ni librerías externas. La información se almacena únicamente en memoria, mediante listas unidimensionales de objetos, mientras el programa está en ejecución.

## Ejecución

### Opción 1: desde el archivo .zip

1. Descomprimir el archivo `.zip`.
2. Abrir `main.py` en Thonny (u otro editor de Python) y ejecutarlo.

### Opción 2: desde GitHub

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/arianaCA123/proyecto2-sistema-gestion-academica.git
   cd proyecto2-sistema-gestion-academica
   ```

2. Ejecutar la aplicación desde la raíz del proyecto:

   ```bash
   python main.py
   ```

   En algunos sistemas el comando es `python3 main.py`.

## Notas

Proyecto académico. Los datos no se guardan: al cerrar la aplicación se pierden.
