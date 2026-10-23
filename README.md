# Notas Colab

Proyecto Django en desarrollo para una aplicación de notas colaborativas. El repositorio contiene actualmente la estructura inicial del proyecto; todavía no hay funcionalidades de notas implementadas.

## Requisitos

- Python 3.12 o posterior
- [uv](https://docs.astral.sh/uv/) para instalar las dependencias del proyecto

## Instalación y ejecución

Desde la raíz del repositorio, instala las dependencias:

```bash
uv sync
```

Prepara la base de datos local (SQLite):

```bash
uv run python manage.py migrate
```

Inicia el servidor de desarrollo:

```bash
uv run python manage.py runserver
```

Abre <http://127.0.0.1:8000/> en el navegador. En esta etapa, la única ruta configurada es el sitio de administración de Django, disponible en <http://127.0.0.1:8000/admin/>.

## Pruebas

Ejecuta las pruebas con:

```bash
uv run python manage.py test
```

## Estructura del proyecto

```text
config/       Configuración, URLs y puntos de entrada ASGI/WSGI de Django
notas/        Aplicación Django para las futuras funcionalidades de notas
src/          Paquete Python del proyecto
manage.py     Herramienta de gestión de Django
pyproject.toml
uv.lock       Dependencias bloqueadas para instalaciones reproducibles con uv
```

## Estado

La aplicación `notas` aún no está conectada a la configuración de Django ni tiene modelos, vistas o rutas implementados. El proyecto está en una fase inicial de desarrollo.