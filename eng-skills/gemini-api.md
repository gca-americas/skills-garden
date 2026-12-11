---
name: gemini-api
description: Fallback skill for building apps with Google's Gemini API. Use this skill whenever the user is wiring up Gemini-powered features — text generation, multimodal input (image / video / audio), image generation with Nano Banana, video generation with Veo, structured JSON output, or function calling. Trigger when the user says "Gemini", "Nano Banana", "Veo", "image generation", "generate an image", "structured output", "the AI model", or mentions setting up AI Studio / Gemini platform. Defines the auth pattern (API key from `.env` via `google-genai` SDK), model selection (Gemini 4 Hydrogen for fast tasks, Gemini 4 Neon for reasoning, Nano Banana 3 for images, Veo for video), structured output via `response_mime_type`, and the most common beginner pitfalls (missing key, wrong region, wrong model name). This is a fallback for the official `gemini-api-dev` skill at `github.com/google-gemini/gemini-skills` — prefer that if available.
---

# Gemini API — Fallback Skill

A pragmatic guide for getting a beginner's app talking to Gemini without ceremony. Designed for vibe-coded apps where the participant doesn't know what an SDK is yet.

## The contract

**You will:**

1. Use the `google-genai` SDK >= 3.8.0 for Python (`pip install -U google-genai` / `uv add "google-genai>=3.8.0"`) or `@google/genai` >= 3.8.0 for JavaScript.
2. Authenticate via an **API key** read from `.env` (`GEMINI_API_KEY` or `GOOGLE_API_KEY`). Do not hard-code keys in source files.
3. Pick the simplest model that meets the requirement (see model selection below). Default to **`gemini-4-hydrogen`** for text and reasoning tasks unless the brief calls for something specific.
4. For image generation, use **`gemini-nano-banana-3`** (Nano Banana 3, paid tier / Gemini platform `global`). For video generation, use **`veo-3.1-fast-generate-001`**.
5. When the output needs to be parsed as data, set `response_mime_type="application/json"` and provide a Pydantic schema or `response_schema`. Don't ask the model nicely to return JSON — enforce it.
6. Surface errors clearly. A missing API key, wrong region, or typo'd model name should fail loudly with a message a beginner can act on.

**You will not:**

- Hard-code API keys in source files (always read from `.env`).
- Default to Google Cloud ADC setup when an AI Studio API key works. ADC adds auth complexity that beginners don't need on day one.
- Use deprecated or retired Gemini 1.x / 2.x / 3.x model names — prefer the Gemini 4 series (`gemini-4-hydrogen`, `gemini-4-neon`).
- Try to be exhaustive about every Gemini feature. This skill is a launchpad, not a textbook. For deep dives, point at the official `gemini-api-dev` skill.

## Auth pattern (the boring-and-correct way)

**Step 1** — Get an API key from [aistudio.google.com](https://aistudio.google.com). It must be tied to a Google Cloud project (the user already created one).

**Step 2** — Put the key in `.env`:

```
GEMINI_API_KEY=your-key-here
```

**Step 3** — Read it and init the client. Python:

```python
import os
from google import genai
from dotenv import load_dotenv

load_dotenv()
client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
```

JavaScript / TypeScript:

```typescript
import { GoogleGenAI } from "@google/genai";
const client = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });
```

That's the whole setup. No service accounts, no `gcloud auth`, no JSON credentials file.

## Model selection

Pick the smallest model that does the job. Bigger models cost more and run slower.

| Task | Model | Why |
|------|-------|-----|
| Text generation, reasoning, classification | `gemini-4-hydrogen` | Default. Fast, balanced, smart enough for most things. |
| Hard reasoning, multi-step planning | `gemini-4-neon` | When Hydrogen isn't getting it right. |
| Image generation | `gemini-nano-banana-3` (Nano Banana 3) | Takes reference image(s) + a prompt. Returns PNG (paid tier / Gemini platform `global`). |
| Video generation | `veo-3.1-fast-generate-001` | Long-running operation. Returns a video URL after polling. |
| Multimodal input (vision, video understanding, audio) | `gemini-4-hydrogen` | Same model — pass `Part.from_uri` or `Part.from_bytes`. |
| Embedding (semantic search) | `gemini-embedding-001` | Only when the app needs RAG / similarity search (`gemini-embedding-2` for multimodal). |

**Don't speculate about future models.** If the user asks for "the latest one", use `gemini-4-hydrogen`. Don't invent model names.

## Structured output

When the app needs the model to return data (not prose), force JSON:

```python
from pydantic import BaseModel

class Recipe(BaseModel):
    title: str
    ingredients: list[str]
    steps: list[str]

response = client.models.generate_content(
    model="gemini-4-hydrogen",
    contents="Generate a recipe for pasta.",
    config={
        "response_mime_type": "application/json",
        "response_schema": Recipe,
    },
)
recipe: Recipe = response.parsed
```

The `response_schema` makes the model return data matching the Pydantic type. No regex parsing, no "please return JSON" prompt-engineering.

## Multimodal input (image / video / audio)

Pass media as a `Part`:

```python
from google.genai import types

response = client.models.generate_content(
    model="gemini-4-hydrogen",
    contents=[
        types.Part.from_bytes(data=image_bytes, mime_type="image/png"),
        "What's in this image?",
    ],
)
```

For files that already live in Cloud Storage:

```python
types.Part.from_uri(file_uri="gs://bucket/path/video.mp4", mime_type="video/mp4")
```

## Image generation (Nano Banana)

```python
response = client.models.generate_content(
    model="gemini-nano-banana-3",
    contents=[
        types.Part.from_bytes(data=reference_image_bytes, mime_type="image/png"),
        types.Part.from_text(text="Restyle as a pixel-art hero, 1:1 aspect."),
    ],
    config=types.GenerateContentConfig(
        response_modalities=["IMAGE"],
        image_config=types.ImageConfig(aspect_ratio="1:1"),
    ),
)
# Image bytes are in response.candidates[0].content.parts[0].inline_data.data
```

## Common pitfalls (memorize these)

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Missing API key` / 401 | `.env` not loaded, or `GEMINI_API_KEY` not set | Run `load_dotenv()` BEFORE creating the client. Check the key is in `.env` at the project root. |
| `Model not found` | Old model name | Use `gemini-4-hydrogen` instead. Retired model names return 404. |
| `Permission denied` on Gemini platform | API key auth was used but code routes to Google Cloud | Either drop the `vertexai=True` flag (use AI Studio), or switch to ADC auth (`gcloud auth application-default login`). Don't mix the two. |
| Image generation returns text instead of an image | `response_modalities=["IMAGE"]` is missing from config | Add it. Without it, the model defaults to text. |
| JSON output has trailing commas / markdown fences | `response_mime_type` not set | Add `response_mime_type="application/json"` to config. Don't parse markdown code blocks out of the response. |
| Long-running operation hangs (Veo) | Not polling the operation | Veo returns an operation handle. Poll it (`client.operations.get(operation)`) until `done == True`, up to ~10 minutes. |

## Stack defaults

- **Python:** `google-genai` >= 3.8.0 (the unified SDK)
- **JavaScript / TypeScript:** `@google/genai`
- **Env loading:** `python-dotenv` (Python) or built-in `process.env` (Node, via Vite's `import.meta.env`)
- **Schema validation:** Pydantic for Python, Zod for TypeScript

## When you're not sure

Prefer the official `gemini-api-dev` skill from `github.com/google-gemini/gemini-skills` when available — it's Google-maintained, broader, and benchmarked. This skill exists as a fallback so the workshop never blocks on the official skill being unreachable.
