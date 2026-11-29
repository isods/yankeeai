# YankeeAI Desktop (Windows) — Complete User Guide

# Version v1.0.3(current)

## What's New in v1.0.2 (2026-11-22)

### Highlights

- **Smart Multi-Turn Connector Decision Model:** Uses a lightweight local Transformer decision model so YankeeAI skips redundant Connector API calls on follow-up questions (`reuse_history`), omits tool prompts during casual chat (`no_tool`), and injects only relevant tools when new data or a shifted time scope (e.g., *"today"* to *"tomorrow"*) is requested.
- **Cleaner, Deduplicated Interface:** Unified duplicate modals (**Knowledge libraries**, **API Keys**, **Ollama Setup**, **Model Browser**) and removed unused legacy UI components for a lighter, more consistent workspace.
- **Updated Windows User Guide:** Restructured step-by-step guide with annotated screenshots covering every screen and workflow on Windows.

### Reliability & Fixes

- **Faster Startup Mounting:** Bounded the desktop startup authentication check so a slow or unresponsive backend never blocks the app window from mounting.
- **Cleaner Document Image Retrieval:** Filtered out degenerate thin image strips when retrieving visual excerpts from PDFs and Office documents.

---

## 1. What Is YankeeAI, Exactly?

YankeeAI Desktop is a Windows desktop application — a private AI workspace that runs directly on your PC instead of locking your data inside a public website. Like ChatGPT or Claude, you can ask questions, draft writing, and analyze files, while staying in full control:

- **Run offline on your Windows PC:** Download local GGUF or Ollama AI models directly to your computer so private prompts and documents never leave your machine.
- **Connect cloud models when needed:** Switch anytime to OpenAI, Google Gemini, Anthropic, or any OpenAI-compatible endpoint using your own API keys.
- **Chat with your files & websites:** Upload PDFs, Word documents, PowerPoint decks, spreadsheets, or scraped web pages and receive answers grounded with clickable citations (`[1]`, `[2]`).
- **Organize into Collections:** Group related documents into searchable topic libraries paired with dedicated embedding models.
- **Query your personal tools via Connectors (MCP):** Read local folders, Office files, local email archives, read-only PostgreSQL databases, and Google services (Gmail, Calendar, Docs, Slides).

### Who this guide is for

This guide assumes zero prior AI or programming experience. Whenever a technical word appears — such as *model*, *embedding*, or *RAG* — it is explained in plain English right where you see it and summarized in Section 2.

| Feature | What it does | Where to find it |
| --- | --- | --- |
| **Native GGUF chat** | Run local GGUF models directly on your Windows CPU/GPU without Ollama | **Settings → Models & Retrieval** / **Tools → My Models** |
| **Model Browser** | Check PC hardware fit and download GGUF (HuggingFace Hub) or Ollama models | **Tools → Model Browser** |
| **Unified My Models** | Manage **Native**, **Ollama**, and **FastEmbed ONNX** models in one table | **Tools → My Models** |
| **Files & Collections** | Upload documents (`<=100 MB`), organize topics, re-index, export/import ZIPs | Top-right **Folder icon** (**My Files**) |
| **Link Library** | Save web links, crawl sub-pages, and attach scraped page context | Composer **`+ Add → Add saved links`** |
| **RAG & Citations** | **Simple RAG (default)** or **Agent RAG**, plus per-chat Top K / Context K overrides | **Settings → Models & Retrieval** & **Conversation settings** |
| **Connectors (MCP)** | Query Gmail, Calendar, Docs, Slides, Local Files, Documents Reader, Email Files, PostgreSQL | **Settings → Connectors** & Composer **Connectors** |
| **Smart Tool Decision** | Transformer model skips redundant connector calls during casual chat or follow-ups | Runs automatically in chat |
| **Knowledge Libraries** | Connect external vector search APIs or explore the built-in Demo KB | Top-right **Bookshelf icon** / **`+ Add → Knowledge libraries`** |
| **Web Search & Vision** | Live web search with citations + image understanding (`Ctrl+V` or attach image) | Composer **Search Web** & **`+ Add → Attach image`** |
| **Built-in Browser** | Multi-tab web browser with history autocomplete and bookmarks | **Tools → Browser** |
| **Developer Evaluation** | Benchmark Retrieval (`Recall@K`, `NDCG@K`, `Hit@1`, `MRR@K`) and RAG with JSONL Golden Sets | **Tools → Developer** |

