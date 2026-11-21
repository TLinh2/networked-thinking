Tokenizer là một bước quan trọng trong việc xử lý văn bản, đặc biệt là khi chạy một mô hình AI xử lý ngôn ngữ tự nhiên.

Ví dụ về bước tokenizer văn bản:
	Tôi thích AI.

**Bước 1**: Tùy theo tokenizer, nó có thể tách thành như sau.
→ \["Tôi", "thích", "học", "AI"]
hoặc 
→ \["Tôi", "thích", "học", "A", "I"]
**Bước 2**: Gán mỗi tokenizer cho một số tương ứng trong vocabulary.
 \["Tôi", "thích", "học", "AI"]
→ `[314, 982, 721, 555]`
**Bước 3**: Thêm token đặc biệt.
Transformer cần thêm:
- `[CLS]` (bắt đầu câu)
- `[SEP]` (kết thúc)
→ `[0, 314, 982, 721, 555, 2]`
**Bước 4**: Attention mask
attention_mask = `[1, 1, 1, 1, 1, 1]`

**OUTPUT**: 
`{`  
`"input_ids": [0, 314, 982, 721, 555, 2],`  
`"attention_mask": [1, 1, 1, 1, 1, 1]`  
`}`
