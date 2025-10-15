---
cssclasses:
  - machine-learning
---

#### The context of its emergence
At this time (2013), AlexNet(2012) was introduced and drew a great attention from researchers into CNNs.
But, CNNs now mostly **focused** on **classification**. *BUT* in **detection** and **localization**, they still used SVM + hand-crafted features extraction, (not end-to-end).

So, there is it, **OverFeat**.
1. **Classification** – like AlexNet.
2. **Localization** – find locations of objects.
3. **Detection** – detect object.
#### How can OverFeat create bouding box?

1. Input image → CNN → feature map.
    
2. Sliding window across feature map.
    
3. Each window → classification + bounding box regression.
    
4. Repeat step 1 with multiscales [[Image Pyramid]].
     
5. Merge results with **NMS**.  
    👉 Final bounding boxes of detected objects.

---
#### Related
[[Deep Learning]],
[[Convolutional Neural Network|CNN]],
[[AlexNet]],
[[Yann LeCun]],


---
**Tag**: #deep-learning #CNN-evolution #


Source : https://arxiv.org/pdf/1312.6229