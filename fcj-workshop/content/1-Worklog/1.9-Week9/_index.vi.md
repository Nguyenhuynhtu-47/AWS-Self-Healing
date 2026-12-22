---
title: "Nhật ký công việc Tuần 9"
date: 2026-12-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
# Tuần 9: Xử lý yêu cầu tạo PR bị hết thời gian chờ (26/11/2026 – 02/12/2026)

### Mục tiêu Tuần 9

- Phân biệt lỗi đầu vào với lỗi phản hồi.
- Xác định khi nào có nguy cơ tạo PR trùng.
- Đánh giá giới hạn của kiểm thử mô phỏng.

### Công việc cần thực hiện trong tuần

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Ngày bắt đầu</th><th scope="col">Ngày hoàn tất</th><th scope="col">Tài liệu tham khảo</th></tr></thead>
<tbody>
<tr><td>5</td><td>- So sánh ba đầu vào gồm thiếu detail, sai nguồn và sai tên cảnh báo.<br>&emsp;+ Ghi điểm dự kiến dừng và những lời gọi bên ngoài cần bỏ qua.</td><td>26/11/2026</td><td>26/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
<tr><td>6</td><td>- Đọc ca kiểm thử khôi phục khi nhánh sửa đã tồn tại.<br>&emsp;+ Kiểm tra cách phân biệt nhánh chưa có PR với nhánh đã gửi yêu cầu duyệt.</td><td>27/11/2026</td><td>27/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
<tr><td>2</td><td>- Phân tích tình huống GitHub nhận yêu cầu nhưng phản hồi về quá chậm.<br>&emsp;+ Tìm PR theo nhánh nguồn và nhánh đích trước khi đề xuất gửi lại.</td><td>30/11/2026</td><td>30/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
<tr><td>3</td><td>- Đối chiếu kiểm thử cấu hình đích với việc giao sự kiện thật.<br>&emsp;+ Chỉ ra những vấn đề về quyền hoặc kết nối mà dữ liệu mô phỏng có thể bỏ sót.</td><td>01/12/2026</td><td>01/12/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
<tr><td>4</td><td>- Soạn ba câu hỏi cho người xem demo.<br>&emsp;+ Sự cố nào tạo PR, có bao nhiêu đề xuất cùng nguồn và ai được quyền duyệt?</td><td>02/12/2026</td><td>02/12/2026</td><td><a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews">GitHub PR reviews</a></td></tr>
</tbody>
</table>
</div>

### Kết quả Tuần 9

- Tôi nhận ra rằng hết thời gian chờ chưa cho biết thao tác ghi thành công hay thất bại.
- Nếu tìm thấy PR phù hợp, tôi sẽ đối chiếu nội dung và trạng thái trước khi cân nhắc tạo thêm PR.

### Tài liệu tham khảo

- [Testing Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html)
- [GitHub Pull Requests API](https://docs.github.com/en/rest/pulls/pulls)
- [GitHub PR reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
