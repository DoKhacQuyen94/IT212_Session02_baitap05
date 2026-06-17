# BÀI LÀM: SESSION 2 - BÀI 5: SÁNG TẠO (THIẾT KẾ QUY TRÌNH & PROMPT KIỂM CHỨNG ĐẦU RA - AI VERIFIER)

### 1. Ý đồ thiết kế quy trình 2 bước
Quy trình này áp dụng nguyên tắc **Phân tách trách nhiệm (Separation of Concerns)** và kích hoạt **Tư duy phản biện độc lập** của AI. 
* **Bước 1 (Generation):** Tập trung tối đa năng lực của AI vào việc chuyển đổi luật nghiệp vụ (Business Rules) thành cấu trúc mã nguồn thô ban đầu.
* **Bước 2 (Auditing):** Ép AI thoát khỏi tư duy "đồng thuận" của người sinh mã để đóng vai một kiểm toán viên nghiêm khắc. Việc này giúp triệt tiêu hoàn toàn các lỗi ảo giác (hallucination), phát hiện các lỗ hổng điều kiện biên (Edge Cases) hoặc lỗi runtime (NullPointerException, OutOfBounds) mà lập trình viên bình thường dễ bỏ sót.

---

### 2. Nội dung Prompt sinh mã nguồn (Bước 1)
> "Bạn là một Kỹ sư phần mềm Java Senior tại dự án GreenBus. Hãy viết một lớp tên là `TicketValidator` chứa phương thức công khai `public static boolean isValidTicket(String ticketCode)` để kiểm tra tính hợp lệ của mã vé xe khách dựa trên các quy tắc nghiệp vụ sau:
> 1. Tiền tố bắt buộc: Phải bắt đầu bằng chữ "BUS-".
> 2. Mã tỉnh thành: Tiếp theo là đúng 2 ký tự chữ in hoa (Ví dụ: HN, SG, DN).
> 3. Định dạng ngày đi: Tiếp theo là dấu gạch ngang "-" và 6 chữ số định dạng YYMMDD (Năm-Tháng-Ngày).
> 4. Ràng buộc logic ngày: Ngày đi không được phép là ngày trong quá khứ so với ngày hiện tại của hệ thống.
> **Yêu cầu kỹ thuật:** Hãy xử lý chặt chẽ các điều kiện biên bao gồm chuỗi mã vé bị null, chuỗi rỗng, hoặc định dạng ngày tháng phi lý (như tháng 13, ngày 32). Chỉ trả về mã nguồn Java, chưa cần tối ưu nâng cao."

---

### 3. Nội dung Prompt kiểm chứng độc lập (Bước 2)
> "Bạn là một Chuyên gia kiểm thử mã nguồn (QA Automation) và Kiểm toán bảo mật hệ thống độc lập. Hãy tiến hành rà soát (Code Review) và phản biện nghiêm khắc đoạn mã nguồn Java được sinh ra ở Bước 1 dưới đây.
> **Nhiệm vụ của bạn:** > 1. Tìm ra ít nhất 3 lỗi logic tiềm ẩn hoặc nguy cơ sập hệ thống (Runtime Exceptions) như: `NullPointerException` khi cắt chuỗi, `ArrayIndexOutOfBoundsException` nếu chuỗi thiếu dấu gạch ngang, lỗi phân tích sai thế kỷ của định dạng năm 2 chữ số (YY), hoặc lỗi không bắt lỗi ngày không tồn tại (ví dụ: ngày 29/02 của năm không nhuận).
> 2. Đưa ra cảnh báo cụ thể về việc xử lý múi giờ hệ thống khi so sánh ngày hiện tại.
> 3. Sau khi chỉ ra lỗi, hãy viết lại phiên bản mã nguồn Java tối ưu nhất, sử dụng thư viện `java.time.LocalDate` và `DateTimeFormatter` hiện đại của Java 8+ để sửa đổi toàn bộ các lỗ hổng trên."

---

### 4. Minh chứng thực tế (Nhật ký hội thoại mô phỏng với AI)

#### [Bước 1] - Mã nguồn Java do AI sinh ra lần đầu:
```java
public class TicketValidator {
    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }
        
        // Cắt chuỗi dựa trên dấu gạch ngang
        String[] parts = ticketCode.split("-");
        
        // Kiểm tra tiền tố và số lượng phần tử
        if (!parts[0].equals("BUS") || parts[1].length() != 2) {
            return false;
        }
        
        String city = parts[1];
        // Kiểm tra ký tự in hoa của mã tỉnh
        if (!city.equals(city.toUpperCase())) {
            return false;
        }
        
        String dateStr = parts[2];
        if (dateStr.length() != 6) {
            return false;
        }
        
        // Ép kiểu thủ công để kiểm tra ngày tháng cơ bản
        int year = Integer.parseInt(dateStr.substring(0, 2)) + 2000;
        int month = Integer.parseInt(dateStr.substring(2, 4));
        int day = Integer.parseInt(dateStr.substring(4, 6));
        
        if (month < 1 || month > 12 || day < 1 || day > 31) {
            return false;
        }
        
        // So sánh ngày (tạm thời)
        java.util.Date today = new java.util.Date();
        java.util.Calendar cal = java.util.Calendar.getInstance();
        cal.set(year, month - 1, day);
        java.util.Date ticketDate = cal.getTime();
        
        return !ticketDate.before(today);
    }
}