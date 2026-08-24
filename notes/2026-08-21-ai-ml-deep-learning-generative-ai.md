# Study Notes — AI, Machine Learning, Deep Learning, and Generative AI

**Date:** 2026-08-21
**Course:** CompTIA Tech+ (Vegas PBS / ed2go), Chapter 22 — Objective 3.5
**Status:** In progress — Phase 1 (Core IT)

## The hierarchy

```
Artificial Intelligence (broadest)
   └── Machine Learning
          └── Deep Learning (most specialized)
```

- **AI** = computer code attempting to simulate human intelligence. Doesn't specify *how* — a simple rules-based system counts.
- **Machine learning (ML)** = a subset of AI that uses statistical methods to learn from data, enabling predictions/decisions without being explicitly programmed for the task.
- **Deep learning** = a subset of machine learning that uses neural networks, particularly for image and sound analysis.

## Real-world scenario used to ground this (spam filter example)

- **Rules-based (AI, not ML):** hand-written rules like "if email contains 'lottery,' mark as spam."
- **Machine learning:** feed the system labeled examples; it statistically learns which patterns correlate with spam.
- **Deep learning:** layered neural networks catch more subtle patterns (sentence structure, phrasing, embedded images) that simpler statistical models would miss.

## Four AI application categories (Chapter 22)

1. **AI chatbots and AI assistants** — chatbots are the conversational interface; assistants (Alexa, Siri, Google Assistant) extend into task execution (weather, smart device control, data-backed suggestions).
2. **AI predictions and suggestions** — stock market analysis, weather forecasting, predictive maintenance. Trained on historical data to project forward — no new content generated.
3. **Generative AI** — creates new content: text, images, code, music. The category generating the most current attention.
   - **Content creation (text)** — essays, reports, tutoring/writing assistance, tone/style adaptation
   - **Content creation (images)** — text-to-image generation
   - **Code creation** — writing, optimizing, and debugging code

## Why this reframing matters

The original question I started this section with was "what is the most advanced operating system?" — carried over from the OS/virtualization session. This AI section reinforced the same underlying lesson: labels like "AI," "machine learning," and "deep learning" aren't a ranking from basic to advanced. They're a nesting of technique, and "advanced" only makes sense relative to a specific job the system is doing.

## Exam clue

Watch for what a question is actually describing:

| Question mentions... | Points to |
|---|---|
| "learns from data," "statistical patterns" | Machine learning |
| "neural network," "layers," image/speech/text recognition at scale | Deep learning |
| Broad description, no mention of *how* it works | AI (the umbrella term) |
| "creates new content" (text, images, code) | Generative AI |

Common trap: picking the most technical-sounding term (deep learning) when a question is really asking about output/purpose (generative AI), not underlying mechanism. Practice questions from the book confirmed this exact pattern — "automated creation of text and images for marketing" is generative AI, not deep learning or machine learning, because neither of those terms specifies content creation on its own.

## Next step

Move into application architecture and delivery (Chapter 20 continuation, Lesson 7).
