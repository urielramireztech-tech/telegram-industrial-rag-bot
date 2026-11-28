# 🏭 Industrial AI Diagnostic Assistant (Telegram RAG Bot)

## 📌 Executive Summary
An advanced automation pipeline and multimodal virtual assistant (Bot) on Telegram, designed to revolutionize electrical diagnostics and maintenance in industrial environments (focused on complex machinery like the Heuft InLine II IXS).

Leveraging **Generative Artificial Intelligence**, multimodal processing, and a **RAG (Retrieval-Augmented Generation)** architecture, the bot allows field technicians to query electrical schematics spanning hundreds of pages via text, voice, or photographs, obtaining structured and actionable responses in seconds.

---

## 📱 User Interface & Output (Telegram)
The system is designed for the shop floor, enabling "hands-free" interactions (voice notes) or image-based queries (taking a photo of a damaged component).

![Telegram Bot Interface](assets/telegram_rag_bot_interface.jpg.png)

To ensure field utility, the bot's output is standardized into 4 critical sections:
1. **Identification & Location:** Equipment, TAG, function, manual sheets, and hardware configuration (e.g., ISI Address).
2. **Pin-to-Pin Connections & Signals:** Physical breakdown of pins, cables, and control modules.
3. **Power Routing & Protections (Upstream):** Complete traceability from the main circuit breaker, transformers, and fuses down to the final component, seamlessly resolving page jumps (Cross-references).
4. **Field Diagnostic Checklist:** Practical steps for multimeter usage, LED indicator checks, and upstream protection verification.

---

## 🏗️ System Architecture & Workflow
The workflow is orchestrated using **n8n**, connecting multiple cutting-edge technologies without relying on rigid, hardcoded scripts.

![n8n Orchestration Workflow](assets/telegram_rag_n8n_workflow.png.png)

### Key Components:
* **Vision & Extraction Engine (Gemini Vision):** Interprets photographs of nameplates, labels, or physical TAGs (e.g., "P23140"), extracting key text via OCR + visual context to initiate the search.
* **Vector Database (Neon DB):** Acts as the "documentary brain." Complex electrical diagrams are indexed, chunked, vectorized, and enriched to prevent the loss of topological context between pages.
* **LLM Inference Engine (Gemini):** Processes the retrieved information from Neon DB and formulates the structured technical diagnosis.

---

## 📈 Industry Impact (Industry 4.0)
* **Drastic MTTR Reduction:** What previously took a technician 30-45 minutes flipping through a 300-page manual to trace a power failure is now resolved in under **10 seconds**.
* **Guided Maintenance:** The "Field Diagnostic Checklist" transforms a static manual into an active agent, elevating safety standards and mitigating the learning curve for junior technicians.
* **Scalability & ROI:** A vendor-agnostic architecture, replicable for packers, fillers, or any heavy machinery, preventing prolonged downtime and generating immediate ROI in high-speed production lines.

---

## 🚀 Code & Configuration
* **n8n Workflow:** The complete orchestration pipeline is exported in [`workflows/telegram_rag_workflow.json`](workflows/telegram_rag_workflow.json). You can import it directly into your n8n instance to audit the multimodal routing logic, RAG extraction, and prompt engineering.
