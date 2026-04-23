
# 🚀 UberX - Space Travel App

UberX es una aplicación web conceptual de transporte espacial que utiliza una interfaz moderna basada en **Glassmorphism** y un esquema de colores **Dark Mode**. El proyecto está diseñado con un enfoque en la experiencia de usuario (UX) y la accesibilidad, manteniendo una coherencia visual a través de todas sus vistas.

## 📱 Vistas del Proyecto

1.  **Splash Screen**: Pantalla de carga con branding y animación de entrada.
2.  **Home**: Pantalla principal con saludo al usuario, banner informativo, categorías de viaje y destinos sugeridos.
3.  **Destination / Confirm**: Flujo de selección de nave espacial (Crew Dragon, Starliner, etc.) con mapa orbital y confirmación mediante gesto (Swipe).
4.  **Métodos de Pago**: Gestión de tarjetas y cuentas, incluyendo estados por defecto y buscador.
5.  **Recibo (Receipt)**: Detalle final del viaje con desglose de costos, información de vuelo y acciones de exportación.

## 🎨 Guía de Estilo y Diseño

El proyecto utiliza un sistema de diseño consistente basado en tokens:

- **Paleta de Colores**: 
  - Fondos: `#0d1117` y degradados radiales oscuros.
  - Acento: Cian/Neón (`--accent`) para elementos interactivos y datos clave.
  - Alertas/Errores: Rojo suave (`#e74c3c`).
- **Efectos Visuales**: 
  - Glassmorphism: `backdrop-filter: blur(20px)` con bordes semi-transparentes.
  - Sombras suaves y bordes redondeados (`border-radius: 24px` / `28px`).
- **Tipografía**: Jerarquía clara con tamaños definidos (`--fz-lg` para títulos).

## 🛠️ Estructura de Archivos

- `index.html` (o `splash.html`): Entrada a la aplicación.
- `home.html`, `travel.html`, `payment.html`, `receipt.html`: Vistas funcionales.
- `/css`:
  - `app.css`: Estilos base, variables globales (tokens) y estructura del contenedor del dispositivo.
  - `utils.css`: Estilos específicos para cada vista, componentes aislados y utilidades de scroll.
- `/assets`: Imágenes de naves, logos de métodos de pago y planetas.

## ♿ Accesibilidad

- Uso de etiquetas semánticas (`<main>`, `<header>`, `<footer>`, `<section>`).
- Atributos `aria-label` en botones iconográficos.
- Soporte para navegación por teclado mediante `role="button"` y `tabindex`.
- Foco visible en elementos interactivos.

## 🚀 Cómo ejecutarlo

1. Clona el repositorio o descarga los archivos.
2. Asegúrate de mantener la estructura de carpetas (`/css`, `/assets`).
3. Abre cualquier archivo `.html` en tu navegador preferido. Se recomienda usar la vista de inspección en modo "Mobile" para una experiencia óptima.

---
*Desarrollado como prototipo funcional de interfaz para UberX.*
