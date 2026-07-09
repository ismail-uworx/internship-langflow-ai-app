# Provider Research

## Goal
Select a cloud LLM provider with low-friction access for Langflow demo use.

## Providers considered
- Groq
- OpenRouter
- Google / Gemini path

## Selection criteria
- easy setup
- OpenAI-compatible endpoint
- suitable for quick demo
- documentation quality

## Selected provider: Groq
Reasoning:
- OpenAI-compatible endpoint
- simple API key setup
- easy to use with Langflow/OpenAI-style components
- fast inference for demos

## OpenAI-compatible endpoint explanation
OpenAI-compatible endpoints reduce vendor lock-in and let tools reuse the same integration pattern by changing mainly the API key, base URL, and model name.