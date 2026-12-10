---
title: Model Comparison
description: Available AI models on campusGenAI, their strengths, and when to use each one.
---

campusGenAI gives you access to multiple AI models through a single interface. This page helps you choose the right one for your task.

:::note
Model availability varies by deployment. Not all models listed here may be available in your institution's instance. Check your model selector for what's currently available. This table reflects the current lineup as of December 2026 — models change frequently.
:::

## Model comparison

<!-- Verify this table against current platform configuration before relying on it — models and capabilities change. -->

| Model | Provider | Cost | Best for | Notes |
|-------|----------|------|----------|-------|
| GPT-6.2 Sol | OpenAI | ~20x | Complex analysis, multi-step reasoning | Advanced reasoning model; includes web search and image generation tools |
| GPT-6.1 Terra | OpenAI | ~10x | Long-context work, large documents and codebases | Includes web search and image generation tools |
| GPT-5.3 Codex | OpenAI | ~25x | Code generation, debugging, software development | Specialized coding model |
| GPT-6 Luna | OpenAI | 1x | Everyday work, quick research | Fast and cost-efficient; includes web search and image generation tools |
| Claude 5.5 Opus | Anthropic | ~40x | Agentic coding, complex knowledge work | Most capable Claude option; includes web search and image generation tools |
| Claude 5.5 Sonnet | Anthropic | ~20x | Coding, reasoning, daily professional use | Strong default for complex work; includes web search and image generation tools |
| Claude 5.5 Haiku | Anthropic | ~1x | Fast, efficient chat and analysis | Lightweight Claude option; includes web search and image generation tools |
| DeepSeek V4 Pro | DeepSeek | ~10x | Advanced reasoning, coding, technical work | Open-weight flagship; includes web search and image generation tools |
| Grok 4.6 | xAI | ~15x | Fast reasoning across diverse tasks | |
| LLaMA 4 Maverick | Meta | ~2x | Multimodal (text and images), 12 languages | Open-weight model; retiring March 30, 2027 |
| Mistral Large 3 | Mistral | ~3.5x | General-purpose work, long-context comprehension | Open-weight Mixture-of-Experts model |

**Cost** shows roughly how much each model costs compared with GPT-6 Luna, the cheapest model on the platform (1x), for typical use. A ~10x model costs about 10 times as much as Luna for the same work. Cheaper models are well-suited to quick lookups and lightweight tasks; pricier models are best reserved for work that needs their extra capability. See [About these estimates](#about-these-estimates) for what can make real costs higher.

## How to choose

Use this as a starting point — the right model depends on your specific task and what's available in your deployment.

**For most tasks:** Claude 5.5 Sonnet is a strong default across writing, Q&A, analysis, and brainstorming. GPT-6 Luna is a fast, lower-cost option for everyday work.

**For quick, simple tasks:** GPT-6 Luna and Claude 5.5 Haiku are faster and lighter than their bigger siblings. Use them for short summaries, simple lookups, or anything that doesn't need deep reasoning.

**For long documents:** GPT-6.1 Terra is built for long-context work. If you're uploading a long report, policy document, or large codebase, try Terra first. Mistral Large 3 also handles long-context comprehension well at a lower cost.

**For high-stakes or complex work:** GPT-6.2 Sol and Claude 5.5 Opus are the most capable options — good for detailed analysis, nuanced writing, agentic workflows, and complex multi-step problems.

**For code:** GPT-5.3 Codex is purpose-built for software tasks. Claude 5.5 Opus handles agentic coding well, and DeepSeek V4 Pro is also strong for code and technical reasoning.

**For images as input:** LLaMA 4 Maverick is multimodal and works with both text and images, across 12 languages.

**For image generation:** GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna, the Claude 5.5 family, and DeepSeek V4 Pro all support generating images via tool use — describe what you want and the model will create it.

**For other reasoning needs:** Grok 4.6 offers fast reasoning across diverse tasks and is available in some deployments.

**For nuanced writing and prose:** Claude models tend to produce well-structured, thoughtful writing. Good for drafting reports, proposals, or detailed analysis where tone and structure matter.

## Switching models mid-conversation

You can switch models at any point using the model selector. Note that switching starts a new context — the new model doesn't have access to the previous conversation history. For tasks where you want to try different models on the same content, copy the relevant context into a new conversation rather than switching mid-thread.

## Model access

Model availability is controlled by your administrator. If a model isn't appearing in your selector that you'd like to use, contact your IT department.

## About these estimates

Cost figures are based on each model's price per token for a typical mix of input and output, and are meant for rough comparison. What you actually spend depends on how you use the model.

**Long prompts cost more.** Several models charge higher rates once a prompt passes a certain length. This happens when you include long documents, large codebases or long conversation histories. Claude 5.5 Haiku costs about 5x for prompts over 100,000 tokens, and Grok 4.6 about 30x for prompts over 200,000 tokens. The GPT models also charge more for very long prompts, above 272,000 tokens.

**Long responses cost more.** Most models charge more for the text they write than for the text you send. Work that produces long responses, such as code generation, drafting or detailed reports, will cost more than the figure suggests. This is especially true for GPT-5.3 Codex.

**A cheaper model isn't always cheaper for the task.** Some models use more steps or more internal reasoning to finish the same job, so the total cost can differ from what the per-token price implies. For high-volume work, try a few requests on two models and compare the results before you commit.

---

## Need help?

- **Get help:** [Contact us](/get-help/)
- **About campusGenAI:** [Main site](https://campusgenai.org)

Your interface may look slightly different depending on your institution's deployment.
