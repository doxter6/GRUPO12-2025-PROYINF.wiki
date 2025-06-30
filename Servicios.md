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
    "id": 2,
    "asignatura": "Matemáticas",
    "tematica": "Raíces",
    "habilidad": "Cálculo",
    "pregunta": "¿Cuál es la raíz cuadrada de 16?",
    "opciones": [
      "2",
      "4",
      "8",
      "16"
    ],
    "correcta": 1,
    "puntos": 2,
    "etiquetas": [
      "matemáticas",
      "números"
    ],
    "createdAt": "2025-06-30T13:28:20.821Z",
    "updatedAt": "2025-06-30T13:28:20.821Z"
  },
  ...
]
```
*Status: 500 - Falla en la conexión* 
```json
{ error: error.message }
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

*Status: 201 - Pregunta creada*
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
*Status: 400 - Formato Incorrecto/Falta de Atributos*
```json
{ error: error.message }
```

### 🔴 Eliminar una pregunta

- **DELETE** `/pregunta/:id`

*Status: 200 - Pregunta Eliminada*
```json
{ message: `Pregunta con ID ${id} eliminada correctamente.` }
```

*Status: 500 - Fallo de Conexión*
```json
{ error: 'Error interno del servidor' }
```

### 🔴 Editar una pregunta

- **PUT** `/pregunta/:id`

*Status: 404 - Pregunta no encontrada*
```json
{ error: 'Pregunta no encontrada' }
```

*Status: 200 - Pregunta editada*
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

*Status: 400 - Formato Incorrecto/Falta de Atributos*
````json
{ error: 'Datos inválidos o incompletos' }
```

## 📄 Ensayos

### 🔵 Obtener todos los ensayos

- **GET** `/ensayo`

**Respuesta:**
```json
[
  {
    "id": 15,
    "titulo": "ensayo 1",
    "descripcion": "mate 1 facil",
    "preguntas": [
      {
        "id": 2,
        "asignatura": "Matemáticas",
        "tematica": "Raíces",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuál es la raíz cuadrada de 16?",
        "opciones": [
          "2",
          "4",
          "8",
          "16"
        ],
        "correcta": 1,
        "puntos": 2,
        "etiquetas": [
          "matemáticas",
          "números"
        ],
        "createdAt": "2025-06-30T13:28:20.821Z",
        "updatedAt": "2025-06-30T13:28:20.821Z"
      },
      {
        "id": 3,
        "asignatura": "Matemáticas",
        "tematica": "Suma",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuánto es 5 + 3?",
        "opciones": [
          "6",
          "7",
          "8",
          "9"
        ],
        "correcta": 2,
        "puntos": 1,
        "etiquetas": [
          "aritmética",
          "suma"
        ],
        "createdAt": "2025-06-30T13:35:02.622Z",
        "updatedAt": "2025-06-30T13:35:02.622Z"
      }
    ],
    "createdAt": "2025-06-30T22:36:58.009Z",
    "updatedAt": "2025-06-30T22:36:58.009Z"
  },
  ...
]
```

*Status: 500 - Fallo de Conexión*
```json
{ error: error.message }
```

### 🟢 Crear un ensayo

- **POST** `/ensayo`

**Body (JSON):**
```json
{
    "id": 15,
    "titulo": "ensayo 1",
    "descripcion": "mate 1 facil",
    "preguntas": [
      {
        "id": 2,
        "asignatura": "Matemáticas",
        "tematica": "Raíces",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuál es la raíz cuadrada de 16?",
        "opciones": [
          "2",
          "4",
          "8",
          "16"
        ],
        "correcta": 1,
        "puntos": 2,
        "etiquetas": [
          "matemáticas",
          "números"
        ],
        "createdAt": "2025-06-30T13:28:20.821Z",
        "updatedAt": "2025-06-30T13:28:20.821Z"
      },
      {
        "id": 3,
        "asignatura": "Matemáticas",
        "tematica": "Suma",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuánto es 5 + 3?",
        "opciones": [
          "6",
          "7",
          "8",
          "9"
        ],
        "correcta": 2,
        "puntos": 1,
        "etiquetas": [
          "aritmética",
          "suma"
        ],
        "createdAt": "2025-06-30T13:35:02.622Z",
        "updatedAt": "2025-06-30T13:35:02.622Z"
      },
     ...
    ],
    "createdAt": "2025-06-30T22:36:58.009Z",
    "updatedAt": "2025-06-30T22:36:58.009Z"
  }
