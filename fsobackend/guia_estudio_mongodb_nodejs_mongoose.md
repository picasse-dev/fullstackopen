# Guía de estudio: MongoDB + Node.js + Mongoose

> Guía práctica de referencia para trabajar con MongoDB desde Node.js usando **Mongoose**. Incluye CRUD, consultas, actualizaciones, operadores, Express y ejemplos.
>
> **Importante:** Mongoose es una librería ODM para Node.js. Algunos métodos de esta guía pertenecen a Mongoose y otros son operadores del propio MongoDB.

---

## 1. Conceptos fundamentales

### Base de datos, colección y documento

La estructura de MongoDB se organiza así:

```text
Base de datos
└── Colección (similar a una tabla)
    ├── Documento (similar a una fila)
    └── Documento
```

Ejemplo de documento:

```json
{
  "_id": "ObjectId(...)",
  "content": "Learn MongoDB",
  "important": true,
  "tags": ["node", "backend"]
}
```

- **Database:** contiene colecciones.
- **Collection:** agrupa documentos.
- **Document:** registro con estructura BSON, similar a un objeto JSON.
- **Field:** propiedad de un documento.
- **`_id`:** identificador único del documento. MongoDB lo crea automáticamente si no se proporciona.

### ¿Qué significa `{ _id: id }`?

```javascript
const id = request.params.id

Note.findOne({ _id: id })
```

Es un objeto de JavaScript:

- `_id` es el nombre del campo de MongoDB.
- `id` es el valor de la variable de JavaScript.

Equivale conceptualmente a:

```javascript
Note.findOne({
  _id: '6b08a6ad3808cab610b3d903'
})
```

En Mongoose, estas dos consultas son equivalentes para buscar por ID:

```javascript
Note.findById(id)
Note.findOne({ _id: id })
```

`id` no es lo mismo que `_id`: normalmente `_id` es el campo real del documento. Mongoose también puede ofrecer una propiedad virtual `id` como representación en texto del `_id`.

---

## 2. Instalar y conectar Mongoose

Instalación:

```bash
npm install mongoose
```

Conexión básica:

```javascript
const mongoose = require('mongoose')

mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('MongoDB connected'))
  .catch(error => console.error('MongoDB connection error:', error))
```

Es recomendable guardar la URI en un archivo `.env` y no subir credenciales al repositorio:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/notes
PORT=3001
```

Cargar variables de entorno al principio del archivo:

```javascript
require('dotenv').config()
```

### Crear un Schema y un Model

```javascript
const mongoose = require('mongoose')

const noteSchema = new mongoose.Schema({
  content: {
    type: String,
    required: true,
    minlength: 5
  },
  important: {
    type: Boolean,
    default: false
  },
  tags: {
    type: [String],
    default: []
  }
})

const Note = mongoose.model('Note', noteSchema)

module.exports = Note
```

- **Schema:** define la estructura, tipos y validaciones.
- **Model:** permite consultar y modificar la colección.
- `mongoose.model('Note', noteSchema)` normalmente utiliza la colección `notes` (pluralización de Mongoose).

---

## 3. CRUD: crear, leer, actualizar y eliminar

CRUD significa:

| Operación | HTTP habitual | Objetivo |
|---|---|---|
| Create | POST | Crear documentos |
| Read | GET | Consultar documentos |
| Update | PUT / PATCH | Reemplazar o modificar documentos |
| Delete | DELETE | Eliminar documentos |

### 3.1 CREATE — Crear documentos

#### `new Model()` + `save()`

Crea una instancia de Mongoose y después la guarda:

```javascript
const note = new Note({
  content: 'Learn MongoDB',
  important: true
})

const savedNote = await note.save()
```

`save()` también sirve para guardar cambios realizados sobre una instancia recuperada:

```javascript
const note = await Note.findById(id)

