🐾 AnimalFoodAPI — Resumen del Repositorio (sin código)

Un proyecto para gestionar animales, tipos de comida y registros de alimentación usando MongoDB.

📁 1. Estructura del Repositorio
animal-food-api/
│
├── models/              → Modelos (schemas) de la base de datos
├── routes/              → Rutas de la API
├── controllers/         → Lógica de negocio
├── config/              → Configuración (como conexión a MongoDB)
└── README.md            → Documentación del proyecto

🧬 2. Modelos de Datos (Schemas en MongoDB — solo descripción)
Colección: animals

Representa los animales registrados.

name: Nombre del animal

species: Especie (ej. perro, gato, león)

age: Edad

isCarnivore: Si es carnívoro (true/false)

createdAt: Fecha de registro

Colección: food

Representa los alimentos disponibles.

name: Nombre del alimento

type: Tipo (carne, vegetal, fruta, grano, mixto)

calories: Calorías por porción

suitableForCarnivores: Si es apto para animales carnívoros

createdAt: Fecha de creación

Colección: feedingRecords

Registra cada vez que un animal es alimentado con un alimento.

animalId: Referencia al animal

foodId: Referencia al alimento

quantityGrams: Cantidad de comida dada (en gramos)

fedAt: Fecha y hora del evento

🔗 3. Relaciones Entre Colecciones

Un animal puede tener muchos registros de alimentación.

Un alimento puede aparecer en muchos registros de alimentación.

Los registros contienen referencias a animals y food.

📘 4. Descripción del Proyecto (README resumido)

AnimalFoodAPI es una API para administrar animales, alimentos y sus registros de alimentación.
Permite:

Registrar animales

Registrar alimentos

Registrar cuándo y cuánto comió cada animal

Consultar historial de alimentación

Tecnologías sugeridas:

Node.js

Express

MongoDB
