# Minimum Dominating Set

Tập thống trị là những đỉnh thuộc đồ thị sao cho với mỗi đỉnh bất kì trên đồ thị đều tồn tại ít nhất một cạnh chung liên kết với ít nhất 1 đỉnh thuộc tập thống trị. Việc đi tìm tập thống trị có kích thước nhỏ nhất đa được chứng minh thuộc lớp bài toán NP-hard, do đó sẽ không tồn tại một thuật toán để giải quyết bài toán này một cách hiệu quả hoàn toàn. Tuy nhiên, ta có thể tiếp cận theo hướng giải trên một số lớp đồ thị phổ biến để đưa ra lời giải chính xác.

Nghiên cứu này sử dụng khái niệm Cây phân rã - Decomposition Tree để phân tách đồ thị ban đầu thành một cấu trúc dạng cây. Từ đó sử dụng kỹ thuật quy hoạch động trên cấu trúc cây phân rã để tìm tập thống trị cực tiểu của đồ thị đã cho.

Thuật toán được triển khai được tham khảo từ nghiên cứu có tên [Improved Tree Decomposition Based Algorithm for Domination-like Problems](https://link.springer.com/chapter/10.1007/3-540-45995-2_52)
