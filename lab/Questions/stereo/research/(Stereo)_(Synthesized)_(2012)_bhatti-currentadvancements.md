![[Pasted image 20261119103240.png]]
Bio-engineering: The required computational power and speed required make it difficult to develop a real-time autonomous system.

### Stereo vision + segmentation
![[Pasted image 20261119111143.png]]


### Depth Estimation
![[Pasted image 20261119160739.png]]
Occluded points in some cases can be solved by interpolated.


![[Pasted image 20261119161145.png]]
Left eye, right eye and ground truth.

**Methods**: 
Epipolar geometry problem
![[Pasted image 20261119161351.png]]
$C_l, C_r$: eyes
$L, R$: image planes
$P$: physical point
$p_l,p_r$: projections of P on planes $L, R$

Simplified version:
![[Pasted image 20261119161907.png]]