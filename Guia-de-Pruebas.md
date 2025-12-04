# 🧪 Guía de Pruebas y QA - SprintBurg POS

Este documento define la estrategia de pruebas para asegurar la calidad y estabilidad del sistema **SprintBurg**. Se divide en dos niveles principales: Pruebas Automáticas (Código) y Pruebas Manuales (Funcionales).

---

## 🏗️ Nivel 1: Pruebas Automáticas (JUnit & Mockito)

El proyecto utiliza **JUnit 5** y **Mockito** para validar la lógica de negocio sin depender de la base de datos o el servidor en ejecución.

### ⚙️ Configuración y Ejecución

Para ejecutar la suite completa de pruebas automatizadas, utiliza Maven desde la terminal en la raíz del proyecto:

```bash
mvn test