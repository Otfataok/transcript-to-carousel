# Transcript-to-Carousel

A model-agnostic editorial skill for transforming long-form transcripts into compelling Instagram carousel copy.

## What it does

Transforms raw transcripts, interviews, podcasts, articles, and long-form text into coherent, engaging, slide-by-slide carousel scripts.

Unlike basic carousel templates, this skill focuses on editorial decisions before writing the final copy.

## Core workflow

1. Extract meaningful ideas, arguments, examples, and insights.
2. Select a strong editorial angle.
3. Develop and select a compelling hook.
4. Build a coherent narrative.
5. Write slide-by-slide copy in the requested tone of voice.
6. Review and refine the final result.

## Design principles

- Source fidelity over sensationalism.
- Meaningful hooks over clickbait.
- Narrative coherence over rigid templates.
- Clear instructions suitable for different LLM capabilities.
- No external APIs, scripts, or platform dependencies.
- Text-only output, ready for a separate design workflow.

## Installation

Download [SKILL.md](./SKILL.md) and add it to your LLM instructions, agent skills, or system prompt.

No additional dependencies are required.

## Usage

Provide a transcript or long-form text together with any optional preferences, such as target audience, tone of voice, language, or carousel length.

Example:

> Transform the following transcript into an Instagram carousel. Use an expert but conversational tone. Prioritize original insights, a compelling hook, and logical storytelling.

## Compatibility

Designed to be model-agnostic. Can be used with GPT, Claude, Gemini, DeepSeek, Qwen, Llama, and other instruction-following language models.

Actual performance depends on model capabilities and available context length.

## Research and validation

The skill combines editorial principles, content repurposing practices, and insights from published social media research.

It does not claim to guarantee virality.

Comparative evaluation across different language models is planned. Performance improvements have not yet been independently validated.

## Version

Current version: 1.1

## License

MIT