if (note) {
  note.important = true
  await note.save()
}
```

#### `Model.create()`

Crea y guarda en una sola operación:

```javascript
const note = await Note.create({
  content: 'Learn Node.js',
  important: false
})
```

#### `Model.insertMany()`

Inserta varios documentos:

```javascript
const notes = await Note.insertMany([
  { content: 'Learn Express', important: true },
  { content: 'Learn MongoDB', important: false }
])
```

**Diferencias:**

- `new Note(data)`: crea una instancia en memoria; todavía no la guarda.
- `save()`: persiste una instancia.
- `create(data)`: crea y guarda.
- `insertMany(data)`: inserta varios documentos; tiene diferencias de validación y middleware respecto a `save()`.

### 3.2 READ — Consultar documentos

#### `find()`

Devuelve todos los documentos que coinciden con el filtro:

```javascript
const allNotes = await Note.find({})
const importantNotes = await Note.find({ important: true })
```

Si no se pasa filtro, devuelve todos:

```javascript
const notes = await Note.find()
```

#### `findOne()`

Devuelve el primer documento que coincide:

```javascript
const note = await Note.findOne({ content: 'Learn MongoDB' })
```

#### `findById()`

Busca por `_id`:

```javascript
const note = await Note.findById(id)
```

#### `exists()`

Comprueba si existe un documento que coincida. Devuelve un objeto con `_id` o `null`:

```javascript
const exists = await Note.exists({ important: true })
```

#### `countDocuments()`

Cuenta documentos que coinciden con un filtro:

```javascript
const total = await Note.countDocuments({})
const importantTotal = await Note.countDocuments({ important: true })
```

#### `estimatedDocumentCount()`

Estima el total de documentos de la colección, sin aplicar un filtro:

```javascript
const total = await Note.estimatedDocumentCount()
```

#### `distinct()`

Obtiene valores únicos de un campo:

```javascript
const uniqueContents = await Note.distinct('content')
```

#### Orden, límite y paginación

```javascript
// Ascendente
const notesAsc = await Note.find().sort({ content: 1 })

// Descendente
const notesDesc = await Note.find().sort({ content: -1 })

// Primeros 10
const firstTen = await Note.find().limit(10)

// Saltar 10 y traer los siguientes 10
const pageTwo = await Note.find().skip(10).limit(10)

// Ordenar y paginar
const notes = await Note.find()
  .sort({ _id: -1 })
  .skip(20)
  .limit(10)
```

`1` significa ascendente y `-1` descendente.

#### Seleccionar campos: `select()`

```javascript
// Incluir campos
const notes = await Note.find().select('content important')

// Excluir un campo
const notesWithoutId = await Note.find().select('-_id')
```

En general, no se mezclan inclusiones y exclusiones en una misma proyección, salvo la excepción de `_id`.

#### `lean()`

Devuelve objetos JavaScript simples en vez de documentos Mongoose completos:

```javascript
const notes = await Note.find().lean()
```

Puede ser más eficiente para lecturas cuando no necesitas métodos, getters, setters ni funcionalidades de documentos Mongoose.

---

## 4. UPDATE — Actualizar documentos

Hay dos enfoques principales:

1. Recuperar una instancia, modificarla y ejecutar `save()`.
2. Ejecutar una operación de actualización directamente sobre el Model.

### 4.1 Recuperar y guardar: `findById()` + `save()`

```javascript
const note = await Note.findById(id)

if (!note) {
  // No existe
  return
}

note.content = 'New content'
note.important = true

