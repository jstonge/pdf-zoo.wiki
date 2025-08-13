### [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)
tags: `addTextLayer`
> Adds searchable OCR text layers to scanned PDFs using tesseract or other engines.

### [PyMuPDF](https://github.com/pymupdf/PyMuPDF)
tags: `#toolkit`  
deps: [tesseract](#tesseract) (OCR)
> PDF manipulation library with optional OCR capabilities via tesseract.

### [docling](https://github.com/DS4SD/docling)
tags: `#layout`   
paper: https://arxiv.org/pdf/2408.09869  
deps:  [easyocr](#easyocr) (ocr, default), [tesseract](#tesseract) (ocr, optionnal), [pypdfium2](#pypdfium2)  
<img width="699" alt="Screenshot 2024-10-13 at 9 35 40 AM" src="https://github.com/user-attachments/assets/7201f24c-acc5-482f-b280-283b65812f9e">
> Document layout analysis toolkit with integrated OCR options.

### [spacylayout](https://github.com/explosion/spacy-layout)
tags: `#layout`, `#llm`   
paper: https://explosion.ai/blog/pdfs-nlp-structured-data  
deps:  [docling](#docling) (ocr, default)  
date: Dec 2024  
> SpaCy extension for PDF layout analysis with OCR integration.
