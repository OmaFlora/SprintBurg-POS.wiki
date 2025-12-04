# 💻 Guía de Instalación en Local

Sigue estos pasos para levantar el entorno de desarrollo de **SprintBurg POS** en tu máquina local.

## 📋 1. Requisitos Previos del Sistema

Antes de comenzar, asegúrate de tener instalado el siguiente software.

| Componente | Versión Mínima | Notas |
| :--- | :--- | :--- |
| **Java JDK** | **17 LTS** | Spring Boot 4 no funciona con versiones anteriores. |
| **Maven** | 3.8+ | Se recomienda usar el wrapper incluido (`mvnw`). |
| **MySQL Server** | 8.0 | El servicio debe estar corriendo en el puerto `3306`. |
| **Git** | 2.x | Para clonar el repositorio. |
| **IDE** | IntelliJ / Eclipse / NetBeans | Se recomienda IntelliJ IDEA Community o Ultimate. |

---

## ⚙️ 2. Configuración de Base de Datos

SprintBurg requiere una base de datos MySQL activa.

### A. Crear la Base de Datos
Abre tu cliente SQL favorito (MySQL Workbench, DBeaver, Terminal) y ejecuta:

```sql
CREATE DATABASE sprintburg_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### B. Configurar Credenciales
Por defecto, la aplicación espera el usuario `root` con contraseña `admin`. Para cambiar esto:

1.  Abre el archivo: `src/main/resources/application.properties`.
2.  Edita las siguientes líneas con tus credenciales locales de MySQL:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sprintburg_db?serverTimezone=America/Mexico_City
spring.datasource.username=TU_USUARIO  <-- Ej. root
spring.datasource.password=TU_PASSWORD <-- Ej. 1234
```

## 🚀 3. Instalación y Ejecución

### Opción A: Desde la Terminal (Línea de Comandos)

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/OmaFlora/SprintBurg-POS.git
    cd SprintBurg-POS
    ```

2.  **Compilar y Descargar Dependencias:**
    Usa el wrapper de Maven para asegurar compatibilidad.
    * *Windows:*
        ```cmd
        mvnw.cmd clean install
        ```
    * *Linux/Mac:*
        ```bash
        ./mvnw clean install
        ```

3.  **Ejecutar la Aplicación:**
    ```bash
    mvn spring-boot:run
    ```

### Opción B: Desde el IDE (IntelliJ IDEA / Eclipse)

1.  Abre tu IDE y selecciona **"Open Project"** o **"Import Maven Project"**.
2.  Selecciona el archivo `pom.xml` en la raíz del proyecto.
3.  Espera a que Maven indexe y descargue las librerías.
4.  Busca la clase principal: `src/main/java/com/sprintburg/pos/SprintBurgPosApplication.java`.
5.  Haz clic derecho y selecciona **"Run 'SprintBurgPosApplication'**.

## ✅ 4. Verificación y Primeros Pasos

Una vez que veas el mensaje `Started SprintBurgPosApplication in X.XXX seconds` en la consola de tu terminal o IDE:

1.  Abre tu navegador web favorito.
2.  Accede a la siguiente URL: [http://localhost:8080/login](http://localhost:8080/login)
3.  Ingresa con las **Credenciales de Administrador (Iniciales)**:

    * **Usuario:** `admin`
    * **Contraseña:** `admin123`

> **Nota:** Estas credenciales se generan automáticamente por la clase `DataInitializer.java` si la base de datos está vacía al momento de iniciar la aplicación.