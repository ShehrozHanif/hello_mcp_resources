---
# 🧙 The Story of Resources in MCP

Imagine your AI agent is like a curious researcher 📚.

* In earlier MCP projects, your AI needed to use **tools** — like “read\_doc\_contents” or “edit\_document” — just like calling a function.
* But sometimes, you don’t want to ask the AI to *do* something. You just want to say:
  👉 *“Show me this document”*
  👉 *“Fetch me that JSON file”*
  👉 *“Read me the PDF”*

This is where **Resources** come in.

Resources are like **books on a library shelf** 🏛️.

* Each book has a **label (URI)** so you know how to find it (`docs://plan.md` or `file:///project/src/main.rs`).
* When the AI wants a book, it doesn’t “call a tool” — it just says: *“Fetch me the content at this URI.”*
* The MCP Server then hands over the data, nicely wrapped with metadata like `mime_type` so the AI knows if it’s text, JSON, or binary (like PDF).

---

## 🛠 How Resources Differ From Tools

* **Tools = actions** → "Do something" (edit, search, write, process).
* **Resources = data** → "Fetch something" (read-only, like GET in HTTP).

Think of Tools as **verbs** and Resources as **nouns**.

* “Edit this doc” → Tool
* “Give me the doc” → Resource

---

## 🗂️ Two Types of Resources

1. **Direct Resource**

   * Like a book that always lives on the same shelf.
   * Example: `docs://documents` → always gives you the list of doc IDs.

2. **Templated Resource**

   * Like asking the librarian for *“the book about {topic}”*.
   * Example: `docs://{doc_id}` → plug in the doc name and get its content.

---

## 🔄 Workflow (How Resources Work)

1. Client sends **resources/list** → MCP Server responds with all available resources.
2. Client sends **resources/read** with a URI → MCP Server responds with the content.
3. AI gets the data, formats it, and uses it for reasoning (e.g., summarize the PDF or rewrite a doc).

---

## 🧩 Key Impacts in This Project

* Makes **data access standardized**: AI doesn’t need a special tool to fetch docs.
* Makes AI smarter in context: like auto-complete (`@doc`) in CLI can fetch content directly.
* Fits perfectly with **RAG (Retrieval-Augmented Generation)** → where AI retrieves info before answering.

---

✅ So this README is basically saying:

* “Let’s upgrade our MCP Server to not only provide *tools* but also *resources* (like a mini knowledge base).”
* And your MCP Client will now know how to **list** resources and **read** them.

---

⚡ ### Quick Analogy to Remember:

> *Tools are like asking a chef to cook you a dish 🍳.*
> *Resources are like walking to the fridge and grabbing ingredients yourself 🥦.*

---

