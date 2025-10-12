## Habito
### Endpoints


| Método | Ruta                          | Descripción                                   | Parámetros |
|-------:|-------------------------------|-----------------------------------------------|------------|
| `PUT`  | `/api/habitos/{id}`              | Actualiza un habito existente.               | Body JSON |
| `PATCH`  | `/api/habitos/{id}`              | Actualiza un habito existente sin tener que pasar todos los atributos.               | Body JSON |
| `POST` | `/api/habitos/`              | Crea un nuevo habito.                        | Body JSON |
| `GET`  | `/api/habitos/`          | Lista todos los usuarios | |
| `GET`  | `/api/habitos/{id}`     | Obtiene el detalle de un habito por **id**.  | `id` |
| `DELETE` | `/api/habitos/{id}`        | Elimina un habito por **id**.  | `id` |

### GET
#### Filtros disponibles


Parámetro | Tipo | Ejemplo | Descripción
-- | -- | -- | --
usuario | string (ObjectId) | ?usuario=68e7259351dcc0080349c7ad | Filtra por el ID del usuario creador.
categoria | string (ObjectId) | ?categoria=68e732f915dc2b12c9d47b91 | Filtra por la categoría del hábito.
dificultad | string | ?dificultad=alta | Filtra por nivel de dificultad.
tipo_frecuencia | string | ?frecuencia=semanal | Filtra por tipo de frecuencia (diaria, semanal, mensual, etc.).
publico | boolean | ?publico=true | Muestra solo hábitos públicos o privados.
activo | boolean | ?activo=true | Filtra hábitos activos o inactivos.
nombre | string | ?nombre=leer | Filtra por coincidencia parcial en el nombre del hábito.

#### Ordenamiento

Parámetro | Ejemplo | Descripción
-- | -- | --
ordering=nombre | ?ordering=nombre | Ordena alfabéticamente por nombre.
ordering=-fecha_inicio | ?ordering=-fecha_inicio | Ordena por fecha de inicio descendente.
ordering=dificultad | ?ordering=dificultad | Ordena por nivel de dificultad ascendente.
ordering=tipo_frecuencia | ?ordering=tipo_frecuencia | Ordena por frecuencia (alfabéticamente).

*Listar los hábitos activos de un usuario, ordenados por fecha:*
```
GET http://localhost:8000/api/habitos/?usuario=68e7259351dcc0080349c7ad&activo=true&ordering=-fecha_inicio
```

*Buscar hábitos públicos de dificultad media:*
```
GET http://localhost:8000/api/habitos/?publico=true&dificultad=media
```

*Filtrar por categoría y ordenar alfabéticamente:*
```
GET http://localhost:8000/api/habitos/?categoria=68e732f915dc2b12c9d47b91&ordering=nombre
```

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
### PATCH
#### Ejemplo del endpoint
```
PATCH http://localhost:8000/api/habitos/68e6fba3ee633b7ba257d519/
```
#### Ejemplo de body valido
```
{
  "nombre": "Leer",
  "descripcion": "Leer 50 páginas diarias",
  "frecuencia": "diaria"
}
```
### POST
#### Ejemplo del endpoint
```
POST http://localhost:8000/api/habitos/652fbef2c8d4a1b7b83456a1/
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
