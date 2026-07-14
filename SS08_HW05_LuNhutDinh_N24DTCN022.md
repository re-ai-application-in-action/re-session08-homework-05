# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch (Creative/Advanced)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Ý đồ thiết kế quy trình đối soát giao dịch
Hệ thống Đối soát (Reconciliation) là trái tim của hệ thống ngân hàng, đảm bảo tiền không bị thất thoát giữa nội bộ và đối tác. Quy trình 3 bước này được thiết kế để bao phủ trọn vẹn vòng đời phát triển phần mềm:
- **Bước 1 (Đánh giá Kiến trúc):** Trước khi code, phải chọn đúng chiến lược. Bài toán 5 triệu giao dịch/ngày sẽ ngay lập tức làm tràn RAM (OutOfMemory) nếu xử lý ngây thơ bằng Java Collection. Việc ép AI so sánh với SQL Join giúp nhận diện rủi ro giới hạn phần cứng.
- **Bước 2 (Giải quyết Logic biên - Múi giờ):** Giao dịch quốc tế luôn đi kèm "Bẫy múi giờ" (Timezone trap). Việc giả định kịch bản lệch múi giờ (Core GMT+7 vs Visa GMT+0) giúp xây dựng thuật toán chuẩn hóa `ZonedDateTime` về chuẩn UTC chung trước khi đem lên bàn cân.
- **Bước 3 (Thực thi Code CoT):** Khi kiến trúc và thuật toán ranh giới đã chuẩn, kỹ thuật CoT sẽ bắt AI tổng hợp thành một mã nguồn Java an toàn, không bị sập giữa chừng khi gặp 1 giao dịch lỗi.

---

## 2. Minh chứng thực tế (Log Chat 3 Lượt Iterative Prompting)

### Lượt Chat 1: Tư vấn Giải pháp Đối soát

**Người dùng (Prompt Bước 1):**
```text
Hãy đóng vai là Kỹ sư Hệ thống (System Designer) của SecureBank. Tôi cần xây dựng hệ thống Đối soát giao dịch (Reconciliation System) giữa Core Banking và Visa. 
Hãy đề xuất và so sánh 2 phương án đối soát:
- Phương án 1: Nạp toàn bộ 2 danh sách vào Java Collection để đối soát trực tiếp trong bộ nhớ RAM (In-memory).
- Phương án 2: Đẩy dữ liệu vào CSDL và thực hiện đối soát ở tầng Database bằng câu lệnh SQL Join.
Yêu cầu: Lập bảng so sánh chi tiết về Hiệu năng (Performance), Mức tiêu thụ RAM, và Khả năng mở rộng (Scalability) khi số lượng lên tới 5 triệu giao dịch/ngày.
```

**AI phản hồi:**
```text
Chào bạn, đối với hệ thống ngân hàng xử lý khối lượng lớn (Volume-heavy), việc chọn sai kiến trúc sẽ trả giá rất đắt. Dưới đây là bảng phân tích của tôi:

| Tiêu chí | P1: Java Collection (In-memory) | P2: SQL Join (Database) |
| :--- | :--- | :--- |
| **Mức tiêu thụ RAM** | **Rất nguy hiểm (High Risk)**: Nạp 10 triệu records (5tr Core + 5tr Visa) vào ArrayList/HashMap sẽ ngốn hàng GB RAM, nguy cơ văng `OutOfMemoryError` (OOM) làm sập Server. | **Rất Thấp**: Dữ liệu nằm trên ổ đĩa CSDL, RAM chỉ dùng để chứa kết quả đầu ra (những giao dịch bị lệch). |
| **Hiệu năng (Performance)**| Rất nhanh nếu RAM đủ lớn (Tra cứu HashMap là O(1)). Nhưng thực tế bị nghẽn (Bottleneck) ở khâu đọc dữ liệu từ File/DB nạp lên RAM. Khởi động Garbage Collector (GC) liên tục gây giật lag. | Nhanh, ổn định. SQL Engine được thiết kế tối ưu hóa siêu việt cho việc JOIN hàng triệu bản ghi dựa trên Indexing. |
| **Khả năng mở rộng (Scalability)**| Kém. Chỉ có thể scale theo chiều dọc (Mua thêm RAM) (Scale-Up), khó chạy song song nhiều máy chủ. | Tốt. Dễ dàng dùng cơ chế Batch Processing, Partitioning hoặc Sharding CSDL để chia nhỏ dữ liệu đối soát. |

**Khuyến nghị:** Với 5 triệu giao dịch/ngày, tuyệt đối **KHÔNG NÊN** dùng Phương án 1 nguyên khối. Hãy dùng Phương án 2 (SQL Join) kết hợp Spring Batch để đối soát theo từng lô nhỏ (Chunk processing).
```