await note.save()
```

Ventaja: trabajas con una instancia Mongoose y se ejecutan las validaciones y middleware de `save()` correspondientes.

### 4.2 `updateOne()`

Actualiza el primer documento que coincide con el filtro:

```javascript
const result = await Note.updateOne(
  { _id: id },
  { $set: { important: true } },
  { runValidators: true }
)
```

Devuelve información de la operación, como `matchedCount` y `modifiedCount`, no necesariamente el documento actualizado.

### 4.3 `updateMany()`

Actualiza todos los documentos que coinciden:

```javascript
const result = await Note.updateMany(
  { important: false },
  { $set: { important: true } },
  { runValidators: true }
)
```

### 4.4 `findByIdAndUpdate()`

Busca por `_id` y actualiza:

```javascript
const updatedNote = await Note.findByIdAndUpdate(
  id,
  { $set: { important: true } },
  {
    returnDocument: 'after',
    runValidators: true
  }
)
```

### 4.5 `findOneAndUpdate()`

Busca usando cualquier filtro y actualiza el primer resultado:

```javascript
const updatedNote = await Note.findOneAndUpdate(
  { content: 'Learn MongoDB' },
  { $set: { important: true } },
  {
    returnDocument: 'after',
    runValidators: true
  }
)
```

### 4.6 `replaceOne()` y `findOneAndReplace()`

Reemplazan el contenido del documento (manteniendo el `_id` existente). Los campos que no estén en el reemplazo desaparecen.

```javascript
const result = await Note.replaceOne(
  { _id: id },
  {
    content: 'New content',
    important: true
  },
  { runValidators: true }
)
```

Si necesitas el documento resultante:

```javascript
const replacedNote = await Note.findOneAndReplace(
  { _id: id },
  {
    content: 'New content',
    important: true
  },
  {
    returnDocument: 'after',
    runValidators: true
  }
)
```

**No construyas el objeto de reemplazo con `new Note(data)`** si eso genera un `_id` nuevo. MongoDB no permite cambiar el `_id` de un documento existente. Utiliza un objeto JavaScript normal y deja que la operación conserve el identificador original.

### 4.7 Diferencia entre `updateOne()` y `findOneAndUpdate()`

| Método | Resultado habitual |
|---|---|
| `updateOne()` | Resultado de la operación (`matchedCount`, `modifiedCount`, etc.) |
| `findOneAndUpdate()` | Documento anterior o posterior, según la opción |
| `findByIdAndUpdate()` | Igual que el anterior, pero busca por `_id` |

Para recibir el documento posterior a la actualización, usa:

```javascript
{ returnDocument: 'after' }
```

En versiones modernas de Mongoose, es preferible a la opción antigua `new: true`, que está deprecada para estas operaciones.

---

## 5. PUT vs PATCH

### PUT: reemplazo completo

PUT representa el reemplazo del recurso. En Mongoose puedes usar `findOneAndReplace()`:

```javascript
app.put('/api/notes/:id', async (request, response, next) => {
  try {
    const body = request.body

    if (typeof body.content !== 'string' || body.content.length === 0) {
      return response.status(400).json({ error: 'content missing' })
    }

    const replacement = {
      content: body.content,
      important: body.important ?? false
    }

    const note = await Note.findOneAndReplace(
      { _id: request.params.id },
      replacement,
      {
        returnDocument: 'after',
        runValidators: true
      }
    )

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(200).json(note)
  } catch (error) {
    next(error)
  }
})
```

Si el documento tenía otros campos que no aparecen en `replacement`, esos campos se eliminan del documento reemplazado. El `_id` original se conserva.

### PATCH: actualización parcial

PATCH cambia solamente los campos enviados:

```javascript
app.patch('/api/notes/:id', async (request, response, next) => {
  try {
    const body = request.body
    const updates = {}

    if (body.content !== undefined) {
      if (typeof body.content !== 'string' || body.content.length === 0) {
        return response.status(400).json({ error: 'content must be a non-empty string' })
      }

      updates.content = body.content
    }

    if (body.important !== undefined) {
      if (typeof body.important !== 'boolean') {
        return response.status(400).json({ error: 'important must be a boolean' })
      }

      updates.important = body.important
    }

    if (Object.keys(updates).length === 0) {
      return response.status(400).json({ error: 'No valid fields to update' })
    }

    const note = await Note.findByIdAndUpdate(
      request.params.id,
      { $set: updates },
      {
        returnDocument: 'after',
        runValidators: true
      }
    )

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(200).json(note)
  } catch (error) {
    next(error)
  }
})
```

¿Por qué comprobar `!== undefined`?

Porque `false`, `0`, `''` y `null` son valores diferentes de `undefined`. En particular, si el cliente envía `important: false`, debe poder actualizar ese campo a `false`.

### PUT y PATCH lado a lado

Documento inicial:

```json
{
  "_id": "123",
  "content": "Learn MongoDB",
  "important": false,
  "category": "backend"
}
```

Petición PATCH:

```json
{
  "important": true
}
```

Resultado: conserva `content` y `category`; solo cambia `important`.

Petición PUT:

```json
{
  "content": "Learn Node.js",
  "important": true
}
```

Resultado: reemplaza el contenido del recurso; `category` desaparece si no forma parte del reemplazo.

---

## 6. DELETE — Eliminar documentos

### `deleteOne()`

Elimina el primer documento que coincide:

```javascript
const result = await Note.deleteOne({ _id: id })
```

### `deleteMany()`

Elimina todos los documentos que coinciden:

```javascript
const result = await Note.deleteMany({ important: false })
```

**Cuidado:** un filtro vacío `{}` en `deleteMany({})` elimina todos los documentos de la colección.

### `findByIdAndDelete()`

Busca por `_id`, elimina y devuelve el documento eliminado:

```javascript
const deletedNote = await Note.findByIdAndDelete(id)
```

### `findOneAndDelete()`

Busca con cualquier filtro, elimina y devuelve el documento eliminado:

```javascript
const deletedNote = await Note.findOneAndDelete({
  content: 'Learn MongoDB'
})
```

---

## 7. Operadores de actualización de MongoDB

Los operadores que empiezan por `$` indican a MongoDB qué operación realizar sobre los campos de un documento.

**Idea clave:**

```javascript
Note.findByIdAndUpdate(
  id,
  { $set: { important: true } }
)
```

- `id`: identifica el documento que quieres modificar.
- `$set`: indica qué operación realizar.
- `important`: campo que quieres modificar.
- `true`: nuevo valor.

### 7.1 Operadores de campos

| Operador | Función | Ejemplo |
|---|---|---|
| `$set` | Asigna o cambia el valor de un campo | `{ $set: { age: 25 } }` |
| `$unset` | Elimina un campo | `{ $unset: { age: 1 } }` |
| `$rename` | Cambia el nombre de un campo | `{ $rename: { name: 'fullName' } }` |
| `$inc` | Incrementa o decrementa un número | `{ $inc: { views: 1 } }` |
| `$mul` | Multiplica un número | `{ $mul: { price: 2 } }` |
| `$min` | Actualiza si el nuevo valor es menor | `{ $min: { lowScore: 10 } }` |
| `$max` | Actualiza si el nuevo valor es mayor | `{ $max: { highScore: 90 } }` |
| `$currentDate` | Asigna la fecha/hora actual | `{ $currentDate: { updatedAt: true } }` |
| `$setOnInsert` | Asigna campos solo al insertar en un upsert | `{ $setOnInsert: { createdAt: new Date() } }` |

Ejemplos:

```javascript
// Cambiar un campo
await Note.updateOne(
  { _id: id },
  { $set: { important: true } }
)

