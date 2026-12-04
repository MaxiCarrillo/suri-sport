# Suri Sport · Información de referencia

Datos y criterios para actualizar la web de Fundación Suri Sport Jujuy. El sitio puede abrirse con doble clic en [index.html](../index.html); no requiere servidor ni instalación.

## Identidad

- **Nombre:** Fundación Suri Sport Jujuy.
- **Origen:** nació en 2022 en la comunidad LGBTIQ+ de San Salvador de Jujuy, Argentina. Está abierta a toda la comunidad.
- **Propósito:** promover el deporte, el bienestar y los vínculos en espacios seguros e inclusivos, sin distinción de experiencia, edad, género u orientación sexual.
- **Práctica:** fútbol y vóley recreativos, entrenamientos mixtos, encuentros deportivos y amistosos. El respeto y el compañerismo tienen prioridad sobre la competencia excluyente.
- **Visión:** consolidarse como una fundación deportiva de referencia en Jujuy, con una organización sostenible que amplíe las disciplinas y oportunidades de participación.
- **Valores para la comunicación:** inclusión, respeto, compañerismo, transparencia y compromiso comunitario.

En la web, la sección **Nosotros** resume el origen y el espíritu de la fundación. No necesita reproducir toda esta ficha.

## Entrenamientos

| Disciplina | Días y horarios | Sede | WhatsApp |
|---|---|---|---|
| Vóley | Lunes, miércoles y viernes, de 19:30 a 21:30 | [Polideportivo La Jaula](https://maps.app.goo.gl/bak7Cz88cXo3cMQe6), Alto Comedero | [388 508 8440](https://wa.me/5493885088440) |
| Fútbol | Miércoles a las 21:00 | [Polideportivo Viviendas 370](https://maps.app.goo.gl/VAgMafJUb9RG7fae6), Alto Comedero | [388 312 0339](https://wa.me/5493883120339) y [388 611 1477](https://wa.me/5493886111477) |

## Cómo actualizar la web

| Si cambia… | Dónde editarlo |
|---|---|
| Horario, sede o contacto de vóley | Bloque `#primer-entrenamiento` en `index.html` |
| Horario, sede o contacto de fútbol | Bloque `#entrenamiento-futbol` en `index.html` |
| Historia o texto institucional | Bloque `#nosotros` en `index.html`; actualizar esta ficha si cambia un dato |
| Colores, tipografías o movimiento | CSS y JavaScript en `index.html`; conservar las reglas de [DESIGN.md](DESIGN.md) |
| Título, descripción o ficha de la fundación para buscadores | `<head>` de `index.html`: `<title>`, metadescripción y JSON-LD |
| Imagen para compartir o icono de pestaña | `img/preview-suri.png` (1200 × 630) y `img/favicon.png` (96 × 96) |

Confirmar horarios, mapas y números antes de cambiarlos. Los enlaces externos (mapas, WhatsApp y crédito) se abren en otra pestaña; el menú interno permanece en la misma. Al terminar, comprobar la web en móvil y con movimiento reducido.

## Antes de publicar

La ficha y la imagen social están preparadas, pero todavía falta la URL pública. Cuando esté confirmada:

1. Agregar la URL HTTPS definitiva en `rel="canonical"`, `og:url` y en el campo `url` del JSON-LD. Usar la misma dirección en los tres.
2. Cambiar `og:image` y `twitter:image` por la URL HTTPS absoluta de `img/preview-suri.png`. La imagen tiene que ser pública y accesible sin iniciar sesión.
3. Probar la página y la imagen desde el sitio publicado. Compartir el enlace para revisar la vista previa: los servicios pueden conservar en caché una versión anterior.

No usar el enlace de Maxdev, un mapa, `localhost` ni una ruta local como URL canónica de Suri Sport.

