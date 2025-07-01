# 📚 API - EduPAES (Puerto 3002)

Esta API permite gestionar usuarios, autenticación y recursos educativos para la plataforma EduPAES.

## 🌐 URL base

http://localhost:3002/api

---

## 👥 Usuarios

### 🔵 Registrar nuevo usuario
- **POST** `/usuario/register`

**Body (JSON):**
```json
{
  "nombre_usuario": "profesor1",
  "contrasena": "clave123",
  "escuela": "Colegio Ejemplo",
  "profesor": true
}
```

**Respuestas:**
- `201 Created` (Registro exitoso):
```json
{
  "id": 5,
  "nombre_usuario": "profesor1",
  "escuela": "Colegio Ejemplo",
  "profesor": true
}
```

- `409 Conflict` (Usuario ya existe):
```json
{
  "error": "El nombre de usuario ya existe"
}
```

---

### 🔵 Iniciar sesión
- **POST** `/usuario/login`

**Body (JSON):**
```json
{
  "nombre_usuario": "profesor1",
  "contrasena": "clave123"
}
```

**Respuestas:**
- `200 OK` (Login exitoso):
```json
{
  "id": 5,
  "nombre_usuario": "profesor1",
  "profesor": true
}
```

- `401 Unauthorized` (Credenciales inválidas):
```json
{
  "error": "Credenciales inválidas"
}
```

---

### 🔵 Obtener usuario por ID
- **GET** `/usuario/:id`

**Respuestas:**
- `200 OK`:
```json
{
  "id": 5,
  "nombre_usuario": "profesor1",
  "escuela": "Colegio Ejemplo",
  "profesor": true,
  "createdAt": "2025-07-01T12:00:00.000Z"
}
```

- `404 Not Found`:
```json
{
  "error": "Usuario no encontrado"
}
```

---

## ❓ Preguntas

### 🔵 Obtener todas las preguntas
- **GET** `/pregunta`

**Respuesta exitosa (200 OK):**
```json
[
  {
    "id": 1,
    "asignatura": "Matemáticas",
    "pregunta": "¿Cuánto es 2+2?",
    "opciones": ["3", "4", "5", "6"],
    "correcta": 1,
    "puntos": 1,
    "creadorId": 5
  }
]
```

### 🟢 Crear pregunta (solo profesores)
- **POST** `/pregunta`

**Headers:**
```
Authorization: Bearer [token]
```

**Body (JSON):**
```json
{
  "asignatura": "Ciencias",
  "pregunta": "¿Cuál es el símbolo del oxígeno?",
  "opciones": ["Ox", "O", "Oi", "On"],
  "correcta": 1,
  "puntos": 2
}
```

**Respuestas:**
- `201 Created`:
```json
{
  "id": 2,
  "asignatura": "Ciencias",
  "pregunta": "¿Cuál es el símbolo del oxígeno?",
  "correcta": 1,
  "creadorId": 5
}
```

- `403 Forbidden` (si no es profesor):
```json
{
  "error": "Acceso no autorizado"
}
```

---

## 📝 Ensayos

### 🔵 Obtener ensayos
- **GET** `/ensayo`

**Respuesta (200 OK):**
```json
[
  {
    "id": 1,
    "titulo": "Matemáticas Básicas",
    "preguntas": [
      {
        "id": 1,
        "pregunta": "¿Cuánto es 2+2?"
      }
    ]
  }
]
```

### 🟢 Crear ensayo (profesores)
- **POST** `/ensayo`

**Body (JSON):**
```json
{
  "titulo": "Ciencias Básicas",
  "preguntasIds": [1, 2, 3]
}
```

**Respuesta (201 Created):**
```json
{
  "id": 2,
  "titulo": "Ciencias Básicas",
  "preguntasCount": 3
}
```

---

## 🔐 Autenticación requerida

Para endpoints marcados con 🔒, incluir header:
```
Authorization: Bearer [token]
```

Donde `[token]` es el ID de usuario recibido al hacer login.

---

## 🚨 Códigos de error comunes

| Código | Descripción                     |
|--------|---------------------------------|
| 400    | Datos de entrada inválidos      |
| 401    | No autorizado (credenciales)    |
| 403    | Prohibido (permisos)            |
| 404    | Recurso no encontrado           |
| 500    | Error interno del servidor      |

---

