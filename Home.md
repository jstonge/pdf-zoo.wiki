
# 📄 PDF Zoo Wiki

Welcome to the **PDF Zoo** - a comprehensive collection of tools, libraries, and models for PDF processing, OCR, and document understanding. From traditional OCR engines to cutting-edge LLM-powered solutions, find the right tool for your document processing needs.

## 🧩 [The PDF Parsing Challenge](The-PDF-Parsing-Challenge)

PDF parsing has evolved from simple OCR to sophisticated layout understanding and vision-language models. Learn about the [history and ongoing challenges](The-PDF-Parsing-Challenge) of document processing and why different tools exist for different needs.

## ⭐ My Favorites

Based on extensive testing, here are some standout tools worth trying first:

- **[olmocr](olmocr)** - Currently one of the most accurate OCR tools available, leveraging cutting-edge vision-language models
- **[PyMuPDF](PyMuPDF)** - Excellent documentation, cost-effective to run, and reliable for most PDF processing tasks  
- **[surya](surya)** - Great performance with bounding boxes and preserved reading order for layout-aware extraction
- **[s2orc-doc2json](s2orc-doc2json)** - Excellent for parsing and structuring academic papers down to the section level, with robust citation extraction

## 🚀 Quick Start

Explore our curated collection of PDF and OCR tools organized by capability:

### 📚 [OCR Solutions](Model‐Based-OCR)
- **[Traditional OCR](Traditional-Classic-OCR-Engines)** - Time-tested engines like Tesseract
- **[Modern Neural OCR](Model‐Based-OCR)** - Deep learning-powered tools
- **[LLM-Based OCR](LLM‐Based-OCR)** - Latest multimodal language models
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
