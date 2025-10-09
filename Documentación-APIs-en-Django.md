## Habito
### Endpoints


| Método | Ruta                          | Descripción                                   | Parámetros |
|-------:|-------------------------------|-----------------------------------------------|------------|
| `PUT`  | `/api/habitos/{id}`              | Actualiza un habito existente.               | Body JSON |
| `POST` | `/api/habitos/`              | Crea un nuevo habito.                        | Body JSON |
| `GET`  | `/api/habitos/`          | Lista todos los usuarios | |
| `GET`  | `/api/habitos/{id}`     | Obtiene el detalle de un habito por **id**.  | `id` |
| `DELETE` | `/api/habitos/{id}`        | Elimina un habito por **id**.  | `id` |

### PUT
#### Ejemplo del endpoint
```
PUT http://localhost:8000/api/usuarios/652fbef2c8d4a1b7b83456a1/
```
> Cabe aclarar que es necesario incluir el object id en la url del endpoint para poder hacer un PUT

#### Parametros base
```
{
    "id": "String",
    "nombre": "String",
    "descripcion": "String",
    "dificultad": "String",
    "fecha_inicio": "String",
    "tipo_frecuencia": "String",
    "dias": array,
    "publico": boolean,
    "activo": boolean,
    "notificaciones": array,
    "usuario": "String",
    "categoria": "String"
}
```
#### Ejemplo de body valido
```
{
    "id": "68e70155ee633b7ba257d51a",
    "nombre": "Hacer ejercicio",
    "descripcion": "Correr 30 minutos cada mañana",
    "dificultad": "Media",
    "fecha_inicio": "2025-10-06",
    "tipo_frecuencia": "semanal",
    "dias": [
        "1",
        "2",
        "3"
    ],
    "publico": true,
    "activo": true,
    "notificaciones": [
        {
            "hora": "2025-11-06T07:00:00Z"
        },
        {
            "hora": "2025-10-06T18:00:00Z"
        }
    ],
    "usuario": "68e561d55a0edc165c983003",
    "categoria": "68e6b0528c3821fb9d9eb1c8"
}
```
#### Ejemplo de body valido

```
{
    "id": "68e70155ee633b7ba257d51a",
    "nombre": "Hacer ejercicio",
    "descripcion": "Correr 30 minutos cada mañana",
    "dificultad": "Media",
    "fecha_inicio": "2025-10-06",
    "tipo_frecuencia": "semanal",
    "dias": [],
    "publico": true,
    "activo": true,
    "notificaciones": [],
    "usuario": "68e561d55a0edc165c983003",
    "categoria": "68e6b0528c3821fb9d9eb1c8"
}
```

### POST
#### Ejemplo del endpoint
```
POST http://localhost:8000/api/usuarios/652fbef2c8d4a1b7b83456a1/
```
> Cabe aclarar que es necesario incluir el object id en la url del endpoint para poder hacer un PUT

#### Parametros base
```
{
    "nombre": "String",
    "descripcion": "String",
    "dificultad": "String",
    "fecha_inicio": "String",
    "tipo_frecuencia": "String",
    "dias": array,
    "publico": boolean,
    "activo": boolean,
    "notificaciones": array,
    "usuario": "String",
    "categoria": "String"
}
```
#### Ejemplo de body valido
```
{
    "nombre": "Hacer ejercicio",
    "descripcion": "Correr 30 minutos cada mañana",
    "dificultad": "Media",
    "fecha_inicio": "2025-10-06",
    "tipo_frecuencia": "semanal",
    "dias": [
        "1",
        "2",
        "3"
    ],
    "publico": true,
    "activo": true,
    "notificaciones": [
        {
            "hora": "2025-11-06T07:00:00Z"
        },
        {
            "hora": "2025-10-06T18:00:00Z"
        }
    ],
    "usuario": "68e561d55a0edc165c983003",
    "categoria": "68e6b0528c3821fb9d9eb1c8"
}
```
#### Ejemplo de body valido

```
{
    "nombre": "Hacer ejercicio",
    "descripcion": "Correr 30 minutos cada mañana",
    "dificultad": "Media",
    "fecha_inicio": "2025-10-06",
    "tipo_frecuencia": "semanal",
    "dias": [],
    "publico": true,
    "activo": true,
    "notificaciones": [],
    "usuario": "68e561d55a0edc165c983003",
    "categoria": "68e6b0528c3821fb9d9eb1c8"
}
```
