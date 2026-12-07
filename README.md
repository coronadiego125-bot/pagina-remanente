# Remanente Blend — sitio web

Sitio estático: HTML, imágenes y fuentes incluidas. No necesita instalar nada ni comando de build.

## Publicar en Vercel
**Sin código:** vercel.com → Add New → Project → sube esta carpeta (o súbela a GitHub e impórtala).
Framework Preset: **Other**. Deja vacíos Build Command y Output Directory. Deploy.

**Con terminal:**
    npm i -g vercel
    cd remanente-blend
    vercel --prod

## Contenido
- index.html: la página completa.
- img/remanente.png: la palabra REMANENTE recortada del logo original (fondo transparente).
- img/og.jpg: imagen que aparece al compartir el enlace en WhatsApp o redes.
- fonts/: Inter y Source Serif 4 (licencia OFL, incluida).
- vercel.json: URLs limpias y caché de imágenes y fuentes.

## Cómo funciona el formulario
Al enviar, abre la app de correo del visitante con el mensaje listo para escribenos@remanenteblend.com.

## Pendiente (no se inventó nada)
- Fechas de eventos: la sección dice "Próximas fechas, muy pronto" hasta que tengan fechas.
- Redes sociales y teléfono: no aparecen todavía.
- Integrantes: las imágenes en img/integrantes/ son una propuesta visual; para cambiarlas, reemplaza el archivo con el mismo nombre (formato vertical 4:5).
