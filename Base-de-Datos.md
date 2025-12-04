# 🎨 Diccionario de Datos

SprintBurg utiliza una base de datos relacional MySQL. A continuación se detallan las tablas principales.

## Diagrama ER (Entidad-Relación)
*(Aquí podrías insertar una imagen de tu diagrama si lo generas)*

## Tablas

### 1. `pos_user` (Usuarios)
Almacena las credenciales y roles del personal.

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, AI | Identificador único. |
| `username` | VARCHAR(255) | UNIQUE, NOT NULL | Nombre de usuario para login. |
| `password` | VARCHAR(255) | NOT NULL | Hash BCrypt de la contraseña. |
| `role` | VARCHAR(50) | NOT NULL | Rol del sistema (`MANAGER` o `EMPLOYEE`). |
| `is_active` | BIT(1) | DEFAULT 1 | `1` si el usuario puede acceder, `0` si está bloqueado. |

### 2. `product` (Inventario)
Catálogo de productos disponibles para la venta.

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, AI | Identificador del producto. |
| `name` | VARCHAR(255) | UNIQUE, NOT NULL | Nombre comercial (ej. "Hamburguesa Clásica"). |
| `price` | DECIMAL(10,2) | NOT NULL | Precio de venta al público. |
| `stock` | INT | | Cantidad actual disponible. |
| `type` | VARCHAR(50) | | Categoría: `BURGER_BASE`, `DRINK`, `SIDE`. |

### 3. `sale` (Ventas - Cabecera)
Registro maestro de cada transacción finalizada.

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, AI | Folio de la venta. |
| `sale_date` | DATETIME | NOT NULL | Fecha y hora de la transacción. |
| `total` | DECIMAL(10,2) | NOT NULL | Monto final pagado. |
| `payment_method`| VARCHAR(10) | NOT NULL | `CASH` o `CARD`. |
| `ticket_number` | VARCHAR(50) | | Referencia externa (Folio o Voucher). |
| `employee_id` | BIGINT | FK | Quién realizó la venta. |

### 4. `sale_item` (Ventas - Detalle)
Detalle de productos incluidos en cada venta.

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, AI | Identificador del ítem. |
| `sale_id` | BIGINT | FK -> sale.id | Relación con la venta padre. |
| `product_id` | BIGINT | FK -> product.id| Producto vendido. |
| `quantity` | INT | NOT NULL | Cantidad vendida. |
| `unit_price...` | DECIMAL(10,2) | NOT NULL | Precio al momento de la venta (histórico). |