Day: 01/04/2026
Experiment: Detect problem with yolo 2 stage model
Problem: Yolo 2 stage is too slow
What I tried:
- Identify pipeline
	`FOR mỗi ảnh:`
	    `1. Load image (CPU + I/O)`
	    `2. Resize → quantize → YOLO input`
	    `3. YOLO inference (TFLite INT8)`
	    `4. Parse 8400 boxes (CPU loop)`
	    `5. FOR mỗi box:`
	        `5.1 Crop ảnh`
	        `5.2 Resize 224x224`
	        `5.3 Quantize`
	        `5.4 Classifier inference (TFLite INT8)`
	    `6. Matching với GT (CPU loop)`
- Calculate time for each of this
![[time-for-each-work.png]]
Arcordding to this image, 90% time in Classifier, and I detect the root cause is boxes.
![[boxes.png]]
the number of boxes is too **large**, such as **235**, **192**, ... for each image, and **each box** it will call classifier (ResNet/ MobileNet), that's what make it too slow.

I will try to reduce the number of box.

