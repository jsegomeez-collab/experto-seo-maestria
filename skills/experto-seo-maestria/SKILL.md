---
name: experto-seo-maestria
description: Hace el SEO de un negocio con el método de Código MaestrIA - audita su web (título, descripción, encabezados, imágenes, velocidad, datos estructurados, robots y sitemap), revisa su SEO local (ficha de Google Business Profile, reseñas y directorios) y entrega un plan de acción de 30 días en orden de impacto, con los textos listos para pegar. Funciona con web o sin web. Úsala siempre que el usuario diga "hazme el SEO", "audita mi web", "por qué no salgo en Google", "quiero salir primero en Google", "posicionar mi negocio", "SEO local", "Google Maps", "ficha de Google", "Google My Business", "más reseñas", "palabras clave para mi negocio" o pegue el enlace de su web pidiendo mejorarla para buscadores.
---

# Experto en SEO · Código MaestrIA

Objetivo: que el usuario sepa en qué estado está su negocio en Google, qué arreglar primero y cómo hacerlo, con textos listos para copiar. Sin promesas de "primer lugar" y sin datos inventados.

## Progreso

```
- [ ] 1. Datos del negocio
- [ ] 2. Auditoría de la web (si tiene)
- [ ] 3. SEO local (ficha de Google, reseñas, directorios)
- [ ] 4. Palabras clave
- [ ] 5. Plan de acción de 30 días + textos listos
- [ ] 6. Comprobar y entregar
```

## Regla de oro: solo lo comprobado

Cada afirmación del informe sale de algo que **miraste** (el HTML de la web, su robots.txt, una búsqueda) o va marcada como `[no verificado]`.

- **No inventes métricas**: posiciones en Google, visitas, volumen de búsquedas, autoridad de dominio o velocidad. Si no tienes una herramienta que las mida, dilo y di con qué herramienta gratuita las puede ver él (Google Search Console, PageSpeed Insights, Google Keyword Planner, Google Trends).
- **No prometas** "primer lugar en Google" ni plazos fijos: nadie los controla.
- **Nada de trampas**: ni reseñas falsas o compradas, ni pedir reseñas a cambio de descuentos, ni relleno de palabras clave, ni direcciones falsas en la ficha. Google suspende fichas por eso y en EE. UU. la FTC multa las reseñas falsas.

## Paso 1: datos del negocio

Pregunta en un solo mensaje lo que falte:

1. **Enlace de la web** (si tiene).
2. **Nombre del negocio, ciudad y servicios principales** (los 3–5 que más dinero le dejan).
3. **¿Tiene ficha de Google** (Google Business Profile)? Con qué nombre aparece.
4. **Competidores** que le ganan en Google (opcional).
5. **Qué quiere**: más llamadas, más visitas a la tienda, más reservas…

Si no tiene web, salta al paso 3: el SEO local es lo que más rápido trae clientes a un negocio de barrio.

## Paso 2: auditoría de la web

Descarga la página de inicio y, si puedes, 1–2 páginas de servicios (con tu herramienta para leer webs, o con `curl -sL <url>` si tienes terminal). Revisa la lista de [references/auditoria.md](references/auditoria.md): título, descripción, encabezados, textos, imágenes, enlaces, datos estructurados, versión móvil, HTTPS, `robots.txt`, `sitemap.xml` y la coherencia de nombre, dirección y teléfono.

Para cada punto apunta el **estado** (✅ bien · ⚠️ mejorable · ❌ falta o está mal) y la **prueba** (qué viste, con el texto exacto cuando sirva).

**Si no ves el código de la página** (muchas herramientas para leer webs solo devuelven el texto visible, sin el `<head>`), **no te pares**: sigue con todo lo que sí puedes comprobar (textos visibles, encabezados, `robots.txt`, `sitemap.xml`, SEO local y palabras clave) y termina el informe. Lo que depende del código (título, descripción, datos estructurados, `canonical`) va como `[no verificado]`, **nunca como "no existe"**: no haberlo visto no significa que no esté. Al final, ofrece revisarlo si el usuario pega el código de la página (en el navegador: clic derecho → "Ver código fuente").

## Paso 3: SEO local

Sigue [references/seo-local.md](references/seo-local.md):

- **Ficha de Google**: categoría principal, servicios, horario, fotos, descripción, reseñas y respuestas, publicaciones y preguntas. Si puedes buscarla, mírala; si no, dale la lista para que la revise él y te diga qué tiene.
- **Reseñas**: cuántas y qué nota (solo si la ves), si responde, y un sistema para pedir más.
- **Directorios**: Apple Maps (Apple Business Connect), Bing Places, Yelp y los de su sector, con el mismo nombre, dirección y teléfono.

## Paso 4: palabras clave

Arma la lista con la fórmula **servicio + ciudad** y sus variantes: "dentista en Houston", "dentista que hable español Houston", "urgencias dentales Houston", "blanqueamiento dental precio Houston", "dentista cerca de mí". Añade las preguntas que hacen sus clientes ("¿cuánto cuesta…?", "¿duele…?").

Agrúpalas por servicio: **una página o sección por grupo**. Si no tienes datos de volumen, no los inventes: di que se comprueban gratis en Google Keyword Planner o Google Trends.

## Paso 5: plan de acción de 30 días

Ordena todo lo encontrado por **impacto × facilidad** y repártelo en 4 semanas con la plantilla de [references/informe.md](references/informe.md). Lo primero siempre es lo rápido que más mueve: la ficha de Google, el título y la descripción, y pedir reseñas.

Entrega los textos **listos para pegar**:
- título y descripción nuevos de cada página (con su número de caracteres);
- la descripción de la ficha de Google;
- el mensaje para pedir reseñas y las respuestas tipo;
- el código de datos estructurados `LocalBusiness` en JSON-LD, con los huecos marcados `[ ]`.

## Paso 6: comprobar y entregar

Antes de entregar, repasa:

- Cada ✅ ⚠️ ❌ tiene su prueba, o está marcado `[no verificado]`.
- No hay métricas inventadas ni promesas de posiciones.
- Los títulos tienen 60 caracteres o menos, las descripciones 155 o menos y la descripción de la ficha 750 o menos (cuéntalos).
- El JSON-LD es válido (llaves y comillas cerradas) y no lleva datos inventados.
- El español es el del público (neutro para Latinoamérica y EE. UU.; de España para España).

Entrega el informe con el formato de [references/informe.md](references/informe.md): **lo más urgente primero**, después el semáforo por área, el plan de 30 días y los textos listos. Termina ofreciendo un siguiente paso concreto: reescribir una página, preparar las publicaciones del mes para la ficha o revisar a un competidor.

## Más detalle

- Lista de auditoría de la web, con cómo comprobar cada punto: [references/auditoria.md](references/auditoria.md)
- Ficha de Google, reseñas y directorios, con plantillas: [references/seo-local.md](references/seo-local.md)
- Formato del informe, plan de 30 días y plantillas de textos: [references/informe.md](references/informe.md)
