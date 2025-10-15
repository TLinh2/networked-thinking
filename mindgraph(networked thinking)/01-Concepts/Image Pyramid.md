---
cssclasses:
  - machine-learning
---

Before **2017**,
When we use [[Support Vector Machine|SVM]] + hand-crafted features, we have to apply a **sliding window** (e.g., 64×128) to scan the whole image. By doing this, the sliding window cuts thousands of patches and tells us whether each small patch contains a person or not.

But there is a **problem**:  
If an image has a person covering the whole frame (e.g., 1920×1080 pixels), and the sliding window is only 64×128, how can it detect that person?

That is why the **Image Pyramid** was introduced.  
The idea is to **resize** the original image step by step:  
1920×1080 → 960×540 → 480×270 → …  
By doing this, the sliding window can still work effectively across multiple scales. And the problem now is solved. Now sliding window can detect that person because the whole image is smaller but the size of sliding window still fixed. And it can scan the whole person.

![[image-pyramid.png]]

#### Disadvantages
But in this way, it is very slow. Because for each scale, it has to apply a sliding window -> create many images -> extract features (multiple conv and pooling layers) -> ...
So, [[Feature Pyramid]] was introduced to improve it.


#### Related
[[Feature Pyramid]]


**Tag**:
