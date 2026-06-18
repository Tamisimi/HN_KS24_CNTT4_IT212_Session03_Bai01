# [Khá]1. Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

**Phương án A:** Mở từng file trong VSCode + dùng GitHub Copilot Chat theo từng đoạn.  
**Phương án B:** Sử dụng Antigravity (v1.23+), index toàn bộ project Guai-api rồi dùng prompt phân tích luồng tổng thể.  
**Phương án C:** Copy nhiều file dán vào Web Chat (ChatGPT/Gemini).

### Đáp án: Phương án B

### Phân tích chi tiết lý do chọn Phương án B:

Phương án **B** là tối ưu nhất vì phát huy tối đa sức mạnh của công cụ AI hiện đại trong Session 10 (Repository-wide Assistant / Agentic AI).

**Lý do chính:**
- Antigravity cho phép **index toàn bộ codebase**, giúp AI hiểu được toàn bộ ngữ cảnh dự án (context) thay vì chỉ một vài đoạn code rời rạc.
- Có khả năng trace luồng logic xuyên suốt từ Controller → Service → Repository → Security Filter (đặc biệt là JWT).
- Prompt được thiết kế rõ ràng theo vai trò (**System Analyst**), yêu cầu output theo chuẩn SRS (Pre-conditions, Main flow, Exceptions) → đảm bảo tài liệu chuyên nghiệp và đầy đủ.
- Giảm thiểu Context Switching và Context Loss – lập trình viên không phải copy-paste thủ công nhiều lần.
- Phù hợp với dự án có quy mô lớn khi logic nghiệp vụ phân tán qua nhiều tầng.

Đây chính là cách tiếp cận “Augmented Developer” chuyên nghiệp: sử dụng AI như một System Analyst thực thụ thay vì chỉ dùng như công cụ hỗ trợ nhỏ lẻ.

### Phân tích lỗ hổng và rủi ro của 2 phương án còn lại:

- **Phương án A**: 
  - Rất tốn thời gian do phải mở từng file, bôi đen và chat riêng lẻ.
  - Dễ bị **thất thoát ngữ cảnh (context loss)** vì AI chỉ thấy từng đoạn nhỏ, không nắm được mối quan hệ giữa các lớp.
  - Khó tổng hợp thành tài liệu SRS hoàn chỉnh và mạch lạc.

- **Phương án C**:
  - Context Window của Web Chat bị giới hạn, khi dán nhiều file lớn dễ bị cắt bớt nội dung.
  - Rủi ro cao về bảo mật (có thể vô tình leak code nhạy cảm).
  - Phải copy-paste thủ công nhiều lần → dễ sai sót và mất nhiều thời gian.
  - AI không có khả năng index và tìm kiếm thông minh trong toàn bộ dự án.

**Kết luận:** Trong các dự án thực tế có codebase lớn, việc chọn đúng công cụ hỗ trợ repository-wide như Antigravity (Phương án B) mang lại hiệu quả vượt trội về chất lượng tài liệu và năng suất làm việc.
