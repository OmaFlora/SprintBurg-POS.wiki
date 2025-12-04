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