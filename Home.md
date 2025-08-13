
# 📄 PDF Zoo Wiki

Welcome to the **PDF Zoo** - a comprehensive collection of tools, libraries, and models for PDF processing, OCR, and document understanding. From traditional OCR engines to cutting-edge LLM-powered solutions, find the right tool for your document processing needs.

## 🧩 The PDF Parsing Challenge

PDF parsing represents one of the most persistent challenges in document processing. While PDFs excel at preserving visual formatting across platforms, they were never designed for easy data extraction or semantic understanding.

### 📜 A Brief History

**The Early Days (1990s-2000s)**
The problem began with scanned documents and images containing text. [Tesseract](tesseract), originally developed by HP in the 1980s and later open-sourced by Google, became the gold standard for Optical Character Recognition (OCR). These early solutions focused purely on character recognition - converting pixel patterns into machine-readable text.

**Text Extraction Era (2000s-2010s)**
As PDFs became ubiquitous, developers realized many contained embedded text that didn't require OCR. Tools like [pdfminer.six](pdfminer.six) and [pdfplumber](pdfplumber) emerged to extract this "selectable" text directly from PDF structure. However, this approach had limitations - the extracted text often lacked logical reading order and lost crucial formatting context.

**The Layout Revolution (2010s-2020s)**
The community recognized that **context is king**. Knowing that "Q3" appears in a table cell next to "Revenue" is far more valuable than extracting these as isolated text fragments. This sparked the development of layout analysis tools like [surya](surya) and comprehensive frameworks like [docling](docling) that combine OCR with document structure understanding.

**The Vision-Language Model Era (2020s-Present)**
The emergence of multimodal LLMs like [florence](florence), [kosmos-2.5](kosmos-2.5), and [GOT-ocr2](GOT-ocr2) promised a paradigm shift. These models can "see" documents like humans do, understanding both visual layout and semantic context. Tools like [olmocr](olmocr) leverage this capability with innovations like "document anchoring" that inject positional information into model prompts.

### 🎯 Why This Matters

The evolution reflects a fundamental insight: **document understanding is not just about reading text, but about comprehending structure, hierarchy, and relationships**. A financial report isn't just words - it's tables with headers, footnotes with references, and charts with captions that together tell a story.

### 🔄 The Unsolved Challenge

Despite decades of progress, PDF parsing remains an active area of research. Each approach trades off between accuracy, speed, cost, and generalization. Vision LLMs show promise but struggle with consistency, hallucination, and computational requirements. The "perfect" PDF parser - one that reliably extracts both content and context from any document - remains elusive.

This is why the PDF Zoo exists: **different documents require different tools**, and the landscape continues to evolve rapidly.

## 🚀 Quick Start

Explore our curated collection of PDF and OCR tools organized by capability:

### 📚 [OCR Solutions](Modern-Model‐Based-OCR)
- **[Traditional OCR](Traditional-Classic-OCR-Engines)** - Time-tested engines like Tesseract
- **[Modern Neural OCR](Modern-Model‐Based-OCR)** - Deep learning-powered tools
- **[LLM-Based OCR](Modern-LLM‐Based-OCR)** - Latest multimodal language models
- **[Layout Analysis](Advanced-OCR-with-Layout-Analysis)** - Advanced document understanding

### 🔧 [Processing Tools](OCR‐Enabled-Toolkits--Libraries-that-include-OCR-as-one-feature-among-many-document-processing-tools.)
- **[OCR Toolkits](OCR‐Enabled-Toolkits--Libraries-that-include-OCR-as-one-feature-among-many-document-processing-tools.)** - Multi-purpose libraries
- **[PDF to Markdown](PDF‐to‐Markdown-with-OCR)** - Conversion specialists
- **[Text Extraction](Text-Extraction-(Not-OCR))** - Non-OCR text extraction
- **[Text Structuring](Structuring-unstructured-text-using-LLMs)** - LLM-powered data extraction

### ☁️ [Cloud Services](Cloud-Document-Processing-Services)
- **[Cloud Document Processing](Cloud-Document-Processing-Services)** - Enterprise managed APIs

## 📋 Entry Format

Each tool entry follows this standardized format:

```markdown
### [Tool Name](repository-url)
tags: `#category`, `#feature1`, `#feature2`  
deps: [dependency1](link), [dependency2](link)  
inst: `organization/company`  
paper: https://arxiv.org/abs/paper-id  
date: Month Year  
live: https://demo-url.com  
models: [model_name](link)  
> Brief description of capabilities and key strengths

<img src="workflow-diagram.png" alt="Tool workflow" width="600">
```

## 🏷️ Tag System (TAGxonomy)

Our classification system helps you find tools by type and functionality:

### Primary Categories
| Tag | Description |
|-----|-------------|
| `#trad` | Traditional/classic OCR approaches |
| `#model-based` | Modern neural network-based OCR |
| `#llm` | Large language model-based OCR |
| `#toolkit` | Multi-purpose libraries with various features |
| `#ocr-free` | Transformer models that bypass traditional OCR |
| `#cloud` | Enterprise cloud-based document processing services |

### Functionality Tags
| Tag | Description |
|-----|-------------|
| `#readingOrder` | Text reading sequence determination |
| `#layoutAnalysis` | Document layout understanding |
| `#pdf2markdown` | PDF to markdown conversion |
| `#layout` | General layout processing |
| `#multiModal` | Multiple input types support |
| `#PDF-wrangling` | PDF manipulation and processing |
| `#tableExtraction` | Table detection and extraction |
| `#formulaOCR` | Mathematical formula recognition |
| `#handwriting` | Handwritten text recognition |
| `#multilingual` | Multi-language support |
| `#structuring` | Unstructured to structured text |
| `#gpu` | GPU acceleration support |
| `addTextLayer` | Adds searchable text layers to PDFs |

## 🤝 Contributing

Found a tool we're missing? Want to suggest improvements? This wiki is a living document that grows with the community's contributions.