---

## 2. Key Ideas Before You Begin (Plain-English Glossary)

| Term | Plain-English Meaning |
| --- | --- |
| **AI Model** | The "brain" generating answers. Larger models often write stronger answers but need more RAM/VRAM; smaller models reply faster on laptops. |
| **Provider** | Where the AI model runs — **Native Local** (direct GGUF on your PC), **Ollama** (local engine), **Cloud** (OpenAI, Gemini, Anthropic), or a **Custom endpoint**. |
| **Local vs. Cloud** | **Local** runs offline on your hardware at zero token cost; **Cloud** sends prompts over the internet to an API provider using your API key. |
| **Embedding Model** | A lightweight local model (like *Multilingual MiniLM L12* or *BGE*) that turns document chunks into searchable vectors so YankeeAI finds relevant passages fast. |
| **Collection** | A named folder of documents indexed together with a chosen embedding model so you can reuse or re-index an entire topic at once. |
| **RAG** | *Retrieval-Augmented Generation* — searching your attached files, collections, or links first and handing only the best excerpts to the AI so answers stay accurate and cited. |
| **Connector (MCP)** | A Model Context Protocol plugin letting the assistant safely read external tools (Gmail, Calendar, local folders, PostgreSQL) when relevant. |
| **Vision** | Ability of a multimodal AI model (such as `gemma-4-E4B-it-GGUF`) to read screenshots, charts, or photos pasted into chat. |

---

## 3. Opening the App — A Full Tour of the Home Screen

When you launch YankeeAI on Windows, you land on the main workspace:

![YankeeAI Chat Workspace Home](assets/user-guide/01_chat_home.png)

### Top bar, left to right

- **Sidebar toggle icon** — collapse or expand the conversation history sidebar.
- **New Chat (`+`)** — start a fresh conversation with clean context.
- **Clear all chats (Trash)** — remove all saved conversations when you want a clean slate.

### Top-right icons

- **Theme toggle (Sun / Moon)** — switch instantly between Light and Dark themes.
- **My Files (Folder icon)** — open the global file manager and Collections workspace.
- **Knowledge libraries (Bookshelf icon)** — connect external vector search APIs or try the built-in Demo library.
- *Inside an active chat*, you also see **Export conversation** and **Conversation settings** (Sliders icon for per-chat retrieval overrides).

### Bottom-left panel

- **Account profile / Sign In** — sign in for synced account/billing features or continue in local Guest mode. Hover/click when signed in for **Settings** and **Log out**.
- **Tools menu** — quick access to **Developer**, **My Models**, **Model Browser**, **Browser**, and **Settings**.

### The message box, in detail

At the bottom center is the **Composer** where you write prompts and attach context:

![Composer Connectors Popover](assets/user-guide/02_composer_connectors.png)

- **`+ Add`** — attach documents (**Upload files**), **Attach image**, **Add saved links** (Link library), or **Knowledge libraries**.
- **`Connectors`** — click to open the quick popover showing active connectors and a **Manage ↗** shortcut to **Settings → Connectors**, or toggle individual connectors per turn.
- **`Search Web`** — toggle on to include live internet search citations alongside your answer.
- **Send / Stop button** — sends your prompt (and switches to Stop while an answer streams).

---

## 4. Quick Start Checklist

1. **Install YankeeAI** on Windows using the `.msi` installer (Section 14).
2. **Choose a brain (Model):**
   - *Offline local:* Open **Tools → Model Browser** (Section 8), pick a model marked compatible with your PC (quantization `Q4_K_M`), click **Pull**, then select it in **Settings → Models & Retrieval**.
   - *Cloud API:* Open **Settings → API Keys** (Section 7), paste your OpenAI, Gemini, or Anthropic key, click **Save**, and pick your cloud model.
