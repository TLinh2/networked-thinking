### Definition:  
là một chuẩn mô tả graph toán học của ONNX framework.

### Intuition
Nó giống với biến thể chăng, biến thể 13 khác biến thể 15 chẳng hạn.

### Why important:  
Mỗi opset định nghĩa:
- Conv hoạt động ra sao
- ReduceMean có tham số gì
- Slice nhận bao nhiêu input

### Context
Khi export model từ Pytorch sang,
`torch.onnx.export(`
    `model_mobileNetv2,`
    `dummy_input,`
    `"models/onnx/mobilenet_v2.onnx",`
    `input_names=["input"],`
    `output_names=["output"],`
    `opset_version=`
`)`

  ---
Connections:  
[[Graph]]