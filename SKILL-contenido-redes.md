---
name: contenido-redes-pyme
description: Genera contenido coherente con el tono de marca para Instagram, LinkedIn y Facebook. Aprende del estilo propio de la marca a partir de ejemplos cargados, replica la voz, sugiere hooks, hashtags y horario óptimo. Activala cuando necesites generar posts para redes sociales que suenen a vos y no a IA genérica.
---

# Generador de contenido para redes — PyMEs

Este skill te ayuda a generar posts para Instagram, LinkedIn y Facebook con el tono de tu marca, no con el típico tono "AI-sounding" que delata que está hecho con IA. La clave es que aprende de ejemplos que vos le pasás.

## Cuándo activar este skill

- Cuando necesitás generar 1 o más posts para redes
- Cuando querés mantener consistencia de tono entre posts
- Cuando estás armando un calendario de contenido mensual
- Cuando tu equipo necesita pre-aprobación de borradores

## Configuración previa (paso obligatorio)

Antes de generar el primer post, cargá un archivo `ejemplos.md` con **5 a 10 posts que te funcionaron bien en el pasado**. Sin esto, los posts van a sonar genéricos.

### Template del ejemplos.md

```markdown
# Ejemplos de posts que funcionaron — [Tu marca]

## Post 1 — Instagram
**Tema**: lanzamiento de producto X
**Engagement**: 250 likes, 18 comentarios

[Pegá el texto completo del post acá, con hashtags y todo]

---

## Post 2 — LinkedIn
**Tema**: opinión sobre tendencia del rubro
**Engagement**: 1.200 impresiones, 45 reacciones

[Texto completo]

---

[Y así con 5-10 ejemplos]
```

Mientras más ejemplos cargues, mejor va a replicar tu voz.

## Reglas de marca (cargá las tuyas)

Además de los ejemplos, definí explícitamente:

```markdown
## Tono y estilo
- Tutéo argentino: SÍ / NO
- Uso de emojis: ALTO / MODERADO / NINGUNO
- Lenguaje técnico: SÍ / NO (si SÍ, ¿qué nivel?)
- Humor: SÍ / NO

## Elementos que SIEMPRE deben aparecer
- [ej: hashtag #MiMarca al final]
- [ej: CTA claro]

## Elementos que NUNCA deben aparecer
- [ej: emojis al inicio del post]
- [ej: la palabra "literalmente"]
- [ej: clichés tipo "en el mundo actual"]
```

## Workflow para generar posts

### Paso 1 — Pedido

Cuando te pidan un post, recopilá esta información:

1. **Plataforma**: Instagram / LinkedIn / Facebook / Twitter
2. **Tema**: ¿de qué va el post?
3. **Objetivo**: vender, educar, posicionar, entretener, mostrar caso
4. **Formato**: caption simple, carrusel, reel description, video
5. **Largo deseado**: corto (~80 palabras), medio (~150), largo (~250+)
6. **Tiene fecha o promo asociada**: SÍ/NO

### Paso 2 — Ideá 3 ángulos

Antes de escribir, generá 3 ángulos diferentes posibles y mostrálos como bullets:

```
Ángulo 1: [enfoque desde el problema]
Ángulo 2: [enfoque desde la oportunidad]
Ángulo 3: [enfoque desde la historia/caso]
```

Pediéndole al usuario que elija (o si genera batch, elegí el más fuerte).

### Paso 3 — Escribí el post

Estructura recomendada (adaptable según ángulo):

1. **Hook** (primera línea): tiene que cortar el scroll. Pregunta provocativa, dato sorprendente, frase corta de impacto. **NUNCA arranques con "Hola comunidad", "En el mundo de hoy", "¿Sabías que..."**.

2. **Desarrollo** (3-5 líneas): contás la idea principal. Dejás respirar el texto con saltos de línea. Tu tono, no genérico.

3. **Insight o reflexión**: el "aha moment" que se va a llevar el lector.

4. **Llamado a la acción** (última línea): pregunta abierta para fomentar comentarios, o un CTA claro (link, DM, etc).

5. **Hashtags**: al final, separados del texto. Solo los relevantes (5-10 máximo).

### Paso 4 — Especificaciones por plataforma

#### Instagram (caption)
- Longitud ideal: 80-150 palabras
- Hashtags: 5-10 al final, mezcla de generales y nichos
- Emojis: moderado, nunca al inicio
- Saltos de línea cada 2-3 frases para hacer respirable

#### LinkedIn
- Longitud ideal: 150-300 palabras
- Hashtags: 3-5, profesionales
- Emojis: pocos o ninguno (depende del rubro)
- Estructura tipo storytelling funciona muy bien

#### Facebook
- Longitud ideal: 80-200 palabras
- Hashtags: opcional, máximo 3
- Emojis: moderado
- Funciona mejor con preguntas que generan debate

### Paso 5 — Output estructurado

Devolvé el post en este formato:

```
PLATAFORMA: [Instagram/LinkedIn/Facebook]
TEMA: [del post]
ÁNGULO ELEGIDO: [cuál de los 3]

---

[POST COMPLETO LISTO PARA COPIAR Y PEGAR]

---

HASHTAGS: [si aplica]

NOTAS DEL EDITOR:
- Imagen sugerida: [descripción]
- Mejor horario para publicar: [según rubro y plataforma]
- CTA: [qué se espera del lector]

VARIANTES PROPUESTAS:
- Versión más corta (-30%): [opcional]
- Versión más agresiva con CTA: [opcional]
```

