# Territorial Scope — UniInfoAI
**Date:** 08/05/2026  

## Câu hỏi 1: User EU?
- Có user EU hiện tại: 0
- Kế hoạch mở rộng EU 12 tháng: NO
- **Lập luận:** Hiện tại UniInfoAI đang pilot cho các trường đại học tại Việt Nam và tập trung hoàn toàn vào học sinh/sinh viên Việt Nam. Chưa có customer hoặc user đến từ EU và roadmap 12 tháng tới cũng chưa bao gồm expansion sang EU market.
- **Kết luận:** EU AI Act áp dụng = NO
                Tuy nhiên: 
                + Nếu sử dụng model provider hoặc cloud có processing liên quan EU 
                + Hoặc tương lai tuyển sinh sinh viên quốc tế/EU
→ vẫn nên monitor EU AI Act vì giáo dục là lĩnh vực high-risk theo EU AI Act.

## Câu hỏi 2: Dữ liệu Việt Nam?
### Loại dữ liệu cá nhân đang xử lý:
1. Họ tên học sinh/sinh viên
2. Email và số điện thoại
3. Nội dung hội thoại tuyển sinh
4. Hành vi sử dụng:
+ click
+ số câu hỏi
+ funnel state
5. Địa chỉ IP và metadata thiết bị

### Dữ liệu chưa xử lý hiện tại
1. Không xử lý biometric
2. Không xử lý dữ liệu tài chính/thẻ
3. Không xử lý voice/face recognition
### Có chuyển ra nước ngoài: YES
**Lý do:**
- Dùng OpenAI API để inference
- Có khả năng dùng Claude/Gemini fallback
- AWS Singapore / GCP region ngoài Việt Nam
- Log/monitoring tool:
+ LangFuse
+ Helicone

→ dữ liệu conversation có thể đi qua infrastructure nước ngoài.
### Kết luận: PDPL áp dụng = YES (gần như chắc chắn) + CTIA = YES
**Lý do áp dụng PDPL:**
- xử lý dữ liệu cá nhân người Việt Nam
- lưu trữ conversation
- tracking hành vi user
- chuyển dữ liệu ra nước ngoài

**Lý do áp dụng CTIA:**
- Nếu:
+ dữ liệu học sinh được transfer sang OpenAI/Anthropic/GCP ngoài Việt Nam
+ hoặc dùng SaaS monitoring lưu log ngoài VN
→ cần đánh giá Cross-border Transfer Impact Assessment (CTIA) theo PDPL.

## Câu hỏi 3: Tầng rủi ro Luật AI VN?
- Phân loại: Cao
- Lập luận: UniInfoAI hoạt động trong lĩnh vực giáo dục — một trong các lĩnh vực được xếp high-risk trong draft Luật AI Việt Nam.
Ngoài ra hệ thống:
- tác động đến quyết định apply của học sinh
- xử lý dữ liệu cá nhân
- tự động generate recommendation/conversation
- có khả năng hallucinate policy tuyển sinh

→ nếu AI trả lời sai:
- học sinh có thể miss deadline
- nộp sai hồ sơ
- ảnh hưởng quyết định giáo dục
Do đó risk không còn chỉ là “chatbot thông thường”.
- Nghĩa vụ tương ứng: Nếu classified high-risk, startup có thể cần:
- Logging & audit trail
- Human fallback/escalation
- Data governance
- Risk management process
- Explainability/source citation
- Incident reporting
- Consent/privacy disclosure

## 4 deadlines đã note vào Notion
- [✓] 1/1/2026 — PDPL hiệu lực (đã qua)
- [✓] 1/3/2026 — Luật AI VN hiệu lực (đã qua)
- [✓] 2/8/2026 — EU AI Act high-risk (3 tháng nữa)
- [✓] 1/3/2027 — Hết ân hạn (10 tháng nữa)