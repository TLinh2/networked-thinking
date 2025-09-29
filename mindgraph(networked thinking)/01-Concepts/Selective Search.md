
Selective search is an improvement over exhaustive search.
1. Generate initial sub-segmentation of input image using the method describe by _Felzenszwalb et al_ in his paper "Efficient Graph-Based Image Segmentation ".
	![[graph-based-segmentation.png]]
2. Recursively combine the smaller similar regions into larger ones. We use Greedy algorithm to combine similar regions to make larger regions. The algorithm is written below.
	**Greedy Algorithm :** 
	`1. From set of regions, choose two that are most similar.
	`2. Combine them into a single, larger region.`
	`3. Repeat the above steps for multiple iterations.`

3. Use the segmented region proposals to generate candidate object locations.
![[graph-based-segmentation(1).png]]

### Similarity in Segmentation
- Color similarity
- Texture similarity
- Size similarity
- Fill similarity

### Selective search in Object recognition

In Object recognition, selective search is used as region proposals, mean it proposes region which possibly contains objects.

And its *result* are **proposal(đề xuất) bounding boxes**. And they are far fewer and smarter than scans the entire image.
![[selective-search.png]]


Refererence : https://www.geeksforgeeks.org/machine-learning/selective-search-for-object-detection-r-cnn/


**Tag**:   