// Eliminar un campo
await Note.updateOne(
  { _id: id },
  { $unset: { category: '' } }
)

// Incrementar un contador
await Note.updateOne(
  { _id: id },
  { $inc: { views: 1 } }
)

// Decrementar
await Note.updateOne(
  { _id: id },
  { $inc: { views: -1 } }
)

// Actualizar fecha
await Note.updateOne(
  { _id: id },
  { $currentDate: { updatedAt: true } }
)
```

### 7.2 Operadores para arrays

Supongamos este documento:

```json
{
  "content": "Learn MongoDB",
  "tags": ["backend", "javascript"]
}
```

| Operador | Función |
|---|---|
| `$push` | Añade un elemento al array; permite duplicados |
| `$addToSet` | Añade un elemento solo si no existe |
| `$pull` | Elimina todos los elementos que coinciden |
| `$pop` | Elimina el primer o último elemento |
| `$pullAll` | Elimina todos los valores indicados |
| `$each` | Modificador para aplicar una operación a varios valores |
| `$position` | Modifica la posición de inserción con `$push` |
| `$slice` | Limita el tamaño del array con `$push` |

Ejemplos:

```javascript
// Añadir un elemento (puede duplicarse)
await Note.updateOne(
  { _id: id },
  { $push: { tags: 'mongodb' } }
)

// Añadir varios elementos
await Note.updateOne(
  { _id: id },
  { $push: { tags: { $each: ['node', 'express'] } } }
)

// Añadir solo si no existe
await Note.updateOne(
  { _id: id },
  { $addToSet: { tags: 'mongodb' } }
)

// Eliminar un valor
await Note.updateOne(
  { _id: id },
  { $pull: { tags: 'javascript' } }
)

// Eliminar el último elemento: 1
// Eliminar el primero: -1
await Note.updateOne(
  { _id: id },
  { $pop: { tags: 1 } }
)

