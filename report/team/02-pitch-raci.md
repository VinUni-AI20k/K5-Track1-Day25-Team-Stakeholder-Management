# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Giám đốc vận hành** (quyết định phạm vi pilot và dùng chính thức)
- Mối lo chính: agent trả lời sai chính sách đổi trả/hoàn tiền với khách, gây khiếu nại và tổn hại thương hiệu, trong khi bộ phận CSKH chưa có bằng chứng agent đáng tin.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Xin duyệt cho agent soạn **nháp** trả lời khách về đơn hàng và đổi trả trong **6 tuần**, mỗi bản do nhân viên CSKH duyệt trước khi gửi; agent không tự gửi cho khách.
- **Lý do:** (1) Nhân viên vẫn là người chốt nên rủi ro sai chính sách được chặn trước khi tới khách. (2) Giảm thời gian soạn các câu hỏi lặp, để nhân viên tập trung ca khó. (3) Pilot có điều kiện dừng rõ nên mất kiểm soát thấp.
- **Bằng chứng:** Chưa có số đo thực, nên nhóm đưa kế hoạch đo: trên 200 phiếu thật của 2 tuần gần nhất, đo (a) thời gian soạn trung bình hiện tại so với khi dùng nháp, (b) tỷ lệ bản nháp được duyệt không phải sửa, (c) số lỗi sai chính sách. Nguồn: log hệ thống phiếu CSKH và bộ kiểm thử 50 tình huống do Trưởng ca định nghĩa. Mục tiêu giả định: ≥ 60% nháp không phải sửa, 0 lỗi sai chính sách lọt tới khách.
- **Việc cần quyết định:** Giám đốc vận hành duyệt phạm vi pilot (một nhóm 5 nhân viên, loại phiếu đơn hàng và đổi trả) và điều kiện dừng **trước thứ Sáu tuần này**, để bắt đầu từ tuần sau. Quyết định dùng chính thức để sau khi có báo cáo tuần 6.

**Phản biện có khả năng gặp:** "Nếu agent trả lời sai chính sách mà nhân viên bỏ qua khi duyệt thì sao?"

**Câu trả lời:** Trưởng ca định nghĩa danh mục chính sách bắt buộc và chấm bộ kiểm thử 50 tình huống trước pilot; agent chỉ chạy khi đạt ngưỡng. Mỗi nháp gắn trích dẫn điều khoản chính sách để người duyệt đối chiếu nhanh. Chọn mẫu ngẫu nhiên 10% bản đã gửi để kiểm tra chéo hằng tuần; nếu có một lỗi sai chính sách tới khách, team tạm dừng agent ngay và rà soát.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot và tiêu chí đánh giá (trong team) | PM | Trưởng dự án | Trưởng ca CSKH | Trưởng phòng CSKH |
| Xây bộ kiểm thử 50 tình huống và ghi bằng chứng | Kỹ sư AI, QA | PM | Trưởng ca CSKH | Trưởng dự án |
| Theo dõi chỉ số và báo cáo tuần | PM | Trưởng dự án | QA, Trưởng ca CSKH | Giám đốc vận hành |
| Che dữ liệu cá nhân và thẩm định luồng dữ liệu | Kỹ sư AI | Trưởng dự án | Pháp chế/Bảo mật, IT | PM |
| Tạm dừng hệ thống khi có lỗi nghiêm trọng | Kỹ sư AI | Trưởng dự án | Trưởng ca CSKH | Giám đốc vận hành, Pháp chế |
| Xin quyết định dùng chính thức | PM | Giám đốc vận hành | Trưởng phòng CSKH, Pháp chế/Bảo mật | Kỹ sư AI, IT |

Ghi chú: Ở dòng cuối, PM chuẩn bị hồ sơ; Giám đốc vận hành là A cho quyết định thuộc thẩm quyền của họ, nhóm cần được họ xác nhận phân công này. Ở dòng tạm dừng, Trưởng ca CSKH được hỏi trước (C) và có thể kích hoạt nút dừng, còn người chịu trách nhiệm cuối là Trưởng dự án trong team. C = hỏi trước khi làm; I = báo sau khi làm.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
