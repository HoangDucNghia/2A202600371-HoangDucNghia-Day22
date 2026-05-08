# Document Trail — UniInfoAI
**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại                                  | Status | Link/Path                               | Deadline build |
| - | ------------------------------------- | ------ | --------------------------------------- | -------------- |
| 1 | Nhật ký kiểm thử claim AI             | ✗      | `/compliance/claim_testing_log.md`      | 15/05/2026     |
| 2 | Hồ sơ rà soát điều khoản vendor       | ✗      | `/compliance/vendor_review_log.md`      | 18/05/2026     |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗      | `/compliance/anomaly_monitoring_log.md` | 20/05/2026     |
| 4 | DPIA / CTIA                           | ✗      | `/compliance/dpia_ctia.md`              | 25/05/2026     |
| 5 | Phê duyệt nội dung marketing          | ✓      | `/marketing/marketing_claims_audit.md`  | Đã có          |


## TOP 1 ưu tiên
**Loại:** #4 - DPIA / CTIA   
**Lý do:** UniInfoAI đang xử lý dữ liệu học sinh Việt Nam, dùng AI vendor nước ngoài và transfer conversation data ra ngoài VN, nhưng chưa có hồ sơ đánh giá tác động dữ liệu và cross-border transfer assessment. Nếu xảy ra data incident, complaint từ trường hoặc regulator audit thì founder sẽ không chứng minh được: “Tôi đã biết risk và đã thẩm định trước.”. Đây là pattern nguy hiểm giống: “Biết dấu hiệu nhưng vẫn tiếp tục vận hành.”

## Template build trong 1 tuần
### Người chịu trách nhiệm: Hoàng Đức Nghĩa — Founder
### Tần suất cập nhật: 
- Khi thay đổi luồng dữ liệu
- Khi đổi vendor/cloud provider
- Quarterly review mỗi 3 tháng
### Sample 3-5 dòng:
DPIA / CTIA Mini Template
- Feature: AI chatbot tuyển sinh
- Dữ liệu xử lý:
+ tên
+ email
+ nội dung hội thoại
+ metadata truy cập
- Vendor liên quan:
+ OpenAI API
+ AWS Singapore
+ LangFuse
- Dữ liệu có ra nước ngoài: YES
- Risk chính: Hallucination + cross-border transfer + log chứa PII
- Mitigation:
+ PII masking
+ retention <90 ngày
+ source citation
+ human escalation