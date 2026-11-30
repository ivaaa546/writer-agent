# ✍️ Writer Agent — Asistente de Escritura e Investigación en CLI

**Writer Agent** es un asistente de escritura e investigación para terminal con arquitectura **Local-First**. Permite redactar, resumir y analizar documentos (`PDF`, `Word`, `Excel`) organizados por proyectos, manteniendo memoria persistente local y soporte multi-proveedor de IA (tanto offline como en la nube).

---

## ✨ Características Principales

- 🔒 **Privacidad Local-First:** Todos los proyectos, contexto e historial se almacenan localmente en **SQLite**.
- 📄 **Análisis Multiformato:** Lectura y extracción de contexto desde archivos PDF, DOCX y XLSX.
- 🤖 **Multi-Proveedor de IA:**
  - **Offline / Local:** Ollama
  - **Cloud:** OpenAI, Anthropic (Claude), Google Gemini
- 🔑 **Seguridad con Keychain:** Almacenamiento cifrado de API Keys directamente en el llavero del sistema operativo.
- 📁 **Organización por Proyectos:** Memoria contextual aislada por cada proyecto de escritura.

---

## 🛠️ Stack Tecnológico

- **Entorno:** CLI / Terminal
- **Base de Datos Local:** SQLite
- **Seguridad:** Integración nativa con Keychain del SO
- **Proveedores IA:** Ollama, OpenAI API, Claude API, Google Gemini API

---

## 🚀 Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ivaaa546/writer-agent.git
   cd writer-agent
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Ejecutar el asistente:**
   ```bash
   npm start
   ```