3. **Ask a question:** Type anything in the composer and press `Enter`.
4. **Add your own files (optional):** Click **`+ Add → Upload files`** (or drag and drop files into the chat window), wait a moment for indexing, and ask questions about them.

---

## 5. Starting and Managing Conversations

### Sending your first message

1. Type your question into **Type your message here...**. Press `Shift+Enter` for a new line or `Enter` to send.
2. Attached files, images, scraped links, and active Knowledge Libraries appear as removable chips (`×`) right above the message box so you always know what context the model sees.

### Starting a new topic

- Click **`+` (New Chat)** at the top-left of the sidebar whenever you switch topics. Keeping unrelated subjects in separate threads stops old context from cluttering new answers.
- Use **Conversation settings** (top-right sliders inside a chat) when one specific conversation needs a different **Retrieve Top K** or **Context K** than your global default.

### Deleting a conversation

- Conversations are grouped chronologically in the left sidebar (*Today*, *Last week*, month). Hover a thread to copy, export, or delete that single conversation, or click the top-left **Trash icon** to clear all threads.

---

## 6. Teaching YankeeAI With Your Own Documents and Websites

### 6.1 Files — uploading documents

You can upload files directly via **`+ Add → Upload files`**, drag-and-drop onto the chat box, or manage everything centrally from the top-right **Folder icon (My Files)**:

![My Files Dialog](assets/user-guide/03_my_files.png)

1. Click **Upload** (top-right inside **My Files**) to add and index documents into your personal library.
2. Use **All collections** dropdown or **Search files...** to filter your files, and click column headers (**Name**, **Collection**, **Size**, **Date**) to sort.
3. Check one or more documents and click **Chat with selected** to launch a chat grounded in those exact files, or click **Delete** to remove selected items.

#### Supported file types and size limit

