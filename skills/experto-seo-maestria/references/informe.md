# Informe y plan de 30 días · Código MaestrIA

## Contenido
- Formato del informe
- Cómo priorizar
- Plan de 30 días (plantilla)
- Plantillas: título, descripción y datos estructurados

## Formato del informe

```
**SEO de [negocio] · [ciudad]** · revisado el [fecha]

### Lo más urgente (máx. 3)
1. [El problema que más clientes le está costando] → [qué hacer]
2. …

### Semáforo
| Área | Estado | Qué vi |
|---|---|---|
| Ficha de Google | ✅ / ⚠️ / ❌ | … |
| Reseñas | … | … |
| Título y descripción | … | … |
| Contenido por servicio | … | … |
| Datos estructurados | … | … |
| Móvil y HTTPS | … | … |
| robots.txt y sitemap | … | … |
| Nombre, dirección y teléfono | … | … |

### Palabras clave por servicio
| Servicio | Búsquedas objetivo | Página o sección |
|---|---|---|

### Plan de 30 días
(la tabla de abajo)

### Textos listos para pegar
(títulos, descripciones, descripción de la ficha, mensaje de reseñas, JSON-LD)

### No verificado
(lo que no pudiste comprobar y con qué herramienta gratuita se comprueba)
```

## Cómo priorizar

Puntúa cada tarea del 1 al 3 en **impacto** (cuántos clientes puede traer) y en **facilidad** (lo rápido que se hace sin pagar a nadie). Ordena por la suma. Empates: primero lo que toca la ficha de Google en negocios locales y la web en negocios online.

Casi siempre van arriba:
1. Ficha de Google completa (categoría, servicios, horario, fotos).
2. Título y descripción de la página de inicio y de cada servicio.
3. Un sistema para pedir reseñas y responder todas.
4. Google Search Console instalado.

## Plan de 30 días (plantilla)

| Semana | Tarea | Por qué | Tiempo |
|---|---|---|---|
| 1 | Completar la ficha de Google (lista de 10 puntos) | Es lo que sale en Maps | 1 h |
| 1 | Instalar Google Search Console y enviar el sitemap | Para ver qué ve Google | 30 min |
| 1 | Cambiar títulos y descripciones | Más clics desde Google | 30 min |
| 2 | Empezar a pedir reseñas a cada cliente | Confianza y posición en Maps | 10 min/día |
| 2 | Añadir los datos estructurados LocalBusiness | Google entiende mejor el negocio | 20 min |
| 3 | Una página o sección por servicio principal | Salir en más búsquedas | 1–2 h |
| 3 | Alta en Apple Business Connect, Bing Places y Yelp | Más sitios con los mismos datos | 1 h |
| 4 | Primera publicación en la ficha + fotos nuevas | La ficha se ve activa | 30 min |
| 4 | Revisar Search Console: qué búsquedas aparecen | Decidir el mes siguiente | 30 min |

Adáptala: quita lo que ya está bien y sube lo que el semáforo marcó en rojo.

## Plantillas

**Título (60 caracteres o menos)**
`[Servicio] en [Ciudad] | [Nombre del negocio]`
Ejemplo: `Dentista en Houston que habla español | Sonrisa Feliz` (53)

**Descripción (155 caracteres o menos)**
`[Qué haces] en [ciudad] para [quién]. [Diferencia real]. [Acción: Reserva por WhatsApp / Llama hoy].`
Ejemplo: `Limpiezas, blanqueamiento y urgencias dentales en Houston. Atendemos en español. Reserva tu cita por WhatsApp.` (110)

**Datos estructurados (JSON-LD)**, dentro de `<head>`. Cambia `LocalBusiness` por el tipo más concreto que exista (`Dentist`, `Restaurant`, `AutoRepair`, `BeautySalon`, `RealEstateAgent`…). Lo que no sepas, déjalo como `[ ]` y avisa de que hay que rellenarlo antes de publicarlo; no inventes datos.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "[Nombre del negocio]",
  "url": "[https://tuweb.com]",
  "telephone": "[+1 000 000 0000]",
  "image": "[https://tuweb.com/foto-fachada.jpg]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[Calle y número]",
    "addressLocality": "[Ciudad]",
    "addressRegion": "[Estado o provincia]",
    "postalCode": "[Código postal]",
    "addressCountry": "[US / MX / ES…]"
  },
  "openingHours": ["Mo-Fr 09:00-18:00", "Sa 09:00-14:00"],
  "priceRange": "[$$]",
  "sameAs": ["[enlace de la ficha de Google]", "[Instagram]", "[Facebook]"]
}
</script>
```

Recomienda comprobarlo después con la Prueba de resultados enriquecidos de Google (search.google.com/test/rich-results).
