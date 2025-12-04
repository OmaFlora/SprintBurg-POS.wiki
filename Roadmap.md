# 🗺️ Roadmap (Futuros Requerimientos)

Este documento describe la hoja de ruta para el desarrollo continuo de **SprintBurg POS**. Aquí se detallan las funcionalidades y mejoras técnicas planificadas para futuras versiones.

---

## 📅 Fase 1: Operatividad y Control (Corto Plazo)
> Enfoque: Mejorar el control financiero y la gestión diaria del restaurante.

- [ ] **Gestión de Clientes (CRM Básico):**
    - Base de datos de clientes frecuentes.
    - Asociación de una venta a un cliente específico.
    - Historial de compras por cliente.
- [ ] **Exportación de Datos:**
    - Generación de reportes de venta en formato **PDF** (para imprimir) y **Excel** (para contabilidad).

---

## 📅 Fase 2: Experiencia (Mediano Plazo)
> Enfoque: Mejorar la experiencia del usuario.

- [ ] **Soporte de Hardware:**
    - Integración con impresoras térmicas (ESC/POS) para tickets físicos.
    - Soporte para lectores de código de barras en la vista de "Nueva Orden".

---

## 📅 Fase 3: Modernización (Largo Plazo)
> Enfoque: Arquitectura robusta.

- [ ] **Tablero de Análisis (BI):**
    - Gráficos avanzados de ventas (Ventas por hora, Productos más vendidos, Rendimiento por empleado).

---

## 🛠️ Deuda Técnica y Mejoras
*Mejoras continuas al código base.*

- [ ] Implementar manejo global de excepciones (`@ControllerAdvice`) para mensajes de error amigables.
- [ ] Optimizar consultas SQL para reportes de gran volumen.