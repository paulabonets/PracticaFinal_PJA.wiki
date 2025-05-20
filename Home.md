# 📘 Documentación de la API

## 🧑‍💻 Autenticación

### Endpoints

| Método | Endpoint     | Descripción                         |
|--------|--------------|-------------------------------------|
| POST   | `/register`  | Registro de usuario                 |
| POST   | `/login`     | Inicio de sesión (devuelve cookie) |
| POST   | `/logout`    | Cierre de sesión                    |

---

## 🎞 Contenido (`/api/content`)

| Método | Endpoint             | Descripción                                |
|--------|----------------------|--------------------------------------------|
| GET    | `/`                  | Listar todos los contenidos                |
| GET    | `/?type=BOOK`        | Filtrar por tipo (BOOK o MOVIE)            |
| GET    | `/?title=Matrix`     | Filtrar por título                         |
| GET    | `/{id}`              | Obtener contenido por ID                   |
| DELETE | `/{id}`              | Eliminar contenido (requiere rol ADMIN)    |

---

## 📚 Libros (`/api/books`)

| Método | Endpoint       | Descripción                          |
|--------|----------------|--------------------------------------|
| POST   | `/`            | Crear un libro (requiere rol ADMIN)  |
| PUT    | `/{id}`        | Actualizar un libro (ADMIN)          |

---

## 🎬 Películas (`/api/movies`)

| Método | Endpoint       | Descripción                            |
|--------|----------------|----------------------------------------|
| POST   | `/`            | Crear una película (requiere ADMIN)    |
| PUT    | `/{id}`        | Actualizar una película (ADMIN)        |

---

## ⭐ Reseñas (`/api/reviews`)

| Método | Endpoint            | Descripción                                  |
|--------|---------------------|----------------------------------------------|
| POST   | `/`                 | Crear una review (requiere sesión)           |
| GET    | `/content/{id}`     | Obtener reviews por ID de contenido          |
| GET    | `/{id}`             | Obtener review por ID                        |
| DELETE | `/{id}`             | Eliminar review propia                       |

---

## 📌 Wishlist (`/api/wishlist`)

| Método | Endpoint         | Descripción                              |
|--------|------------------|------------------------------------------|
| GET    | `/`              | Obtener la wishlist del usuario          |
| POST   | `/{contentId}`   | Añadir contenido a la wishlist           |
| DELETE | `/{contentId}`   | Eliminar contenido de la wishlist        |