// Eliminar varios valores concretos
await Note.updateOne(
  { _id: id },
  { $pullAll: { tags: ['node', 'express'] } }
)
```

Ejemplo de `$push` con opciones:

```javascript
await Note.updateOne(
  { _id: id },
  {
    $push: {
      tags: {
        $each: ['node', 'express'],
        $position: 0,
        $slice: 5
      }
    }
  }
)
```

Esto añade los elementos al principio y limita el array a cinco elementos.

### 7.3 Operadores de actualización con condiciones y arrays

| Operador | Función |
|---|---|
| `$` | Actualiza el primer elemento de un array que coincide con el filtro |
| `$[]` | Actualiza todos los elementos del array |
| `$[identifier]` | Actualiza elementos que cumplen un filtro `arrayFilters` |

Ejemplo conceptual de `$`:

```javascript
// Actualiza el primer elemento de items que coincide
await Order.updateOne(
  { _id: orderId, 'items.productId': productId },
  { $set: { 'items.$.quantity': 5 } }
)
```

Ejemplo de `$[]`:

```javascript
// Actualiza todos los elementos del array
await Order.updateOne(
  { _id: orderId },
  { $set: { 'items.$[].active': true } }
)
```

Ejemplo de `$[identifier]`:

```javascript
// Actualiza los elementos que cumplen el arrayFilter
await Order.updateOne(
  { _id: orderId },
  { $set: { 'items.$[item].active': false } },
  {
    arrayFilters: [{ 'item.quantity': { $lt: 1 } }]
  }
)
```

---

## 8. Operadores de consulta (filtros)

No hay que confundirlos con los operadores de actualización. Estos se usan para encontrar documentos.

### Comparación

| Operador | Significado | Ejemplo |
|---|---|---|
| `$eq` | Igual a | `{ age: { $eq: 20 } }` |
| `$ne` | Distinto de | `{ age: { $ne: 20 } }` |
| `$gt` | Mayor que | `{ age: { $gt: 18 } }` |
| `$gte` | Mayor o igual | `{ age: { $gte: 18 } }` |
| `$lt` | Menor que | `{ age: { $lt: 65 } }` |
| `$lte` | Menor o igual | `{ age: { $lte: 65 } }` |
| `$in` | Coincide con algún valor de una lista | `{ age: { $in: [18, 20] } }` |
| `$nin` | No coincide con los valores de una lista | `{ age: { $nin: [18, 20] } }` |

Ejemplos:

```javascript
await Note.find({ views: { $gt: 10 } })
await Note.find({ age: { $gte: 18, $lte: 30 } })
await Note.find({ status: { $in: ['draft', 'published'] } })
```

### Lógicos

| Operador | Significado |
|---|---|
| `$and` | Todas las condiciones deben cumplirse |
| `$or` | Al menos una condición debe cumplirse |
| `$not` | Niega una expresión |
| `$nor` | Ninguna de las condiciones debe cumplirse |

```javascript
// AND
await Note.find({
  $and: [
    { important: true },
    { views: { $gt: 10 } }
  ]
})

// OR
await Note.find({
  $or: [
    { important: true },
    { views: { $gt: 100 } }
  ]
})

// NOR
await Note.find({
  $nor: [
    { important: true },
    { views: { $gt: 100 } }
  ]
})
```

MongoDB combina condiciones diferentes del mismo objeto mediante AND implícito:

```javascript
await Note.find({
  important: true,
  views: { $gt: 10 }
})
```

### Elementos y tipos

| Operador | Significado |
|---|---|
| `$exists` | Comprueba si un campo existe |
| `$type` | Comprueba el tipo BSON |
| `$regex` | Busca usando expresión regular |
| `$size` | Busca arrays de un tamaño concreto |
| `$all` | Comprueba que un array contenga todos los valores |

```javascript
// El campo category existe
await Note.find({ category: { $exists: true } })

// Buscar contenido que empiece por "Learn"
await Note.find({ content: { $regex: '^Learn', $options: 'i' } })

// Array con exactamente 2 elementos
await Note.find({ tags: { $size: 2 } })

