# 🛠️ Referencia de API REST

Esta documentación detalla los endpoints disponibles en **SprintBurg POS**.
Estas APIs son consumidas principalmente por el frontend (JSP + JavaScript) para realizar operaciones sin recargar la página.

## 🔐 Autenticación y Seguridad

Todas las peticiones a la API deben estar autenticadas.
* **Sesión:** La API comparte la sesión del navegador (`JSESSIONID`).
* **CSRF:** Las peticiones `POST`, `PUT`, `PATCH`, `DELETE` deben incluir el token CSRF en el encabezado `X-CSRF-TOKEN` o en el cuerpo.
* **Roles:**
    * 🔵 **EMPLOYEE / MANAGER:** Acceso a Pedidos y Ventas.
    * 🔴 **MANAGER:** Acceso exclusivo a Administración.

---

# 🛒 API de Pedidos (Orders)

Esta sección detalla los *endpoints* utilizados para el ciclo de vida de una venta en el Punto de Venta. Estas APIs son consumidas por el frontend (`order.jsp` y `payment.jsp`) mediante AJAX (`fetch`).

**Base URL:** `/api/orders`

---

## 🔐 Requisitos de Cabecera (Headers)

Para todas las peticiones `POST` a esta API, es obligatorio incluir:

| Header | Valor | Descripción |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | El cuerpo de la petición es JSON. |
| `X-CSRF-TOKEN` | *[Token Dinámico]* | Token de seguridad CSRF (se obtiene del input oculto en el JSP). |

---

## 1. Calcular Totales (Cotización)
Calcula el desglose financiero del carrito actual (Subtotal, Impuestos, Total) sin realizar ningún cambio en la base de datos ni en el stock.

* **URL:** `/api/orders/calculate`
* **Método:** `POST`
* **Permisos:** `EMPLOYEE`, `MANAGER`

### 📥 Cuerpo de la Petición (Request Body)
```json
{
  "items": [
    {
      "productId": 1,
      "quantity": 2,
      "addIngredients": [101],   // IDs de ingredientes extra (opcional)
      "removeIngredients": []    // IDs de ingredientes a quitar (opcional)
    },
    {
      "productId": 3,
      "quantity": 1
    }
  ],
  "employeeId": 1
}