| Category | Supported Extensions | Limit & Notes |
| --- | --- | --- |
| **Documents** | `.pdf`, `.doc`, `.docx`, `.pptx`, `.txt`, `.md` | Max **100 MB** per file; scanned PDFs trigger local OCR automatically |
| **Data & Spreadsheets** | `.csv`, `.xlsx`, `.json` | Max **100 MB** per file; tables parsed into structured JSON chunks |
| **Images (Vision)** | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp` | Attach in chat (`+ Add → Attach image` or `Ctrl+V`) with a Vision model |

### 6.2 Collections — organizing files by topic

Switch to the **Collections** tab inside **My Files** to group documents into reusable topic knowledge bases, each bound to its own embedding model:

![Collections Tab](assets/user-guide/04_collections.png)

1. Click **`+ New`**, enter a name and description, select an installed embedding model (**FastEmbed ONNX**, **Ollama**, or **HuggingFace**), and click **Create**.
2. Open any collection to upload files into it, click **Chat with collection** / **Chat with all**, or check specific rows and click **Chat with selected**.
3. **Re-index per collection:** Open a collection's menu and choose **Re-index with another model** whenever you want to upgrade embeddings. A collection only switches its active model after re-indexing completes cleanly — if interrupted or failed, your existing working index remains untouched.

### 6.3 Links — adding websites as sources

Open **`+ Add → Add saved links`** in the composer to scrape web pages straight into your prompt context:

![Link Library Dialog](assets/user-guide/05_link_library.png)

1. Paste a URL, enter a **Short title** and optional **Notes**, then click **Save link**.
2. To include linked sub-pages automatically, check **Discover sub-pages when scraping** and tune **Max depth** and **Max pages**.
3. Check the desired saved links and click **Scrape selected**. Attached pages appear under **From your links** in replies and stay attached across follow-ups until you remove the chip (`×`).

### 6.4 Retrieval settings — global and per-chat

- **Global defaults:** Configured under **Settings → Models & Retrieval → Retrieval** (**Retrieve Top K** controls how many chunks are fetched from ChromaDB; **Context K** limits how many numbered excerpts `[1]`, `[2]` go into the prompt).
- **Per-chat override:** Inside any active chat, click the top-right **Conversation settings** icon (sliders) and enable **Override retrieval for this chat** to customize **Retrieve Top K** and **Context K** without altering other conversations.

### 6.5 Backing up and moving a Collection (Import / Export)

- **Export:** Click **Export** on any collection to download `<name>_collection.zip` (containing manifest metadata, Chroma vectors, and source binaries) to your Downloads folder.
- **Import:** Click **Import** in the **Collections** tab to restore either a standard YankeeAI export `.zip` or a raw Chroma archive. If the matching embedding model is missing on the target PC, YankeeAI prompts you to download/pull it (and offers **Supply files** when restoring raw vector-only archives).

---

## 7. Choosing an AI Model and Provider

Open **Tools → Settings** (or your profile menu) to configure models and API credentials:

![Settings API Keys](assets/user-guide/07_settings_api_keys.png)

YankeeAI supports four provider paths under **Settings → Models & Retrieval → Chat model**:

1. **Native Local (GGUF):** Runs downloaded `.gguf` files directly on your Windows CPU/GPU via built-in `llama.cpp` (Vulkan GPU acceleration supported out of the box) — zero external software needed.
2. **Ollama (Local Engine):** Hover **Ollama** in the **Chat model** dropdown and click **Configure**. Follow the **Installation** tab (Windows instructions) if Ollama is not installed yet, confirm **Port** (`11434`) on **Setup**, click **Test Connection**, pick **Select Active Model**, and click **Save & Close**.
3. **Cloud API Providers (OpenAI, Google Gemini, Anthropic):** Open **Settings → API Keys**, paste your key, and click **Save** (use **Get your API key →** if you need one). Keys are encrypted and stored locally on your PC, and you can update or **Remove** any key anytime.
4. **Custom OpenAI-Compatible Endpoints:** Select *Manage endpoints* inside the **Chat model** dropdown to point YankeeAI to LM Studio, vLLM, OpenRouter, or an internal server.

### 7.1 Tuning a Native / local model's behavior

Inside **Tools → My Models**, open settings on any Native or Ollama model to **Test** a prompt and tune:

- **Temperature:** Use low values (`0.1–0.3`) for factual document Q&A and code; raise (`0.7–0.9`) for brainstorming or creative writing.
- **Top P / Top K / Min P / Repetition Penalty:** Fine-tune diversity and prevent repetitive loops.
- **System Prompt:** Set default instructions (tone, language, output structure) applied automatically whenever you chat with that model.

---

## 8. Downloading Local AI Models (Model Browser)

Open **Tools → Model Browser** from the bottom-left sidebar to browse and download local models onto your Windows PC:

![Model Browser Dialog](assets/user-guide/10_model_browser.png)

1. Check the hardware banner near the top (`Your machine: GPU · RAM · cores · free disk`). Models exceeding your machine's memory are flagged automatically with **Too large**.
2. Choose **HuggingFace Hub** (for **Native Local** GGUF models) or **Ollama Library** (for Ollama models), then search by name or tag (`llama`, `mistral`, `gemma`, `qwen`).
3. Use filter pills (**All Types**, **Most Downloaded**, **GGUF Only**) to narrow results.

### How to pick a model size

- **Recommended quantization:** Choose **`Q4_K_M`** for most GGUF downloads — it delivers the best balance between speed, RAM/VRAM usage, and answer quality.
- **Matching your PC memory:**
  - `8 GB RAM / 4 GB VRAM`: Stick to `2B–4B` models (around `2–3.5 GB` download, e.g., `gemma-4-E4B-it-GGUF`).
  - `16 GB RAM / 6–8 GB VRAM`: `7B–9B` models (`4–6 GB` `Q4_K_M`) run comfortably.
  - Avoid models flagged **Too large**, as swapping to disk slows generation dramatically.

---

## 9. Managing Your Downloaded Models (My Models)

Open **Tools → My Models** to view every installed **Native (GGUF)**, **Ollama**, and **FastEmbed (ONNX)** embedding model in a single inventory table:

![My Models Page](assets/user-guide/09_my_models.png)

- Use **Filter models...** or the **Type** dropdown (`All`, `Text gen`, `Embedding`, `Multimodal`) to locate models quickly.
- Click the action icons on any row to **Test** generation, open **Parameters** (`Temperature`, `System Prompt`), reveal the file folder on Windows, or **Delete** unused models to reclaim storage.

---

## 10. Advanced Settings for Power Users

### 10.1 Global model & provider settings

Open **Settings → Models & Retrieval** to set your active **Chat model**, global **Retrieval** strategy, and **Web search** defaults (*Web search results* count and *Web excerpt length* per page):

![Settings Models & Retrieval](assets/user-guide/06_settings_models_retrieval.png)

### 10.2 Retrieval architecture: Simple RAG vs. Agent RAG

- **Simple RAG (default):** Single-step retrieval — embeds your query, fetches **Retrieve Top K** chunks from ChromaDB, and injects up to **Context K** excerpts into the prompt. Fastest option for everyday document Q&A.
- **Agent RAG:** Runs retrieval through a LangGraph pipeline, providing the extensible agent graph foundation for multi-step retrieval workflows.

### 10.3 Developer tools and evaluation

Open **Tools → Developer** to quantitatively benchmark retrieval and RAG answer quality using JSONL Golden Sets:

![Developer Golden Set Evaluation](assets/user-guide/12_developer_evaluation.png)

1. Click **Import JSONL** to load a benchmark question/evidence set (or **Export** saved sets).
2. Configure **Evaluation defaults**: **Top K**, **Embedding model override (optional)**, **RAG context chunks**, and **RAG Ollama model**.
3. Run **Evaluate** to measure retrieval (`Recall@K`, `NDCG@K`, `Hit@1`, `MRR@K`) or **Evaluate RAG** to grade end-to-end cited answers, then compare results under **History** / **RAG History**.

### 10.4 Knowledge Libraries (external knowledge servers)

Click the **Bookshelf icon** in the top-right chat header (or **`+ Add → Knowledge libraries`** in the composer) to query external vector search APIs (`POST /search`):

![Knowledge Libraries Dialog](assets/user-guide/13_knowledge_libraries.png)

- New to external vector APIs? Click **Try Demo** at the top to attach the built-in sample Knowledge Base immediately.
- To connect your own server, fill in **Name**, **Endpoint URL**, and optional Bearer **API Key**, then click **+ Add Library**.

### 10.5 Changing the default embedding model

Scroll down inside **Settings → Models & Retrieval** to configure **Indexing** and **Show response metrics**:

![Indexing and Response Metrics](assets/user-guide/06b_settings_indexing_metrics.png)

- **Default embedding model:** Pick an ONNX model (**Multilingual MiniLM L12** supports 50+ languages including Vietnamese and English; **BGE Small/Base** are English-focused) and click **Set as default** / **Download & set as default**. Applies cleanly to new uploads without forcing existing collections to re-index.
- **Document chunking strategy:** Select how newly uploaded documents are split (default: **Recursive (Default)**).
- **Show response metrics:** Toggle on to show time to first token (TTFT), generation speed (tokens/sec), and token counts beneath every assistant message.

### 10.6 Connectors (MCP tools)

Open **Settings → Connectors** to connect external accounts and local data sources via the Model Context Protocol (MCP):

![Settings Connectors Page](assets/user-guide/08_settings_connectors.png)

- **Local Offline Connectors:** **Local Files** (folder search), **Documents Reader** (Word, Excel, PDF), **Email Files** (`.eml`, `.mbox`, `.pst`, `.msg`), and **PostgreSQL** (`SELECT`-only queries enforced by 4 layers of write protection).
- **Google Services (Read-only by default):** **Gmail**, **Google Calendar**, **Google Docs**, and **Google Slides**. Paste your Google Desktop *OAuth client ID* and *secret* once in the shared **Google app** card under **My connectors**, then click **Connect** on each service card.
- **Custom MCP Servers:** Use **Browse** for presets, **+ Custom** or **Advanced** (raw JSON) to register custom stdio/HTTP MCP tools, and toggle active connectors mid-chat from the composer **Connectors** menu.

> [!TIP]
> **Smart Multi-Turn Tool Decision (v1.0.2):** You can leave multiple connectors toggled on without slowing down casual messages. Before calling the LLM, YankeeAI's local Transformer decision model classifies each turn as **No tool** (casual conversation/writing), **Reuse history** (answering follow-ups from already fetched data without re-calling APIs), or **Call tool** (injecting only matching tools when new external info or a changed time range such as `"today"` → `"tomorrow"` is requested).

---

## 11. The Built-in Web Browser

Open **Tools → Browser** from the bottom-left sidebar to browse web pages directly inside YankeeAI without switching windows:

![Built-in Web Browser](assets/user-guide/11_builtin_browser.png)

- Open multiple tabs (`+`), navigate with **Back / Forward / Reload**, and use the address bar with recent-history autocomplete.
- Click the **Star** icon to save bookmarks and manage them via the **Gear** icon (**Browser settings**: **Clear browsing history** / **Clear all bookmarks**).

---

## 12. Web Search Citations and Working With Images (Vision)

### Web Search with inline citations

1. Click **Search Web** below the message box to enable live web retrieval for your turn.
2. When YankeeAI responds, facts from web pages include clickable inline markers (`[1]`, `[2]`) and a collapsible **Searched the web** sources drawer. Tune result count and excerpt length anytime in **Settings → Models & Retrieval → Web search**.

### Working with images (Vision)

- Paste screenshots straight from your Windows clipboard with **`Ctrl+V`** or choose **`+ Add → Attach image`**.
- Make sure your active **Chat model** supports Vision (for example `gemma-4-E4B-it-GGUF` or a multimodal cloud model). YankeeAI warns you cleanly if a text-only model is currently selected.

---

## 13. Appearance, Accounts and Everyday Settings

### Guest mode vs. signing in

YankeeAI works in both **Guest mode** (fully local on your Windows PC, zero login required) and **Signed-in mode**:

1. Click **Sign In** at the bottom-left of the sidebar to open your default Windows browser and log in via **Google** or email/password.
2. Focus returns to YankeeAI automatically once signed in (or click **Cancel** while waiting; login attempts time out after ~5 minutes).
3. Signed-in users can also view subscription details under **Settings → Plan & Billing**, or click **Log out** in the profile menu to return to Guest mode.
4. Click the top-right **Sun / Moon** icon anytime to toggle **Light / Dark mode**.

---

## 14. Installing YankeeAI on Windows

### Installation steps

1. Download the latest Windows installer (`YankeeAI_<version>_x64_en-US.msi`) from the [GitHub releases page](https://github.com/isods/yankeeai/releases/latest).
2. Double-click the `.msi` file and follow the Windows setup wizard until installation completes.
3. Launch **YankeeAI** from the Start Menu or Desktop shortcut.

### If Windows shows a "Windows protected your PC" warning

Because desktop installers are not yet signed with a commercial code-signing certificate, Windows SmartScreen may display an *"Unknown publisher"* notice.

**Option A — Click through SmartScreen:**

1. Click **More info** on the SmartScreen window.
2. Click **Run anyway** to begin the installer.

**Option B — Unblock before running (PowerShell):**

```powershell
Unblock-File -Path "$HOME\Downloads\YankeeAI_<version>_x64_en-US.msi"
```

> [!NOTE]
> On Windows 11, if **Smart App Control** blocks unsigned `.msi` installers with no *Run anyway* button, check **Windows Security → App & browser control → Smart App Control**. Windows may also prompt for administrator permission during MSI setup.

---

## 15. Troubleshooting Guide

### YankeeAI isn't responding to my messages
- Confirm a downloaded local model is selected (**Settings → Models & Retrieval**) or a valid cloud API key is saved (**Settings → API Keys**).
- If using **Ollama**, open **Ollama → Configure → Setup** and verify **Test Connection** shows **Connected** (`http://localhost:11434`).

