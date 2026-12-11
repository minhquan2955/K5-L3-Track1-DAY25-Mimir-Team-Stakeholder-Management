# Thông tin nhóm Mimir

- **Trưởng nhóm** Nguyễn Minh Quân ([minhquan2955](https://github.com/minhquan2955))
- **Đề tài đã chọn** Meeting notes – Biên bản và chia việc tự động
- **Repo chung** [Day 25](https://github.com/minhquan2955/K5-L3-Track1-DAY25-Mimir-Team-Stakeholder-Management)

## Thành viên

| STT | Họ và tên         | MSSV        | Vai trò                         | Phân công Day 25                                     |
| --: | ----------------- | ----------- | ------------------------------- | ---------------------------------------------------- |
|   1 | Nguyễn Minh Quân  | 2A202603510 | Điều phối nhóm và phạm vi pilot | Bài 1, pitch và RACI (Bài 2)                         |
|   2 | Nguyễn Văn Ba     | 2A202603489 | Kỹ thuật và kiểm soát truy cập  | Sơ đồ AI team (Bài 3), rà quy trình tạm dừng ở Bài 2 |
|   3 | Đỗ Thị Thanh Bình | 2A202603709 | Kiểm thử và tổng hợp phản hồi   | Team Health & Growth (Bài 4), rà cách đo ở Bài 2     |

## Sử dụng AI

| Công cụ | Dùng vào việc gì                    | Nội dung kiểm tra                                                                                                                                    |
| ------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Codex   | Soạn và rà soát nội dung bài Day 25 | Tôi dùng Codex để rà ma trận stakeholder, kiểm tra mỗi dòng RACI có đúng một người chịu trách nhiệm cuối và kiểm tra các mốc trong kế hoạch 30 ngày. |
| Antigravity (Gemini) | Rà soát Bài 3, Bài 4 và phần đóng góp của Ba | Ba dùng để rà tiêu chí CP3/CP4 theo RUBRIC.md, đối chiếu số liệu Day 19 khi chấm Team Health và tự kiểm tra lại toàn bộ nội dung trước khi commit. |

## INDIVIDUAL · Đóng góp cá nhân

Nhóm đã chốt các phân công dưới đây. Mỗi thành viên bổ sung kết quả thực tế, bằng chứng và điều rút ra khi hoàn thành phần việc.

### NguyenMinhQuan-2A202603510

- **Phần việc** Lập ma trận stakeholder, soạn pitch và phân vai RACI. [Bài 1](report/team/01-stakeholder.md) · [Bài 2](report/team/02-pitch-raci.md)
- **Kết quả thực tế** Tôi lập ma trận cho bảy stakeholder, ghi mối lo và cách làm việc với từng bên. Tôi soạn pitch đề xuất thử Option C trên dữ liệu giả và lập bảng RACI năm dòng, trong đó có quy trình tạm dừng hệ thống và bước xin quyết định dùng chính thức. [Bài 1](report/team/01-stakeholder.md) · [Bài 2](report/team/02-pitch-raci.md)
- **Rà soát bài nhóm** Tôi kiểm tra mỗi dòng RACI có đúng một người chịu trách nhiệm cuối và ít nhất một người thực hiện. Tôi cũng tự chấm bốn khía cạnh Team Health và ghi căn cứ cho từng điểm. [Bảng RACI](report/team/02-pitch-raci.md#raci-đề-xuất) · [Phiếu điểm](report/working/04-diem-ca-nhan.md)
- **Điều rút ra** Khi phân vai, tôi thấy cần làm rõ ai có quyền tạm dừng hệ thống trong lúc thử và ai quyết định dùng chính thức. Khi rà pitch, tôi thấy người dùng thích bảng được điền sẵn, nhưng nhóm vẫn cần quan sát xem họ có tự phát hiện và sửa hạn sai trước khi chốt hay không.

### NguyenVanBa-2A202603489

- **Phần việc** Thiết kế sơ đồ AI team và rà trách nhiệm khi cần tạm dừng hệ thống. [Bài 3](report/team/03-ai-team.md) · [Bài 2](report/team/02-pitch-raci.md)
- **Kết quả thực tế** Hoàn thiện [Bài 3](report/team/03-ai-team.md) (kiến trúc tập trung, Stream-aligned team, sơ đồ Mermaid, bảng vai trò hiện tại/6 tháng và thứ tự bổ sung 3 vị trí); tự chấm 4 khía cạnh Team Health (2, 3, 4, 3) kèm căn cứ trong [phiếu điểm](report/working/04-diem-ca-nhan.md) và tổng hợp điểm nhóm cùng chênh lệch lớn nhất (Chất lượng AI: 2–4) sang [Bài 4](report/team/04-team-health-growth.md).
- **Đóng góp vào thảo luận** Tiếp thu góp ý của Bình để bổ sung rõ nhu cầu phối hợp, lợi ích và hạn chế phụ thuộc một người dựng prototype cùng cách quản lý ở [Bài 3](report/team/03-ai-team.md); rà dòng RACI tạm dừng hệ thống (`R=Ba, A=Quân`) và phương án xử lý mâu thuẫn nguồn ở [Bài 2](report/team/02-pitch-raci.md); hoàn thiện pitch cá nhân 3 câu gửi thành viên cung cấp tin nhắn trong [nháp pitch](report/working/02-pitch-ca-nhan.md).
- **Điều rút ra** Khi đối chiếu điểm Team Health, góc nhìn kỹ thuật cho thấy điểm yếu nhất hiện tại là chất lượng AI (phản hồi dựng sẵn, chưa có cờ xung đột) và rủi ro phụ thuộc một người dựng prototype. Vì vậy ưu tiên số 1 không phải nối model ngay mà là rà quyền dữ liệu/cơ chế tạm dừng và đặt nguồn gốc cạnh hạn để người dùng tự kiểm chứng.

### DoThiThanhBinh-2A202603709

- **Phần việc** Soạn kế hoạch cải thiện trong 30 ngày và rà cách đo kết quả thử. [Bài 4](report/team/04-team-health-growth.md) · [Bài 2](report/team/02-pitch-raci.md)
- **Kết quả thực tế** Tôi tự chấm bốn khía cạnh Team Health (chất lượng AI 2, tiến độ 4, tinh thần team 5, tốc độ ra sản phẩm 3) kèm căn cứ trong [phiếu điểm](report/working/04-diem-ca-nhan.md). Tôi rà phần cách đo ở Bài 2 và viết lại hàng "Kiểm thử ít thiên lệch hơn" trong [Bài 4](report/team/04-team-health-growth.md): số lượt thử, cách đổi thứ tự hai bản, lời dẫn cố định và dấu hiệu hoàn thành.
- **Đóng góp vào thảo luận** Tôi góp ý với Quân ở [Bài 1](report/team/01-stakeholder.md) rằng nhóm phó phụ trách bảng việc đang xếp ở ô ảnh hưởng thấp nhưng lại được gắn nhãn Champion 2, mâu thuẫn với định nghĩa Champion là người ủng hộ và có ảnh hưởng. Tôi góp ý với Ba ở [Bài 3](report/team/03-ai-team.md) rằng phần lập luận chọn kiến trúc tập trung chưa nêu hạn chế (như phụ thuộc vào một người dựng prototype) và cách nhóm quản lý hạn chế đó.
- **Điều rút ra** Khi chấm có căn cứ, tôi thấy chất lượng AI là điểm thấp nhất vì chưa có model thật và lỗi hạn Slide chưa ai phát hiện. Khi rà phần đo, tôi nhận ra chỉ thêm tin nhắn gốc cạnh hạn thì chưa đủ để biết người dùng có tự phát hiện lỗi. Cần đổi thứ tự thử, giữ lời dẫn cố định và ghi lại việc tester có mở nguồn không, vì ở Day 19 lời giải thích của chính tôi có thể đã ảnh hưởng đến lựa chọn của tester.
