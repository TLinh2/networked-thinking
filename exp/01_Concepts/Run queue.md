#os 
là hàng đợi của các tiến trình (process/thread) chờ đến lượt để CPU chạy.
Trong hệ điều hành, khái niệm này còn là metrics để đo tại một thời điểm có bao nhiêu thread phải chờ đến lượt.
##### Trực giác
Giả sử run queue = 2.95. Nghĩa là:
Trung bình tại mỗi thời điểm (trong cửa sổ 5 hoặc 15 phút), có khoảng **2.95 process/thread runnable nhưng chưa được CPU xử lý ngay**

##### Ý nghĩa
Nếu chỉ số run queue cao -> có **nhiều** thread tranh cpu.