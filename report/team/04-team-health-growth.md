# Bài 4 · Team Health & Growth Plan

## Hiện trạng

| Khía cạnh | Trung bình | Thấp–cao | Dữ liệu từ Day 19 và quan sát khi chấm |
| --- | ---: | --- | --- |
| Chất lượng AI | 2,7 | 2–4 | Option C điền sai hạn Slide trong tình huống dựng sẵn, phiếu T2 và T3 chưa ghi nhận tester tự phát hiện; chưa đánh giá trên model thật. |
| Tiến độ | 3,3 | 3–4 | Đã có 3 prototype HTML, 3 phiếu thử và chốt 1 thay đổi cho vòng sau, nhưng bản cải tiến có trích dẫn cạnh hạn và quy trình tạm dừng chưa xong để thử. |
| Tinh thần team | 4,7 | 4–5 | Cả 3 thành viên chia sẻ thẳng thắn điểm chưa đạt ở Day 19 và góp ý trực tiếp cho nhau; còn rủi ro dồn việc dựng prototype vào một người. |
| Tốc độ ra sản phẩm | 3,3 | 3–4 | Dựng nhanh được 3 bản HTML để thử trong Day 19, nhưng chưa có số đo thời gian từ lúc chốt thay đổi đến khi có bản kiểm thử mới. |

**Chênh lệch lớn nhất** **Chất lượng AI** lệch 2 điểm (2–4: Quân chấm 4, Ba và Bình chấm 2) theo [phiếu 1–5](../working/04-diem-ca-nhan.md). Nguyên nhân là Quân nhìn từ trải nghiệm giảm thao tác ở T1 (chọn Option C vì bảng điền sẵn và vẫn sửa được), trong khi Ba và Bình đánh giá theo độ tin cậy kỹ thuật và kiểm thử (phản hồi vẫn dựng sẵn, chưa có model thật và lỗi sai hạn Slide chưa được tester phát hiện). **Điều nhóm rút ra:** không đánh giá chất lượng dựa trên cảm giác tiện tay, mà phải gắn nguồn đối chiếu cạnh hạn và đo trực tiếp tỷ lệ tester tự phát hiện lỗi trong vòng thử tới, dựa trên [kết quả Day 19](https://github.com/minhquan2955/K5-Track1-Day19-Mimir/blob/main/interview/group-feedback-synthesis.md).

## Kế hoạch 30 ngày

| Ưu tiên | Việc và thời hạn | Phụ trách dự kiến | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Phát hiện hạn AI điền sai | Ngày 1–7, bổ sung trích dẫn cạnh hạn, hiển thị hai nguồn khi xung đột và kiểm tra luồng sửa trước khi chốt | Ba | Bản demo có ca Slide và ca Use Case chưa rõ hạn, mỗi ca có kết quả mong đợi |
| Kiểm thử ít thiên lệch hơn | Ngày 8–20: thử 4–6 lượt với người chưa từng thấy prototype, cùng nhiệm vụ (người nhận và hạn Use Case, hạn Slide). Đổi thứ tự bản gốc và bản cải tiến giữa hai nửa số lượt, dùng một lời dẫn viết sẵn và quay màn hình mỗi lượt | Bình | Mỗi lượt có phiếu ghi thứ tự bản, nguyên văn lời dẫn, hạn Slide tester chốt cuối (đối chiếu đáp án thứ 7) và việc đã mở tin nhắn gốc trước khi điều phối gợi ý chưa. Có ít nhất 4 phiếu đủ ô |
| Kiểm soát phạm vi đọc và dừng thử | Ngày 21–30, rà nguồn được phép, diễn tập tạm dừng và cập nhật tay trên dữ liệu giả | Quân | Có checklist đồng ý, danh sách nguồn và biên bản diễn tập ghi người ra quyết định |

**Năng lực cần nâng** Governance cho vai trò kỹ thuật (Ba), tự đánh giá dự kiến L1 → hướng tới L2. Trong 30 ngày, lập bảng quyền theo nguồn, mô phỏng một lần đọc ngoài phạm vi và nhờ Quân, Bình rà quy trình ngắt xử lý.

**Hỗ trợ cần bổ sung** Một cố vấn bảo vệ dữ liệu để rà quyền đồng ý, phạm vi đọc và điều kiện lưu/xóa trước khi đề xuất thử với chat thật.
