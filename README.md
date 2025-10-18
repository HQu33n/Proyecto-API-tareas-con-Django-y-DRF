# API RESTful de Tareas – Django + DRF

## Recursos y URIs

| Recurso        | URI                       | Acción   |
|----------------|---------------------------|----------|
| Tareas         | `/api/v1/tareas/`         | Listar, Crear          |
| Tarea por ID   | `/api/v1/tareas/{id}/`    | Ver, Modificar, Eliminar|

---

## Verbos y Códigos HTTP

| Método  | Endpoint                      | Acción             | Código esperado         |
|---------|-------------------------------|--------------------|------------------------|
| GET     | `/api/v1/tareas/`             | Listar tareas      | 200 OK                 |
| POST    | `/api/v1/tareas/`             | Crear nueva tarea  | 201 Created / 400      |
| GET     | `/api/v1/tareas/{id}/`        | Ver detalle        | 200 OK / 404           |
| PATCH   | `/api/v1/tareas/{id}/`        | Modificar tarea    | 200 OK / 400 / 404     |
| DELETE  | `/api/v1/tareas/{id}/`        | Eliminar tarea     | 204 No Content / 404   |

- **GET**: Obtiene recursos, 200 OK.
- **POST**: Crea recurso, 201 Created si exitoso, 400 Bad Request si falta información.
- **PATCH**: Modifica parcial, 200 OK si exitoso, 400 error de validación, 404 si no existe.
- **DELETE**: Elimina, 204 No Content si exitoso, 404 si no existe.

---
## Reglas REST utilizadas en la API

- **Stateless:**  
  Todas las peticiones hechas a la API son independientes, es decir, no se almacena información de sesión entre ellas. Esto facilita la escalabilidad y simplifica el manejo de usuarios para esta práctica, pues cada solicitud tiene que contener toda la información necesaria para funcionar.

- **JSON:**  
  El formato utilizado para enviar y recibir información es JSON. Todas las respuestas tienen el encabezado `Content-Type: application/json` para asegurar la interoperabilidad con distintos clientes.

- **Versionado:**  
  Las rutas de la API incluyen el prefijo `/api/v1/` (por ejemplo, `/api/v1/tareas/`), lo que permite mantener la compatibilidad hacia futuro si se agregan nuevas versiones o cambios importantes en la estructura de la API.

- **Idempotencia:**  
  El verbo GET nunca modifica datos, sólo los consulta, por lo que el resultado será siempre el mismo y no cambia el estado del sistema. El verbo PATCH aplicado varias veces con el mismo body deja el recurso en el mismo estado, es decir, no tiene efectos secundarios adicionales por repetir la acción.

---

[Cliente (curl/Postman/SPA)]
     Solicita información y envía datos desde frontend o herramientas externas.
        |
    HTTP/JSON
        |
[ API /api/v1/ (DRF ViewSets/URLs) ]
     Recibe, enruta y responde las peticiones HTTP usando Django REST Framework.
        |
[ Lógica/Serializers (validación) ]
     Valida y transforma los datos entre la base de datos y el formato JSON.
        |
[ Modelo Django (ORM) ]
     Gestiona la estructura de datos y el mapeo entre objetos Python y tablas de la base de datos.
        |
[ DB SQLite (local) ]
     Almacena de forma persistente todas las tareas gestionadas por la API.

---

**Nota:** Todos los ejemplos usan JSON y cumplen reglas REST (stateless, versionado `/api/v1/`, validación de campos, etc).

