---
title: "Worklog Tuần 10"
date: 2026-07-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Kiểm tra OCR hóa đơn với các tài liệu mẫu.
* Trích xuất các trường chính như tên cửa hàng, ngày hóa đơn và tổng tiền.
* Thử Amazon Bedrock cho phân tích chi tiêu đơn giản.
* Lưu kết quả vào database để kiểm tra lại.

### Các công việc cần triển khai trong tuần này:
| Ngày | Nội dung công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra nhận diện hóa đơn bằng Amazon Textract với các file mẫu. <br> - Xem lại các trường dữ liệu trích xuất. | 06/07/2026 | 06/07/2026 | [Amazon Bedrock Model Access](https://000039.awsstudygroup.com/vi/2-lbed/2.2/2.2.2/) |
| 3 | - Trích xuất và kiểm tra lại thông tin quan trọng như tên cửa hàng, ngày và tổng tiền. | 07/07/2026 | 07/07/2026 | Tài liệu dự án FinVantage |
| 4 | - Xem xét cách nội dung hóa đơn có thể được nhóm vào các danh mục chi tiêu. | 08/07/2026 | 08/07/2026 | Tài liệu dự án FinVantage |
| 5 | - Thử Amazon Bedrock để tạo gợi ý chi tiêu và phân tích đơn giản. | 09/07/2026 | 09/07/2026 | [Amazon Bedrock Model Access](https://000039.awsstudygroup.com/vi/2-lbed/2.2/2.2.2/) |
| 6 | - Lưu dữ liệu đã trích xuất và xử lý vào PostgreSQL và kiểm tra kết quả lưu. | 10/07/2026 | 10/07/2026 | [RDS PostgreSQL](https://000116.awsstudygroup.com/vi/) |

### Kết quả đạt được tuần 10:

* Em thử OCR trên các hóa đơn mẫu và trích xuất được một số thông tin quan trọng như tên cửa hàng, ngày và tổng tiền.

* Em bắt đầu phân loại thông tin giao dịch theo các nhóm chi tiêu đơn giản.

* Em cũng thử Bedrock để tạo các gợi ý phân tích trước khi lưu kết quả vào database.

* Quá trình này hoạt động tốt trên dữ liệu mẫu, nhưng độ chính xác vẫn phụ thuộc vào chất lượng ảnh hóa đơn.

* Em hiểu luồng từ dữ liệu hóa đơn thô đến kết quả phân tích vẫn cần cải thiện thêm.