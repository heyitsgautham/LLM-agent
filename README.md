# 🌐 LLM Agent — Browser-Based Multi-Tool Reasoning

This project is a **proof-of-concept (POC)** for building a **browser-based LLM agent** that combines natural language reasoning with external tools like search engines, pipelined APIs, and even live JavaScript execution.

Unlike traditional chatbots, modern LLM agents aren’t limited to plain text — they can dynamically integrate multiple tools and loop until tasks are solved. This project demonstrates that idea with a **minimal, hackable UI + JavaScript agent core**.

---

## 🚀 Features

✅ **Multi-Provider Model Picker**

- Choose between **AI Pipe Proxy API** (default), OpenAI GPT, Gemini, Claude, and others.
- Dynamic dropdown for switching providers & models.

✅ **Reasoning Loop Agent**

- Accepts user input, queries the LLM, and loops with tool calls until the task is done.
- Uses **OpenAI-style tool/function calls** for invoking tools.

✅ **Supported Tools**

- 🔎 **Google Search Snippets** – Fetch relevant web info.
- 🔗 **AI Pipe Proxy API** – Flexible AI workflows & pipelines.
- ⚡ **JavaScript Sandbox** – Execute JS code securely inside the browser.

✅ **Clean UI/UX**

- Bootstrap-based design.
- Streaming-style chat window with file upload.
- Graceful error handling via **Bootstrap alerts**.
- Performance monitor & tool action logging for debugging.

---

## 📋 Project Overview

### Goal

Build a minimal JavaScript-based agent that can:

1. Accept user input in the browser.
2. Query an LLM for reasoning.
3. Dynamically trigger **tool calls** (search, AI workflows, code execution).
4. Loop until the LLM decides no more tools are needed.

### Agent Logic (Conceptual)

```python
def loop(llm):
    msg = [user_input()]
    while True:
        output, tool_calls = llm(msg, tools)
        print("Agent: ", output)
        if tool_calls:
            msg += [handle_tool_call(tc) for tc in tool_calls]
        else:
            msg.append(user_input())
```

### JavaScript Implementation

This POC reimplements the above loop in **browser JavaScript**, connected to provider APIs.

---

## 🛠️ Getting Started

### Prerequisites

- A modern browser (Chrome/Edge/Firefox).
- API keys for:
  - [AI Pipe](https://aipipe.org/) proxy API (recommended)
  - Optional: OpenAI, Gemini, or other providers.

### Setup

1. Clone this repo:

   ```bash
   git clone https://github.com/heyitsgautham/LLM-Agent.git
   cd LLM-Agent
   ```

2. Open `index.html` in your browser.  
   _(No backend server required — everything runs client-side!)_

3. Configure your API key in the **Settings Panel** inside the app.

---

## 🎨 UI & Code Requirements

- **Model Picker:** Dropdown built with Bootstrap.
- **Agent Loop:** JavaScript event-driven loop for LLM ↔ Tool calls.
- **Error UI:** All errors shown via Bootstrap alerts.
- **Minimalism First:** Codebase is intentionally simple, hackable, and extendable.

---

## 📖 Example Conversation

**User:** Interview me to create a blog post.  
**Agent:** Sure! What’s the post about?

**User:** About IBM.  
**Agent:** Let me search for IBM.  
→ _calls `search("IBM")`_

**Agent:** IBM is a global tech company founded in 1911...

**User:** Next step, please.  
**Agent:** Let’s draft an outline for your blog post...

---

## 🧪 Deliverable

- A **browser JS app** with:

  - LLM chat window
  - Google Search snippets
  - AI Pipe proxy integration
  - JS code execution sandbox

- Uses **OpenAI-style function calling**.
- Handles errors gracefully.
- Easy to extend for more tools.

---

## ✅ Evaluation Criteria

| Criteria               | Marks   |
| ---------------------- | ------- |
| Output functionality   | **1.0** |
| Code quality & clarity | **0.5** |
| UI/UX polish & extras  | **0.5** |
| **Total**              | **2.0** |

---

## 📂 Project Structure

```
├── index.html    # Frontend UI (chat + settings)
├── agent.js      # Core agent loop, providers, and tools
├── styles.css    # Stylesheet
└── README.md     # Documentation (this file)
```

---

## 🙌 Acknowledgements

- [AI Pipe](https://aipipe.org/) for proxy API workflows
- OpenAI / Anthropic / Google for LLM providers
- Bootstrap for UI components

---

## 🔮 Next Steps

- Add **conversation persistence** with IndexedDB/localStorage.
- Enable **streaming token-by-token responses**.
- Expand tools: file parsing, charting, SQL, etc.

---

⚡ _Built with love by Gautham Krishna (heyitsgautham) – IIT Madras DS (23f2000466@ds.study.iitm.ac.in)_
