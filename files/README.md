# VectorDB — A Vector Database Engine in C++

**Author: Yash Bandekar**

I built this project to get a ground-up understanding of how vector databases actually work. Instead of calling into an existing library, I wrote the core data structures myself — the HNSW graph, the KD-Tree, the distance functions, the HTTP layer, and the RAG pipeline — all in a single C++ file with a browser-based UI.

> Pinecone, Weaviate, and Chroma are production systems most engineers use as black boxes. This project cracks one open.

---

## What's Inside

| Feature | Details |
|---|---|
| **3 Search Algorithms** | HNSW, KD-Tree, and Brute Force running in parallel — compare their speed live |
| **3 Distance Metrics** | Cosine similarity, Euclidean distance, Manhattan distance |
| **16D Demo Vectors** | 20 hand-crafted semantic vectors spanning 4 topics: CS, Math, Food, Sports |
| **2D PCA Scatter Plot** | The full vector space projected down to two dimensions — clusters are visible at a glance |
| **Real Text Embeddings** | Drop in any text and Ollama converts it to a 768D vector with `nomic-embed-text` |
| **RAG Pipeline** | Question → HNSW retrieval → local LLM answer, fully offline |
| **REST API** | Full CRUD: insert, delete, search, benchmark, inspect HNSW graph structure |

---

## System Overview

```
Input Text
    │
    ▼
nomic-embed-text (via Ollama)      ← text → 768-dimensional float vector
    │
    ▼
HNSW Graph Index (C++)             ← vector inserted into multilayer proximity graph
    │
    ▼
K-Nearest Neighbor Search          ← top-k semantically similar vectors retrieved
    │
    ▼
llama3.2 (via Ollama)              ← retrieved chunks used as context, answer generated
    │
    ▼
Response
```

**HNSW — Hierarchical Navigable Small World** is the index algorithm at the heart of most production vector databases. The core idea: build a layered graph where upper layers have sparse long-range connections and the bottom layer has dense local connections. A query starts at the top, greedily descends, and arrives at the right neighborhood in O(log N) time instead of scanning everything.

---

## Prerequisites

Three tools need to be installed before anything will run:

1. **MSYS2** — provides the g++ compiler on Windows
2. **Git** — for cloning the repo
3. **Ollama** — runs the embedding and language models locally

---

## Setup Guide (Windows)

### Step 1 — Install MSYS2

1. Download the installer from **https://www.msys2.org**
2. Run it, leave the install path as `C:\msys64`
3. Open **MSYS2 UCRT64** from the Start Menu (orange icon)
4. Update and install gcc:

```bash
pacman -Syu
```
Restart the terminal if prompted, then:
```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

5. Register g++ on your Windows PATH:
   - `Win + R` → type `sysdm.cpl` → Enter
   - Advanced → Environment Variables → System Variables → Path → Edit → New
   - Add `C:\msys64\ucrt64\bin`, click OK through all dialogs
   - Open a fresh PowerShell and confirm:
   ```
   g++ --version
   ```
   Expected output: `g++ (GCC) 15.x.x` or similar

---

### Step 2 — Install Git

Download from **https://git-scm.com/download/win** and run with default settings. Confirm with:

```
git --version
```

---

### Step 3 — Install Ollama and Pull Models

1. Download from **https://ollama.com** and install
2. Ollama will appear in your system tray automatically
3. Pull both required models:

```powershell
ollama pull nomic-embed-text
```
*(~274 MB — the embedding model)*

```powershell
ollama pull llama3.2
```
*(~2 GB — the generation model)*

4. Verify both are present:
```powershell
ollama list
```

> **RAM requirement:** 8 GB recommended. Both models together use roughly 3 GB.

---

### Step 4 — Clone the Repo

```powershell
git clone https://github.com/yashbandekar/VectorDB.git
cd VectorDB
```

---

### Step 5 — Compile

```powershell
g++ -std=c++17 -O2 main.cpp -o db -lws2_32
```

Produces `db.exe` in about 10–20 seconds.

**If something goes wrong:**
- `g++: command not found` → PATH wasn't set correctly, redo Step 1 point 5
- `undefined reference to WSA...` → `-lws2_32` is missing from the compile command
- Compile too slow? Drop `-O2` — the binary will be slightly slower but build instantly

---

### Step 6 — Run

**Terminal 1** — make sure Ollama is serving:
```powershell
ollama serve
```
*(Skip if Ollama is already running in the system tray)*

**Terminal 2** — start the database server:
```powershell
./db
```

A successful start looks like:
```
=============================================
  VectorDB — by Yash Bandekar
  github.com/yashbandekar
