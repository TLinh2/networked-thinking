Thông thường Model NLP sẽ có 2 phần: Backbone + Head.
### Backbone
Backbone trong các mô hình NLP đảm nhân nhiệm vụ:
Biến `input_ids → vector biểu diễn (embedding có nghĩa)`

Chẳng hạn như:
`{`  
`"input_ids": [0, 314, 982, 721, 555, 2],`  
`"attention_mask": [1, 1, 1, 1, 1, 1]`  
`}`

`input_ids` trên sẽ thành một vector (768 chiều) chẳng hạn.
*Trực giác: Backbone là **người hiểu dữ liệu**.*
### Head
Head là phần thêm vào để xử lý một bài toán cụ thể. 
Ví dụ: `self.classifier = nn.Linear(768, 3)`

*Trực giác: Head = **người đưa ra quyết định cuối cùng***
