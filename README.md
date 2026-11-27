# 📊 API REST - Control de Gastos y Ganancias

API desarrollada en **Node.js** con **Express** y **SQLite** para gestionar los movimientos financieros (ingresos y gastos) de un comercio, permitiendo realizar operaciones CRUD completas, filtrar por categoría y calcular automáticamente la ganancia neta en tiempo real.

---

## 🚀 Tecnologías Utilizadas

* **Node.js** (Entorno de ejecución con ES Modules)
* **Express.js** (Framework para el servidor y enrutamiento)
* **SQLite (`sqlite` y `sqlite3`)** (Base de datos relacional ligera con persistencia en disco)

---

## 📁 Estructura del Proyecto

El código está organizado bajo una arquitectura modular separando responsabilidades:

```text
Control-Financiero-main/
├── controllers/
│   └── transaccionesCtrl.js   # Lógica de negocio, cálculos de balance y consultas SQL
├── data/
│   ├── transacciones.js       # Conexión a SQLite y creación automática de tablas
│   └── finanzas.db            # Archivo físico de la base de datos (autogenerado)
├── routes/
│   └── transaccionesRoutes.js # Definición de los endpoints de la API
├── package.json               # Dependencias y configuración del proyecto
├── README.md                  # Documentación del proyecto
└── server.js                  # Punto de entrada que inicializa el servidor
```

---

## ⚙️ Instalación y Ejecución

1. **Clonar o descargar el proyecto** y abrir la carpeta en la terminal:
   ```bash
   cd Control-Financiero-main
   ```

2. **Instalar las dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar el servidor:**
   ```bash
   node server.js
   ```
   El servidor quedará corriendo en: `http://localhost:3000`

*(Nota: Al iniciar por primera vez, el sistema crea automáticamente el archivo `data/finanzas.db` con la tabla `transacciones` y dos registros de ejemplo).*

---

## 📌 Endpoints de la API

### 1. Obtener Balance General y Lista de Movimientos
Devuelve el resumen financiero (`totalIngresos`, `totalGastos`, `gananciaNeta`) junto con el listado de transacciones.

* **Método:** `GET`
* **URL:** `http://localhost:3000/`
* **Filtro opcional por categoría:** `http://localhost:3000/?categoria=Ventas`

**Ejemplo de respuesta (`200 OK`):**
```json
{
  "mensaje": "Control de Gastos y Ganancias (SQLite)",
  "Balance": {
    "totalIngresos": 50000,
    "totalGastos": 15000,
    "gananciaNeta": 35000
  },
  "transacciones": [
    {
      "id": 1,
      "tipo": "INGRESO",
      "monto": 50000,
      "categoria": "Ventas",
      "descripcion": "Ventas lunes"
    }
  ]
}
```

---

### 2. Registrar una Nueva Transacción
Crea un nuevo ingreso o gasto en la base de datos.

* **Método:** `POST`
* **URL:** `http://localhost:3000/api/transacciones`
* **Body (`raw` -> `JSON`):**
```json
{
  "tipo": "GASTO",
  "monto": 12000,
  "categoria": "Servicios",
  "descripcion": "Pago de internet"
}
```
* **Respuesta (`201 Created`):** Devuelve el objeto creado con su `id` asignado.

---

### 3. Actualizar una Transacción Existente
Modifica uno o más campos de un registro específico mediante su ID.

* **Método:** `PUT`
* **URL:** `http://localhost:3000/api/transacciones/:id` *(ej. `/api/transacciones/1`)*
* **Body (`raw` -> `JSON`):**
```json
{
  "monto": 60000,
  "descripcion": "Ventas lunes actualizadas"
}
```
* **Respuesta (`200 OK`):** Devuelve el registro modificado.

---

### 4. Eliminar una Transacción
Borra definitivamente un movimiento de la base de datos mediante su ID.

* **Método:** `DELETE`
* **URL:** `http://localhost:3000/api/transacciones/:id` *(ej. `/api/transacciones/2`)*
* **Respuesta (`200 OK`):**
```json
{
  "mensaje": "Transacción eliminada correctamente"
}
```


http://localhost:3000/
http://localhost:3000/?categoria=Ventas 

POST http://localhost:3000/api/transacciones
PUT http://localhost:3000/api/transacciones/1
DELETE http://localhost:3000/api/transacciones/2


1) server.js1. : Recibe la llamada y la pasa a las rutas.
2. Pasa por routes/transaccionesRoutes.js: Aquí es donde están escritos literalmente los links (/ y /api/transacciones). Esta carpeta lee qué link pediste y decide a qué función llamar.
3. Se procesa en controllers/transaccionesCtrl.js: Ejecuta la acción correspondiente a ese link (filtrar, sumar, crear, editar o borrar).
4. Toca data/transacciones.js y data/finanzas.db: Guarda o lee los datos reales en la base de datos SQLite y devuelve el resultado.

GET             router.get                                 obtenerResumen
POST            router.post ("/api/transacciones", ...)    crearTransaccion     
PUT           	router.put("/api/transacciones/:id", ...)	actualizarTransaccion
DELETE 	        router.delete("/api/transacciones/:id", ...)	eliminarTransaccion

