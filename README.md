<div align="center">

# 🔎 Sherlock Holmes Information Retrieval Lab

</div>

# 🎯 Problem Statement

This project builds an end-to-end Information Retrieval (IR) system over a
collection of Sherlock Holmes stories. The Streamlit application lets users
load or upload documents, search the collection with normal or wildcard terms,
inspect preprocessing and the inverted index, compare biword and positional
phrase retrieval, review BST and B-tree benchmarks, and try spelling
correction with k-grams and edit distance.
Wildcard matches use indexed terms, so the hyphen-handling setting determines
whether compounds such as `bald-headed` are indexed as one term.

[app.py](app.py) is a standalone Streamlit application. It contains the
whole implementation (document loading, preprocessing, indexing, retrieval,
experiments) and the front end, organised in the order of the assignment tasks:
shared setup, Task A (documents), Task B (preprocessing and inverted index,
stemming vs lemmatization), Task C (biword and positional phrase queries),
Task D (BST vs B-tree), Task E (tolerant retrieval), then the Streamlit tabs in
the same order.

## Assignment Report and Demo Evidence

See [`report/REPORT.md`](report/REPORT.md) for the implementation summary,
experimental results, inferences, and limitations. Screenshots of the front end
are in [`report/screenshots/`](report/screenshots/), and the screen recording or
demo screenshots go in [`demo_evidence/`](demo_evidence/).

---

# 📂 Dataset Description

| **Attribute** | **Details** |
|:--------------|:------------|
| **Dataset** | Sherlock Holmes stories |
| **Source** | Project Gutenberg; source links are recorded in `dataset/manifest.csv` |
| **Dataset Type** | A document collection for information retrieval |
| **Documents** | 55 unique stories |
| **Formats** | TXT, DOCX, PDF |
| **Collections** | Five Sherlock Holmes collections |
| **Manifest** | `dataset/manifest.csv` |

## 📑 Document and Metadata Fields

Each manifest row identifies a document and its source. Its columns are:

| **Field** | **Description** |
|:----------|:----------------|
| `document_id` | Unique corpus identifier |
| `title` | Story title |
| `collection` | Sherlock Holmes collection |
| `source_url` | Project Gutenberg source |
| `format` | File format (`TXT`, `DOCX`, or `PDF`) |
| `filename` | Path relative to `dataset/` |

The corpus exceeds the assignment's 50-document minimum and includes multiple
document formats. It does not currently include an Excel workbook; add one if
the assignment's Excel-format wording is mandatory.

# ⚙️ Setup and Run

### Install Dependencies

The project requires Python 3.10 or newer. From the repository root, create
and activate a virtual environment:

```bash
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS/Linux or
`.venv\Scripts\activate` on Windows. Install the application dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

POS-aware WordNet lemmatization requires the WordNet corpus and NLTK's English
perceptron tagger. These are bundled in the repository's `nltk_data/` folder and
used automatically, so no download is needed. If that folder is missing, the app
falls back to downloading them, or you can run
`python -m nltk.downloader wordnet omw-1.4 averaged_perceptron_tagger_eng`.
The fixed retrieval judgments and typo cases are in `dataset/experiment_config.json`.

### Run the Application

From the repository root, start the Streamlit application with:

```bash
streamlit run app.py
```

---

# 🔗 GitHub Repository

**👉 [View the GitHub Repository](https://github.com/DivyaPurple/group-36-sherlock-holmes-ir)**

---

# 🧰 IR Methods Used

| ✔ | Method |
|:--:|:-------|
| ✅ | Tokenization, lowercasing, stop-word removal, and hyphen handling |
| ✅ | Porter stemming and POS-aware WordNet lemmatization |
| ✅ | Inverted index with OR/AND retrieval |
| ✅ | Biword and positional phrase indexes |
| ✅ | Binary Search Tree and B-tree term dictionaries |
| ✅ | Wildcard queries with k-gram candidate filtering |
| ✅ | K-gram spelling and edit-distance correction |
| ✅ | Soundex phonetic suggestions |
| ✅ | Streamlit document upload and corpus search |

---

# 🌐 Streamlit Application

**Deployed app:** [https://group-36-ir.streamlit.app/](https://group-36-ir.streamlit.app/)

The application is started locally from the repository root:

```bash
streamlit run app.py
```

By default, Streamlit serves the application at **http://localhost:8501**.

---

# 🗂️ Project Structure

```text
.
├── app.py                         # 1. Streamlit application code (.py file)
├── requirements.txt               #    Supporting file: dependencies
├── nltk_data/                     #    Supporting file: bundled WordNet and POS tagger data
├── dataset/                       # 2. Dataset used
│   ├── manifest.csv
│   ├── experiment_config.json
│   └── collections/               #    55 stories (TXT, DOCX, PDF)
├── report/                        # 3. Report
│   ├── REPORT.md                  #    Implementation, results, tables, inferences
│   └── screenshots/               #    Screenshots of the Streamlit front end
├── demo_evidence/                 # 4. Demo evidence (screenshots or screen recording)
└── README.md                      # 5. Install steps and run command
```
