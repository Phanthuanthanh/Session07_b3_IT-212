# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

### 1. Phân tích các lỗ hổng và vi phạm Clean Code của mã nguồn ban đầu
Đoạn mã `ReportGenerator` cũ là một ví dụ điển hình của "Spaghetti code", vi phạm hàng loạt tiêu chuẩn kỹ thuật phần mềm:

* **Vi phạm Quy tắc Đặt tên (Naming Conventions):** Các biến được đặt tên theo kiểu viết tắt vô nghĩa (`f`, `out`, `r`, `l`, `t`, `p`, `w`). Người đọc mã nguồn không thể hiểu `f` là file input hay output, `t` là total (tổng) hay time (thời gian).
* **Vi phạm Nguyên lý Trách nhiệm Đơn nhất (SRP):** Hàm `gen` đang ôm đồm tới 3 việc cùng lúc: (1) Mở và đọc luồng I/O từ file, (2) Xử lý logic nghiệp vụ (lọc đơn hàng, tính tổng tiền), (3) Mở luồng I/O để ghi báo cáo. Nếu cấu trúc file thay đổi, hoặc logic tính toán thay đổi, ta đều phải sửa cùng một hàm.
* **Thiếu an toàn và Quản lý tài nguyên kém (Robustness):** * Sử dụng `.close()` thủ công. Nếu có lỗi xảy ra ở giữa vòng lặp, hàm sẽ văng lỗi và file không bao giờ được đóng, gây rò rỉ tài nguyên (Resource Leak).
    * Không bắt lỗi `NumberFormatException`. Chỉ cần 1 dòng trong file có giá trị tiền tệ bị sai định dạng (chứa chữ cái), toàn bộ tiến trình sẽ sập ngay lập tức.
    * Ném ngoại lệ chung chung `throws Exception` thay vì bắt các ngoại lệ cụ thể.
* **Hardcode (Số ma thuật / Chuỗi ma thuật):** Các giá trị như `"COMPLETED"`, `100`, `","` bị nhúng cứng vào code, khiến mã nguồn mất đi tính linh hoạt và khó tái sử dụng.
* **Thiếu Logging chuyên nghiệp:** Sử dụng `System.out.println` thay vì thư viện ghi log.

---

### 2. Thiết kế chuỗi Prompt Cải tiến đầu ra (Iterative Prompting)

Dưới đây là chuỗi 3 vòng prompt để hướng dẫn AI "dọn dẹp" đoạn mã trên một cách có hệ thống:

**Vòng 1 (Robustness - Tăng tính an toàn):**
> "Hãy đóng vai là một Senior Java Developer. Tôi có đoạn code `ReportGenerator` cũ cần được tối ưu lại. Trước tiên, hãy tập trung vào tính an toàn (Robustness):
> 1. Sử dụng cú pháp `try-with-resources` của Java để tự động quản lý việc đóng file an toàn.
> 2. Bổ sung kiểm tra null và rỗng cho các tham số đầu vào.
> 3. Bắt các ngoại lệ cụ thể như `IOException`. Đặc biệt, thêm khối `try-catch` bao bọc lấy phần parse số tiền để bắt lỗi `NumberFormatException`. Nếu một dòng dữ liệu bị lỗi định dạng, hãy ghi log (tạm dùng System.err) và dùng `continue` để bỏ qua dòng đó, đảm bảo luồng đọc file không bị sập."

**Vòng 2 (Clean Code & SRP - Chuẩn hóa cấu trúc):**
> "Tuyệt vời. Bước tiếp theo, hãy refactor đoạn code vừa rồi để tuân thủ triệt để nguyên tắc Clean Code và SRP (Single Responsibility Principle):
> 1. Đổi tên toàn bộ các biến viết tắt (f, out, r, l, t, p, w, amt...) thành các tên tiếng Anh rõ nghĩa theo chuẩn CamelCase (ví dụ: inputFile, outputFile, totalAmount...). Đổi tên hàm `gen` cho chuẩn mực.
> 2. Tách hàm chính đang quá dài thành 3 phương thức nhỏ với trách nhiệm đơn nhất: (1) Đọc file và xử lý dữ liệu, (2) Lọc và tính toán nghiệp vụ (có thể tạo ra một lớp đối tượng phụ hoặc Record để truyền dữ liệu), (3) Ghi file báo cáo."

