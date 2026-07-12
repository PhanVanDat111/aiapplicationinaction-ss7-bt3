# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
Lớp `ReportGenerator` vi phạm nghiêm trọng các chuẩn thiết kế Clean Code sau:
1. **Vi phạm Nguyên tắc Đơn nhiệm (SRP - Single Responsibility Principle):** Hàm `gen` vừa gánh trách nhiệm đọc tệp tin (`BufferedReader`), vừa thực hiện tính toán logic và lọc dữ liệu đơn hàng (lọc trạng thái `"COMPLETED"` và số tiền > 100), vừa thực hiện ghi dữ liệu báo cáo ra tệp tin (`PrintWriter`), và tự in thông báo log ra console. Điều này khiến mã nguồn cực kỳ khó bảo trì và không thể viết unit test riêng lẻ cho từng nghiệp vụ.
2. **Đặt tên biến vô nghĩa và viết tắt:** Các biến đặt tên rất cẩu thả như `f` (file đầu vào), `out` (file đầu ra), `l` (dòng text), `t` (tổng tiền), `p` (mảng split từ line), `w` (writer), `r` (reader). Quy tắc Clean Code yêu cầu tên biến phải rõ nghĩa và tuân thủ lạc đà CamelCase.
3. **Quản lý tài nguyên không an toàn:** Việc đóng file thủ công qua `r.close()` và `w.close()` ở cuối hàm rất nguy hiểm. Nếu xảy ra ngoại lệ `IOException` ở giữa hàm, các lệnh close này sẽ bị bỏ qua, dẫn đến rò rỉ tài nguyên hệ thống (Resource Leak). Cần thay thế bằng cấu trúc `try-with-resources`.
4. **Hardcode chuỗi rẽ nhánh và không có Logging:** Kiểm tra trạng thái `"COMPLETED"` và số tiền ngưỡng `100` bị hardcode cứng trong mã nguồn. Việc dùng `System.out.println` để ghi log là một lỗi bảo mật và hiệu năng lớn trong môi trường Production.

---

## 2. Chi tiết nội dung 3 lượt Prompt cải tiến

### Vòng 1 (Robustness Prompt)
```text
Hãy đóng vai trò là Senior Java Developer. Hãy refactor phương thức gen của lớp ReportGenerator dưới đây để tăng tính an toàn (Robustness):
1. Sử dụng try-with-resources để quản lý BufferedReader và BufferedWriter an toàn, tránh rò rỉ tài nguyên.
2. Xử lý ngoại lệ IOException và NumberFormatException khi parse số tiền. Nếu một dòng dữ liệu bị lỗi format, hãy bỏ qua dòng đó, ghi log cảnh báo và tiếp tục đọc dòng tiếp theo thay vì làm sập toàn bộ tiến trình.

Mã nguồn ban đầu:
[Đoạn code ReportGenerator ban đầu]
```

### Vòng 2 (Clean Code & SRP Prompt)
```text
Dựa trên mã nguồn ở Vòng 1, hãy cấu trúc lại lớp ReportGenerator để đạt chuẩn Clean Code và tuân thủ nguyên tắc SRP:
1. Tách lớp ReportGenerator thành các phương thức chuyên biệt:
   - Phương thức đọc danh sách đơn hàng từ file: đọc và trả về List<Order>.
   - Phương thức lọc và tính toán báo cáo: nhận List<Order> và trả về ReportData.
   - Phương thức ghi báo cáo ra file.
2. Đổi tên toàn bộ biến viết tắt (f, out, l, t, p, w, r) thành các tên biến rõ nghĩa theo quy tắc CamelCase (ví dụ: inputFilePath, outputFilePath, line, totalAmount, orderFields...).
```

### Vòng 3 (Logging & Context Tuning Prompt)
```text
Dựa trên mã nguồn ở Vòng 2, hãy hoàn thiện mã nguồn chuẩn doanh nghiệp:
1. Tích hợp thư viện Lombok (sử dụng @Slf4j) để ghi nhận vết log thay thế cho System.out.println().
2. Tham số hóa các biến hardcode: Cho phép cấu hình trạng thái cần lọc (mặc định "COMPLETED") và ngưỡng số tiền tối thiểu (mặc định 100.0) thông qua constructor hoặc thuộc tính của lớp ReportGenerator thay vì fix cứng trong logic code.
```

---

## 3. Minh chứng thực tế (Prompt & Phản hồi của AI)

