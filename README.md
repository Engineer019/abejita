# Tienda Online - Django + React + MySQL con Docker

Proyecto full stack empaquetado en tres contenedores:
- `db`: MySQL 8.0 (con volumen para que los datos persistan)
- `backend`: Django REST Framework con JWT (puerto 8000)
- `frontend`: React + Vite (puerto 5173)

## Requisitos
Solo Docker Desktop (no hace falta instalar Python, Node ni MySQL).

## Cómo ejecutarlo
1. Copiar el archivo de variables de entorno y poner contraseñas propias:
   ```
   copy .env.example .env
   ```
2. Construir y levantar todo:
   ```
   docker compose up --build
   ```
3. Crear un superusuario (en otra terminal):
   ```
   docker compose exec backend python manage.py createsuperuser
   ```
4. Abrir:
   - Frontend: http://localhost:5173
   - Backend / Swagger: http://localhost:8000

## Comandos útiles
- Ver contenedores: `docker ps`
- Apagar (los datos se conservan): `docker compose down`
- Volver a encender: `docker compose up`
- Apagar Y BORRAR los datos: `docker compose down -v`

## Estructura
- `backend/`: API de Django (Dockerfile propio)
- `frontend/`: aplicación React (Dockerfile propio)
- `docker-compose.yml`: orquesta los tres servicios 