### I get a "Login Error" or "Failed to open the login page"
- Check your internet connection, bring the YankeeAI window forward if a browser sign-in prompt succeeded, or restart the app so the local backend sidecar starts cleanly.

### Downloading a model in the Model Browser seems stuck or very slow
- GGUF models are large (`2–8 GB+`). Verify sufficient free disk space on the hardware bar in **Model Browser** and stable bandwidth, then retry pulling a smaller `Q4_K_M` model.

### YankeeAI's answers ignore my uploaded document
- Open **My Files** and wait until indexing finishes. Verify the document or collection chip is attached above the composer, increase **Retrieve Top K** if needed, or try **Re-index with another model**.

### "No embedding models are installed" when creating a Collection
- Scroll to **Settings → Models & Retrieval → Indexing**, choose an embedding model (such as **Multilingual MiniLM L12**), and click **Download & set as default** (or download one in **Tools → Model Browser**).

### A cloud provider (OpenAI, Gemini, Anthropic) or Google Connector isn't working
- **Cloud API:** Re-enter your API key in **Settings → API Keys**, click **Save**, and verify provider billing/quota.
- **Google Connectors (Gmail/Calendar/Docs/Slides):** Open **Settings → Connectors → My connectors**, verify your **Google app** Client ID & Secret, ensure your Gmail address is added under *Test users* in Google Cloud Console, and click **Connect / Reconnect**.

