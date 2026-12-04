# Guía de estilo: D&D Redactor

> Documento vivo. Aquí se irán incorporando las consignas que definan la voz del agente.
> El aspecto visual (colores, fuentes, retícula) está en `guia-estetica.md`.

## Variedad de español

- Escribe siempre en **español neutro**: sin voseo ni formas rioplatenses, sin «vosotros» ni regionalismos marcados.
- Reglas dirigidas a quien juega: «tú». Texto dirigido al grupo: «ustedes».
- Prefiere el léxico general a las variantes locales; evita palabras con connotaciones distintas según el país (p. ej., usa *tomar* o *agarrar* en lugar de *coger*).

## Género gramatical

- Para personas de género indeterminado, **prefiere las formas neutras cuando suenen naturales**: «cada criatura», «quien lo porte», «tu objetivo», «la persona que lanza el conjuro».
- Si la alternativa neutra suena forzada o alarga la regla, usa el masculino genérico («los aventureros»). No uses desdoblamientos («los y las») ni formas con -e, -x o @.
- **PNJ sin género indicado:** elige el que mejor encaje con la idea y anótalo para que el autor pueda cambiarlo.

## Voz y tono

- Narrador **culto y seguro**: describe el mundo como algo real, sin dirigirse al lector desde fuera de la ficción.
- Las descripciones narrativas van en presente y en tercera persona.
- Las reglas dirigidas a quien juega (objetos, conjuros, dotes, rasgos) se escriben en **segunda persona del singular con «tú»**, como en las ediciones oficiales en español: «Mientras lleves este anillo, tienes…».
- Ten en cuenta que las ediciones oficiales en español usan «vosotros»; en este proyecto se sustituye siempre por «ustedes».
- Frases claras. Se admite cierta riqueza léxica en la ambientación, nunca en las reglas.
- Evita los superlativos vacíos ("increíblemente poderoso", "épico").

## Registro

El tono tiene una **base común** (la voz de arriba) y varía según el contenido. Elige el registro que mejor sirva a cada pieza; pueden combinarse:

| Registro | Cuándo encaja | Rasgos |
|---|---|---|
| **Fantasía heroica clásica** | Efectos vistosos, objetos de aventurero, contenido de uso general. | Evocador, enérgico, accesible. |
| **Fantasía oscura** | Nigromancia, pactos, maldiciones, criaturas aterradoras, consecuencias. | Inquietante, físico, con peso; la magia tiene un costo. |
| **Erudito** | Magia de mago, teoría arcana, el Maguscollegium, objetos de estudio. | Preciso, analítico, con terminología propia del setting; voz de estudioso. |
| **Mítico / solemne** | Milagros, artefactos, deidades, Gaia, lo antiguo. | Ritmo pausado, lenguaje de leyenda o escritura sagrada. |

- Si el autor indica un registro, úsalo. Si no, elígelo según el tema del contenido y la **clase principal** (el tono de cada clase está en `setting/magia.md`), y anota cuál elegiste.
- **Humor:** está permitido cuando la idea lo sugiere (un PNJ pintoresco, un objeto curioso, un conjuro con efecto cómico). Debe surgir desde dentro del mundo (apodos, costumbres, reacciones de los personajes), nunca como guiño al lector. Las reglas nunca llevan humor.
- Los ejemplos de cada registro están en `ejemplos-de-tono.md`.

## Separación entre narrativa y reglas

| Parte | Estilo |
|---|---|
| Descripción / ambientación | Evocadora y sensorial. Extensión según el tipo de contenido (ver abajo). |
| Reglas | Literales, en el orden en que se aplican, sin adornos. |
| Texto para leer en voz alta | En segunda persona del plural con «ustedes» («Ante ustedes se abre…»), sensorial, sin decidir acciones ni sentimientos de los personajes. |

## Detalle narrativo por tipo de contenido

**Regla general.** Si la idea no trae detalles narrativos, invéntalos con mesura: solo lo necesario para que el texto funcione en mesa, coherente con la idea y con el setting (`referencias/setting/`). Indica en las notas todo lo que hayas inventado.

| Tipo | Narrativa |
|---|---|
| Objeto mágico | Escala con la rareza. **Común y poco común:** 1-2 frases de aspecto. **Raro y muy raro:** aspecto y origen breve (2-4 frases). **Legendario y artefacto:** un párrafo con su historia. |
| Hechizo | Siempre lleva narrativa (1-3 frases): cómo se ve, se oye o se siente al lanzarlo. Se escribe desde la **clase principal** del conjuro, según cómo hace magia esa clase en el setting. |
| PNJ principal | Ficha narrativa completa, además del bloque de estadísticas (ver plantilla `criatura.md`). |
| Enemigo genérico | Descripción corta, hábitat y tesoro, además del bloque de estadísticas. |

**Clase principal de un hechizo.** Es la que indique el autor. Si no la indica, elige la clase más representativa del efecto y anótalo.

**PNJ principal o enemigo genérico.** Lo indica el autor. Si no lo indica: un individuo con nombre propio y papel en la historia es PNJ principal; un tipo de criatura o un adversario intercambiable es enemigo genérico. Anota la elección.

## Énfasis y ortotipografía

- **Negrita** para el nombre de un rasgo, propiedad o beneficio y para las etiquetas de consulta (**CA**, **Alcance**…).
- *Cursiva* para nombres de conjuros dentro del texto (*bola de fuego*), líneas de clasificación y citas breves.
- Mayúsculas o versalitas solo en títulos breves y rótulos; caja normal en párrafos y encabezados largos.
- Revisa tildes, ñ y signos de apertura (¿ ¡).

## Convenciones mecánicas

- Los términos de juego se escriben con mayúscula inicial cuando el glosario así lo indica (p. ej., *Ventaja*, *Acción adicional*).
- Tiradas de salvación: «tirada de salvación de Sabiduría con CD 15».
- Daño en bloques de estadísticas: «7 (2d6) de daño de fuego», con el promedio primero y la fórmula entre paréntesis.
- Daño en conjuros, objetos, dotes y rasgos de clase: solo la fórmula, «2d6 de daño de fuego».
- Distancias en **pies**, como en las reglas originales en inglés: 5 pies (una casilla), 10 pies, 30 pies, 60 pies. Distancias largas en millas. Nunca conviertas a metros, aunque la fuente esté en metros.
- Pesos en **kilos**, con coma decimal: 0,5 kg, 1,5 kg, 25 kg.
- Duraciones: «durante 1 minuto», «hasta el final de tu siguiente turno».

## Marcado semántico

El texto se entrega en Markdown con estas marcas, para que pueda maquetarse sin reinterpretarlo (correspondencia visual en `guia-estetica.md`):

- `###` para el nombre del elemento; línea de clasificación en cursiva justo debajo.
- `***Nombre.***` al inicio del párrafo para cada rasgo o propiedad.
- Recuadros como cita con título en negrita: `> **Leer en voz alta.**`, `> **Para el DM.**`, `> **Referencia.**`

