Large language models that can "read" images and understand context.

### [GOT-ocr2](https://huggingface.co/stepfun-ai/GOT-OCR2_0)
tags: `#llm`   
paper: 2405.14295  
date: Sep 2024  
> Large language model specifically designed for optical character recognition tasks.

### [florence](https://huggingface.co/microsoft/Florence-2-large)
tags: `#llm`  
paper: 2311.06242  
date: Feb 2025 
> Microsoft's multimodal LLM capable of OCR along with other vision-language tasks.

### [kosmos-2.5](https://github.com/microsoft/unilm/tree/master/kosmos-2.5)
tags: `#llm`, `#multiModal`  
date: Sep 2023  
> Microsoft's multimodal model specialized for reading text-intensive images.

### [molmo](https://huggingface.co/collections/allenai/molmo-66f379e6fe3b8ef090a8ca19)
live: https://molmo.allenai.org/  
> AllenAI's multimodal model with OCR capabilities.

### [olmocr](https://github.com/allenai/olmocr)
tags: `#pdf2markdown`, `#llm`    
deps: poppler-utils, [Qen2-VL-7B-Instruct](#Qen2-VL-7B-Instruct)
date: Feb 2025  
live: https://olmocr.allenai.org/  
paper: https://arxiv.org/abs/2502.18443
> LLM-based approach for converting PDFs to markdown with OCR capabilities.

OLMOcr provides a cool innovation note in their technical report, called "document anchoring":

> Document anchoring extracts coordinates of salient elements in each page (e.g., text blocks and images) and injects them alongside raw text extracted from the PDF binary file. [...]
>
>Document anchoring processes PDF document pages via the PyPDF library to extract a representation of the page’s structure from the underlying PDF. All of the text blocks and images in the page are extracted, including position information. Starting with the most relevant text blocks and images, these are sampled and added to the prompt of the VLM, up to a defined maximum character limit. This extra information is then available to the model when processing the document.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/bd07424c-a989-4e5d-b8b8-bba3a97f86cf" />