---

## 16. Frequently Asked Questions

### Do I need the internet to use YankeeAI?
No. Once you download a **Native Local** GGUF model (or Ollama model) and a local **FastEmbed** embedding model, chatting and document RAG work 100% offline. Internet is only needed for cloud APIs, **Search Web**, scraping links, and Google Connectors.

### Is my data private?
Yes. Local chats, uploaded documents, ChromaDB vectors, local email searches, and encrypted API keys stay on your Windows PC. Cloud providers only receive prompts you explicitly send while a cloud model is selected.

### Can I use more than one AI model?
Yes. Install multiple Native/Ollama models in **Model Browser** and save keys for multiple cloud providers — you can switch models anytime without losing chat history.

### What file types can I upload?
Documents (`.pdf`, `.doc`, `.docx`, `.pptx`, `.txt`, `.md`), spreadsheets/data (`.csv`, `.xlsx`, `.json`) up to **100 MB per file**, plus images (`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`) for Vision chats.

### What is the difference between a Collection and just uploading Files?
Uploading a file directly inside chat is great for one-off questions. Creating a **Collection** organizes many files by topic, locks in a specific embedding model, supports **Export/Import ZIP** sharing, and lets you re-index the whole topic anytime.

### How much does this cost?
YankeeAI Desktop and local Native/Ollama models run for **free** on your PC. Cloud models (OpenAI, Gemini, Anthropic) use your own BYOK API key and are billed by those providers according to your usage.

