## usuario-controlador

### Endpoints

| Método | Ruta                          | Descripción                                   | Parámetros |
|-------:|-------------------------------|-----------------------------------------------|------------|
| `PUT`  | `/api/usuarios/`              | Actualiza un usuario existente.               | Body JSON |
| `POST` | `/api/usuarios/`              | Crea un nuevo usuario.                        | Body JSON |
| `GET`  | `/api/usuarios/list`          | Lista todos los usuarios (paginación opcional). | Query opcionales (p. ej. `page`, `size`) |
| `GET`  | `/api/usuarios/list/{id}`     | Obtiene el detalle de un usuario por **id**.  | `id` (path) |
| `DELETE` | `/api/usuarios/{id}`        | Elimina (o desactiva) un usuario por **id**.  | `id` (path) |

---

## rol-controlador

### Endpoints

| Método | Ruta                        | Descripción                              | Parámetros |
|-------:|-----------------------------|------------------------------------------|------------|
| `PUT`  | `/api/roles/`               | Actualiza un rol.                        | Body JSON |
| `POST` | `/api/roles/`               | Crea un nuevo rol.                       | Body JSON |
| `GET`  | `/api/roles/list`               | Lista todos los roles.                   | — |
| `GET`  | `/api/roles/list/{id}`      | Obtiene el detalle de un rol por **id**. | `id` (path) |

## recordatorio-controlador

### Endpoints

| Método | Ruta                                        | Descripción                                              | Parámetros |
|-------:|---------------------------------------------|----------------------------------------------------------|------------|
| `GET`  | `/api/recordatorios/{id}`                   | Obtiene un recordatorio por **id**.                      | `id` (path) |
| `PUT`  | `/api/recordatorios/{id}`                   | Actualiza un recordatorio por **id**.                    | `id` (path), Body JSON |
| `DELETE` | `/api/recordatorios/{id}`                 | Elimina un recordatorio por **id**.                      | `id` (path) |
| `POST` | `/api/recordatorios/`                       | Crea un recordatorio.                                    | Body JSON |
| `GET`  | `/api/recordatorios/list`                   | Lista recordatorios.                                     | Query opcionales |
| `GET`  | `/api/recordatorios/habito/{habitoId}`      | Lista recordatorios asociados a un **hábito**.           | `habitoId` (path) |

---

## habito-controlador

### Endpoints

| Método | Ruta                                      | Descripción                                                | Parámetros |
|-------:|-------------------------------------------|------------------------------------------------------------|------------|
| `PUT`  | `/api/habitos/{id}`                        | Actualiza un hábito por **id**.                            | `id` (path), Body JSON |
| `DELETE` | `/api/habitos/{id}`                      | Elimina un hábito por **id**.                              | `id` (path) |
| `POST` | `/api/habitos/`                            | Crea un nuevo hábito.                                      | Body JSON |
| `GET`  | `/api/habitos/usuarios/{usuarioId}`        | Lista hábitos privados de un **usuario**.                  | `usuarioId` (path) |
| `GET`  | `/api/habitos/publicos`                    | Lista hábitos marcados como **públicos**.                  | — |
| `GET`  | `/api/habitos/list`                        | Lista todos los hábitos (según permisos).                  | Query opcionales |
| `GET`  | `/api/habitos/list/{id}`                   | Obtiene el detalle de un hábito por **id**.                | `id` (path) |

---

## frecuencia-habito-controlador

### Endpoints

| Método | Ruta                           | Descripción                               | Parámetros |
|-------:|--------------------------------|-------------------------------------------|------------|
| `GET`  | `/api/frecuencias/{id}`        | Obtiene una frecuencia por **id**.        | `id` (path) |
| `PUT`  | `/api/frecuencias/{id}`        | Actualiza una frecuencia por **id**.      | `id` (path), Body JSON |
| `DELETE` | `/api/frecuencias/{id}`      | Elimina una frecuencia por **id**.        | `id` (path) |
| `POST` | `/api/frecuencias/`            | Crea una frecuencia.                      | Body JSON |
| `GET`  | `/api/frecuencias/list`        | Lista frecuencias configuradas.           | — |

---

## categoria-controlador

### Endpoints

| Método | Ruta                         | Descripción                               | Parámetros |
|-------:|------------------------------|-------------------------------------------|------------|
| `PUT`  | `/api/categorias/`           | Actualiza una categoría.                  | Body JSON |
| `POST` | `/api/categorias/`           | Crea una nueva categoría.                 | Body JSON |
| `GET`  | `/api/categorias/{id}`       | Obtiene una categoría por **id**.         | `id` (path) |
| `GET`  | `/api/categorias/list`       | Lista todas las categorías.               | — |




