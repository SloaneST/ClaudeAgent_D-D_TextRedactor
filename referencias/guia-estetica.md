# Guía de maquetación para materiales de D&D 5.5e

Usa esta guía al diseñar PDFs, documentos editables y materiales para mesa. Toma como referencia las convenciones editoriales del Player’s Handbook y el Dungeon Master’s Guide de 2024, el Monster Manual de 2025 y suplementos asociados como The Crooked Moon. Los colores, tamaños y familias tipográficas de esta guía son elecciones de maquetación propias, inspiradas en las muestras públicas.

## Cómo aplicar la guía

- Aplica el diseño al contenido y al formato pedidos. Si hay una plantilla aprobada para la serie, conserva su retícula, jerarquía y componentes.
- Trata el texto entregado como fuente de contenido. Conserva los nombres, cifras, niveles y efectos mecánicos durante la maquetación. Señala posibles erratas aparte cuando la tarea sea exclusivamente visual.
- En Claude, estructura el contenido con encabezados, tablas y énfasis semántico. Si el formato de salida es Markdown, especifica las decisiones visuales que dependan del renderizador.
- En Claude Code, reutiliza la plantilla y el sistema de exportación del proyecto cuando existan. Define los colores y fuentes como estilos compartidos para que todas las fichas de la serie puedan actualizarse juntas.
- Esta guía cubre el aspecto visual. La voz y la redacción están en `guia-de-estilo.md`, la terminología en `glosario.md` y la estructura detallada de cada tipo de contenido en `plantillas/`. Si algo entra en conflicto, la plantilla manda sobre el orden de los elementos y esta guía sobre su aspecto.

## Paleta

| Función | Color | HEX | Aplicación |
|---|---|---|---|
| Papel | Marfil cálido | `#F7F3E9` | Fondo general. |
| Tinta | Carbón | `#252120` | Prosa, reglas, etiquetas y valores. |
| Acento principal | Borgoña | `#752B35` | Títulos y divisores de sección. |
| Ornamento | Ocre apagado | `#A38150` | Bordes, filetes y detalles gráficos. |
| Fondo secundario | Arena suave | `#EDE4D4` | Recuadros y filas alternas. |
| Fondo técnico | Gris lavanda | `#E7E3ED` | Bloques de estadísticas y paneles de referencia. |
| Acento temático | Rojo óxido | `#963F32` | Aperturas, citas o viñetas de fantasía oscura. |

Usa marfil y carbón como base. Elige borgoña como acento general o rojo óxido como acento para terror. Reserva el ocre para detalles gráficos. Acompaña los cambios de color con rótulos o peso tipográfico para que cada bloque se reconozca también en escala de grises.

## Tipografía y escala

| Función | Fuente principal | Alternativas | Punto de partida para impresión |
|---|---|---|---|
| Título principal o apertura | Cinzel Semibold | Cormorant Garamond Semibold | 24–32 pt |
| Encabezado de sección | Source Serif 4 Semibold | Crimson Pro Bold | 14–18 pt |
| Nombre de rasgo | Source Serif 4 Semibold | Crimson Pro Bold | 11–13 pt |
| Cuerpo | Source Serif 4 Regular | Alegreya o EB Garamond | 10,5–11,5 pt, interlineado de 1,30–1,40 |
| Tablas, etiquetas y pies de imagen | Source Sans 3 | IBM Plex Sans | 9–10 pt |

- Reserva las mayúsculas o versalitas para títulos breves y rótulos. Usa caja normal en párrafos y encabezados largos.
- Marca con **negrita** el nombre de un rasgo o una etiqueta de consulta. Usa *cursiva* para nombres de conjuros, líneas de clasificación y citas breves.
- Verifica tildes, ñ, signos de apertura y símbolos de juego. Si una fuente se sustituye durante la exportación, revisa cortes y espacios con la fuente realmente utilizada.

## Cifras y fórmulas

- Expresa las distancias en pies (5 pies, 30 pies, 60 pies) y las distancias largas en millas, como en las reglas originales en inglés. Los pesos van en kilos (0,5 kg, 25 kg). Usa coma decimal cuando haya decimales.
- No partas entre líneas una cifra y su unidad («30 pies»), ni el promedio y la fórmula del daño («7 (2d6)»), ni una abreviatura y su valor («CA 15», «CD 13»). Usa espacios de no separación en la exportación.
- Alinea a la derecha o al centro las columnas numéricas de las tablas y de la fila de características del bloque de estadísticas (puntuación, Mod, Salv).

## Marcado semántico en Markdown

El texto que entrega el redactor llega en Markdown. Al maquetarlo, cada marca se traduce así:

