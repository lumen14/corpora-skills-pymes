# Corpora Skills 🚀

> Skills curadas por **Corpora** para potenciar tu PyME con Claude.

Estas skills están pensadas para PyMEs y profesionales independientes argentinos. Resuelven procesos concretos que vimos repetirse en cientos de empresas: atención al cliente, procesamiento de facturas, y generación de contenido para redes.

## ¿Qué son las skills?

Las skills son módulos que extienden las capacidades de Claude. Una vez instaladas, Claude las activa automáticamente cuando detecta que la tarea las necesita. Es la forma estándar y oficial (Anthropic + OpenAI desde diciembre 2025) de darle "superpoderes" a tu asistente de IA.

**Funcionan en**: Claude.ai (planes pagos), Claude Code, Claude API, OpenAI Codex CLI, Gemini CLI y otros agentes compatibles con el formato `SKILL.md`.

## Skills disponibles

| Skill | Para qué sirve |
|---|---|
| [`atencion-clientes`](./atencion-clientes) | Sistema de atención al cliente vía WhatsApp/email/chat. Clasifica mensajes, responde con tono argentino, deriva los importantes |
| [`procesador-facturas`](./procesador-facturas) | Extrae datos de facturas argentinas (A/B/C/M) en JSON listo para Excel o sistema contable |
| [`contenido-redes`](./contenido-redes) | Genera posts para Instagram/LinkedIn/Facebook con tu tono de marca, no genérico |

## Cómo instalarlas

### Opción 1 — Para usar en Claude.ai (más fácil)

1. **Cloná o descargá este repo**:
   ```bash
   git clone https://github.com/lumen14/corpora-skills-pymes.git
   ```
2. En Claude.ai, andá a **Settings → Capabilities → Skills**
3. Click en **Upload skill** y subí la carpeta de la skill que quieras (`atencion-clientes/`, `procesador-facturas/`, etc.)
4. La skill queda activa para todas tus conversaciones

### Opción 2 — Para Claude Code

```bash
# Cloná en tu carpeta de skills personales
git clone https://github.com/lumen14/corpora-skills-pymes.git ~/.claude/skills/corpora

# O instalá una skill puntual
mkdir -p ~/.claude/skills
cp -r corpora-skills/atencion-clientes ~/.claude/skills/

# Reiniciá Claude Code
claude --debug
```

### Opción 3 — Para Claude API

```python
# Subí cada skill como un archivo de contexto
import anthropic

client = anthropic.Anthropic()

with open('atencion-clientes/SKILL.md', 'r') as f:
    skill_content = f.read()

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    system=skill_content,  # La skill va como system prompt
    messages=[
        {"role": "user", "content": "Llegó este mensaje de cliente: ..."}
    ]
)
```

## Cómo usarlas

Una vez instaladas, las skills se activan **automáticamente** según el contexto. No tenés que invocarlas explícitamente. Por ejemplo:

- Si le pegás un mensaje de cliente a Claude → activa `atencion-clientes`
- Si le pasás una foto de factura → activa `procesador-facturas`
- Si le pedís "armame un post de Instagram sobre X" → activa `contenido-redes`

Cada skill tiene un archivo `SKILL.md` con las instrucciones detalladas y los ejemplos. Antes de usar la primera vez, **leé ese archivo** porque algunas requieren configuración previa (por ejemplo, cargar tu FAQ para atención al cliente).

## ¿Qué viene con este repo?

Cada skill incluye:

- **`SKILL.md`** — instrucciones, workflow, reglas críticas y ejemplos
- Templates de archivos auxiliares cuando aplican (ej: `FAQ.md` para atención al cliente)
- Ejemplos reales de output esperado

Todas las skills tienen documentación completa, sin "stubs" ni placeholders.

## ¿Por qué son útiles?

Porque están pensadas desde la realidad de una PyME argentina:

- **Tono argentino real** (vos, tutéo, no español neutro)
- **Procesos administrativos AR** (facturas A/B/C, CUIT, monotributo)
- **Patrones probados** (las usamos con clientes reales, no son teóricas)
- **Output estructurado** (listo para integrar con Excel, Google Sheets, sistemas contables)

## Dudas, sugerencias, contribuciones

- 📧 Email: hola@somoscorpora.com
- 🌐 Web: [somoscorpora.com](https://somoscorpora.com)
- 💼 LinkedIn: [Ariadna Luján Martínez](https://linkedin.com/in/ariadnaluján)

¿Querés que te acompañemos a implementarlas en tu empresa? Agendá una reunión 1:1: 
[corpora.tiendup.com/s/automatizacion-inteligente-por-donde-empezar](https://corpora.tiendup.com/s/automatizacion-inteligente-por-donde-empezar)

¿Querés ir más profundo y aprender a crear tus propias skills? Workshop Nivel 2:
[corpora.tiendup.com/e/workshop-ai-nivel-2-construi-agentes-de-ia-sin-programar](https://corpora.tiendup.com/e/workshop-ai-nivel-2-construi-agentes-de-ia-sin-programar)

## Licencia

MIT License — usá las skills libremente en tu empresa, modificalas, compartilas. Solo te pedimos que si las publicás reformuladas, mantengas la atribución a Corpora.

---

**Hecho con 💜 desde Mendoza, Argentina**

[![Corpora](https://img.shields.io/badge/Corpora-Argentina-42E59F?style=for-the-badge)](https://somoscorpora.com)
