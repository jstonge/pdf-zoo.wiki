### [MinerU](https://github.com/opendatalab/MinerU)
tags: `#layoutAnalysis`, `#pdf2markdown`  
inst: `OpenDataLab`  
deps: [PDF-Extract-Kit](#pdfextractkit), , [LayoutLMv3](#layoutlmv3), [YOLOv8](#yolov8), [UniMERNet](#unimernet), [StructEqTable](#structeqtable), [PaddleOCR](#paddleocr)  
paper: https://arxiv.org/abs/2409.18839  
limitations: Complex setup and requires specific environment configuration  
<img width="641" alt="minerU_pipeline" src="https://github.com/user-attachments/assets/1d041939-1c51-40f7-a634-94b7f2fc3a70">
```
# minerU has its own environment
conda create -n MinerU python=3.10
conda activate MinerU
pip install -U magic-pdf[full] --extra-index-url https://wheels.myhloli.com
```
> Comprehensive PDF processing pipeline with OCR, layout analysis, and markdown conversion.

The output might look something like that, identifying the different markdown objects:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/255eab37-7585-4170-aa23-d29b22734450" />