// Array que contiene ambos valores
await Note.find({ tags: { $all: ['node', 'backend'] } })
```

---

## 9. Otros métodos útiles de Mongoose

| Método | Uso |
|---|---|
| `populate()` | Recupera documentos referenciados |
| `aggregate()` | Ejecuta pipelines de agregación |
| `distinct()` | Obtiene valores únicos |
| `exists()` | Comprueba si existe un documento |
| `countDocuments()` | Cuenta documentos según un filtro |
| `estimatedDocumentCount()` | Estima el total de documentos |
| `lean()` | Devuelve objetos simples en consultas |
| `bulkWrite()` | Agrupa varias operaciones de escritura |
| `watch()` | Escucha cambios de la colección (Change Streams; requiere configuración compatible) |
| `startSession()` | Inicia una sesión para operaciones y transacciones |

### `populate()`

Permite obtener el documento referenciado en lugar de recibir solo su ID.

Schema:

```javascript
const commentSchema = new mongoose.Schema({
  text: String,
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }
})
```

Consulta:

```javascript
const comments = await Comment.find().populate('author')
```

### `aggregate()`

Permite transformar y agrupar documentos mediante etapas:

```javascript
const result = await Order.aggregate([
  { $match: { status: 'paid' } },
  {
    $group: {
      _id: '$customerId',
      totalSpent: { $sum: '$amount' }
    }
  },
  { $sort: { totalSpent: -1 } }
])
```

Etapas habituales:

- `$match`: filtra documentos.
- `$group`: agrupa documentos.
- `$sort`: ordena.
- `$project`: selecciona o calcula campos.
- `$limit`: limita resultados.
- `$skip`: omite resultados.
- `$unwind`: separa elementos de un array en documentos.
- `$lookup`: combina datos de otra colección (similar a un join).

### `bulkWrite()`

Agrupa distintas operaciones:

```javascript
await Note.bulkWrite([
  {
    updateOne: {
      filter: { _id: id1 },
      update: { $set: { important: true } }
    }
  },
  {
    deleteOne: {
      filter: { _id: id2 }
    }
  },
  {
    insertOne: {
      document: {
        content: 'New note',
        important: false
      }
    }
  }
])
```

---

## 10. Mongoose vs driver nativo de MongoDB

No todos los métodos existen con el mismo nombre en ambos.

| Operación | Mongoose Model | Driver nativo (Collection) |
|---|---|---|
| Insertar uno | `create()` / `save()` | `insertOne()` |
| Insertar varios | `insertMany()` | `insertMany()` |
| Buscar varios | `find()` | `find()` |
| Buscar uno | `findOne()` | `findOne()` |
| Buscar por ID | `findById()` | `findOne({ _id: new ObjectId(id) })` |
| Actualizar uno | `updateOne()` | `updateOne()` |
| Actualizar varios | `updateMany()` | `updateMany()` |
| Buscar y actualizar | `findOneAndUpdate()` | `findOneAndUpdate()` |
| Reemplazar | `replaceOne()` | `replaceOne()` |
| Eliminar uno | `deleteOne()` | `deleteOne()` |
| Eliminar varios | `deleteMany()` | `deleteMany()` |

`findById()`, `save()` y `populate()` son funcionalidades de Mongoose, no métodos equivalentes de una colección del driver nativo.

Con el driver nativo, `find()` devuelve un cursor. Por ejemplo:

```javascript
const notes = await db.collection('notes').find({ important: true }).toArray()
```

Con Mongoose:

```javascript
const notes = await Note.find({ important: true })
```

---

## 11. Códigos HTTP habituales en una API REST

| Código | Significado | Uso habitual |
|---|---|---|
| `200 OK` | Operación exitosa | GET, PUT, PATCH |
| `201 Created` | Recurso creado | POST |
| `204 No Content` | Operación exitosa sin cuerpo | DELETE |
| `400 Bad Request` | Petición o datos inválidos | Validación, ID mal formado |
| `404 Not Found` | Recurso inexistente | ID válido pero sin documento |
| `409 Conflict` | Conflicto con el estado del recurso | Duplicados u otras restricciones |
| `413 Payload Too Large` | Cuerpo demasiado grande | JSON demasiado grande |
| `500 Internal Server Error` | Error inesperado del servidor | Fallo no controlado |

### Diferencia entre 400 y 404 al buscar por ID

- Un ID con formato inválido puede producir un `CastError`: normalmente se responde `400`.
- Un ID válido que no corresponde a ningún documento: `404`.

---

## 12. Express: ejemplo de estructura CRUD

Ejemplo con `async/await` y manejo de errores:

```javascript
const express = require('express')
const Note = require('./models/note')

const app = express()

app.use(express.json())

// GET all
app.get('/api/notes', async (request, response, next) => {
  try {
    const notes = await Note.find({})
    response.status(200).json(notes)
  } catch (error) {
    next(error)
  }
})

// GET by ID
app.get('/api/notes/:id', async (request, response, next) => {
  try {
    const note = await Note.findById(request.params.id)

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(200).json(note)
  } catch (error) {
    next(error)
  }
})

// POST
app.post('/api/notes', async (request, response, next) => {
  try {
    const body = request.body

    if (typeof body.content !== 'string' || body.content.length === 0) {
      return response.status(400).json({ error: 'content missing' })
    }

    const note = new Note({
      content: body.content,
      important: body.important ?? false
    })

    const savedNote = await note.save()
    response.status(201).json(savedNote)
  } catch (error) {
    next(error)
  }
})

// PUT: reemplazo completo
app.put('/api/notes/:id', async (request, response, next) => {
  try {
    const body = request.body

    if (typeof body.content !== 'string' || body.content.length === 0) {
      return response.status(400).json({ error: 'content missing' })
    }

    const replacement = {
      content: body.content,
      important: body.important ?? false
    }

    const note = await Note.findOneAndReplace(
      { _id: request.params.id },
      replacement,
      { returnDocument: 'after', runValidators: true }
    )

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(200).json(note)
  } catch (error) {
    next(error)
  }
})