=============================================
  http://localhost:8080
  20 demo vectors | 16 dims
  Algorithms: HNSW + KD-Tree + Brute Force
  Ollama: ONLINE
    embed model: nomic-embed-text   gen model: llama3.2
=============================================
```

Then open **http://localhost:8080** in a browser.

---

## How to Use It

### Tab 1 — Search

Type any concept (`hash table`, `ramen`, `chess`, `eigenvalues`) into the search box. Pick an algorithm and a distance metric, then hit **⚡ SEARCH**. Results show up with their distances, and the corresponding point lights up on the scatter plot.

Hit **▶ COMPARE ALL ALGOS** to run all three algorithms against the same query and see timing differences side by side.

The scatter plot is a live PCA projection of all 20 vectors into 2D. The four topic clusters (CS, Math, Food, Sports) are visually separated — that separation is what semantic similarity actually looks like in a reduced space.

### Tab 2 — Documents

This tab works with real embeddings, not the hand-crafted demo ones.

1. Give your document a title
2. Paste any text (lecture notes, articles, anything)
3. Click **⚡ EMBED & INSERT**

Documents longer than ~250 words are automatically split into overlapping chunks. Each chunk is embedded independently and stored in its own slot in the HNSW index.

### Tab 3 — Ask AI (RAG)

Insert at least one document first, then type a question and click **🤖 ASK AI**.

Under the hood:
```
1. Question → embedded to a 768D vector
2. HNSW searches for the 3 most similar document chunks
3. Those chunks are passed as context to llama3.2
4. The model generates an answer grounded in your documents
```

The answer types out progressively. Clicking the source chips shows exactly which chunks were retrieved.

---

## API Reference

Base URL: `http://localhost:8080`

### Demo Vector Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/search?v=f1,f2,...&k=5&metric=cosine&algo=hnsw` | K-NN search |
| `POST` | `/insert` | Add a new demo vector |
| `DELETE` | `/delete/:id` | Remove a vector by ID |
| `GET` | `/items` | Retrieve all stored vectors |
| `GET` | `/benchmark?v=...&k=5&metric=cosine` | Time all 3 algorithms on one query |
| `GET` | `/hnsw-info` | Inspect the HNSW graph (layers, edges, nodes) |
| `GET` | `/stats` | General database stats |

### Document & RAG Endpoints

| Method | Endpoint | Body | Purpose |
|---|---|---|---|
| `POST` | `/doc/insert` | `{"title":"...","text":"..."}` | Embed and store a document |
| `GET` | `/doc/list` | — | List stored document chunks |
| `DELETE` | `/doc/delete/:id` | — | Remove a chunk |
| `POST` | `/doc/ask` | `{"question":"...","k":3}` | Full RAG: retrieve + generate |
| `GET` | `/status` | — | Check Ollama availability and model info |

### Quick curl Examples

Search demo vectors:
```powershell
curl "http://localhost:8080/search?v=0.9,0.8,0.7,0.6,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1&k=3&metric=cosine&algo=hnsw"
```

Ask a RAG question:
```powershell
curl -X POST http://localhost:8080/doc/ask `
  -H "Content-Type: application/json" `
  -d '{"question":"What is dynamic programming?","k":3}'
```

---

## File Structure