```markdown
### Lượt Chat: Quy trình cải tiến 3 vòng cho ReportGenerator

**User Prompt (Vòng 1 - Robustness):**
> Hãy đóng vai trò là Senior Java Developer. Hãy refactor phương thức gen của lớp ReportGenerator dưới đây để tăng tính an toàn (Robustness):
> 1. Sử dụng try-with-resources để quản lý BufferedReader và BufferedWriter an toàn, tránh rò rỉ tài nguyên.
> 2. Xử lý ngoại lệ IOException và NumberFormatException khi parse số tiền. Nếu một dòng dữ liệu bị lỗi format, hãy bỏ qua dòng đó, ghi log cảnh báo và tiếp tục đọc dòng tiếp theo thay vì làm sập toàn bộ tiến trình.
>
> Mã nguồn ban đầu:
> [Đoạn code ReportGenerator ban đầu]

**AI Response (Vòng 1):**
Chào bạn, tôi đã refactor mã nguồn ban đầu của bạn sang sử dụng cấu trúc `try-with-resources` và bổ sung bẫy lỗi để bảo đảm tiến trình đọc file không bị gián đoạn:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {
    public void gen(String inputPath, String outputPath) {
        double total = 0;
        List<String> list = new ArrayList<>();

        // Sử dụng try-with-resources để tự động đóng file
        try (BufferedReader reader = new BufferedReader(new FileReader(inputPath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                if (line.trim().isEmpty()) continue;

                String[] parts = line.split(",");
                if (parts.length < 3) {
                    System.err.println("Bỏ qua dòng lỗi (thiếu trường thông tin): " + line);
                    continue;
                }

                if (parts[2].equals("COMPLETED")) {
                    try {
                        double amount = Double.parseDouble(parts[1]);
                        if (amount > 100) {
                            total += amount;
                            list.add(parts[0]);
                        }
                    } catch (NumberFormatException e) {
                        System.err.println("Bỏ qua dòng lỗi format số tiền: " + line);
                    }
                }
            }
        } catch (IOException e) {
            System.err.println("Lỗi khi đọc file đầu vào: " + e.getMessage());
            return;
        }

        try (PrintWriter writer = new PrintWriter(new FileWriter(outputPath))) {
            writer.println("Total: " + total);
            for (String id : list) {
                writer.println("Order ID: " + id);
            }
            System.out.println("Done processing " + inputPath);
        } catch (IOException e) {
            System.err.println("Lỗi khi ghi file báo cáo: " + e.getMessage());
        }
    }
}
```

---

**User Prompt (Vòng 2 - Clean Code & SRP):**
> Dựa trên mã nguồn ở Vòng 1, hãy cấu trúc lại lớp ReportGenerator để đạt chuẩn Clean Code và tuân thủ nguyên tắc SRP:
> 1. Tách lớp ReportGenerator thành các phương thức chuyên biệt:
>    - Phương thức đọc danh sách đơn hàng từ file: đọc và trả về List<Order>.
>    - Phương thức lọc và tính toán báo cáo: nhận List<Order> và trả về ReportData.
>    - Phương thức ghi báo cáo ra file.
> 2. Đổi tên toàn bộ biến viết tắt (f, out, l, t, p, w, r) thành các tên biến rõ nghĩa theo quy tắc CamelCase (ví dụ: inputFilePath, outputFilePath, line, totalAmount, orderFields...).