| Marca en Markdown | Componente en la maqueta |
|---|---|
| `#` / `##` | Título de apertura / encabezado de sección (borgoña). |
| `###` | Nombre del elemento: objeto, conjuro, criatura, dote, rasgo de subclase. |
| `*Línea en cursiva*` bajo el nombre | Línea de clasificación. |
| `***Nombre.***` o `**Nombre.**` al inicio de párrafo | Nombre de rasgo o propiedad. |
| `> **Leer en voz alta.**` | Recuadro de texto para leer en voz alta (fondo arena). |
| `> **Para el DM.**` | Recuadro de consejo o ejemplo (fondo arena). |
| `> **Referencia.**` | Panel de datos de consulta (fondo lavanda). |
| Bloque de estadísticas completo | Panel lavanda con filetes ocre. |

## Composición de página

- **Retícula.** Usa dos columnas para reglas densas en páginas completas. Como punto de partida para A4 o Carta, usa márgenes de 16–20 mm y una separación de 5–7 mm. Una sola columna sirve para fichas breves y páginas que se leerán principalmente en pantalla.
- **Apertura.** Combina un título dominante, una línea breve de ambientación si el contenido la requiere y una ilustración cuando haya arte disponible. Puedes dar a la imagen o a una tabla amplia el ancho de página.
- **Recuadros.** Usa fondo arena para ejemplos y consejos. Identifica con un título breve los recuadros de «Para el DM» o «Leer en voz alta». Reserva el fondo lavanda para datos de consulta.
- **Tablas.** Usa encabezados claros, filas alternas suaves y cifras alineadas. En tablas de más de una página, repite el encabezado. Mantén cada fila unida.
- **Ornamentos y navegación.** Aplica filetes finos, viñetas o iconos cuando marquen una división o identifiquen una categoría. En documentos largos, incluye número de página y nombre de capítulo o sección.
- **Ilustración.** Prioriza el arte que identifica una clase, criatura, conjuro o lugar. Usa un pie cuando aporte contexto o crédito. Mantén la prosa sobre un fondo uniforme.

## Estructuras por tipo de material

| Material | Orden de lectura |
|---|---|
| **Objeto mágico** | Nombre → *tipo, rareza y sintonización* → descripción breve → propiedades en negrita, en el orden en que se usan → cargas y recuperación. |
| **Dote** | Nombre → *categoría y requisito* → frase de concepto, si la hay → beneficios en negrita. |
| **Subclase** | Nombre → clase base y ambientación breve → rasgos en orden de nivel → tablas asociadas junto al rasgo que las usa. Plantilla de encabezado: **Nivel 3 — Nombre del rasgo**. |
| **Conjuro** | Nombre → *nivel y escuela* → **Tiempo de lanzamiento**, **Alcance**, **Componentes** y **Duración** → efecto → escalado, cuando corresponda. |
| **Criatura o PNJ con estadísticas** | Nombre → clasificación → datos principales de combate → características, modificadores y salvaciones → rasgos → acciones, acciones adicionales y reacciones que figuren en el contenido. |
| **Aventura o encuentro** | Lugar o escena → situación para el DM → texto para leer en voz alta, si existe → pistas, tiradas o consecuencias → referencias y recompensas, cuando correspondan. |
| **Entrada de ambientación** | Nombre → párrafo de contexto → secciones temáticas → recuadro con hechos de consulta si facilita el uso en mesa. |

La estructura detallada de cada material, con ejemplos de formato, está en `plantillas/`.

## Revisión de la entrega

1. Confirma que cada elemento del texto original aparece en la pieza y que las reglas conservan sus valores.
2. Revisa que títulos, etiquetas y cifras importantes se reconozcan al hojear. Comprueba que el color, el peso y el espaciado tengan un uso consistente.
3. Revisa la salida renderizada, especialmente los saltos de página, el orden de lectura entre columnas, las filas partidas, los caracteres especiales y el contraste a tamaño real.
4. Si entregas un PDF, comprueba que el texto se pueda seleccionar y buscar.

## Referencias visuales

- [Player’s Handbook de 2024 — fotos del interior y páginas de subclases](https://www.gamesradar.com/tabletop-gaming/forget-classes-my-favorite-thing-about-the-dandd-2024-players-handbook-is-its-art/)
- [Dungeon Master’s Guide de 2024 — ilustración, cartografía y tablas](https://www.polygon.com/review/477470/dungeon-masters-guide-2024)
- [D&D Beyond — vista previa del bloque de estadísticas del Monster Manual](https://www.dndbeyond.com/posts/1890-preview-the-new-stat-block-design-in-the-2024)
- [D&D Beyond — estructura de las descripciones de conjuros](https://www.dndbeyond.com/sources/dnd/br-2024/spell-descriptions)
- [The Crooked Moon — muestra de la edición para las reglas de 2024](https://d1vzi28wh99zvq.cloudfront.net/pdf_previews/523939-sample.pdf)
- [Ghostfire Gaming — vista previa de Grim Hollow: Player’s Guide, con subclases desde 4:23](https://www.youtube.com/watch?v=MTo6mN5Gbt4&t=263s)