---

### Lượt Chat 2: Phân tích Kịch bản Lệch Múi Giờ (What-if Scenario)

**Người dùng (Prompt Bước 2):**
```text
Tuyệt vời. Bây giờ hãy phân tích kịch bản What-if sau: "Chuyện gì xảy ra nếu hệ thống Core Banking ghi nhận thời gian theo múi giờ GMT+7, còn đối tác Visa ghi nhận theo GMT+0? Điều này sẽ dẫn đến sai lệch thế nào khi đối soát?"
Hãy đề xuất giải pháp kỹ thuật sử dụng Java 8 Date Time API (ZonedDateTime) để chuẩn hóa thời gian về cùng một hệ quy chiếu múi giờ UTC trước khi đối soát.
```

**AI phản hồi:**
```text
**Phân tích sự cố Lệch Múi Giờ (Timezone Trap):**
Ví dụ: Khách hàng quẹt thẻ vào đúng khoảnh khắc 07:00 sáng theo giờ Việt Nam.
- Core Banking (GMT+7) ghi nhận giao dịch lúc: `07:00`.
- Visa (GMT+0) ghi nhận giao dịch lúc: `00:00`.
Nếu bạn dùng các class cũ như `Date`, `LocalDateTime` hay so sánh bằng chuỗi String, thuật toán đối soát sẽ lập tức báo CẢNH BÁO LỆCH GIAO DỊCH, dù bản chất chúng xảy ra vào cùng một khoảnh khắc vật lý (Instant) tuyệt đối. Hậu quả là hàng vạn giao dịch báo lỗi giả (False Positive).

**Giải pháp bằng ZonedDateTime (Chuẩn hóa UTC):**
Tuyệt đối không dùng `LocalDateTime` vì nó là "Thời gian vô hướng" (không chứa thông tin múi giờ). Hãy ép kiểu cả 2 mốc thời gian sang `ZonedDateTime` và chuyển chúng về UTC để so sánh.
- Core (GMT+7): `ZonedDateTime.of(localDate, ZoneId.of("Asia/Ho_Chi_Minh"))` -> Gọi hàm `.withZoneSameInstant(ZoneOffset.UTC)`
- Visa (GMT+0): `ZonedDateTime.of(localDate, ZoneOffset.UTC)`
Lúc này, `07:00 (GMT+7)` sẽ được Java tự dịch lùi về `00:00 (UTC)`, khớp hoàn toàn với Visa!
```

---

### Lượt Chat 3: Sinh Mã Nguồn (Code Generation with CoT)

**Người dùng (Prompt Bước 3):**
```text
Hãy đóng vai trò Senior Developer. Áp dụng cấu trúc CoT (suy nghĩ từng bước ra màn hình trước khi code) để viết mã nguồn Java Spring Boot cho dịch vụ `ReconciliationService` với phương thức `reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)`. (Giả định chúng ta xử lý theo lô nhỏ để không tràn RAM).
Ràng buộc: 
1. So sánh khớp 2 danh sách theo ID.
2. Áp dụng chuẩn hóa ZonedDateTime về UTC (Core: Asia/Ho_Chi_Minh, Partner: UTC).
3. Nếu phát hiện lệch số tiền (amount), lệch trạng thái, hoặc lệch thời gian, KHÔNG LÀM SẬP hệ thống mà hãy ném ngoại lệ tùy chỉnh `ReconciliationMismatchException` trong một khối try-catch, ghi log chi tiết lỗi bằng `@Slf4j` và tiếp tục xử lý các giao dịch khác.
```