**Vòng 3 (Logging & Context Tuning - Tinh chỉnh cho môi trường Doanh nghiệp):**
> "Hoàn hảo. Ở bước cuối cùng, hãy chuẩn hóa class này cho môi trường Production của Spring Boot:
> 1. Tích hợp thư viện Lombok bằng annotation `@Slf4j` để thay thế hoàn toàn `System.out` và `System.err`. Ghi log số dòng đọc thành công và số dòng bị bỏ qua do lỗi.
> 2. Trích xuất các giá trị hardcode (như `"COMPLETED"`, `100`, `","`) thành các hằng số (`private static final`) hoặc biến cấu hình.
     > Hãy xuất ra cho tôi mã nguồn Java hoàn chỉnh nhất sau cùng."

---

### 3. Mã nguồn Java hoàn chỉnh sau khi tối ưu (Kết quả từ AI)

```java
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    // Trích xuất các giá trị hardcode thành hằng số (Constants)
    private static final String CSV_DELIMITER = ",";
    private static final String STATUS_COMPLETED = "COMPLETED";
    private static final double MIN_ORDER_AMOUNT = 100.0;

    /**
     * Phương thức chính điều phối luồng sinh báo cáo
     */
    public void generateReport(String inputFilePath, String outputFilePath) {
        if (inputFilePath == null || inputFilePath.isBlank() || 
            outputFilePath == null || outputFilePath.isBlank()) {
            log.error("Lỗi: Đường dẫn file đầu vào hoặc đầu ra không hợp lệ.");
            throw new IllegalArgumentException("Đường dẫn file không được để trống.");
        }

        log.info("Bắt đầu xử lý báo cáo từ file: {}", inputFilePath);
        ReportData reportData = readAndProcessOrders(inputFilePath);

        if (reportData != null) {
            writeReportToFile(reportData, outputFilePath);
            log.info("Hoàn tất sinh báo cáo. File lưu tại: {}", outputFilePath);
        }
    }

    /**
     * Tách riêng trách nhiệm: Đọc file và lọc dữ liệu (Single Responsibility Principle)
     */
    private ReportData readAndProcessOrders(String inputFilePath) {
        double totalAmount = 0.0;
        List<String> validOrderIds = new ArrayList<>();
        int errorLinesCount = 0;

        // Sử dụng try-with-resources để tự động đóng file (Tránh Resource Leak)
        try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                String[] parts = line.split(CSV_DELIMITER);
                
                // Bỏ qua dòng thiếu dữ liệu
                if (parts.length < 3) {
                    errorLinesCount++;
                    continue;
                }

                String orderId = parts[0].trim();
                String amountString = parts[1].trim();
                String status = parts[2].trim();

                if (STATUS_COMPLETED.equalsIgnoreCase(status)) {
                    try {
                        double amount = Double.parseDouble(amountString);
                        if (amount > MIN_ORDER_AMOUNT) {
                            totalAmount += amount;
                            validOrderIds.add(orderId);
                        }
                    } catch (NumberFormatException e) {
                        // Bắt lỗi an toàn, bỏ qua dòng lỗi mà không làm sập tiến trình
                        log.warn("Bỏ qua dòng lỗi định dạng số tiền tại Order ID [{}]: {}", orderId, amountString);
                        errorLinesCount++;
                    }
                }
            }
        } catch (IOException e) {
            log.error("Lỗi I/O khi đọc file đầu vào: {}", e.getMessage(), e);
            return null;
        }

        log.info("Đọc file xong. Số dòng lỗi/bỏ qua: {}. Số đơn hàng hợp lệ: {}", errorLinesCount, validOrderIds.size());
        return new ReportData(totalAmount, validOrderIds);
    }

    /**
     * Tách riêng trách nhiệm: Ghi dữ liệu ra file báo cáo
     */
    private void writeReportToFile(ReportData reportData, String outputFilePath) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total: " + reportData.totalAmount());
            for (String orderId : reportData.orderIds()) {
                writer.println("Order ID: " + orderId);
            }
        } catch (IOException e) {
            log.error("Lỗi I/O khi ghi file báo cáo: {}", e.getMessage(), e);
        }
    }

    // Sử dụng Java Record để tạo đối tượng mang dữ liệu thay cho các biến rời rạc
    private record ReportData(double totalAmount, List<String> orderIds) {}
}