// PATCH: actualización parcial
app.patch('/api/notes/:id', async (request, response, next) => {
  try {
    const body = request.body
    const updates = {}

    if (body.content !== undefined) updates.content = body.content
    if (body.important !== undefined) updates.important = body.important

    if (Object.keys(updates).length === 0) {
      return response.status(400).json({ error: 'No fields to update' })
    }

    const note = await Note.findByIdAndUpdate(
      request.params.id,
      { $set: updates },
      { returnDocument: 'after', runValidators: true }
    )

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(200).json(note)
  } catch (error) {
    next(error)
  }
})

// DELETE
app.delete('/api/notes/:id', async (request, response, next) => {
  try {
    const note = await Note.findByIdAndDelete(request.params.id)

    if (!note) {
      return response.status(404).json({ error: 'Note not found' })
    }

    response.status(204).end()
  } catch (error) {
    next(error)
  }
})

// Endpoint desconocido
app.use((request, response) => {
  response.status(404).json({ error: 'Unknown endpoint' })
})

// Middleware de errores: debe tener cuatro parámetros
app.use((error, request, response, next) => {
  console.error(error.message)

  if (error.name === 'CastError') {
    return response.status(400).json({ error: 'Malformed id' })
  }

  if (error.name === 'ValidationError') {
    return response.status(400).json({ error: error.message })
  }

  if (error.type === 'entity.parse.failed') {
    return response.status(400).json({ error: 'Malformed JSON' })
  }

  if (error.type === 'entity.too.large') {
    return response.status(413).json({ error: 'Payload too large' })
  }

  response.status(500).json({ error: 'Internal server error' })
})
```

> Nota: este ejemplo es una base de estudio. En producción también conviene validar estrictamente los campos permitidos, los tipos, los valores y las reglas de autorización.

---

## 13. Errores y conceptos que debes recordar

### `_id` es inmutable

No intentes reemplazar un documento con un `_id` nuevo:

```javascript
// Evitar para reemplazar un documento existente:
const replacement = new Note({
  content: 'New content'
})
```

`new Note()` genera un `_id` nuevo. Para `findOneAndReplace()`, utiliza un objeto normal:

```javascript
const replacement = {
  content: 'New content',
  important: false
}
```

MongoDB conserva el `_id` del documento reemplazado.

### `runValidators: true`

En operaciones de actualización, las validaciones del Schema no se ejecutan automáticamente de la misma manera que con `save()`. Puedes solicitar validadores de actualización:

```javascript
{
  runValidators: true
}
```

Ten presente que los validadores de actualización tienen diferencias respecto a la validación de un documento completo con `save()`. En particular, suelen ejecutarse sobre los campos actualizados y no reproducen todos los comportamientos de `save()`.

### `returnDocument: 'after'`

En operaciones como `findOneAndUpdate()` y `findOneAndReplace()`:

```javascript
{
  returnDocument: 'after'
}
```

Solicita el documento posterior a la operación. Es la opción moderna recomendada frente a `new: true` en estas consultas.

### `||` vs `??`

```javascript
const important = body.important || false
```

`||` usa el valor de la derecha cuando el de la izquierda es falsy.

```javascript
const important = body.important ?? false
```

`??` usa el valor de la derecha solo cuando el de la izquierda es `null` o `undefined`.

Para booleanos opcionales suele ser mejor `??`, porque conserva explícitamente `false`.

### No confundir filtro con actualización

En:

```javascript
Note.findByIdAndUpdate(
  id,
  { $set: { important: true } }
)
```

El primer argumento identifica qué documento buscar. El segundo describe qué modificar.

En:

```javascript
Note.updateOne(
  { important: false },
  { $set: { important: true } }
)
```

- Primer objeto: filtro.
- Segundo objeto: actualización.

---

## 14. Chuleta rápida

### Métodos CRUD

| Quiero... | Método |
|---|---|
| Crear y guardar una instancia | `new Model(data)` + `save()` |
| Crear directamente | `Model.create(data)` |
| Insertar muchos | `Model.insertMany(data)` |
| Buscar todos | `Model.find(filter)` |
| Buscar uno | `Model.findOne(filter)` |
| Buscar por ID | `Model.findById(id)` |
| Actualizar uno | `Model.updateOne(filter, update)` |
| Actualizar varios | `Model.updateMany(filter, update)` |
| Buscar y actualizar por ID | `Model.findByIdAndUpdate(id, update, options)` |
| Buscar y actualizar por filtro | `Model.findOneAndUpdate(filter, update, options)` |
| Reemplazar | `Model.findOneAndReplace(filter, replacement, options)` |
| Eliminar uno | `Model.deleteOne(filter)` |
| Eliminar varios | `Model.deleteMany(filter)` |
| Buscar y eliminar por ID | `Model.findByIdAndDelete(id)` |
| Buscar y eliminar por filtro | `Model.findOneAndDelete(filter)` |

### Operadores de actualización más importantes

| Quiero... | Operador |
|---|---|
| Asignar un valor | `$set` |
| Eliminar un campo | `$unset` |
| Incrementar/decrementar | `$inc` |
| Multiplicar | `$mul` |
| Añadir a un array (permite duplicados) | `$push` |
| Añadir a un array sin duplicados | `$addToSet` |
| Eliminar de un array por valor | `$pull` |
| Eliminar primero/último del array | `$pop` |
| Actualizar fecha actual | `$currentDate` |
| Renombrar campo | `$rename` |

### Operadores de consulta más importantes

| Quiero... | Operador |
|---|---|
| Igual | `$eq` |
| Diferente | `$ne` |
| Mayor / mayor o igual | `$gt` / `$gte` |
| Menor / menor o igual | `$lt` / `$lte` |
| Dentro de una lista | `$in` |
| Fuera de una lista | `$nin` |
| AND / OR | `$and` / `$or` |
| Comprobar existencia | `$exists` |
| Expresión regular | `$regex` |
| Comprobar elementos de array | `$all` |

---

## 15. Ejercicios para practicar

Usa una colección `notes` con documentos que tengan `content`, `important` y `tags`.

1. Inserta tres notas con `create()` o `insertMany()`.
2. Busca todas las notas con `find()`.
3. Busca una nota por `_id` con `findById()`.
4. Busca las notas importantes con `find({ important: true })`.
5. Busca notas cuyo contenido coincida con una expresión regular usando `$regex`.
6. Cambia `important` a `true` con `$set`.
7. Incrementa un campo `views` con `$inc`.
8. Añade una etiqueta con `$push`.
9. Añade una etiqueta sin duplicarla con `$addToSet`.
10. Elimina una etiqueta con `$pull`.
11. Actualiza varias notas con `updateMany()`.
12. Implementa un PUT que reemplace un documento.
13. Implementa un PATCH que cambie solo los campos enviados.
14. Implementa un DELETE que responda `404` cuando el documento no exista.

---

## 16. Preguntas de autoevaluación

1. ¿Cuál es la diferencia entre `find()` y `findOne()`?
2. ¿Qué diferencia hay entre `findById(id)` y `findOne({ _id: id })`?
3. ¿Qué hace `$set` y por qué es útil en PATCH?
4. ¿Cuál es la diferencia entre `$push` y `$addToSet`?
5. ¿Qué diferencia hay entre `updateOne()` y `findOneAndUpdate()`?
6. ¿Qué diferencia hay entre PUT y PATCH?
7. ¿Por qué `_id` no debe cambiar al reemplazar un documento?
8. ¿Qué hace `runValidators: true`?
9. ¿Qué devuelve `findByIdAndUpdate()` si no se configura `returnDocument: 'after'`?
10. ¿Para qué sirven `populate()` y `aggregate()`?

### Respuestas breves

1. `find()` devuelve los documentos que coinciden; `findOne()` devuelve uno.
2. Ambos buscan por `_id`; `findById()` es el atajo de Mongoose.
3. `$set` asigna valores a campos sin reemplazar todo el documento.
4. `$push` permite duplicados; `$addToSet` evita añadir un valor que ya existe.
5. `updateOne()` devuelve el resultado de la operación; `findOneAndUpdate()` puede devolver el documento.
6. PUT reemplaza el recurso; PATCH modifica parcialmente.
7. MongoDB trata `_id` como un campo inmutable.
8. Pide a Mongoose ejecutar validadores en la operación de actualización.
9. Normalmente devuelve el documento anterior.
10. `populate()` resuelve referencias; `aggregate()` transforma y agrupa documentos.

---

## Referencias oficiales

- [MongoDB — Update Operators](https://www.mongodb.com/docs/manual/reference/operator/update/)
- [MongoDB — Query and Projection Operators](https://www.mongodb.com/docs/manual/reference/operator/query/)
- [MongoDB — CRUD Operations](https://www.mongodb.com/docs/manual/crud/)
- [Mongoose — Model API](https://mongoosejs.com/docs/api/model.html)
- [Mongoose — Documents](https://mongoosejs.com/docs/documents.html)
- [Mongoose — Queries](https://mongoosejs.com/docs/queries.html)
- [Mongoose — Validation](https://mongoosejs.com/docs/validation.html)
- [Mongoose — Populate](https://mongoosejs.com/docs/populate.html)
- [Mongoose — Aggregate](https://mongoosejs.com/docs/api/aggregate.html)
