# Auditoría de la web · Código MaestrIA

## Contenido
- Cómo conseguir lo que hay que mirar
- La lista (12 puntos)
- Lo que no se puede medir sin herramientas

## Cómo conseguir lo que hay que mirar

- **El HTML de la página**: con la herramienta para leer webs o con `curl -sL "<url>"`. Revisa la página de inicio y 1–2 páginas de servicios.
- **robots.txt**: `<dominio>/robots.txt`.
- **sitemap**: `<dominio>/sitemap.xml` (o el que indique robots.txt).
- **Si la web está hecha con JavaScript** y el HTML llega casi vacío, dilo: puede ser que Google tampoco vea bien el contenido. Revisa lo que haya y recomienda comprobarlo en Google Search Console con "Inspección de URLs".

## La lista (12 puntos)

| # | Qué mirar | Bien (✅) | Cómo comprobarlo |
|---|---|---|---|
| 1 | **Título** (`<title>`) | Único por página, con servicio + ciudad, 60 caracteres o menos, nombre del negocio al final | Busca `<title>` |
| 2 | **Descripción** (`<meta name="description">`) | Existe, 155 caracteres o menos, dice qué haces, dónde y qué hacer ahora | Busca `name="description"` |
| 3 | **Encabezados** | Un solo `<h1>` con el servicio principal; `<h2>` por secciones | Cuenta los `<h1>` |
| 4 | **Texto útil** | Cada servicio importante tiene su página o sección con texto propio (no solo una frase) y la ciudad mencionada con naturalidad | Lee el texto visible |
| 5 | **Imágenes** | Tienen `alt` descriptivo y no son enormes | Busca `<img` sin `alt` y archivos de varios MB |
| 6 | **Enlaces** | El menú llega a todos los servicios; no hay enlaces rotos en lo que revisaste | Revisa los `href` del menú |
| 7 | **Datos estructurados** | Hay JSON-LD de tipo `LocalBusiness` (o uno más concreto: `Dentist`, `Restaurant`…) con nombre, dirección, teléfono y horario | Busca `application/ld+json` |
| 8 | **Móvil** | `<meta name="viewport" content="width=device-width, initial-scale=1">` y diseño que se adapta | Busca `viewport` |
| 9 | **HTTPS** | La web abre con `https://` y la versión `http://` redirige | Prueba las dos |
| 10 | **robots.txt** | Existe y no bloquea la web entera (`Disallow: /` para todos es un error grave) | Abre `/robots.txt` |
| 11 | **Sitemap** | Existe y lista las páginas importantes | Abre `/sitemap.xml` |
| 12 | **Nombre, dirección y teléfono** | Iguales en la web, en la ficha de Google y en los directorios, escritos igual | Compara |

Extras si sobra tiempo:
- `<html lang="es">` (o `en`) correcto.
- Etiqueta `canonical` sin errores.
- Si la web tiene dos idiomas, cada versión en su propia dirección.
- Botón de teléfono o WhatsApp visible en el móvil.

## Lo que no se puede medir sin herramientas

Dilo así en el informe y da la herramienta gratuita:

| Dato | Herramienta gratuita |
|---|---|
| Velocidad y Core Web Vitals | PageSpeed Insights (pagespeed.web.dev) |
| Si Google tiene la web indexada, qué búsquedas traen visitas y en qué posición | Google Search Console |
| Volumen de búsquedas de una palabra | Google Keyword Planner, Google Trends |
| Enlaces que apuntan a la web | Google Search Console → Enlaces |

Si el usuario no tiene Google Search Console, ponlo como tarea de la semana 1: es gratis y es la única fuente fiable de lo que Google ve.
