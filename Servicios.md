# 📚 API - EduPAES

Esta API permite crear, consultar y administrar preguntas para un **Banco de Preguntas** educativo.

## 🌐 URL base

http://localhost:3001/api


## 📄 Preguntas

### 🔵 Obtener todas las preguntas

- **GET** `/pregunta`

**Respuesta:**
```json
[
  {
    "id": 1,
    "asignatura": "Matemáticas",
    "tematica": "Álgebra",
    "habilidad": "Resolución de problemas",
    "pregunta": "Resuelve la ecuación: 2x + 5 = 15",
    "opciones": ["5", "10", "7.5", "20"],
    "correcta": 0,
    "puntos": 2,
    "etiquetas": ["ecuaciones", "lineales"],
    "createdAt": "2025-06-12T21:45:59.348Z",
    "updatedAt": "2025-06-12T21:45:59.348Z"
  },
  ...
]
```

### 🟢 Crear una pregunta

- **POST** `/pregunta`

**Body (JSON):**
```json
{
  "asignatura": "Ciencias",
  "tematica": "Física",
  "habilidad": "Interpretación",
  "etiquetas": ["movimiento", "velocidad"],
  "pregunta": "¿Cuál es la velocidad si recorre 100m en 10s?",
  "opciones": ["5 m/s", "10 m/s", "100 m/s", "0.1 m/s"],
  "correcta": 1,
  "puntos": 3
}
```

### 🔴 Eliminar una pregunta

- **DELETE** `/pregunta/:id` (en proceso)