```

*Status: 201 - Ensayo creado*
```json
{
    "id": 15,
    "titulo": "ensayo 1",
    "descripcion": "mate 1 facil",
    "preguntas": [
      {
        "id": 2,
        "asignatura": "Matemáticas",
        "tematica": "Raíces",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuál es la raíz cuadrada de 16?",
        "opciones": [
          "2",
          "4",
          "8",
          "16"
        ],
        "correcta": 1,
        "puntos": 2,
        "etiquetas": [
          "matemáticas",
          "números"
        ],
        "createdAt": "2025-06-30T13:28:20.821Z",
        "updatedAt": "2025-06-30T13:28:20.821Z"
      },
      {
        "id": 3,
        "asignatura": "Matemáticas",
        "tematica": "Suma",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuánto es 5 + 3?",
        "opciones": [
          "6",
          "7",
          "8",
          "9"
        ],
        "correcta": 2,
        "puntos": 1,
        "etiquetas": [
          "aritmética",
          "suma"
        ],
        "createdAt": "2025-06-30T13:35:02.622Z",
        "updatedAt": "2025-06-30T13:35:02.622Z"
      },
     ...
    ],
    "createdAt": "2025-06-30T22:36:58.009Z",
    "updatedAt": "2025-06-30T22:36:58.009Z"
  }
```
*Status: 400 - Formato Incorrecto/Falta de Atributos*
```json
{ error: error.message }
```

### 🔴 Eliminar un Ensayo

- **DELETE** `/ensayo/:id`

*Status: 200 - Ensayo Eliminado*
```json
{ message: `Ensayo ${req.params.id} eliminado` }
```

*Status: 500 - Fallo de Conexión*
```json
{ error: err.message }
```

### 🔴 Editar un Ensayo

- **PUT** `/ensayo/:id`

*Status: 404 - Ensayo no encontrado*
```json
{ error: 'Ensayo no encontrado' }
```

*Status: 200 - Ensayo editado*
```json
{
    "id": 16,
    "titulo": "a",
    "descripcion": "a",
    "preguntas": [
      {
        "id": 6,
        "asignatura": "Matemáticas",
        "tematica": "Radicación",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuál es la raíz cuadrada de 49?",
        "opciones": [
          "5",
          "6",
          "7",
          "8"
        ],
        "correcta": 2,
        "puntos": 1,
        "etiquetas": [
          "raíces",
          "radicación"
        ],
        "createdAt": "2025-06-30T13:35:29.682Z",
        "updatedAt": "2025-06-30T13:35:29.682Z"
      },
      {
        "id": 7,
        "asignatura": "Matemáticas",
        "tematica": "Multiplicación",
        "habilidad": "Cálculo",
        "pregunta": "¿Cuánto es 3 × 7?",
        "opciones": [
          "21",
          "24",
          "18",
          "27"
        ],
        "correcta": 0,
        "puntos": 1,
        "etiquetas": [
          "aritmética",
          "multiplicación"
        ],
        "createdAt": "2025-06-30T13:35:37.462Z",
        "updatedAt": "2025-06-30T13:35:37.462Z"
      }
    ],
    "createdAt": "2025-07-01T00:55:04.933Z",
    "updatedAt": "2025-07-01T00:55:04.933Z"
}
```

*Status: 400 - Formato Incorrecto/Falta de Atributos*
````json
{ error: error.message }
```

*Status 500 - Error de conexión*
```json
{ error: err.message }
```