**AI phản hồi:**
```text
Dưới đây là luồng suy nghĩ (CoT) của tôi để xây dựng thuật toán đối soát an toàn:
1. Để tránh 2 vòng lặp lồng nhau O(N^2), tôi sẽ nạp `partnerTxns` vào một `HashMap` với Key là Transaction ID (O(1) cho tra cứu).
2. Duyệt qua từng giao dịch `coreTxn`. Tìm `partnerTxn` tương ứng trong Map.
3. Chuyển đổi 2 mốc thời gian sang ZonedDateTime(UTC) để cân bằng.
4. Đối chiếu (If-else): So sánh Amount, Status, và Thời gian đã chuẩn hóa.
5. Nếu lệch, dùng Try-Catch ngay trong vòng lặp để ghi log lỗi và đánh dấu, TUYỆT ĐỐI KHÔNG `throw` Exception ra ngoài vòng lặp làm sập toàn bộ lô hàng (Batch).

**Mã nguồn Java hoàn chỉnh:**
```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Slf4j
@Service
public class ReconciliationService {

    // Ngoại lệ tự định nghĩa dùng nội bộ
    public static class ReconciliationMismatchException extends Exception {
        public ReconciliationMismatchException(String message) {
            super(message);
        }
    }

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu đối soát {} giao dịch Core và {} giao dịch Partner...", coreTxns.size(), partnerTxns.size());

        // 1. Tối ưu O(N) bằng HashMap
        Map<String, Transaction> partnerMap = partnerTxns.stream()
                .collect(Collectors.toMap(Transaction::getId, txn -> txn));

        int mismatchCount = 0;

        // 2. Vòng lặp đối soát
        for (Transaction coreTxn : coreTxns) {
            try {
                Transaction partnerTxn = partnerMap.get(coreTxn.getId());

                // Lỗi: Bên Core có nhưng Partner không có (Mất giao dịch)
                if (partnerTxn == null) {
                    throw new ReconciliationMismatchException("Giao dịch " + coreTxn.getId() + " không tồn tại phía Visa.");
                }

                // 3. Chuẩn hóa Múi giờ về UTC
                ZonedDateTime coreTimeUtc = coreTxn.getTimestamp()
                        .atZone(ZoneId.of("Asia/Ho_Chi_Minh")) // Core ở GMT+7
                        .withZoneSameInstant(ZoneOffset.UTC);  // Ép về UTC

                ZonedDateTime partnerTimeUtc = partnerTxn.getTimestamp()
                        .atZone(ZoneOffset.UTC);               // Visa đã ở UTC

                // 4. Đối chiếu các trường trọng yếu
                if (Double.compare(coreTxn.getAmount(), partnerTxn.getAmount()) != 0) {
                    throw new ReconciliationMismatchException(String.format("Lệch số tiền (Core: %s, Visa: %s)", coreTxn.getAmount(), partnerTxn.getAmount()));
                }

                if (!coreTxn.getStatus().equals(partnerTxn.getStatus())) {
                    throw new ReconciliationMismatchException(String.format("Lệch trạng thái (Core: %s, Visa: %s)", coreTxn.getStatus(), partnerTxn.getStatus()));
                }

                // Dùng phương thức isEqual để so sánh mốc thời gian vật lý
                if (!coreTimeUtc.isEqual(partnerTimeUtc)) {
                    throw new ReconciliationMismatchException("Lệch thời gian thực thi giao dịch sau chuẩn hóa UTC.");
                }

                // Nếu xuống được đây -> Khớp 100%
                log.debug("Giao dịch {} khớp hoàn toàn.", coreTxn.getId());

            } catch (ReconciliationMismatchException e) {
                // Bẫy lỗi: Ghi log cảnh báo lệch số liệu, không làm sập tiến trình
                log.error("PHÁT HIỆN LỆCH GIAO DỊCH [ID: {}] - Lý do: {}", coreTxn.getId(), e.getMessage());
                mismatchCount++;
                // (Trong thực tế, có thể Insert ID lỗi này vào bảng `reconciliation_errors` trong DB)
            } catch (Exception e) {
                // Bắt mọi lỗi ngoại lệ hệ thống khác (vd: NullPointerException)
                log.error("Lỗi hệ thống bất ngờ khi đối soát giao dịch [ID: {}]: {}", coreTxn.getId(), e.getMessage());
            }
        }

        log.info("Kết thúc đối soát lô. Có {} giao dịch bị lệch số liệu cần can thiệp tay.", mismatchCount);
    }
}
```
```
