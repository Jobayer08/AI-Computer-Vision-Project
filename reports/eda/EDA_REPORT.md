
# CXR Insight — Exploratory Data Analysis Report

## 1. Dataset Overview

- Training images: 15,000
- Test images: 3,000
- Annotation rows: 67,914
- Unique Radiologists: 17
- Abnormality classes: 14
- No finding: 10,606 images

## 2. Image Quality

- Inspected images: 15,000
- Corrupted images: 0
- Image format: JPEG
- Color mode: RGB
- Image dimensions: Variable

## 3. Annotation Quality

- Valid bounding boxes: 36,096
- Invalid bounding boxes: 0
- Partial bounding boxes: 0
- Missing bounding boxes: 31,818
- All missing boxes belong to No finding annotations.

## 4. Radiologist Analysis

- Three readers per training image.
- 45,000 reader-image assignments.
- Different levels of class-specific agreement.
- Multiple boxes may exist for the same image-class-reader combination.

## 5. Class Imbalance

- Most frequent abnormality: Aortic enlargement
- Least frequent abnormality: Pneumothorax
- Any-reader positives differ significantly across classes.

## 6. Multi-label Analysis

- Multiple abnormalities can coexist in one image.
- Any-reader and majority-reader labels were analyzed.
- Class co-occurrence and Jaccard similarity were calculated.
- Integer overflow was corrected using int64.

## 7. Important Limitations

- Original DICOM metadata is unavailable in the JPEG package.
- Patient identifiers are not present in the inspected CSV.
- Radiologist annotations may disagree on individual findings.
- The 3,000 test images have no corresponding labels in the provided train.csv.

## 8. Next Stage

Build a reproducible medical image preprocessing
pipeline for classification and object detection.