```
VectorDB/
├── main.cpp        ← Everything: HNSW, KD-Tree, BruteForce, HTTP server, RAG pipeline
├── httplib.h       ← cpp-httplib (single-header HTTP library, bundled)
├── index.html      ← Frontend: scatter plot, search UI, chat interface
└── README.md       ← This file
```

### Code Architecture

```
BruteForce       O(N·d)      Scans every vector — exact, used as baseline
KDTree           O(log N)    Binary space partitioning — exact but degrades at high dims
HNSW             O(log N)    Multilayer proximity graph — approximate, scales well

VectorDB         Wraps all three for the 16D demo index
DocumentDB       HNSW-only index for Ollama's 768D embeddings
OllamaClient     Thin HTTP client over /api/embeddings and /api/generate
```

---

## Algorithm Notes

### HNSW

Each inserted node is randomly assigned a maximum layer level. Layer 0 holds every node with dense connections; each higher layer holds an exponentially smaller subset with sparser, longer-range links.

**Insertion:** Starting at the top layer, greedily navigate to the nearest node, then drop a layer and repeat. At each layer from the node's assigned max down to 0, run a beam search (`ef_construction = 200`) and wire the node to its M nearest neighbors bidirectionally. If any neighbor exceeds its connection limit, prune by keeping only its M closest.

**Query:** Same greedy descent. At layer 0, expand a candidate pool of size `ef` using a min-heap and return the top-k.

The upper layers act as a coarse index — you skip most of the graph before zooming in at layer 0.

### KD-Tree

Recursively partitions space by splitting on one dimension at a time, cycling through all dimensions. During search, entire subtrees are skipped when the minimum possible distance to that partition can't beat the current best candidate.

This pruning breaks down in high-dimensional spaces because points become nearly equidistant from any partition boundary — almost nothing gets skipped. At 768D it approaches brute force performance.

### Why HNSW Holds Up at 768D

KD-Tree pruning depends on axis-aligned bounding boxes being informative. In high dimensions they're not — the curse of dimensionality means every corner of the bounding box is far away. HNSW's graph traversal doesn't rely on geometric bounds at all, so it stays efficient regardless of dimension count.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Ollama: OFFLINE` shown in the UI | Open a terminal and run `ollama serve` |
| First embedding is very slow | The model is loading for the first time — wait about 2 minutes |
| `g++: command not found` | `C:\msys64\ucrt64\bin` isn't on your PATH, redo Step 1 |
| Port 8080 already taken | Find and kill the process: `netstat -ano \| findstr 8080` → `taskkill /PID <pid> /F` |
| LLM responses are slow | Expected — llama3.2 takes 10–30s on a CPU. Switch to the 1B model (see below) |

### Switching to a Faster Model

```powershell
ollama pull llama3.2:1b
```

Then in `main.cpp`, find the line where `genModel` is initialized and change it:
```cpp
std::string genModel = "llama3.2:1b";
```
Recompile and restart the server.

---

## Design Decisions

**Everything from scratch.** No vector-search libraries — HNSW, KD-Tree, and Brute Force are all written directly in `main.cpp`. The whole point was to understand the internals, not abstract them away.

**One binary, no config.** The backend compiles to a single executable. No CMake, no package manager, no config files — just `g++ main.cpp -o db -lws2_32` and it runs.

**Deterministic HNSW graph.** The RNG is seeded with a fixed value (`42`) so the graph structure is identical across runs. This makes benchmarks reproducible and bugs easier to track down.

**KD-Tree does a full rebuild on delete.** Rather than tombstoning deleted nodes, the tree is reconstructed from the remaining items. This keeps all searches exact at the cost of slower deletes — a reasonable trade-off for an in-memory store of this size.

**RAG prompt avoids hedging language.** The system prompt explicitly tells the model not to say things like "the context doesn't mention…" — it just answers. Cleaner output, more useful responses.

---

## License

MIT — do whatever you want with it.
