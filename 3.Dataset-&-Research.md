## Dataset Selection & Preparation

### Primary Dataset: RGB-D Stair Dataset

**Source**: Public research dataset for stair detection studies  
**Original Purpose**: Computer vision research for autonomous navigation  
**Total Images**: 400+ images with RGB + depth information  
**Annotation Format**: Pascal VOC XML (converted to YOLO format)

#### Dataset Composition

| Split | RGB Images | Depth Maps | Labels | Usage |
|-------|-----------|------------|--------|-------|
| **Train** | 280 | 280 | 280 | Model training |
| **Validation** | 60 | 60 | 60 | Hyperparameter tuning |
| **Test** | 60 | 60 | 60 | Final evaluation |

#### Stair Type Distribution

| Type | Count | Percentage | Description |
|------|-------|------------|-------------|
| Ascending | 150 | 37.5% | Stairs going upward |
| Descending | 180 | 45% | Stairs going downward |
| Side View | 70 | 17.5% | Profile/lateral view |

### Why This Dataset Was Selected

**1. Domain Specificity**
- Purpose-built for stair detection research
- Real-world stair environments (homes, offices, outdoor)
- Includes RGB-D data (though we used only RGB for mobile deployment)

**2. Annotation Quality**
- Professional bounding box annotations
- Consistent labeling across images
- Pascal VOC format (industry standard)

**3. Environmental Diversity**
- Multiple lighting conditions (natural, artificial, mixed)
- Various stair materials (wood, concrete, metal, carpet)
- Different stair widths and configurations
- Indoor and outdoor scenarios

**4. Size Appropriateness**
- 400 images sufficient for YOLO transfer learning
- Pre-trained COCO weights provide base knowledge
- Avoids overfitting while enabling specialization

**5. Accessibility**
- Publicly available research dataset
- No privacy concerns (no people visible)
- Reproducible results for academic validation

### Dataset Limitations & Mitigation

#### Identified Limitations:

1. **Limited Spiral Stairs**: Only 12 examples
   - **Mitigation**: Labeled as "UNKNOWN" class, focused on straight stairs

2. **Depth Data Unused**: RGB-only for TFLite efficiency
   - **Trade-off**: Faster inference > 3D accuracy on mobile

3. **No Rain/Snow Conditions**: Primarily indoor dataset
   - **Future Work**: Augment with weather variations

4. **Single-class Annotations**: All stairs labeled as "stairs"
   - **Enhancement**: Manual sub-classification during preprocessing

### Annotation Process

#### Original Format: Pascal VOC XML
```xml
<annotation>
  <filename>stair_001.jpg</filename>
  <object>
    <name>stairs</name>
    <bndbox>
      <xmin>120</xmin>
      <ymin>80</ymin>
      <xmax>520</xmax>
      <ymax>450</ymax>
    </bndbox>
  </object>
</annotation>
```

#### Conversion to YOLO Format
```
0 0.500000 0.413281 0.625000 0.734375
# class x_center y_center width height (normalized)
```

**Conversion Script**: `convert_pascal_to_yolo.py`
- Automated XML → TXT conversion
- Bounding box normalization
- Train/val/test split generation
- Data integrity validation

#### Manual Enhancement

For each image, we added:
1. **Stair Type Label**: Ascending/descending/side classification
2. **Quality Check**: Verified bounding box accuracy
3. **Lighting Assessment**: Tagged low-light images
4. **Challenging Cases**: Flagged partial occlusions

### Data Quality Assurance

**Pre-training Validation:**
- Visualized all 400 bounding boxes
- Checked for annotation errors (found and fixed 8)
- Verified class distribution balance
- Confirmed image resolution consistency (640×640)

**Data Augmentation (via Ultralytics):**
- Horizontal flip: 50% probability
- Rotation: ±10 degrees
- Scale variation: 0.1-1.9x
- HSV color shift
- Mosaic augmentation (4 images combined)

### Research Papers Referenced

#### 1. **YOLOv8 Architecture**
- Jocher, G., et al. (2023). "Ultralytics YOLOv8"
- **Key Insights**: Anchor-free detection, improved backbone, task-aligned assignment
- **Application**: Model architecture selection and training strategy

#### 2. **Stair Detection for Assistive Technology**
- Cheng, K., et al. (2021). "Real-time Stair Detection Using RGB-D Sensors"
- **Key Insights**: Importance of depth cues, common failure modes
- **Application**: Distance estimation heuristics

#### 3. **Mobile Object Detection**
- Howard, A., et al. (2019). "Searching for MobileNetV3"
- **Key Insights**: Efficiency vs. accuracy trade-offs for mobile deployment
- **Application**: Model size optimization (TFLite Float32)

#### 4. **Visual Accessibility Systems**
- Tapu, R., et al. (2020). "Wearable Assistive Devices for Visually Impaired"
- **Key Insights**: Multi-modal feedback importance, real-world testing challenges
- **Application**: Audio + haptic interface design

#### 5. **Transfer Learning for Small Datasets**
- Tan, M., & Le, Q. (2019). "EfficientNet: Rethinking Model Scaling"
- **Key Insights**: Pre-trained models critical for limited data scenarios
- **Application**: Using COCO-pretrained YOLOv8 weights