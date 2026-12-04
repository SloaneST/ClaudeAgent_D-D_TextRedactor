# D&D Redactor

Subagente de Claude Code que toma ideas en bruto para *Dungeons & Dragons* 5e (edición 2024), como objetos mágicos, hechizos, PNJ, criaturas, dotes, subclases, encuentros o entradas de ambientación, y las redacta con la voz, el formato y el acabado de un suplemento profesional en español.

## Uso

Abre este repositorio en Claude Code y pide, por ejemplo:

> Usa dnd-redactor: una daga que absorbe la sombra de quien mata y da Ventaja en Sigilo durante 1 hora.

El agente devuelve el texto final y unas breves *notas del redactor*.

## Estructura

```
.claude/agents/dnd-redactor.md     Definición e instrucciones del subagente
referencias/guia-de-estilo.md      Voz, tono, convenciones y marcado semántico
referencias/guia-estetica.md       Maquetación para PDF y materiales de mesa
referencias/glosario.md            Terminología oficial 2024 en español
referencias/equilibrio.md          Criterios y tablas de equilibrio de mecánicas
referencias/ejemplos-de-tono.md    Ejemplos orientativos de cada registro
referencias/plantillas/            Una plantilla por tipo de contenido
referencias/setting/               Información del mundo de campaña (magia por clase…)
```

Para ampliar el agente a un nuevo tipo de contenido, añade su plantilla en `referencias/plantillas/`.
