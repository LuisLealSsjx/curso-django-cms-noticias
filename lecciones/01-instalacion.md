# 1️⃣ Instalación y proyecto

## 1. Crea un entorno virtual

Un entorno virtual guarda las librerías de este proyecto aparte de las de tu computadora.

```bash
mkdir cms-noticias && cd cms-noticias
python -m venv .venv

# macOS / Linux
source .venv/bin/activate
# Windows
.venv\Scripts\activate
```

## 2. Instala Django y Pillow

Pillow sirve para manejar imágenes (portadas, galería y fotos de perfil).

```bash
pip install django pillow
```

## 3. Crea el proyecto y la app

```bash
django-admin startproject config .
python manage.py startapp noticias
```

- `config/` guarda la configuración general.
- `noticias/` guarda todo lo del sitio: modelos, vistas y plantillas.

## 4. Registra la app y configura idioma y archivos

En `config/settings.py`:

```python
INSTALLED_APPS = [
    # ... las de Django
    "noticias",
]

LANGUAGE_CODE = "es-mx"
TIME_ZONE = "America/Mexico_City"

STATIC_URL = "static/"
MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"   # aquí se guardan las imágenes subidas

LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "inicio"
LOGOUT_REDIRECT_URL = "inicio"
```

## 5. Arranca el servidor

```bash
python manage.py migrate
python manage.py runserver
```

Abre http://127.0.0.1:8000 y verás el cohete de Django 🚀.

## ✅ Checklist

- [ ] Entorno virtual activo
- [ ] Django y Pillow instalados
- [ ] Proyecto y app creados
- [ ] Servidor corriendo

➡️ Siguiente: [Modelos y migraciones](02-modelos-y-migraciones.md)
