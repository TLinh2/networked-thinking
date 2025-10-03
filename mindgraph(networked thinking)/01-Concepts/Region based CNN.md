---
aliases:
  - R-CNN
cssclasses:
  - machine-learning
---



Traditional method use sliding window to across the image to detect objects. But this requires **a lot of** computation and resources. Because of that, **R-CNN**, was born(**2014**), based on **selective searc**h (a method that propose regions for sliding window instead of scanning the entire image).

- **Region Proposals (Selective Search)**    
    - From the input image, generate ~2000 candidate bounding boxes (region proposals).
    - These are “object-like” areas, much fewer than sliding windows.
- **Feature Extraction (CNN)**
    - Each proposal is cropped & warped to a fixed size (e.g., 224×224).
    - Pass through a pretrained CNN (AlexNet, at that time).
    - Get a feature vector (e.g., 4096-D from the fully connected layer).

- **Classification (SVMs)**
    - Instead of using the CNN’s softmax, train a separate **SVM classifier** for each object class vs. background.
    - Each region proposal gets classified.
- **Bounding Box Regression**
    - A linear regressor adjusts/refines the predicted bounding box coordinates to better fit the object.


### Disadvantages of R-CNN
- Too slow for real-time
	Each image has to be **resized**, **crop**, **passed** through CNN. And that means it takes several minutes to process an image (on hardware at that era)
- High storage cost
	If each image must have 2000 region proposals, we need to save many images
- Complex architecture
	Use selective search -> CNN extract features -> SVM classifier

### Other variations of R-CNN
[[Fast R-CNN]],



**Tag**: #R-CNN-family #deep-learning #CNN-evolution 