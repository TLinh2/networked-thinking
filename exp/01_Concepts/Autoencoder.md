---
aliases:
  - AE
---
là mô hình học cách nén dữ liệu (giúp giảm tải khi truyền đi) và giải nén chính dữ liệu đó.

Và latent space là nơi chứa những thông tin quan trọng đó.

![[autoencoder.png|697]]
Hàm loss,
$$
L = \|x - \hat{x}\|^2
$$
Nhưng nó có nhược điểm,
Latent space không có cấu trúc rõ ràng
Các điểm trong z có thể rời rạc và không liên tục.

Nên có phiên bản cải tiến là **VAE**.
## Variational Autoencoder (VAE)
VAE không học để nhớ như AE, nó hiểu cấu trúc không gian của dữ liệu

| AE                         | VAE                                 |
| -------------------------- | ----------------------------------- |
| Encode thành một hàm "nhớ" | Encode thành một phân phối xác suất |
