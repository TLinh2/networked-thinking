Cho:
- một điểm $P$
- một điểm $Q=kP$
tìm $k$.

**Điểm mấu chốt**: Tìm $Q=kP$ dễ, nhưng tìm k từ $P$ và $Q$ cực khó.
Và cryptography đã tận dụng ý tưởng này.

#### ECC - Elliptic Curves Cryptography
![[elliptic-curves.mp4]]
Giả sử có P (là g trong video trên), chúng ta có 2P, 3P, ... thông qua phép toán phức tạp.
![[scattered-elliptic-curves.png]]
Sau hữu hạn k bước, chúng ta sẽ có hình trên (giả sử ghi lại toàn bộ bước nhảy k).
Vậy thì nếu chúng ta có điểm bắt đầu P, và một điểm kết thúc Q, nhưng tìm ra k bước nhảy rất khó.

#### Liên quan đến Fermat's Theory
Điểm thú vị là nó liên quan đến Fermat's Theory, khi nó cần phải chứng minh thông qua elliptic curves.