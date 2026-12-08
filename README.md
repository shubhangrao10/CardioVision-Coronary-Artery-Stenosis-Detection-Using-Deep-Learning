CardioVision | Coronary Artery Stenosis Detection Using Deep Learning

Tech Stack: Python, PyTorch, YOLOv8, OpenCV, NumPy, Pandas, Streamlit, Computer Vision

Developed an end-to-end medical imaging pipeline using the ARCADE dataset of 3,000 annotated coronary angiograms for coronary artery segmentation and stenosis localization.

Fine-tuned two YOLOv8n-Seg models using transfer learning, automated COCO-to-YOLO annotation conversion, dataset caching and optimized 320 × 320 image preprocessing.

Achieved 49.57% validation and 47.10% test mask mAP@50 for coronary artery segmentation, with a test precision of 52.75% and recall of 47.47%.

Evaluated model generalization using independent test datasets, precision, recall and mAP@50:95, identifying small-lesion detection as a key performance bottleneck.

Developed an interactive Streamlit application for stenosis localization, segmentation overlays, confidence-based filtering and geometry-based diameter reduction estimation.
