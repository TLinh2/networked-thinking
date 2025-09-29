Đây là thuật toán xử lý chuỗi (string). Mục tiêu là tìm một chuỗi **needle** liệu là có trong chuỗi **haystack** hay không?
`string haystack = "abacaabaccabacabaabb";`
`string needle =   "abacab";`

Nếu là thuật toán **brute force**, sẽ là 2 vòng lặp lồng nhau. Độ phức tạp trong trường hợp tệ nhất là O(n^2).

Với thuật toán KMP thì tối ưu hơn, vì nó tận dụng những phần tử trùng nhau trong chuỗi needle (Ví dụ trong trường hợp trên là "**ab**"). Việc này sẽ giúp giảm bớt phép so sánh dư thừa.
1. Trước hết, tìm một failure function cho needle.
![[failure-function.png]]
2. Bắt đầu so sánh với haystack.
![[needle_vs_haystack.png]]


Link code: https://github.com/TLinh2/leetcode-algorithms/blob/main/string/find_the_index_first_occurence.cpp.