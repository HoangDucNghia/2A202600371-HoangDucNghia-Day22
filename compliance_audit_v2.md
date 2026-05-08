# Compliance Audit v2 — UniInfoAI

**Ngày rà soát:** 08/05/2026  
**Người rà soát:** Hoàng Đức Nghĩa

## Tổng quan hệ thống bị rà soát
- Sản phẩm: UniInfoAI — chatbot AI hỗ trợ tuyển sinh cho trường đại học.

- Tech stack hiện tại:
+ OpenAI API
+ AWS Singapore
+ PostgreSQL
+ LangFuse
+ Helicone
+ FAISS fallback
+ CRM integration

- Data flow hiện tại:
Học sinh
→ Chat widget
→ OpenAI API
→ Retrieval từ KB tuyển sinh
→ Log vào LangFuse + PostgreSQL
→ CRM trường
→ Dashboard admin

- Dữ liệu cá nhân đang xử lý
+ Họ tên
+ Email
+ SĐT
+ Nội dung chat
+ Hành vi click/chat
+ IP/device metadata
+ Lịch sử tuyển sinh quan tâm

## VI PHẠM 1 — Claim “thay thế hoàn toàn tư vấn viên”
**Luật áp dụng**
- Bộ luật Hình sự VN
- Điều 198 — Tội lừa dối khách hàng
- Luật Quảng cáo

**Bằng chứng trong sản phẩm**
- Claim trên landing page: “AI tuyển sinh thay thế hoàn toàn tư vấn viên”

**Pattern khớp với**
- Vụ Kera: “1 viên kẹo = 1 đĩa rau”
- Pattern:
+ dùng claim tuyệt đối
+ vượt quá evidence thực tế
+ tạo kỳ vọng sai

**Vì sao nguy hiểm**
- Hiện startup chưa có:
+ benchmark accuracy
+ case study thay thế nhân sự
+ SLA chính thức
- Nếu trường dùng claim này để cắt giảm nhân sự rồi chatbot trả lời sai:
+ founder có thể bị xem là knowingly overselling capability.

**Hành động sửa trong 1 tuần**
- Action 1:
Tôi sẽ thay toàn bộ wording: “thay thế hoàn toàn”
→ thành: “hỗ trợ xử lý câu hỏi lặp lại”

-Action 2:
Tôi sẽ cấm dùng: “100%”, “mọi” và “không bao giờ sai” trong toàn bộ marketing materials.

- Action 3: Tôi sẽ tạo approval checklist trước khi publish claim mới.

**Deadline**
Immediate — trước mọi launch/pilot mới.

## VI PHẠM 2 — Claim “AI trả lời chính xác 100%”
**Luật áp dụng**
- BLHS Điều 198
- Luật AI VN 134/2025/QH15

**Bằng chứng trong sản phẩm**
- Pitch deck: “AI trả lời chính xác 100%”

**Pattern khớp với**
- Vụ Kera: “Sản phẩm có thể thay rau xanh”

**Vì sao nguy hiểm**
- Không có:
+ evaluation framework
+ hallucination benchmark
+ QA report
Nhưng marketing đang dùng deterministic wording.

**Hành động sửa**
- Action 1:
Tôi sẽ đổi claim thành: “độ chính xác đang được theo dõi và cải thiện”

- Action 2:
Tôi sẽ thêm disclaimer: “AI có thể trả lời sai và cần verify với nguồn chính thức.”

- Action 3:
Tôi sẽ build dashboard tracking hallucination rate.

**Deadline**
Trong 7 ngày.

## VI PHẠM 3 — Không disclose AI limitations
**Luật áp dụng**
- Luật AI VN
- Điều về transparency với AI systems

**Bằng chứng**
- Chatbot hiện:
+ không warning
+ không disclosure
+ không explain escalation

**Pattern khớp với**
- Air Canada-style hallucination pattern
- User tin rằng: chatbot = nguồn chính thức tuyệt đối.

**Vì sao nguy hiểm**
- Admissions chatbot thuộc domain: giáo dục nên nó có thể ảnh hưởng quyết định thật của học sinh.
- Không disclose limitation → risk legal + reputational.

**Hành động sửa**
- Action 1:
Tôi sẽ thêm banner: “AI có thể trả lời sai. Vui lòng verify với trường.”

- Action 2:
Tôi sẽ show source link cho mọi policy answer.

- Action 3:
Tôi sẽ force human escalation cho confidence thấp.

**Deadline**
Trong 1 tuần.

## VI PHẠM 4 — Chuyển dữ liệu cá nhân ra nước ngoài không disclose
**Luật áp dụng**
- Luật BVDLCN 91/2025/QH15
- PDPL Điều 30

**Bằng chứng**
Hệ thống dùng:
+ OpenAI API
+ AWS Singapore
Nhưng hiện chưa có:
+ consent flow
+ cross-border disclosure
+ CTIA documentation

