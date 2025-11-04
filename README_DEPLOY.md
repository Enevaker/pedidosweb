# Guía rápida para subir **pedidos_gs_v3_6_2** a la web

Esta carpeta ya está lista para desplegarse en **Render** (o **PythonAnywhere**) sin tocar tu código.

> **Importante sobre la base de datos (SQLite)**  
> En Render, el sistema de archivos del código se resetea en cada despliegue. Si guardas `pedidos.db` dentro del proyecto, **se borrará al redeploy**. Para producción usa un **Disco Persistente** o migra a **PostgreSQL**. Para pruebas/demos, te sirve así.

---

## Opción A) Render (recomendada para empezar)

1. **Sube el repo a GitHub** (el contenido de esta carpeta).
2. Entra a **render.com** → *New +* → **Web Service** → conecta tu repo.
3. Configura:
   - **Environment:** Python
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** *(Render detecta `Procfile` automáticamente)*
   - **Branch:** main
   - **Region:** la más cercana
4. Variables de entorno (*Environment → Add Environment Variable*):
   - `SECRET_KEY` → cualquier valor largo y secreto (ej: `use_una_llave_larga_aqui`).
5. (Opcional pero recomendado) **Disco Persistente** para SQLite:
   - *Add Disk* → Nombre: `db-disk`, **Size:** 1GB+, **Mount Path:** `/data`
   - Luego **mueve** tu `pedidos.db` a `/data/pedidos.db` y en el código ajusta `DB_PATH` para apuntar a `/data/pedidos.db`. (Ahora mismo el código usa el archivo dentro de la carpeta del proyecto.)
6. Deploy. Al terminar, Render te da una URL pública.

### Notas Render
- Si necesitas puerto, Render lo maneja con Gunicorn (`web: gunicorn app:app ...` del `Procfile`).
- Logs: pestaña **Logs** para revisar errores de arranque.
- Si cambias la versión de Python, ajusta `runtime.txt` (por ejemplo: `python-3.12.5`).

---

## Opción B) PythonAnywhere (muy simple)

1. Crea cuenta en **pythonanywhere.com**.
2. **Upload a file** → sube toda esta carpeta.
3. Crea un **Virtualenv** con Python 3.11 y ejecuta:  
   `pip install -r requirements.txt`
4. Ve a **Web** → *Add a new web app* → *Manual configuration* → **Flask** → Python 3.11.
5. En **WSGI configuration file**, apunta a `app:app` y el **Working directory** a esta carpeta.
6. Variables de entorno: en **Web → Environment variables** agrega `SECRET_KEY`.
7. Reinicia la app. Te dará una URL pública (`yourusername.pythonanywhere.com`).

---

## ¿Y la base de datos?

- Archivo actual: `pedidos.db`. Este proyecto usa **SQLite** por defecto.
- Para **pruebas**: puedes usar SQLite en el mismo directorio.
- Para **producción**: considera moverlo a un disco persistente (Render) o migrar a **PostgreSQL**.
- Para migrar el path rápidamente, en tu `app.py` puedes cambiar:
  ```python
  DB_PATH = os.getenv("DB_PATH", os.path.join(BASE_DIR, "pedidos.db"))
  ```
  y luego definir `DB_PATH=/data/pedidos.db` como variable de entorno en Render.

---

## Credenciales demo

- Admin: `admin@demo.local` / `admin123`
- Vendedora: `vendedora@demo.local` / `demo123`

> Si es el **primer arranque** y no existe la base `pedidos.db`, el sistema crea datos demo automáticamente.

---

## Comandos locales (opcional)

```bash
# Crear entorno
python -m venv .venv
# Activarlo (Windows PowerShell)
. .venv/Scripts/Activate.ps1
# Instalar dependencias
pip install -r requirements.txt
# Ejecutar la app
python app.py
```

¡Listo! Con esto ya puedes publicar tu app.
