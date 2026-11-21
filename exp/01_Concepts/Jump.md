### Definition:  
1 loại instruction của máy tính. Giúp nhảy, hoặc trỏ đến địa chỉ khác.
  
### Intuition:  
![[jump.png]]
  Câu lệnh trên thực hiện instruction jump đến địa chỉ 0000h. Lúc này nó sẽ trỏ về giá trị tại 0000h address.
### Why important:  
Giả sử muốn nhân một số cho 8.
Chúng ta có thể cộng số đó 8 lần với chính nó.
Nếu số đó nằm ở địa chỉ A7h chẳng hạn, vậy thì sau mỗi lần cộng ta chỉ việc jump về địa chỉ A7h một lần nữa.
Nhưng nếu chỉ jump, nó sẽ không bao giờ biết dừng, vậy nên ta mới cần tới [[Conditional jump]]

  ---
Connections:  
[[]]