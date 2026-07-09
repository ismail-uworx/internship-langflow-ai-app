# Cloud LLM Provider Research

## Selected Provider

This project uses **Groq Cloud** as its Large Language Model (LLM) provider.

## Why Groq?

Groq was selected because it offers:

- Free developer access
- Fast inference speeds
- OpenAI-compatible API
- Simple integration with Langflow
- Good developer documentation

---

## Why OpenAI-Compatible APIs?

Many AI providers implement the OpenAI API specification.

Using an OpenAI-compatible endpoint allows applications such as Langflow to communicate with different LLM providers using the same API format.

When switching providers, developers typically only need to update:

- API Base URL
- API Key
- Model Name

The rest of the application remains unchanged.

---

## Other Supported Providers

Langflow can also connect to providers such as:

- Google Gemini
- OpenRouter
- OpenAI

provided they offer compatible APIs or supported integrations.

---

## Conclusion

Groq provides a good balance of performance, simplicity, and free developer access, making it a suitable choice for this project.