# TareasPro

TareasPro es una aplicación web sencilla para gestionar tareas pendientes.
Las tareas se guardan en SQLite y permanecen disponibles al reiniciar la aplicación.

## Funciones

- Agregar tareas con prioridad alta, media o baja.
- Marcar tareas como completadas o devolverlas a pendientes.
- Filtrar todas las tareas, las pendientes o las completadas.
- Eliminar tareas.

## Tecnologías

- Python y Flask.
- SQLite, incluido en Python.
- HTML y CSS.

## Instalación y ejecución

Desde una terminal, entra en la carpeta del proyecto y crea un entorno virtual:

```shell
python -m venv venv
```

Actívalo:

- Windows (PowerShell): `.\venv\Scripts\Activate.ps1`
- Windows (cmd): `venv\Scripts\activate.bat`
- macOS/Linux: `source venv/bin/activate`

Instala las dependencias y ejecuta la aplicación:

```shell
pip install -r requirements.txt
python app.py
```

Abre http://127.0.0.1:5000 en el navegador. La base de datos `tareas.db`
se crea automáticamente en la carpeta desde la que se ejecuta la aplicación.

La aplicación utiliza el servidor de desarrollo y una clave de ejemplo; no está
configurada para producción.

## Autor

Maria Jose Vargas Collazos
