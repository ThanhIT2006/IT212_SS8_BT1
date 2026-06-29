# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

- #### JSON không đúng định dạng
- #### Thiếu trường bắt buộc
- #### Sai kiểu dữ liệu
- #### Giá trị không hợp lệ
- #### Sai định dạng ngày giờ
- #### Dữ liệu hỗn hợp
- #### Yêu cầu về độ ổn định

## Nội dung Prompt tối ưu

- Vai trò: Bạn là Senior Java Developer có nhiều kinh nghiệm phát triển hệ thống ngân hàng bằng Java 17 và Spring Boot

- Bối cảnh: SecureBank cần import dữ liệu giao dịch từ hệ thống Core Banking cũ. Dữ liệu được truyền vào dưới dạng một chuỗi JSON thô (Raw JSON String) chứa danh sách các giao dịch. Trong dữ liệu có thể tồn tại nhiều lỗi như thiếu trường, sai kiểu dữ liệu hoặc giá trị không hợp lệ

- Nhiệm vụ: Sinh mã nguồn Java 17 cho

  + TransactionDTO (Java record)
  + TransactionParser

- Input:

  + Một chuỗi JSON đại diện cho danh sách giao dịch, mỗi giao dịch gồm:

    * id
    * amount
    * status
    * transactionDate

- Output:

  + TransactionParser phải có phương thức:

    * "public List<TransactionDTO> parse(String json)"
    * "Trả về List<TransactionDTO> chỉ gồm các bản ghi hợp lệ"

- Ràng buộc kỹ thuật:

  + Java 17
  + Spring Boot
  + Jackson ObjectMapper để parse JSON
  + TransactionDTO phải dùng Java record
  + transactionDate chuyển sang LocalDateTime
  + amount phải > 0
  + status chỉ được phép:

      * SUCCESS
      * FAILED

  + Nếu một bản ghi không hợp lệ:

      * ghi log lỗi bằng System.err.println()
      * bỏ qua bản ghi
      * tiếp tục xử lý các bản ghi khác

  + Không để Exception của một dòng làm dừng toàn bộ quá trình import.
  + Code sạch, dễ đọc, chia nhỏ hàm nếu cần.

## Minh chứng chạy thực tế

- Phác thảo thuật toán

      Thuật toán:      
      Bước 1:
      Nhận chuỗi JSON đầu vào.
      
      Bước 2:
      Dùng ObjectMapper đọc thành JsonNode hoặc mảng JsonNode.
      
      Bước 3:
      Khởi tạo List<TransactionDTO> kết quả.
      
      Bước 4:
      Duyệt từng phần tử.
      
      Bước 5:
      Đọc từng trường:
      - id
      - amount
      - status
      - transactionDate
      
      Bước 6:
      Kiểm tra:
      
      - id không null và không rỗng
      - amount là số
      - amount > 0
      - status chỉ SUCCESS hoặc FAILED
      - transactionDate parse được LocalDateTime
      
      Bước 7:
      Nếu hợp lệ
      -> tạo TransactionDTO
      -> thêm vào List
      
      Nếu không hợp lệ
      -> ghi log lỗi
      -> bỏ qua
      
      Bước 8:
      Tiếp tục với bản ghi tiếp theo.
      
      Bước 9:
      Trả về List<TransactionDTO>.

  - #### TransactionDTO

        import java.time.LocalDateTime;
    
        public record TransactionDTO(
                String id,
                double amount,
                String status,
                LocalDateTime localDateTime
        ) {
        }



    - #### TransactionParser

            import com.fasterxml.jackson.databind.JsonNode;
            import com.fasterxml.jackson.databind.ObjectMapper;
            
            import java.time.LocalDateTime;
            import java.util.ArrayList;
            import java.util.List;
            
            public class TransactionParser {
      
          private final ObjectMapper objectMapper = new ObjectMapper();
      
          public List<TransactionDTO> parse(String json) {
      
              List<TransactionDTO> result = new ArrayList<>();
      
              try {
      
                  JsonNode root = objectMapper.readTree(json);
      
                  if (!root.isArray()) {
                      System.err.println("Input JSON phải là mảng.");
                      return result;
                  }
      
                  for (JsonNode node : root) {
      
                      try {
      
                          String id = node.path("id").asText().trim();
      
                          if (id.isEmpty()) {
                              System.err.println("Bỏ qua: id rỗng.");
                              continue;
                          }
      
                          JsonNode amountNode = node.get("amount");
      
                          if (amountNode == null || !amountNode.isNumber()) {
                              System.err.println("Bỏ qua: amount không phải số.");
                              continue;
                          }
      
                          double amount = amountNode.asDouble();
      
                          if (amount <= 0) {
                              System.err.println("Bỏ qua: amount <= 0.");
                              continue;
                          }
      
                          String status = node.path("status").asText();
      
                          if (!status.equals("SUCCESS")
                                  && !status.equals("FAILED")) {
      
                              System.err.println("Bỏ qua: status không hợp lệ.");
                              continue;
                          }
      
                          String dateText =
                                  node.path("transactionDate").asText();
      
                          LocalDateTime dateTime;
      
                          try {
                              dateTime = LocalDateTime.parse(dateText);
                          } catch (Exception e) {
                              System.err.println("Bỏ qua: transactionDate sai định dạng.");
                              continue;
                          }
      
                          result.add(
                                  new TransactionDTO(
                                          id,
                                          amount,
                                          status,
                                          dateTime
                                  )
                          );
      
                      } catch (Exception e) {
      
                          System.err.println(
                                  "Lỗi khi xử lý bản ghi: "
                                          + e.getMessage()
                          );
                      }
      
                  }
      
              } catch (Exception e) {
      
                  System.err.println(
                          "Không thể đọc JSON: "
                                  + e.getMessage()
                  );
              }
      
              return result;
            }
          }