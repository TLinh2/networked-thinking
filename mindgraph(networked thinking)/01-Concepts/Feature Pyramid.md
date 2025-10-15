---
cssclasses:
  - machine-learning
---

![[feature-pyramid.png]]
This is an improvement for **image pyramid**. 
But here is how it works.

#### Pipeline
1. Start with an input image (e.g., 1920×1080).

2. Apply **convolution + pooling** to extract a **feature map** (e.g., size 1080×810). The idea is that the feature map becomes progressively smaller.
    
3. Apply a **sliding window** to scan the extracted feature map.
    
4. Repeat step 2 multiple times.
    

Now, even if a person covers the whole input image (1920×1080), the feature map becomes smaller and smaller, and the **sliding window** (still fixed in size) can scan that person.



Source : https://arxiv.org/pdf/1612.03144 (FPN paper)