**AI Response (Vòng 2):**
Chào bạn, dưới đây là phiên bản refactor theo nguyên tắc SRP giúp mã nguồn vô cùng sạch sẽ và rõ nghĩa:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public static class Order {
        private final String id;
        private final double amount;
        private final String status;

        public Order(String id, double amount, String status) {
            this.id = id;
            this.amount = amount;
            this.status = status;
        }
        public String getId() { return id; }
        public double getAmount() { return amount; }
        public String getStatus() { return status; }
    }

    public static class ReportData {
        private final double totalAmount;
        private final List<String> matchingOrderIds;

        public ReportData(double totalAmount, List<String> matchingOrderIds) {
            this.totalAmount = totalAmount;
            this.matchingOrderIds = matchingOrderIds;
        }
        public double getTotalAmount() { return totalAmount; }
        public List<String> getMatchingOrderIds() { return matchingOrderIds; }
    }

    public void generateReport(String inputFilePath, String outputFilePath) {
        List<Order> orders = readOrdersFromFile(inputFilePath);
        ReportData reportData = processReportData(orders);
        writeReportToFile(outputFilePath, reportData);
        System.out.println("Hoàn tất xử lý tệp: " + inputFilePath);
    }

    private List<Order> readOrdersFromFile(String filePath) {
        List<Order> orders = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                if (line.trim().isEmpty()) continue;
                String[] fields = line.split(",");
                if (fields.length < 3) continue;
                try {
                    double amount = Double.parseDouble(fields[1]);
                    orders.add(new Order(fields[0], amount, fields[2]));
                } catch (NumberFormatException e) {
                    System.err.println("Lỗi chuyển đổi số tiền ở dòng: " + line);
                }
            }
        } catch (IOException e) {
            System.err.println("Lỗi I/O khi đọc file: " + e.getMessage());
        }
        return orders;
    }

    private ReportData processReportData(List<Order> orders) {
        double total = 0;
        List<String> matchingIds = new ArrayList<>();
        for (Order order : orders) {
            if ("COMPLETED".equals(order.getStatus()) && order.getAmount() > 100) {
                total += order.getAmount();
                matchingIds.add(order.getId());
            }
        }
        return new ReportData(total, matchingIds);
    }

    private void writeReportToFile(String filePath, ReportData reportData) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(filePath))) {
            writer.println("Total: " + reportData.getTotalAmount());
            for (String id : reportData.getMatchingOrderIds()) {
                writer.println("Order ID: " + id);
            }
        } catch (IOException e) {
            System.err.println("Lỗi ghi file báo cáo: " + e.getMessage());
        }
    }
}
```

---

**User Prompt (Vòng 3 - Logging & Context Tuning):**
> Dựa trên mã nguồn ở Vòng 2, hãy hoàn thiện mã nguồn chuẩn doanh nghiệp:
> 1. Tích hợp thư viện Lombok (sử dụng @Slf4j) để ghi nhận vết log thay thế cho System.out.println().
> 2. Tham số hóa các biến hardcode: Cho phép cấu hình trạng thái cần lọc (mặc định "COMPLETED") và ngưỡng số tiền tối thiểu (mặc định 100.0) thông qua constructor hoặc thuộc tính của lớp ReportGenerator thay vì fix cứng trong logic code.

**AI Response (Vòng 3):**
Chào bạn, dưới đây là phiên bản hoàn thiện nhất đạt chuẩn doanh nghiệp của lớp `ReportGenerator`:

```java
import java.io.*;
import java.util.*;
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class ReportGenerator {

    private final String targetStatus;
    private final double minAmountThreshold;

    // Constructor mặc định nạp cấu hình tiêu chuẩn
    public ReportGenerator() {
        this.targetStatus = "COMPLETED";
        this.minAmountThreshold = 100.0;
    }

    // Constructor tùy biến tham số linh hoạt
    public ReportGenerator(String targetStatus, double minAmountThreshold) {
        this.targetStatus = targetStatus;
        this.minAmountThreshold = minAmountThreshold;
    }

    public static class Order {
        private final String id;
        private final double amount;
        private final String status;

        public Order(String id, double amount, String status) {
            this.id = id;
            this.amount = amount;
            this.status = status;
        }
        public String getId() { return id; }
        public double getAmount() { return amount; }
        public String getStatus() { return status; }
    }

    public static class ReportData {
        private final double totalAmount;
        private final List<String> matchingOrderIds;

        public ReportData(double totalAmount, List<String> matchingOrderIds) {
            this.totalAmount = totalAmount;
            this.matchingOrderIds = matchingOrderIds;
        }
        public double getTotalAmount() { return totalAmount; }
        public List<String> getMatchingOrderIds() { return matchingOrderIds; }
    }

    public void generateReport(String inputFilePath, String outputFilePath) {
        log.info("Bắt đầu khởi chạy báo cáo. File nguồn: {}, File đích: {}", inputFilePath, outputFilePath);
        List<Order> orders = readOrdersFromFile(inputFilePath);
        ReportData reportData = processReportData(orders);
        writeReportToFile(outputFilePath, reportData);
        log.info("Báo cáo hoàn tất thành công. Số lượng đơn hàng khớp: {}", reportData.getMatchingOrderIds().size());
    }

    private List<Order> readOrdersFromFile(String filePath) {
        List<Order> orders = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                if (line.trim().isEmpty()) continue;
                String[] fields = line.split(",");
                if (fields.length < 3) {
                    log.warn("Dòng dữ liệu không đủ cột thông tin: {}", line);
                    continue;
                }
                try {
                    double amount = Double.parseDouble(fields[1]);
                    orders.add(new Order(fields[0], amount, fields[2]));
                } catch (NumberFormatException e) {
                    log.warn("Định dạng số tiền không hợp lệ tại dòng: {}. Chi tiết lỗi: {}", line, e.getMessage());
                }
            }
        } catch (IOException e) {
            log.error("Không thể đọc tệp dữ liệu đầu vào tại: {}. Lỗi: {}", filePath, e.getMessage());
        }
        return orders;
    }

    private ReportData processReportData(List<Order> orders) {
        double total = 0;
        List<String> matchingIds = new ArrayList<>();
        for (Order order : orders) {
            // Sử dụng các thuộc tính cấu hình linh hoạt thay vì hardcode
            if (this.targetStatus.equals(order.getStatus()) && order.getAmount() > this.minAmountThreshold) {
                total += order.getAmount();
                matchingIds.add(order.getId());
            }
        }
        return new ReportData(total, matchingIds);
    }

    private void writeReportToFile(String filePath, ReportData reportData) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(filePath))) {
            writer.println("Total: " + reportData.getTotalAmount());
            for (String id : reportData.getMatchingOrderIds()) {
                writer.println("Order ID: " + id);
            }
        } catch (IOException e) {
            log.error("Không thể ghi tệp báo cáo đầu ra tại: {}. Lỗi: {}", filePath, e.getMessage());
        }
    }
}
```
```
