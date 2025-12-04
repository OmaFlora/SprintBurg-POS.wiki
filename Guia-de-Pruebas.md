# 🧪 Guía de Estrategia de Pruebas y QA

Este documento describe la metodología completa de aseguramiento de calidad (QA) para **SprintBurg POS**, abarcando desde pruebas unitarias hasta la integración continua en la nube.

---

### 🛒 Pruebas Unitarias: OrderService

El componente `OrderService` contiene la lógica de negocio más crítica del sistema (cálculos financieros y gestión de inventario). Para garantizar su fiabilidad, utilizamos pruebas unitarias aisladas.

**Detalles Técnicos:**
* **Clase de Prueba:** `OrderServiceTest.java`
* **Ubicación:** `src/test/java/com/sprintburg/pos/service/OrderServiceTest.java`
* **Frameworks:** JUnit 5 (Motor de pruebas), Mockito (Simulación de dependencias).
* **Objetivo:** Verificar la lógica matemática y las validaciones sin conectar a la base de datos real.

#### Escenarios Cubiertos

| Escenario | Descripción | Resultado Esperado |
| :--- | :--- | :--- |
| **Cálculo de Totales** | Se envía un pedido con productos y extras. | El servicio debe retornar la suma correcta del precio base + extras + impuestos (16%). |
| **Validación de Stock** | Se intenta comprar un producto sin stock. | Debe lanzar `InsufficientStockException`. |
| **Validación de Pago** | El monto entregado es menor al total. | Debe lanzar excepción y no registrar la venta. |

#### Ejemplo de Código (Happy Path)

El siguiente fragmento muestra cómo simulamos el repositorio de productos (`ProductRepository`) para probar el cálculo matemático sin acceder a MySQL:

```java
@Test
public void testCalculateOrderTotal() {
    // 1. PREPARACIÓN (GIVEN)
    // Creamos un producto ficticio (Mock)
    Product burger = new Product();
    burger.setId(1L);
    burger.setName("Hamburguesa Test");
    burger.setPrice(new BigDecimal("10.00"));
    
    // Simulamos la respuesta de la Base de Datos
    // Cuando el servicio busque productos, le damos nuestra lista falsa
    List<Product> productList = List.of(burger);
    Mockito.when(productRepository.findAllById(Mockito.anyList())).thenReturn(productList);

    // 2. ACCIÓN (WHEN)
    // Creamos la solicitud del cliente (Carrito)
    OrderItemRequest item = new OrderItemRequest();
    item.setProductId(1L);
    item.setQuantity(2); // Cantidad: 2

    OrderRequest request = new OrderRequest();
    request.setItems(List.of(item));
    request.setEmployeeId(1L);

    // 3. VERIFICACIÓN (THEN)
    OrderTotalResponse response = orderService.calculateOrderTotal(request);

    // Validamos las matemáticas:
    // Subtotal: 10.00 * 2 = 20.00
    // Impuestos (16%): 3.20
    // Total Esperado: 23.20
    Assertions.assertEquals(new BigDecimal("23.20"), response.getTotal());
}