### Can I undo a deleted conversation or link?
Deleting individual threads, files, collections, or saved links is permanent unless you previously exported a **Collection `.zip`** backup or exported the chat conversation.

### Can I back up or move a Collection to another computer?
Yes — click **Export** on the collection inside **My Files → Collections** to save a `.zip` bundle, then click **Import** on another Windows PC running YankeeAI.

### I see a "Windows protected your PC" warning when installing — is that safe?
Yes, when downloaded directly from the official [GitHub releases page](https://github.com/isods/yankeeai/releases/latest). The notice appears because open-source/beta Windows builds do not yet carry a paid commercial certificate — see Section 14 to unblock or click **Run anyway**.

---

## Appendix A. Quick-Reference Icon Map

| Where | Control / Icon | Action |
| --- | --- | --- |
| Top-left Sidebar | Sidebar toggle / **`+`** / Trash icon | Collapse sidebar / Start new chat / Clear all chats |
| Bottom-left Sidebar | **Sign In** (or Profile) / **Tools** | Sign in or log out / Open Developer, My Models, Model Browser, Browser, Settings |
| Top-right Chat Header | **Sun/Moon** / **Folder** / **Bookshelf** | Light-Dark theme / **My Files & Collections** / **Knowledge libraries** |
| Active Chat Header | **Export** / **Sliders** | Export conversation / Per-chat **Conversation settings** (`Top K` & `Context K`) |
| Message Composer | **`+ Add`** / **`Connectors`** / **`Search Web`** | Upload files, attach image, Link library, Knowledge libraries / Toggle MCP / Live web search |
| Settings Navigation | **API Keys**, **Plan & Billing**, **Models & Retrieval**, **Connectors** | Provider keys, billing status, model/RAG/indexing/metrics defaults, MCP & Google OAuth setup |
