# Bài 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu

Để AI phân tích chính xác và đưa ra cách sửa lỗi an toàn, hoàn chỉnh, chúng ta cần tái cấu trúc prompt thô dựa trên 5 thành phần (Role, Context, Task, Constraints, Output).

***

**[Vai trò]**
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger Expert).

**[Bối cảnh]**
Tôi đang chạy thử nghiệm lớp `PaymentProcessor` trong dự án Spring Boot và gặp lỗi sập chương trình. 
Dưới đây là mã nguồn gây lỗi:
```java
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}
```

Và đây là Stack Trace hiển thị trên Console:
```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null 
at PaymentProcessor.processPayment(PaymentProcessor.java:7) 
at Main.main(Main.java:8)
```

**[Nhiệm vụ]**
Hãy phân tích Stack Trace, tìm ra nguyên nhân gốc rễ (Root Cause) của lỗi và đề xuất cách sửa chữa an toàn nhất cho lớp `PaymentProcessor`.

**[Ràng buộc & Chỉ dẫn]**
- Giải thích chi tiết, ngắn gọn nguyên nhân gây ra ngoại lệ `NullPointerException` dựa vào Stack Trace.
- Đề xuất cách sửa lỗi bằng cách khởi tạo map sử dụng `ConcurrentHashMap` để đảm bảo an toàn trong môi trường đa luồng (thread-safe), vì đây là dự án Spring Boot.
- Cách sửa phải tuân thủ nghiêm ngặt tính bao đóng (Encapsulation) của OOP: Không làm lộ tham chiếu của Map ra bên ngoài (không đổi thành `public`), quản lý việc khởi tạo hợp lý.

**[Định dạng đầu ra]**
- Phần 1: Giải thích nguyên nhân gốc rễ.
- Phần 2: Mã nguồn Java hoàn chỉnh đã được sửa chữa.

***

## 2. Kết quả do AI sinh ra dựa trên Prompt tối ưu

Dưới đây là nội dung phản hồi mô phỏng của AI khi được cung cấp Prompt tối ưu ở trên:

### Phần 1: Giải thích nguyên nhân gốc rễ (Root Cause)
Dựa vào Stack Trace, nguyên nhân gốc rễ của lỗi `NullPointerException` nằm ở dòng 7 trong file `PaymentProcessor.java`:
```java
double rate = exchangeRates.get(currency);
```
Ngoại lệ xảy ra vì thuộc tính `this.exchangeRates` mang giá trị `null`. Trong Java, các biến đối tượng (reference types) chỉ được khai báo mà không khởi tạo (bằng từ khóa `new`) sẽ mặc định là `null`. Khi luồng thực thi cố gắng gọi phương thức `get()` trên một đối tượng `null`, JVM sẽ ném ra `NullPointerException` và làm sập chương trình.

### Phần 2: Mã nguồn Java đã sửa chữa hoàn chỉnh
Để khắc phục và đảm bảo hệ thống hoạt động tốt trong môi trường đa luồng của Spring Boot (nơi các bean thường là Singleton), chúng ta sẽ khởi tạo `exchangeRates` bằng `ConcurrentHashMap`. Đồng thời, biến này sẽ được gắn từ khóa `final` kết hợp với Constructor để giữ nguyên tính bao đóng (Encapsulation), không cho phép gán lại toàn bộ cấu trúc dữ liệu sau khi đối tượng đã được sinh ra.

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Giữ access modifier là private để đảm bảo tính bao đóng (Encapsulation).
    // Dùng final để không bị gán tham chiếu khác vào biến này, và sử dụng ConcurrentHashMap 
    // để tránh xung đột dữ liệu trong môi trường Spring Boot đa luồng.
    private final Map<String, Double> exchangeRates;

    // Sử dụng Constructor để khởi tạo các thuộc tính nội bộ
    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
        
        // Mock dữ liệu ban đầu (thực tế có thể lấy từ Database hoặc API)
        this.exchangeRates.put("USD", 1.0);
        this.exchangeRates.put("VND", 25000.0);
        this.exchangeRates.put("EUR", 0.92);
    }

    // Phương thức hỗ trợ việc cập nhật tỷ giá mà không phá vỡ tính bao đóng
    public void updateRate(String currency, double rate) {
        if (currency != null && rate > 0) {
            this.exchangeRates.put(currency, rate);
        }
    }

    public double processPayment(String currency, double amount) {
        // Khắc phục thêm lỗi NullPointerException nếu currency truyền vào không có trong map
        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("Không tìm thấy tỷ giá cho loại tiền tệ: " + currency);
        }

        return amount * rate;
    }
}
```
