# Bài 1 · Sơ đồ stakeholder và chiến lược

> Dự án: **MuaHai CSKH Copilot** (agent soạn nháp trả lời khách, nhân viên CSKH duyệt trước khi gửi), giai đoạn pilot. Vai trò và thái độ là **giả định cần xác minh** qua phỏng vấn.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Giám đốc vận hành (ủng hộ, quyết định dùng chính thức) · Pháp chế/Bảo mật dữ liệu (thận trọng, có quyền chặn) · IT/Hạ tầng (trung lập, giữ cổng tích hợp) | **Quản lý chặt:** Trưởng phòng CSKH (ủng hộ, chủ sở hữu quy trình) · Trưởng ca/nhân viên CSKH kỳ cựu (thận trọng, người duyệt bản nháp hằng ngày) |
| **Ảnh hưởng thấp** | **Theo dõi:** Bộ phận kho/vận (trung lập, nguồn dữ liệu đơn hàng) · Phòng Marketing (trung lập) | **Thông tin đầy đủ:** Nhân viên CSKH mới (ủng hộ, giảm việc lặp lại) · Khách hàng (trung lập, nhận trả lời cuối) |

**Cơ sở xếp:** *Ảnh hưởng* = có quyền duyệt/dừng, nắm nguồn lực hoặc dữ liệu, hoặc có thể làm pilot chậm. *Quan tâm* = công việc, trách nhiệm hay khối lượng việc hằng ngày bị đổi, hoặc chủ động hỏi về dự án. Giám đốc vận hành có quyền duyệt nhưng chỉ xem kết quả mốc nên ở "giữ hài lòng". Trưởng ca dùng sản phẩm mỗi ngày, chịu trách nhiệm chất lượng câu trả lời nên ở "quản lý chặt" dù chức vụ thấp hơn.

## Đánh giá và chiến lược

Top 2 Champion: Trưởng phòng CSKH, Giám đốc vận hành. Top 2 thận trọng: Pháp chế/Bảo mật, Trưởng ca CSKH. Chưa có Blocker công khai (giả định, xác minh sau buổi phỏng vấn đầu).

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Trưởng phòng CSKH | Champion 1 · ủng hộ | Được: giảm thời gian soạn, trả lời đồng nhất. Mất: phải bố trí người rà soát trong pilot | Phát sinh thêm việc, chất lượng trả lời tụt | Cùng chốt người rà soát, lịch pilot và điều kiện dừng; họp 30 phút | Trước tuần pilot đầu |
| Giám đốc vận hành | Champion 2 · ủng hộ | Được: thời gian phản hồi khách giảm, có số liệu quyết định. Mất: chịu trách nhiệm nếu mở rộng sai | Rủi ro thương hiệu nếu agent trả lời sai chính sách đổi trả | Gửi 1 trang tóm tắt phạm vi, điều kiện dừng và chỉ số; xin duyệt pilot | Cuối tuần này |
| Pháp chế / Bảo mật dữ liệu | Thận trọng 1 | Được: luồng dữ liệu khách rõ ràng. Mất: thêm việc thẩm định, chịu trách nhiệm khi mở quyền | Lộ thông tin cá nhân khách (tên, SĐT, địa chỉ) | Gửi sơ đồ luồng dữ liệu, danh sách trường được che, hồ sơ nhà cung cấp model trước khi kết nối | Trước khi cấp quyền dữ liệu |
| Trưởng ca CSKH | Thận trọng 2 | Được: bớt việc gõ lặp. Mất: phải sửa bản nháp, lo bị đánh giá theo agent | Agent trả lời sai chính sách, mình chịu trách nhiệm | Cùng lập bộ kiểm thử 50 tình huống từ mục bắt buộc; cho quyền bấm "tạm dừng" | Trong tuần 1 |
| IT / Hạ tầng | Trung lập · giữ hài lòng | Được: quy trình tích hợp rõ. Mất: thêm vận hành | Tải hệ thống, quyền truy cập API | Gửi yêu cầu tích hợp và kế hoạch rollback; hẹn rà soát | Tuần 2 |
| Nhân viên CSKH mới | Ủng hộ · thông tin đầy đủ | Được: có mẫu trả lời. Mất: phụ thuộc agent, ít luyện kỹ năng | Bị thay thế | Demo nội bộ, thu phản hồi qua form ngắn mỗi tuần | Hằng tuần trong pilot |
| Khách hàng · bộ phận kho/vận | Trung lập | Được: phản hồi nhanh hơn. Mất: nếu sai, mất niềm tin | Thông tin đơn hàng không khớp | Theo dõi khiếu nại liên quan; kho/vận xác nhận API tra cứu đơn | Xem lại hai tuần/lần |
