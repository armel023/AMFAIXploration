# High Level Architecture

                 Streamlit
                     │
                     ▼
             Service Layer
                     │
     ┌───────────────┼───────────────┐
     ▼               ▼               ▼

Language Document AI Vision
▼ ▼ ▼
Azure AI Azure DI Azure Vision

                     │
                     ▼

              Semantic Kernel

                     │

      Azure OpenAI / Azure AI Search

                     │

             Azure Blob Storage

---

# Principles

- Modular
- Service-oriented
- Azure-first
- Easy to extend
