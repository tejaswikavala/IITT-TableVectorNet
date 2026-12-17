# TableVectorNet: Benchmarking and Experimental Analysis of Table Segmentation

### Research Internship — Indian Institute of Technology Tirupati (IIT Tirupati)

**Internship Programme:** EHR Research Internship  
**Laboratory:** Vision Technology Lab  
**Supervisor:** Dr. Kalidas Yeturu   
**Institution:** National Institute of Technology Mizoram

---

## 1. Project Overview

This project focuses on benchmarking and experimental analysis of deep learning-based table segmentation using TableVectorNet.

The work was carried out as part of the TableSeg WACV Research Project under the EHR Research Internship at the Vision Technology Lab, IIT Tirupati.

Table segmentation is an important task in document image analysis. It involves identifying individual table cells and their spatial structure in document images, enabling downstream applications such as Optical Character Recognition (OCR), information extraction and document understanding.

The project aimed to establish a standardized benchmarking workflow using public datasets, consistent preprocessing procedures and comparative evaluation strategies.

## 2. Research Objectives

- Understand the TableVectorNet architecture and segmentation workflow.
- Study benchmark datasets used for table segmentation.
- Verify dataset integrity and XML annotations.
- Establish a consistent preprocessing workflow.
- Support benchmark evaluation using pretrained model weights.
- Analyse the influence of different Non-Maximum Suppression (NMS) strategies.
- Prepare publication-quality research figures and dataset statistics.
- Maintain reproducible research documentation.

## 3. Benchmark Datasets

The experiments focused on two public benchmark datasets.

### 3.1 Wireless Table Warehouse (WTW)

WTW is a large-scale benchmark dataset containing document images with diverse table structures and XML-based cell annotations.

**Dataset statistics:**

| Metric | Value |
|---|---:|
| Training images | 10,970 |
| Testing images | 3,611 |
| Training cells | 1,111,516 |
| Testing cells | 346,686 |
| Average training cells/image | 101.32 |
| Average testing cells/image | 96.01 |

### 3.2 ICDAR2013

ICDAR2013 is a benchmark dataset containing scanned document images with different table layouts, including bordered and borderless tables.

**Dataset statistics:**

| Metric | Value |
|---|---:|
| Training images | 206 |
| Testing images | 52 |
| Training cells | 17,865 |
| Testing cells | 4,308 |
| Average training cells/image | 86.72 |
| Average testing cells/image | 82.85 |

## 4. Research Methodology

The experimental workflow consisted of the following stages:

1. Environment setup and repository exploration.
2. Dataset organization and integrity verification.
3. XML annotation parsing and validation.
4. Image and annotation correspondence checking.
5. Dataset preprocessing and cell extraction.
6. Dataset statistics generation.
7. Pretrained TableVectorNet model inference.
8. Benchmark evaluation and result comparison.
9. Research visualization and documentation.

## 5. My Contributions — Intern 1

My primary responsibilities focused on dataset preparation, preprocessing validation, research visualization and experimental documentation.

### Dataset Verification and Analysis

- Verified WTW and ICDAR2013 dataset organization.
- Validated XML annotation files.
- Checked image–annotation correspondence.
- Examined dataset splits and annotation completeness.
- Identified missing or corrupted files.

### Dataset Statistics

- Generated training and testing dataset statistics.
- Calculated annotated table cell counts.
- Computed average cells per image.
- Prepared dataset comparisons for the research paper.

### Benchmarking Support

- Verified the pretrained TableVectorNet weights.
- Supported benchmark evaluation on WTW and ICDAR2013.
- Examined Standard NMS and No NMS configurations.
- Organized benchmark outputs for comparative analysis.

### Research Paper Contributions

- Prepared Figure 1: Overall benchmarking workflow.
- Prepared Figure 2: Five-channel tensor design.
- Contributed to Table 1: Dataset statistics.
- Contributed to Table 3.
- Prepared publication-quality visualizations and technical documentation.

## 6. TableVectorNet and Five-Channel Representation

TableVectorNet uses a five-channel representation for table-cell localization.

The five channels consist of:

- Channel 0: Cell centre heatmap.
- Channel 1: Distance to top boundary.
- Channel 2: Distance to bottom boundary.
- Channel 3: Distance to left boundary.
- Channel 4: Distance to right boundary.

This representation combines centre-point information with boundary regression maps to support table-cell localization and segmentation.

## 7. Benchmark Evaluation

The pretrained TableVectorNet model was evaluated on the WTW and ICDAR2013 benchmark datasets.

Different post-processing strategies were examined:

- Standard Non-Maximum Suppression (Standard NMS).
- No Non-Maximum Suppression (No NMS).
- Containment NMS.
- Without Containment NMS.

The evaluation considered:

- Precision
- Recall
- F1-Score
- Mean Intersection over Union (Mean IoU)
- Execution time
- Inference throughput

The report documents comparative results for the different configurations and datasets.

## 8. Technologies and Tools

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Image Processing:** OpenCV, Pillow
- **Numerical Computing:** NumPy
- **Visualization:** Matplotlib
- **Geometry Processing:** Shapely
- **Version Control:** Git and GitHub
- **Data Format:** XML annotations

## 9. Research Outcomes and Learning

This internship provided practical experience in:

- Document image analysis.
- Deep learning-based table segmentation.
- Dataset preparation and validation.
- XML annotation processing.
- Benchmarking pretrained models.
- Comparative experimental analysis.
- Scientific visualization.
- Collaborative research and GitHub workflows.

## 10. Conclusion

The internship provided valuable research exposure to document image analysis and deep learning-based table segmentation.

As Intern 1, my contributions focused on dataset verification, preprocessing, dataset statistics, benchmarking support, preparation of research figures, GitHub repository organization and technical documentation.

The completed work contributed to the experimental workflow and documentation of the TableSeg WACV research project.

## 11. Research Figures and Visualizations

### Figure 1 — TableVectorNet Benchmarking Workflow

The overall workflow followed for dataset preparation, preprocessing and benchmarking.

![TableVectorNet Workflow](figures/fig1.png)

### Figure 2 — Five-Channel Tensor Design

Illustration of the five-channel representation used for table-cell localization.

![Five Channel Tensor Design](figures/fig2.png)

### Figure 3 — Benchmark Evaluation Results

Comparative experimental results from the table segmentation benchmarking study.

![Benchmark Evaluation Results](figures/fig3%20Benchmark%20Evaluation%20Results.png)
---

**Internship Organization:** Indian Institute of Technology Tirupati  
**Laboratory:** Vision Technology Lab  
**Research Project:** TableSeg WACV — TableVectorNet  
**Supervisor:** Dr. Kalidas Yeturu
