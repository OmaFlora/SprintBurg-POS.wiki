# 🧪 Guía de Estrategia de Pruebas y QA

Este documento describe la metodología completa de aseguramiento de calidad (QA) para **SprintBurg POS**, abarcando desde pruebas unitarias hasta la integración continua en la nube.

---

## 🏗️ 1. Pirámide de Pruebas Automatizadas

Seguimos el modelo de la pirámide de pruebas para garantizar estabilidad y velocidad.

### A. Pruebas Unitarias (Unit Tests) - *Capa Base*
Se enfocan en probar la lógica de negocio de los Servicios (`Service`) de forma aislada, "burlando" (mocking) las dependencias de base de datos.

* **Tecnologías:** JUnit 5, Mockito.
* **Ubicación:** `src/test/java/com/sprintburg/pos/service/`
* **Comando:** `mvn test`

**Ejemplo de Escenario:**
> *Dado* un pedido con 2 hamburguesas y un cupón de descuento, *Cuando* se llama a `calculateTotal()`, *Entonces* el total debe ser la suma menos el 20% más impuestos.

### B. Pruebas de Integración (Integration Tests) - *Capa Media*
Verifican que los Controladores REST (`Controller`) reciban las peticiones HTTP correctamente, validen los datos y se comuniquen bien con la capa de Servicio.

* **Tecnologías:** Spring Boot Test, MockMvc.
* **Ubicación:** `src/test/java/com/sprintburg/pos/controller/`

**Ejemplo de Código (`SaleControllerTest.java`):**
```java
@SpringBootTest
@AutoConfigureMockMvc
class SaleControllerTest {
    @Autowired private MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "MANAGER")
    void testGetHistory_Returns200() throws Exception {
        mockMvc.perform(get("/api/sales/history")
                .param("start", "2025-01-01")
                .param("end", "2025-01-31"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$").isArray());
    }
}