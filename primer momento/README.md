# 🍔 Sistema Premium de Gestión de Comidas 2026

¡Bienvenido al **Sistema de Gestión de Comidas Premium**! Este proyecto ha sido transformado integralmente para ofrecer una experiencia visual de vanguardia (Modern UI 2026) y una arquitectura robusta para la gestión de una tienda de alimentos.

---

## 👥 Autores del Proyecto
Este proyecto fue desarrollado y refactorizado por:
*   **Mateo Arcila Patiño**
*   **Daniela Bravo**

---

## 🚀 Descripción General
El sistema se divide en tres ecosistemas principales que trabajan en conjunto para ofrecer una solución completa de E-commerce y Administración:

1.  **Tienda Virtual (Restaurant Website):** Una interfaz de cara al cliente donde los usuarios pueden explorar el menú, agregar productos al carrito y finalizar compras.
2.  **Dashboard Administrativo:** Un panel de control avanzado para gestionar productos, pedidos, clientes y usuarios del sistema.
3.  **Backend API (Node.js + MySQL):** Una API robusta que maneja la persistencia de datos y la lógica de negocio.

---

## 🎨 Refactorización UI/UX (Estándar 2026)
Se ha realizado un rediseño completo siguiendo los lineamientos de "Aplicación Moderna 2026":

*   **Tipografía:** Uso de `Poppins` para títulos impactantes y `Inter` para una legibilidad superior en el cuerpo de texto.
*   **Paleta de Colores:** 
    *   **Primario:** Amarillo Ámbar (`#FFB800`) para evocar energía y apetito.
    *   **Acento:** Carbón Profundo (`#1A1A1A`) para un contraste elegante y profesional.
*   **Componentes Visuales:**
    *   **Imágenes Pro:** Imágenes de productos circulares de gran tamaño con bordes premium y efectos de relieve (Soft UI).
    *   **Floating Sidebar:** Menú lateral administrativo flotante y minimalista.
    *   **Modern Tables:** Tablas con espaciado dinámico (`border-collapse: separate`) y etiquetas de estado tipo "pill".
    *   **Feedback Visual:** Implementación de **SweetAlert2** para todas las interacciones, alertas y notificaciones (Toasts) del sistema.

---

## 🛠️ Stack Tecnológico
*   **Frontend:** HTML5, Vanilla CSS3 (Custom Variables, Flexbox, Grid), JavaScript (ES6+).
*   **UI Libraries:** Bootstrap 5 (Base), FontAwesome 6 (Icons), SweetAlert2 (Modals).
*   **Backend:** Node.js, Express.
*   **Base de Datos:** MySQL.

---

## 📂 Estructura del Proyecto
```text
├── BACKEND_TIENDA_NODE_MYSQL/   # API RESTful y conexión a DB
├── dashboard-tienda/            # Panel de Administración (Frontend)
│   └── frontend-apicrud/
│       ├── css/modern-dashboard.css # Estilos Premium creados
│       └── ... (Módulos de gestión)
└── Restaurant Website/          # Tienda para Clientes
    └── platilla-carrito/
        ├── style.css            # Estilos refactorizados de la tienda
        └── index.html           # Menú principal dinámico
```

---

## ⚙️ Configuración y Ejecución

### 1. Backend
1. Navega a `BACKEND_TIENDA_NODE_MYSQL/BACKEND_TIENDA_NODE_MYSQL`.
2. Configura tu archivo `.env` con las credenciales de tu base de datos MySQL.
3. Ejecuta `npm install` y luego `npm start`.

### 2. Frontend
Simplemente abre el archivo `index.html` de la carpeta `Restaurant Website/platilla-carrito` o `dashboard-tienda/frontend-apicrud` en tu navegador. 
*Nota: Asegúrate de que el backend esté corriendo para que los datos carguen correctamente.*

---

## 🌟 Características Destacadas
*   **Responsive Design:** Optimizado para móviles, tablets y escritorio.
*   **Gestión Dinámica:** CRUD completo de productos con previsualización de imágenes circular gigante.
*   **Sistema de Pedidos:** Control de estados (Pendiente, Procesando, Completado, Cancelado) con selectores tipo pill.
*   **Carrito de Compras:** Persistencia local para una experiencia de usuario sin interrupciones.

---
© 2026 - Proyecto de Evaluación Front-End II.
