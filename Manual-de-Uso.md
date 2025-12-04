## 📘 Manual de Uso

Esta sección sirve como referencia rápida para la operación del sistema **SprintBurg POS**.

### 👤 Sección de Referencia: Usuario Final (Cajero)
> Dirigido a: Empleados con rol `EMPLOYEE`.

El flujo de trabajo principal para la toma de pedidos es el siguiente:

1.  **Inicio de Sesión:**
    * Ingrese sus credenciales en la pantalla de login.
    * Al acceder, será redirigido al **Menú Principal**.

2.  **Crear Nueva Orden:**
    * Seleccione la opción **"Nueva Orden"** (🛒).
    * **Agregar Productos:** Haga clic en las tarjetas de productos (Hamburguesas, Bebidas, Extras) para añadirlos al carrito lateral.
    * **Quitar Productos:** Use el botón "X" en el carrito si cometió un error.
    * **Pagar:** Una vez completada la orden, presione el botón verde **"Pagar"**.

3.  **Procesar Pago:**
    * Verifique el monto total en la pantalla de confirmación.
    * Seleccione el método: **Efectivo** o **Tarjeta**.
    * **Referencia:** Ingrese el número de folio (si es efectivo) o los últimos dígitos del voucher (si es tarjeta).
    * Al confirmar, el sistema registrará la venta, descontará el inventario y volverá al inicio.

4.  **Consultar Historial:**
    * Desde el menú principal, acceda a **"Historial"** para ver sus ventas del día o reimprimir detalles de una orden anterior.

---

### ⚙️ Sección de Referencia: Usuario Administrador (Gerente)
> Dirigido a: Usuarios con rol `MANAGER`.

Además de todas las funciones del Cajero, el Administrador tiene acceso al panel de control (`Back Office`).

1.  **Acceso Administrativo:**
    * En el Menú Principal, verá disponible la opción **"Administración"** (⚙️). (Esta opción está oculta para cajeros).

2.  **Gestión de Inventario (Productos):**
    * **Alta de Productos:** Llene el formulario superior para registrar nuevos ítems (Nombre, Precio, Costo, Stock Inicial).
    * **Ajuste Rápido de Stock:** En la tabla de productos, use los botones **`+5`** o **`-1`** para correcciones rápidas de inventario en tiempo real.

3.  **Gestión de Personal (Usuarios):**
    * Navegue a la pestaña **"Personal"**.
    * Use el botón **"+ Nuevo Empleado"** para registrar nuevos usuarios.
    * **Importante:** Asigne el rol correcto (`EMPLOYEE` para ventas, `MANAGER` para control total).

4.  **Reportes Financieros:**
    * Desde la sección de **Historial**, utilice los filtros de fecha para generar el reporte de ingresos del periodo seleccionado.