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

## 🛒 API de Pedidos (Orders)
**Base URL:** `/api/orders`

### 1. Calcular Total (Cotización)
Calcula los montos (subtotal, impuestos, total) de una lista de productos antes de procesar el pago.

* **URL:** `/api/orders/calculate`
* **Método:** `POST`
* **Body (JSON):**
  ```json
  {
    "items": [
      {
        "productId": 1,
        "quantity": 2,
        "addIngredients": [101, 102],
        "removeIngredients": []
      }
    ],
    "employeeId": 1,
    "discountCode": "SPRINT20"
  }