#  Let’s break this project down step by step so you clearly see **what’s happening**, **why we do it**, and **what we achieve** ✅

---

## 🔹 What’s Happening

### **Server (`server.py`)**

1. **Create the MCP server**

   ```python
   mcp = FastMCP("DocumentMCP", stateless_http=True)
   ```

   * This sets up an MCP server named **DocumentMCP**.
   * It runs in **stateless\_http** mode (using HTTP like a REST server).

2. **Define some data (`docs`)**

   ```python
   docs = {
       "plan.md": "The plan outlines the steps for the project's implementation.",
       "spec.txt": "These specifications define the technical requirements for the equipment.",
   }
   ```

   * Think of `docs` as your "database".
   * It’s just a Python dictionary mapping **document IDs** (keys) → **document contents** (values).

3. **Expose resources**

   * **List all docs**

     ```python
     @mcp.resource("docs://documents", mime_type="application/json")
     def list_docs() -> list[str]:
         return list(docs.keys())
     ```

     * Exposes a **resource URI**: `docs://documents`
     * Returns a list of document IDs (`["plan.md", "spec.txt"]`) in **JSON format**.

   * **Get a specific doc**

     ```python
     @mcp.resource("docs://{doc_id}", mime_type="text/plain")
     def get_doc(doc_id: str) -> str:
         return docs[doc_id]
     ```

     * Exposes **templated resources**: `docs://plan.md`, `docs://spec.txt`
     * Lets the client fetch the actual content of a doc.

4. **Run the server**

   ```python
   mcp_app = mcp.streamable_http_app()
   ```

   * Starts an HTTP app using Starlette.
   * Waits for clients to send JSON-RPC requests.

---

### **Client (`client.py`)**

The client sends **JSON-RPC requests** to the server (`http://localhost:8000/mcp/`).

1. **Helper function**

   ```python
   def get_body(method: str, params: dict = {}, id: int = 1):
       return {"jsonrpc": "2.0", "method": method, "id": id, "params": params}
   ```

   * Builds a **JSON-RPC request body**.
   * Standard format: `{ "jsonrpc": "2.0", "method": ..., "id": ..., "params": ... }`

2. **List available resources**

   ```python
   response_list = requests.post(url, headers=headers, json=get_body("resources/list", id=1))
   ```

   * Asks the server: "What resources do you have?"
   * Gets back: `docs://documents`, `docs://plan.md`, `docs://spec.txt`

3. **Read a resource**

   ```python
   response_read = requests.post(url, headers=headers, json=get_body("resources/read", {"uri": "docs://documents"}, id=2))
   ```

   * Reads the contents of `docs://documents` (the list of available docs).

4. **List resource templates**

   ```python
   response_templates = requests.post(url, headers=headers, json=get_body("resources/templates/list", id=3))
   ```

   * Gets info about **templated resources** (`docs://{doc_id}`).
   * Tells the client how to fetch specific documents.

5. **Read a specific document**

   ```python
   body_read = get_body("resources/read", {"uri": "docs://plan.md"}, id=4)
   response_read = requests.post(url, headers=headers, json=body_read)
   ```

   * Reads the content of `docs://plan.md`.
   * Returns `"The plan outlines the steps for the project's implementation."`

---

## 🔹 Why We Do This

* We want a **standardized way** for clients (human apps or AI models) to fetch data from servers.
* Instead of writing **custom REST APIs**, MCP gives a **common protocol**.
* **Resources** are like "read-only APIs" that can:

  * List what’s available
  * Fetch specific data
  * Work across different servers consistently

---

## 🔹 What We Achieve

✅ **Discoverability**: Clients can ask the server what resources exist (`resources/list`).
✅ **Structured access**: Each resource has a URI (`docs://plan.md`).
✅ **Standardized**: No matter if it’s docs, database, or files — the client fetches them the same way.
✅ **AI-friendly**: AI tools can easily explore resources without needing custom code.
✅ **Simplicity**: With just a few lines, you’ve built a "mini API" for documents.

---

⚡ **Difference from your previous projects:**

* Earlier projects exposed **tools** (actions like `search_online`) — that’s "do something".
* This project exposes **resources** (data like documents) — that’s "read something".
* Tools = **actions** 🛠️, Resources = **information** 📚

---

![Resouces](resource_without_ai.jpeg)