**Pattern khớp với**
- Vụ rò rỉ CIC
- Pattern:
+ xử lý dữ liệu lớn
+ thiếu governance/documentation

**Vì sao nguy hiểm**
Dữ liệu học sinh đang được:
+ gửi ra nước ngoài
+ log vào external vendors
Mà user chưa consent rõ ràng.

**Hành động sửa**
- Action 1:
Tôi sẽ thêm consent banner trước khi chat.

- Action 2:
Tôi sẽ build privacy policy giải thích:
+ dữ liệu đi đâu
+ lưu bao lâu
+ chia sẻ ai.

- Action 3:
Tôi sẽ chuẩn bị CTIA + data transfer documentation.

**Deadline**
Trước 01/03/2027 grace period kết thúc.

## VI PHẠM 5 — Lưu PII trong logs quá rộng
**Luật áp dụng**
- PDPL
- GDPR principles
- Luật BVDLCN

**Bằng chứng**
- LangFuse + PostgreSQL hiện log:
+ full conversations
+ email
+ phone
+ metadata
- Chưa có:
+ masking
+ retention policy
+ auto delete

**Pattern khớp với**
- CIC data leak pattern

**Vì sao nguy hiểm**
- Nếu DB leak:
+ admissions history
+ phone/email học sinh
-> có thể bị lộ hàng loạt.

**Hành động sửa**
- Action 1: 
Tôi sẽ mask phone/email trước khi log.

- Action 2:
Tôi sẽ set retention <90 ngày.

- Action 3:
Tôi sẽ disable raw prompt logging cho sensitive flows.

**Deadline**
14 ngày.

## VI PHẠM 6 — AI risk classification chưa đúng
**Luật áp dụng**
- Luật AI VN Điều 9

**Bằng chứng**
- Startup hiện classify mình như: “chatbot thông thường”
Trong khi thực tế:
+ xử lý giáo dục
+ ảnh hưởng quyết định admissions
+ xử lý dữ liệu cá nhân

**Pattern khớp với**
- Regulatory under-classification risk

**Vì sao nguy hiểm**
- Nếu regulator classify lại thành high-risk educational AI thì startup sẽ thiếu:
+ audit trail
+ human oversight
+ transparency controls.

**Hành động sửa**
- Action 1:
Tôi sẽ classify internal system là “AI trung bình → cao”

- Action 2:
Tôi sẽ build audit logging đầy đủ.

- Action 3:
Tôi sẽ thêm human fallback mandatory.

**Deadline**
Trong 30 ngày.

## VI PHẠM 7 — Vendor dependency không có fallback governance
**Luật áp dụng**
- Operational compliance
- Vendor governance obligations

**Bằng chứng**
- Current architecture:
+ phụ thuộc OpenAI gần như hoàn toàn.

**Pattern khớp với**
- Replika vendor dependency pattern

**Vì sao nguy hiểm**
- Nếu:
+ OpenAI pricing shock
+ ToS change
+ moderation false positive
→ system gần như unusable.

**Hành động sửa**
- Action 1:
Tôi sẽ maintain abstraction layer.

- Action 2:
Tôi sẽ test Claude fallback mỗi tháng.

- Action 3:
Tôi sẽ cache FAQ critical offline.

**Deadline**
Trong 2 tuần.

## VI PHẠM 8 — Không có human review cho policy-critical answers
**Luật áp dụng**
- Luật AI VN
- Human oversight requirement

**Bằng chứng**
- Hiện chatbot tự generate deadline, học phí, hồ sơ mà không cần approval.

**Pattern khớp với**
- Air Canada hallucination pattern

**Vì sao nguy hiểm**
- Sai admissions policy thì sẽ ảnh hưởng trực tiếp cơ hội học sinh.

**Hành động sửa**
- Action 1:
Tôi sẽ chuyển deadline, học phí, học bổng sang retrieval-only mode.

- Action 2:
Tôi sẽ add escalation nếu confidence thấp.

- Action 3:
Tôi sẽ review manually top 50 FAQ.

**Deadline**
Trong 7 ngày.

## TOP 5 VI PHẠM NGHIÊM TRỌNG NHẤT
| Priority | Vi phạm                                     | Risk               |
| -------- | ------------------------------------------- | ------------------ |
| 1        | Claim “AI trả lời chính xác 100%”           | Điều 198           |
| 2        | Chuyển dữ liệu cá nhân ra nước ngoài không disclose | PDPL               |
| 3        | Không disclose AI limitations               | Luật AI VN         |
| 4        | Không có human review cho policy-critical answers        | Air Canada pattern |
| 5        | Lưu PII trong logs quá rộng               | CIC-style risk     |

## Đối chiếu với Workshop trước
**AI tìm ra mà tôi chưa nghĩ đủ sâu**
- AI risk classification
- Cross-border transfer disclosure
- Logging retention risk

**Focus bị lệch**
- Tôi trước đây focus quá nhiều vào hallucination và vendor outage nhưng chưa focus đủ vào:
+ legal documentation
+ founder liability
+ evidence trail