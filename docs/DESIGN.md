# DESIGN · Fundación Suri Sport Jujuy

## La idea

Una cancha abierta a la comunidad: identidad nocturna y de alto contraste como el escudo, con la información práctica al alcance. La bienvenida presenta la actividad; las escenas deportivas muestran cómo sumarse y **Nosotros** cierra con el origen de la fundación y su propósito. Los datos institucionales y operativos se mantienen en [SURI.md](SURI.md).

## Colores

| Nombre | Valor | Uso |
|---|---|---|
| Noche | `#0c0b10` | Fondo general y texto sobre rellenos de acento |
| Encuentro | `#16151d` | Fondo de la bienvenida |
| Cal | `#fafafa` | Titulares y texto principal |
| Humo | `#b4b4c2` | Textos secundarios |
| Magenta Suris | `#ff007a` | Inicio, Nosotros y loader |
| Dorado Cancha | `#f4c84a` | Fútbol y cursor Cabrita |
| Cian Eléctrico | `#00e5ff` | Vóley y cursor Betooo |
| Línea | Cal al 12 % | Bordes y divisores |

Cada contexto usa un acento. Las entradas deportivas cambian el fondo y el acento al llegar. El indicador del menú, el progreso superior y la barra de desplazamiento toman el color del destino desde el clic.

## Tipografías

- **Barlow Condensed**: titulares de bienvenida y entradas a las disciplinas.
- **Plus Jakarta Sans**: textos, títulos de entrenamiento, contenido de las fichas y sección institucional. La parte acentuada de los títulos de entrenamiento va en itálica.
- **JetBrains Mono**: etiquetas breves de los cursores y del puntero.

Las fuentes están incluidas en el HTML para conservar el funcionamiento sin conexión.

## Composición

- Bloques redondeados de alto limitado por el viewport, con márgenes exteriores y espacio interior. Si la pantalla necesita más espacio, se adapta el contenido: no se recortan datos ni se agrega una barra de desplazamiento dentro del bloque.
- Grilla sutil con desvanecido hacia los bordes. La bienvenida mantiene texto y escudo en columnas en escritorio.
- Línea de tiempo con hitos alternados en escritorio y en una columna en móvil. Las filas crecen según el contenido. Los badges son píldoras; sus centros se alinean con los nodos.
- **Nosotros** es el cierre institucional y contiene el pie con la atribución a Maxdev.

## Movimiento

- **Apertura:** cae el escudo y el magenta cubre la pantalla antes de revelar la bienvenida.
- **Bienvenida:** «encuentra» usa scramble. Los cursores con nombre recorren la escena y se pausan fuera de vista. La línea de «Baja despacio» se anima solo mientras es visible.
- **Entradas deportivas:** la pregunta hace scramble antes de que la gota cian o dorada caiga y cambie la paleta.
- **Entrenamientos:** el bloque sube sobre su antesala. El revelado empieza un poco después del centrado y responde al scroll en ambas direcciones; al final queda un tramo breve para leer.
- **Pasajes horizontales:** Inicio → Vóley y entrenamiento de fútbol → Nosotros, con un margen visible entre paneles.
- **Nosotros:** dos líneas se acercan y revelan el texto. Con **Reducir movimiento**, las escenas conservan el orden vertical y la información se muestra sin desplazamientos animados.

## Recursos gráficos

- `img/logo.png`: escudo provisto como identidad de la fundación.
- `img/whatsapp.svg`: icono para los botones de contacto.
- `img/preview-suri.png`: tarjeta social de 1200 × 630 px, compuesta con el escudo, la paleta y las fuentes del sitio.
- `img/favicon.png`: icono de pestaña derivado del escudo.

## Reglas

1. Una idea por bloque y un gesto protagonista; las animaciones no deben ocultar información necesaria para participar.
2. Sobre rellenos magenta, cian o dorado, usar texto Noche.
3. Los enlaces internos recorren la página; los externos abren otra pestaña.
4. El cursor personalizado no se usa en dispositivos táctiles.
5. Conservar el HTML como archivo único con CSS, JavaScript y fuentes embebidos. Las imágenes se mantienen en `img/`.

