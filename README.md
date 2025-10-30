# Tarea 11 — API REST con Ruby on Rails

**Curso:** Programación Web  
**Semana:** 14  
**Objetivo:** Crear una API REST que devuelva información en formato JSON.  
**Tecnologías usadas:** Ruby on Rails 7.1.3, SQLite3, JavaScript (Fetch).  

---

## Endpoints principales
| Método | Ruta | Descripción |
|--------|------|--------------|
| GET | /api/v1/articles | Lista todos los artículos |
| POST | /api/v1/articles | Crea un nuevo artículo |
| GET | /api/v1/articles/:id | Muestra un artículo |
| PUT/PATCH | /api/v1/articles/:id | Actualiza un artículo |
| DELETE | /api/v1/articles/:id | Elimina un artículo |

---

## Ejemplo de JSON devuelto
```json
[
  { "id": 1, "title": "Artículo ejemplo", "body": "Texto de ejemplo con más de 10 caracteres." }
]
fetch('http://localhost:3000/api/v1/articles')
  .then(res => res.json())
  .then(console.log);

