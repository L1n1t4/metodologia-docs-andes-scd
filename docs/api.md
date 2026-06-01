# Documentación de API

## Información general

- **URL base:** `[URL base de la API, ej: https://api.empresa.com/v1]`
- **Formato:** JSON
- **Autenticación:** [Tipo de autenticación, ej: Bearer Token / API Key]

## Autenticación

Para autenticarte incluye el token en el header de cada solicitud:

```http
Authorization: Bearer [tu-token]
```

Para obtener un token:

```http
POST /auth/login
Content-Type: application/json

{
  "usuario": "tu-usuario",
  "contrasena": "tu-contrasena"
}
```

**Respuesta exitosa:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expira_en": "24h"
}
```

## Endpoints

### [Módulo 1 — nombre del módulo]

#### Obtener lista de [recurso]

```http
GET /[recurso]
```

**Parámetros opcionales:**

| Parámetro | Tipo | Descripción |
|---|---|---|
| page | integer | Número de página (default: 1) |
| limit | integer | Resultados por página (default: 20) |

**Respuesta:**
```json
{
  "data": [...],
  "total": 100,
  "pagina": 1
}
```

#### Crear [recurso]

```http
POST /[recurso]
Content-Type: application/json
```

**Body:**
```json
{
  "campo1": "valor",
  "campo2": "valor"
}
```

**Respuesta exitosa (201):**
```json
{
  "id": "123",
  "campo1": "valor",
  "campo2": "valor",
  "creado_en": "2026-05-31T20:00:00Z"
}
```

## Códigos de respuesta

| Código | Significado |
|---|---|
| 200 | Éxito |
| 201 | Recurso creado exitosamente |
| 400 | Solicitud incorrecta |
| 401 | No autenticado |
| 403 | Sin permisos |
| 404 | Recurso no encontrado |
| 500 | Error interno del servidor |