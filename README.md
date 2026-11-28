# 🏭 Industrial AI Diagnostic Assistant (Telegram RAG Bot)

## 📌 Resumen Ejecutivo
Pipeline de automatización avanzada y asistente virtual multimodal (Bot) en Telegram, diseñado para revolucionar el diagnóstico y mantenimiento eléctrico en entornos industriales (enfocado en maquinaria compleja como el Heuft InLine II IXS). 

Utilizando **Inteligencia Artificial Generativa**, procesamiento multimodal y una arquitectura **RAG (Retrieval-Augmented Generation)**, el bot permite a los técnicos de campo consultar esquemas eléctricos de cientos de páginas mediante texto, voz o fotografías, obteniendo respuestas estructuradas y accionables en cuestión de segundos.

---

## 📱 Interfaz de Usuario y Output (Telegram)
El sistema está diseñado para el piso de producción, permitiendo interacciones "manos libres" (notas de voz) o basadas en imágenes (tomando una foto de un componente dañado). 

![Telegram Bot Interface](assets/telegram_rag_bot_interface.jpg,png)

Para garantizar la utilidad en campo, la salida del bot está estandarizada en 4 secciones críticas:
1. **Identificación y Ubicación:** Equipo, TAG, función, hojas del manual y configuración de hardware (ej. Dirección ISI).
2. **Conexionado Pin a Pin y Señales:** Detalle físico de pines, cables y módulos de control.
3. **Ruta de Alimentación (Aguas Arriba):** Trazabilidad completa desde el disyuntor principal, transformadores, y fusibles, hasta el componente final, resolviendo los saltos de página (Cross-references).
4. **Checklist de Diagnóstico en Campo:** Pasos prácticos para el uso del multímetro y comprobación de protecciones.

---

## 🏗️ Arquitectura del Sistema y Flujo de Trabajo
El flujo de trabajo está orquestado mediante **n8n**, conectando múltiples tecnologías de vanguardia sin depender de código rígido.

![n8n Orchestration Workflow](assets/telegram_rag_n8n_workflow.png.png)

### Componentes Clave:
* **Motor de Extracción y Visión (Gemini Vision):** Interpreta fotografías de placas, etiquetas o TAGs físicos (ej. "P23140") extrayendo el texto clave mediante OCR + Contexto visual para iniciar la búsqueda.
* **Base de Datos Vectorial (Neon DB):** Actúa como el "cerebro documental". Los diagramas eléctricos complejos se encuentran indexados, fragmentados (chunks) y vectorizados, enriquecidos para evitar la pérdida de contexto topológico.
* **Motor de Inferencia LLM (Gemini):** Procesa la información recuperada de Neon DB y formula el diagnóstico técnico estructurado.

---

## 📈 Impacto en la Industria (Industria 4.0)
* **Reducción Drástica del MTTR:** Lo que tomaba a un técnico 30-45 minutos hojeando un manual de 300 páginas para trazar una falla de alimentación, ahora se resuelve en menos de **10 segundos**.
* **Mantenimiento Guiado:** El "Checklist de Diagnóstico" transforma un manual estático en un agente activo, elevando los estándares de seguridad y mitigando la curva de aprendizaje para técnicos junior.
* **Escalabilidad y ROI:** Arquitectura agnóstica al fabricante, replicable para empaquetadoras, llenadoras o cualquier maquinaria pesada, previniendo paros prolongados (downtime) y generando un retorno de inversión inmediato en líneas de alta velocidad.

---

## 🚀 Código y Configuración
* **n8n Workflow:** El pipeline completo de orquestación se encuentra exportado en [`telegram_rag_workflow.json`](telegram_rag_workflow.json). Puedes importarlo directamente a tu instancia de n8n para auditar la lógica de enrutamiento multimodal, extracción RAG y prompts.
