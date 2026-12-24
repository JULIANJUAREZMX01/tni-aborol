# Tortas No Identificadas y AURORA

Esta distribución de GitHub Pages contiene las dos tiendas públicas. La ruta principal abre Tortas No Identificadas. La ruta /aurora/ abre Panadería y Repostería Artesanal AURORA. Las rutas son relativas y funcionan con cualquier nombre de repositorio.

## Publicación

1. Extrae el archivo y sube el contenido a la raíz de la rama main. Incluye la carpeta oculta .github.
2. Selecciona Settings > Pages > Build and deployment > GitHub Actions.
3. Abre Actions > Tiendas de Cancún > Run workflow. Los cambios posteriores en main publican automáticamente.

## Operación

Ambas tiendas consultan el catálogo y envían los pedidos a https://tni-ghost-kitchens-cancun.mossysundae7.chatgpt.site/api/tienda. Los pedidos requieren confirmación de cocina. Visita /panel y /equipo en ese dominio para administrar el negocio. Los cambios de precios y existencias se ven sin volver a publicar. Mantén activo el servidor de Sites.

El código de GitHub Pages no contiene las credenciales ni la base de datos del equipo. La distribución incluye el cliente compilado. Los cambios de diseño se desarrollan en el proyecto de Sites y se recompilan con node scripts/pages.mjs.

El número público de WhatsApp abre el mensaje y el cliente pulsa Enviar. La notificación automática a cocina depende de una plantilla y de credenciales configuradas en el servidor. La consulta automática de pedidos de Uber Eats requiere acceso a la API de Marketplace. La simulación es local y no genera pedidos externos.
