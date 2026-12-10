---
title: Using Agents
description: Create and use AI agents on campusGenAI — custom instructions, model selection, and use cases.
---

## What are agents?

Agents are AI assistants pre-configured with specific instructions, a chosen model, and optionally tools, skills, and reference files. Instead of writing a detailed prompt every time you do a recurring task, you configure an agent once and reuse it.

An agent configuration includes:

- **Instructions**: How the agent should behave, what tone to use, what to include or exclude
- **Model**: Which AI model the agent uses
- **Tools** (optional): Capabilities from the Tool Library, such as file search, web search, or image generation
- **Skills** (optional): Reusable sets of instructions for specific tasks
- **Files** (optional): Reference documents the agent can draw from in every conversation

## Creating an agent

1. Select **Agents** in the left sidebar. The agent builder opens with **Create New Agent** at the top.
2. Fill in the basics:
   - **Agent name** and **What this agent does**: something descriptive, such as "Grant Writing Assistant"
   - **Model**: choose based on the task. See [Model Comparison](/models/model-comparison/).
   - **Category**: where the agent appears in the Agent Center
   - **Agent instructions**: how the agent should behave (see [Writing good instructions](#writing-good-instructions))
3. Add **tools** and **skills** if the agent needs them (see below).
4. Optionally, add a **support contact** name and email so people using a shared agent know who to ask.
5. Select **Create**.
6. To give the agent reference files, add them under **File context** after it's created.

<img src="/platform/agents/agent-builder.png" alt="The agent builder panel with fields for name, model, category, instructions, tools, skills, file context, and support contact" width="300" />

To reuse this setup as a starting point for other agents, turn on **Save as Template**.

### Tools and the Tool Library

Select **Add** next to **Tools** to open the **Tool Library**, then select the tools you want. They include:

- **File Search**: turns uploaded files into a searchable knowledge base (see [Adding files](#adding-files))
- **Artifacts**: shows output such as diagrams, web pages, and formatted documents in a side panel (see [Artifacts](#artifacts))
- **Google**: searches the web for current information
- **OpenAI Image Tools**: generates and edits images
- **Wolfram** and **Calculator**: math and computation
- **document-generator**: creates PDF, Word, and CSV files (see [Generating documents](#generating-documents))

Use the categories on the left (**Native**, **Tools**, **MCP servers**, **Actions**) or the search box to find a tool. Available tools vary by deployment.

![The Tool Library, listing Artifacts, File Search, document-generator, Google, OpenAI Image Tools, Wolfram, and Calculator](/platform/agents/tool-library.png)

### Skills

Skills are reusable sets of instructions for specific tasks, such as working with spreadsheets or producing a one-page brief. Under **Skills**, choose:

- **Off**: the agent uses no skills.
- **All**: the agent can use every available skill.
- **Selected**: only the skills you pick. Select **Add skill** to choose them.

### Adding files

There are two ways to give an agent reference documents:

- **File context**: the agent gets the full content of these files. Best for a few short documents, such as a style guide or a policy. You can add files only after the agent is created.
- **File Search** (a tool in the Tool Library): the agent searches your files and retrieves only the most relevant passages. Best for large documents or many files.

### Advanced settings

Select **Advanced** at the bottom of the builder for more options. These include the maximum number of steps the agent can take, and ways to have it work with other agents: **Subagents** (beta), **Handoffs** (beta), and **Chain**.

## Writing good instructions

The quality of an agent depends almost entirely on its instructions. Be specific about:

- **Role:** what the agent is and who it serves
- **Tone:** formal, conversational, technical, plain language
- **Output format:** how responses should be structured — bullet points, tables, prose paragraphs
- **Constraints:** what it should and shouldn't include or do

### Example: grant writing assistant

```
You are a grant writing assistant for a social services non-profit.
When given a program description, funder requirements, or a draft section:

1. Write in clear, evidence-based language appropriate for foundation funders
2. Structure responses to match standard LOI/proposal formats unless instructed otherwise
3. Flag any claims that need supporting data or citations
4. Suggest specific language improvements, not just general feedback
5. Do not invent statistics or outcomes — ask for real data if needed

Tone: professional but not overly formal. Avoid jargon.
```

## Use cases

Common agent types across campusGenAI organizations:

- **Grant writing and LOI drafting** — pre-loaded with funder requirements or your organization's style guide
- **Board report generator** — turns program data and meeting notes into narrative summaries
- **Intake form reviewer** — checks client intake forms for completeness and flags missing information
- **Policy Q&A** — answers staff questions about internal policies, referencing uploaded policy documents
- **Meeting summarizer** — takes raw notes and produces structured summaries with action items
- **Training material creator** — generates staff training content based on your programs and workflows

## Artifacts

Artifacts let an agent display generated output in a live-rendered panel alongside the chat, rather than as plain text in the conversation. This is useful when the output is something you'd want to view, interact with, or copy — a diagram, a formatted table, a working HTML component, or a code file.

Supported output types:
- **HTML/JavaScript** — rendered as a live preview in the panel
- **React components** — interactive UI prototypes
- **Mermaid diagrams** — flowcharts, sequence diagrams, entity-relationship diagrams
- **Structured content** — tables, formatted reports, code files

### Enabling artifacts

Artifacts are enabled per agent, not globally. When creating or editing an agent, open the **Tool Library** and select **Artifacts**. Not all models render artifacts equally well. If output isn't rendering as expected, try a different model.

### Example use cases

- **Process diagram** — describe a workflow and ask the agent to generate a Mermaid flowchart
- **Data table** — paste in raw data and ask for a formatted summary table
- **Web prototype** — ask the agent to build a simple HTML/CSS layout for a page or component
- **Report template** — generate a structured document with headers, tables, and placeholder text ready to fill in

## Sharing agents

Agents you create are private by default. You can share them with specific people or make them available to everyone on your deployment.

**To share an agent:**
1. Open the agent and go to its settings
2. Choose **Share with everyone** to make it available platform-wide, or invite specific users by name or email
3. Set the permission level:
   - **Viewer** — can start conversations with the agent but cannot see or edit its configuration
   - **Advanced Viewer** — can see the agent's instructions and settings but cannot edit
   - **Editor** — can modify the agent's configuration
   - **Owner** — full control, including sharing and deletion

You can also generate a **shareable link** to send directly to someone. Links respect the permission level you set.

## Agent Center

The Agent Center is a browsable directory of agents that have been shared on your deployment. You can find it in the sidebar under **Agents**.

Use the Agent Center to:
- **Discover** agents other users have shared
- **Filter** by category, agents shared with you, agents created by you, agent templates, and more
- **Start a conversation** with any shared agent directly

Agents marked with a **registered badge** have been reviewed and endorsed — these are typically maintained by your institution or a trusted team.

## Generating documents

Agents can produce downloadable files — PDFs, Word documents (.docx), and spreadsheets (.csv) — when configured with the appropriate MCP. This is useful for agents that generate recurring reports, formatted summaries, or structured data exports that users need to save or share outside the platform.

To enable document generation, open the **Tool Library** and select **document-generator**. See [MCP & External Tools](/skills/mcp-guides/) for details.

---

## Need help?

- **Get help:** [Contact us](/get-help/)
- **About campusGenAI:** [Main site](https://campusgenai.org)

Your interface may look slightly different depending on your institution's deployment.
