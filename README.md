# dev-ops-s17-ex03-elasticsearch-log-index

## 1. Mục tiêu bài tập
Cấu hình Logstash sử dụng biến động trong output để phân loại log theo từng ứng dụng (`user-service`, `order-service`) và ngày tạo index trên Elasticsearch.

## 2. Nguyên nhân và cách xử lý
- **Nguyên nhân:** Cấu hình ban đầu đặt cố định `index => "logstash-%{+YYYY.MM.dd}"` khiến toàn bộ log từ các service dồn chung vào một index, gây khó khăn cho việc tách quyền, quản lý vòng đời dữ liệu (ILM) và tra cứu theo từng service.
- **Cách xử lý:** Cập nhật thuộc tính `index` trong khối `output.elasticsearch` thành `"%{[app_name]}-%{+YYYY.MM.dd}"` dựa trên trường `app_name` gửi kèm trong JSON từ Logback, đồng thời chuyển `app_name` sang chữ thường để tuân thủ quy tắc đặt tên index của Elasticsearch.

## 3. Hướng dẫn chạy và kiểm tra thử nghiệm
Khởi chạy Logstash với file cấu hình:
```bash
logstash -f logstash.conf
```

Gửi thử log cho `user-service` và `order-service` qua cổng TCP `5000`:
```bash
printf '{"app_name":"user-service","level":"INFO","message":"User logged in"}\n' | nc localhost 5000
printf '{"app_name":"order-service","level":"INFO","message":"Order created"}\n' | nc localhost 5000
```

Kiểm tra danh sách index trên Elasticsearch:
```bash
curl -s "http://localhost:9200/_cat/indices?v"
```

