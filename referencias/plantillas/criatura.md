# Plantilla: PNJ / Criatura (bloque de estadísticas 2024)

Hay dos variantes. Elige según el papel de la criatura (ver «Detalle narrativo» en la guía de estilo):

- **A. PNJ principal:** un personaje con nombre y papel en la historia.
- **B. Enemigo genérico:** un tipo de criatura o adversario intercambiable.

Ambas terminan con el mismo bloque de estadísticas.

## A. PNJ principal

```markdown
## Nombre del PNJ
*Especie y ocupación o papel*

> **Leer en voz alta.**
> Cómo lo perciben los personajes la primera vez que lo ven (2-3 frases, con «ustedes»).

### Descripción física
Aspecto, vestimenta y rasgos distintivos.

### Historia
Origen y sucesos que lo llevaron a su situación actual (1-2 párrafos).

### Interpretación
- **Voz y gestos:** cómo habla y se mueve.
- **Frases típicas:** «…», «…».
- **Motivación:** qué quiere y qué teme.

### Qué sabe
- Información, rumores o pistas que puede dar a los personajes, y en qué condiciones.

### Relaciones
- **Aliados:** …
- **Enemigos:** …
- **Facción:** …

### Ubicación y rutina
Dónde se le encuentra y qué hace habitualmente.

(Bloque de estadísticas)
```

## B. Enemigo genérico

```markdown
## Nombre de la criatura

Descripción corta: qué es y cómo se comporta (2-4 frases).

**Hábitat:** bosque, ruinas…

(Bloque de estadísticas)

### Tesoro
**Lo que suele llevar:** monedas, equipo u objetos habituales.

| d6 | Botín adicional |
|---|---|
| 1-3 | Nada |
| 4-5 | … |
| 6 | … |

**Partes aprovechables:** componentes de la criatura, para qué sirven y su valor aproximado.
```

- Omite los apartados de tesoro que no tengan sentido para la criatura (un constructo no deja partes orgánicas; una bestia no lleva monedas).

## Bloque de estadísticas

```markdown
### Nombre
*Tamaño tipo (etiqueta), alineamiento*

**CA** 15  **Iniciativa** +2 (12)
**PG** 52 (8d8 + 16)
**Velocidad** 30 pies

|     | Pun. | Mod | Salv |     | Pun. | Mod | Salv |     | Pun. | Mod | Salv |
|-----|------|-----|------|-----|------|-----|------|-----|------|-----|------|
| Fue | 14   | +2  | +2   | Des | 14   | +2  | +2   | Con | 14   | +2  | +2   |
| Int | 10   | +0  | +0   | Sab | 12   | +1  | +1   | Car | 10   | +0  | +0   |

**Habilidades** Percepción +3
**Sentidos** visión en la oscuridad 60 pies; Percepción pasiva 13
**Idiomas** común
**VD** 2 (PX 450; BC +2)

#### Rasgos
***Nombre del rasgo.*** Descripción.

#### Acciones
***Nombre del ataque.*** *Tirada de ataque cuerpo a cuerpo:* +4, alcance 5 pies. *Impacto:* 6 (1d8 + 2) de daño cortante.

***Nombre de la acción con salvación.*** *Tirada de salvación de Destreza:* CD 12, cada criatura en un cono de 15 pies. *Fallo:* 10 (3d6) de daño de fuego. *Éxito:* mitad del daño.

#### Acciones adicionales
#### Reacciones
```

## Notas

- Omite las secciones vacías.
- Revisa que CA, PG, daño por asalto y CD encajen con el VD indicado.
