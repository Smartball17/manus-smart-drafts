# Manus Smart Drafts Framework

Un framework de código abierto para convertir a **Manus** en tu asistente ejecutivo de correo definitivo. Lee tu bandeja de entrada, consulta tu base de conocimiento personal (Knowledge Base), imita tu tono de voz exacto y te prepara borradores perfectos listos para enviar.

> **Zero-Send Architecture:** Este framework está diseñado bajo un modelo de seguridad estricto. El agente **nunca** enviará un correo automáticamente. Siempre generará una tarjeta nativa (Two-Step Card) para que tú revises el borrador y pulses "Send" o "Save to drafts".

## Características Principales

- 🧠 **4-Layer Intelligence:** Busca respuestas primero en tus reglas de negocio (Layer 0), luego en el hilo del correo/Drive (Layer 1) y finalmente en la web (Layer 2).
- 🗣️ **Personal Voice Engine:** Una plantilla detallada para que Manus aprenda tus saludos, firmas, muletillas y "anti-vocabulario" (palabras que odias usar).
- 🛡️ **Seguridad Two-Step Card:** Entregas limpias. Primero un resumen/fuentes, luego la tarjeta nativa de Gmail para actuar.
- 📅 **Integración con Calendar:** Revisa tu disponibilidad y propone huecos automáticamente si te piden una reunión.
- 🏷️ **Auto-Etiquetado:** Mantiene tu bandeja limpia etiquetando lo que ya ha procesado.

---

## 🛠️ Guía de Instalación (Cómo montarlo en tu Manus)

Sigue estos pasos para instalar tu propio Smart Drafts en un proyecto de Manus.

### Paso 1: Crear el Proyecto en Manus
1. Ve a Manus y crea un nuevo Proyecto (ej. "Mi Smart Drafts").
2. Abre el archivo `PROJECT_INSTRUCTIONS.md` de este repositorio.
3. Copia el texto y pégalo en la sección **Project instructions** de la configuración de tu proyecto en Manus.

### Paso 2: Configurar los Conectores (MCPs)
Para que el agente pueda leer y preparar borradores, necesita acceso a tus herramientas.
1. En Manus, asegúrate de tener activado el conector **Gmail**.
2. Asegúrate de tener activado el conector **Google Calendar** (para que pueda proponer reuniones).
3. *(Opcional)* Activa **Google Drive** si quieres que busque documentos o PDFs para adjuntar.

### Paso 3: Instalar los Skills
Los Skills son el "cerebro" operativo del agente.
1. Pídele a Manus en el chat: *"Quiero crear dos skills nuevos basados en unos archivos que te voy a pasar."*
2. Sube el archivo `/skills/gmail-smart-drafts/SKILL.md` y dile que lo guarde como el skill `gmail-smart-drafts`.
3. Sube el archivo `/skills/my-personal-voice/SKILL.md`. **¡IMPORTANTE!** Antes de subirlo, ábrelo en tu ordenador y rellena todos los corchetes `[...]` con tu propio estilo, saludos y frases típicas. Dile a Manus que lo guarde como el skill `my-personal-voice`.

### Paso 4: Subir tu Base de Conocimiento (Project Files)
Para que Manus sepa qué vender, cómo cualificar leads o cómo responder FAQs, necesita contexto.
1. Ve a la carpeta `/project-files/` de este repositorio.
2. Abre `CONTEXTO_NEGOCIO.md` y `REGLAS_OPERATIVAS.md`, y rellénalos con la información de tu empresa.
3. Sube estos archivos a la sección **Project Files** de tu proyecto en Manus.

---

## 🚀 Cómo usarlo

Una vez configurado, simplemente abre tu proyecto "Mi Smart Drafts" en Manus y dile:

> *"Revisa mi bandeja de entrada y prepárame los borradores pendientes."*

**Lo que hará Manus:**
1. Leerá tus correos no leídos.
2. Los ordenará por prioridad (1 al 10).
3. Te preguntará por cuál empezar.
4. Leerá tu contexto de negocio y tu voz personal.
5. Te presentará el borrador en una tarjeta nativa lista para enviar.

---

## 🤝 Contribuir
Si mejoras el orquestador o creas nuevas plantillas de contexto (ej. plantillas específicas para Abogados, Inversores, Ventas), ¡abre un Pull Request!

*Basado en la arquitectura original de Samuel Martínez Ballesteros.*
