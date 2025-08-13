### [marker](https://github.com/VikParuchuri/marker)
tags: `#pdf2markdown`  
deps: [surya](#surya) (OCR), [texify](#texify) (clean and format each block)  
models: [pdf_postprocessor_t5](#pdf_postprocessor_t5)
> High-accuracy PDF to markdown conversion using advanced OCR and post-processing.

### [nougat](https://github.com/facebookresearch/nougat)
tags: `#pdf2markdown`  
deps: [donut](#donut)
> Facebook Research's neural OCR model for academic document processing.

### [MinerU](https://github.com/opendatalab/MinerU)
tags: `#layoutAnalysis`, `#pdf2markdown`  
deps: [PDF-Extract-Kit](#pdfextractkit), , [LayoutLMv3](#layoutlmv3), [YOLOv8](#yolov8), [UniMERNet](#unimernet), [StructEqTable](#structeqtable), [PaddleOCR](#paddleocr)  
paper: https://arxiv.org/abs/2409.18839  
<img width="641" alt="minerU_pipeline" src="https://github.com/user-attachments/assets/1d041939-1c51-40f7-a634-94b7f2fc3a70">
```
# minerU has its own environment
conda create -n MinerU python=3.10
conda activate MinerU
pip install -U magic-pdf[full] --extra-index-url https://wheels.myhloli.com
```
> Comprehensive PDF processing pipeline with OCR, layout analysis, and markdown conversion.