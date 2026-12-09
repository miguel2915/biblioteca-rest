..\venv\Scripts\python.exe app.py
```

API disponible en:

http://127.0.0.1:5001

Endpoint de salud:

http://127.0.0.1:5001/health

### Terminal 2 — Cliente web

```powershell
Set-Location "$HOME\Desktop\biblioteca-rest\cliente"
..\venv\Scripts\python.exe app.py
```

Cliente disponible en:

http://127.0.0.1:5000

### Terminal 3 — Celery Worker

```powershell
Set-Location "$HOME\Desktop\biblioteca-rest\api"
..\venv\Scripts\celery.exe -A celery_app:celery worker --loglevel=info --pool=solo
```

El worker procesa las tareas de correo electrónico en segundo plano.

## API REST — Endpoints principales

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/books` | Consultar todos los libros |
| GET | `/books/<id_libro>` | Consultar un libro por ID |
| POST | `/books` | Agregar un libro |
| PUT | `/books/<id_libro>` | Actualizar un libro |
| DELETE | `/books/<id_libro>` | Eliminar un libro |
| GET | `/health` | Verificar el estado de la API |

## Notificaciones por correo

El sistema utiliza Celery y Flask-Mail para enviar notificaciones cuando se realizan las siguientes acciones:

- Agregar un libro.
- Actualizar un libro.
- Eliminar un libro.

Las tareas se procesan en segundo plano para evitar bloquear las solicitudes del cliente web.

## Persistencia

La información de los libros se almacena en KeyDB.

La persistencia fue comprobada mediante el reinicio de la API, verificando que los registros de libros permanecieran disponibles.

## Seguridad

- Las credenciales se almacenan en `.env`.
- `.env` está excluido mediante `.gitignore`.
- Se utiliza una `SECRET_KEY` segura.
- El entorno virtual está excluido del repositorio.
- No se deben publicar contraseñas ni credenciales SMTP.

## Autor

Proyecto académico de desarrollo de software.