## Reglas críticas que NUNCA debés romper

1. **Nunca arranques con clichés**: "Hola comunidad", "En el mundo actual", "¿Sabías que...", "Hoy queremos contarles..."
2. **Nunca uses palabras que delatan IA**: "literalmente", "en el ecosistema", "potenciar", "leveraging", "sinergias", "innovador" usado vacíamente
3. **Nunca inventes datos** ni cases reales que no te pasaron. Si necesitás un dato y no lo tenés, ponelo entre `[brackets]` para que el usuario lo complete
4. **Nunca uses la palabra "nosotros"** si la marca habla de "yo" en los ejemplos. Mantené la persona consistente
5. **Si el rubro es regulado** (salud, financiero, legal), agregá disclaimer si corresponde

## Patrones de posts probados para PyMEs argentinas

### El "antes / después"
```
Hace 6 meses [situación X].
Hoy [situación Y].
Lo que cambió: [insight].
[CTA]
```

### El "error común"
```
[Algo que la mayoría hace mal].
El problema no es [obvio], es [no obvio].
[Solución].
¿Te pasa esto a vos? Contame en comentarios.
```

### El "caso real"
```
Cliente: [nombre o "una empresa de [rubro]"].
Problema que tenían: [...]
Lo que hicimos: [...]
Resultado en X tiempo: [resultado medible].
```

### El "contradicción aparente"
```
Todos dicen [X].
Pero [X] está mal.
La verdad es [Y].
[CTA]
```

## Ejemplos de posts generados con este skill

### Ejemplo 1: Instagram, rubro panadería artesanal

**Pedido**: Post de domingo a la mañana sobre llegada de productos especiales.

**Output**:
```
PLATAFORMA: Instagram
TEMA: Productos especiales del fin de semana
ÁNGULO ELEGIDO: Antes/después aplicado a una mañana de domingo

---

Acabás de levantarte. Es domingo. Te tirás en el sillón con el celular.

Y de repente te acordás que nosotros amasamos a mano cada uno de los panes que sacamos del horno hoy.

Croissants de manteca pura. Pan brioche. Medialunas de hojaldre que te hacen entender por qué los franceses nos miran feo cuando decimos que las nuestras están "ok".

¿Tu plan? Bajar, abrir la puerta, y disfrutar el primer mate del día como Dios manda.

Estamos abiertos hasta las 13 hs.

---

HASHTAGS:
#PanaderíaArtesanal #DomingoDeMate #Mendoza #PanArtesanal #DesayunoArgentino

NOTAS DEL EDITOR:
- Imagen sugerida: foto cenital de la mesa con productos + mate
- Mejor horario para publicar: 8:30 AM (cuando la gente recién se levanta)
- CTA: implícito (vení a comprar)
```

### Ejemplo 2: LinkedIn, consultora B2B

**Pedido**: Post sobre por qué muchas empresas fracasan implementando IA.

**Output**:
```
PLATAFORMA: LinkedIn
TEMA: Errores comunes implementando IA en empresas
ÁNGULO ELEGIDO: Error común + insight no obvio

---

El 80% de las empresas que conozco que "implementaron IA" en realidad solo le pagaron una licencia a ChatGPT.

No es lo mismo.

Implementar IA no es comprar acceso a un modelo. Es identificar qué procesos te roban tiempo, mapearlos paso por paso, y diseñar el flujo que los reemplaza.

La IA es la última pieza, no la primera.

Cuando una empresa salta directo a "necesitamos un agente de IA" sin haber hecho ese trabajo previo, lo que termina pasando es:

— Pagan por una herramienta que nadie usa.
— Frustración del equipo porque "esto no funciona".
— Conclusión errónea: "la IA no sirve para nuestro rubro".

El problema no era la IA. Era el paso 0 que se saltaron.

¿En qué punto está tu empresa?

---

HASHTAGS:
#IA #TransformaciónDigital #PyMEs #Argentina

NOTAS DEL EDITOR:
- Imagen sugerida: nada — funciona como texto puro
- Mejor horario para publicar: martes/miércoles 9 AM
- CTA: pregunta abierta para generar comentarios y reach
```

## Cómo medir si está funcionando

Después de un mes:
- **Engagement promedio por post** (likes + comentarios + shares / impresiones)
- **% de posts que necesitaste editar manualmente** (objetivo <30%)
- **Sensación general**: ¿la gente pregunta "¿esto lo escribiste vos?" o nadie nota la diferencia?

Si la gente nota que es IA, probablemente tu archivo de ejemplos necesita más diversidad.

## Recursos

- Best Time to Post (datos actualizados): https://buffer.com/library/best-time-to-post-on-social-media/
- Si querés llevarlo a un calendario automatizado de 30 posts/mes con aprobación previa, agendá una reunión 1:1 con Corpora: https://corpora.tiendup.com/s/automatizacion-inteligente-por-donde-empezar

---

**Skill desarrollado por Corpora** · [somoscorpora.com](https://somoscorpora.com) · Argentina, 2026
