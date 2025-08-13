### [MinerU](https://github.com/opendatalab/MinerU)
tags: `#layoutAnalysis`, `#pdf2markdown`  
inst: `OpenDataLab`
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