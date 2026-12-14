# DropAlert — Proyecto web

Sitio web académico para descubrir ofertas demostrativas de ropa, tenis, calzado y accesorios.

## Estructura
- `index.html`: inicio y ofertas destacadas.
- `ofertas.html`: buscador, filtros por categoría/tienda/descuento y ordenamiento.
- `alertas.html`: lista de seguimiento guardada en `localStorage`.
- `comparador.html`: comparación de precio anterior, precio actual y ahorro.
- `informacion.html`: descripción, tecnologías y preguntas frecuentes.
- `assets/css/styles.css`: estilos y adaptación responsiva.
- `assets/js/app.js`: datos de demostración e interacciones.

## Cómo ejecutarlo
1. Descarga o descomprime la carpeta.
2. Abre `index.html` en un navegador. Para una experiencia de desarrollo recomendada, abre la carpeta en Visual Studio Code y ejecuta con Live Server.
3. Bootstrap 5.3.3 y Bootstrap Icons se cargan desde CDN; se requiere conexión a internet para esos recursos.

## Funciones incluidas
- Navegación entre cinco páginas.
- Diseño adaptable a computadora, tableta y celular.
- Búsqueda de productos y filtros combinables.
- Ordenamiento por precio y porcentaje de descuento.
- Guardar, quitar y vaciar alertas con persistencia local.
- Modal de detalles del producto.
- Comparación de precio anterior, precio actual y ahorro.
- Tooltips y popovers de Bootstrap.
- Mensajes toast para confirmar acciones.

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube todos los archivos y carpetas de este proyecto, conservando la estructura.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, elige `main` y la carpeta `/ (root)`.
5. Guarda y espera a que GitHub Pages publique el sitio.

## Nota
Los productos, tiendas, precios y descuentos son datos ficticios para demostrar el funcionamiento de la interfaz. No se consultan tiendas reales ni se procesan compras o notificaciones externas.
