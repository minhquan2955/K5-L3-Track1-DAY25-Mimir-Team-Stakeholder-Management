# Bài 3 · Thiết kế AI team Mimir

**Giai đoạn** Kiểm chứng Option C sau thử nghiệm prototype Day 19. **Kiến trúc tập trung** trong một nhóm 3 người:
- **Nhu cầu phối hợp:** thiết kế luồng duyệt bảng, kiểm thử phát hiện sai hạn và kiểm soát phạm vi nguồn dữ liệu gắn chặt với nhau, cần phản hồi qua lại hằng ngày.
- **Lợi ích của mô hình:** thống nhất tiêu chí đánh giá và chuẩn dữ liệu trên một đầu mối duy nhất, giảm độ trễ bàn giao khi team nhỏ và chưa mở rộng nhiều nhóm người dùng.
- **Hạn chế và cách quản lý:** dễ phụ thuộc vào một người dựng prototype (Ba) và dễ nghẽn khi vừa sửa giao diện vừa lo kiểm soát truy cập; nhóm quản lý bằng cách chia sẻ kịch bản thử, ghi rõ quy trình tạm dừng/cập nhật tay (Quân là A, Ba là R) và nhờ cố vấn bảo vệ dữ liệu rà trước khi dùng dữ liệu thật.

**Team Topologies** Stream-aligned team. Mimir sở hữu luồng từ nhập biên bản và đoạn chat đã chọn đến bảng việc có nguồn để nhóm phó đối chiếu, xử lý mục mơ hồ và chốt trước khi chia sẻ.

```mermaid
flowchart LR
    U["Nhóm phó pilot"] <-->|Phản hồi và xác nhận| Q["Quân · điều phối sản phẩm"]
    Q <-->|Kịch bản và kết quả| B["Bình · kiểm thử"]
    Q <-->|Phạm vi và ưu tiên| A["Ba · prototype"]
    B <-->|Ca lỗi và sửa lỗi| A
    G["Còn thiếu · bảo vệ dữ liệu, AI evaluation, tích hợp"] -.-> Q
```

| Vai trò | Hiện tại, theo Day 19 và phân công đề xuất | Nhu cầu nếu tiến tới pilot trong 6 tháng |
| --- | --- | --- |
| Điều phối sản phẩm / UX | Quân, Option A và T1 | Sở hữu tiêu chí nghiệm thu, phạm vi và luồng làm tay |
| Kiểm thử / nghiên cứu | Bình, Option B và T2 | Chuẩn hóa kịch bản, ghi cách người dùng phát hiện sai |
| Prototype / kỹ thuật | Ba, Option C và T3 | Duy trì luồng chốt bảng, hoàn tác và tạm dừng |
| Bảo vệ dữ liệu | Thiếu đầu mối chuyên trách | Rà quyền truy cập, đồng ý, lưu và xóa dữ liệu |
| Kỹ sư đánh giá AI | Thiếu, phản hồi AI đang dựng sẵn | Bộ ca chuẩn và kiểm thử hồi quy nếu kết nối model thật |
| Kỹ sư tích hợp / vận hành | Thiếu, đang thử HTML | Quyền truy cập, theo dõi lỗi và phục hồi nếu pilot dùng thật |

| Ưu tiên | Vị trí | Cách bổ sung | Lý do |
| ---: | --- | --- | --- |
| 1 | Cố vấn bảo vệ dữ liệu | Hợp tác với mentor hoặc đầu mối bảo mật | Chốt phạm vi nguồn, quyền đồng ý và cách tạm dừng trước khi dùng dữ liệu thật |
| 2 | Kỹ sư đánh giá AI | Tự tuyển nếu mở rộng đội | Xây bộ kiểm thử người nhận, hạn và mâu thuẫn nguồn trước khi kết nối model thật |
| 3 | Kỹ sư tích hợp / vận hành | Thuê ngoài theo đợt | Chỉ cần khi đã đạt tiêu chí thử và chuẩn bị tích hợp bảng việc thật |
