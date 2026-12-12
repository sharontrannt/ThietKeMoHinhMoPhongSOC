# Xây dựng hệ thống mô phỏng SOC

Báo cáo cuối kỳ, Khoa Công nghệ Thông tin 2, Học viện Công nghệ Bưu chính Viễn thông.

Thu thập log truy cập web và phát hiện tấn công SQL Injection, Path Traversal, XSS bằng Nginx, Filebeat, Kafka, Elasticsearch và Graylog.

## Luồng dữ liệu

```
Kali ──tấn công──> Nginx ─access.log─> Filebeat ─> Kafka (topic graylog-input) ─> Graylog ─> Elasticsearch
```

Graylog đọc message từ Kafka, lưu và đánh chỉ mục vào Elasticsearch, đồng thời cung cấp giao diện tìm kiếm và cảnh báo.

| Máy | IP | Cấu hình | Thành phần |
|---|---|---|---|
| SIEM (Ubuntu) | 192.168.22.143 | 4 GB RAM, 2 CPU | Elasticsearch, MongoDB, Graylog, Kafka, ZooKeeper |
| Web server (Ubuntu) | 192.168.22.140 | 4 GB RAM, 2 CPU | Nginx, PHP-FPM, Filebeat |
| Attacker (Kali) | cùng lớp mạng | 2 GB RAM, 4 CPU | Trình duyệt, công cụ tấn công |

| Phần mềm | Phiên bản |
|---|---|
| Elasticsearch | 7.10.2 |
| MongoDB | 6.0 |
| Graylog | 5.2 |
| Kafka | 3.7.0 (OpenJDK 11) |
| Filebeat | 8.14.1 |

## Cài đặt tóm tắt

Trên máy SIEM:

1. Cài Elasticsearch 7.10.2 (Graylog không hỗ trợ bản mới hơn), kiểm tra bằng `curl localhost:9200`.
2. Cài MongoDB 6.0 và Graylog 5.2.
3. Trong `/etc/graylog/server/server.conf` đặt `password_secret`, `root_password_sha2`, `http_bind_address`, `elasticsearch_hosts`.
4. Cài Kafka, tạo service systemd cho ZooKeeper và Kafka, rồi tạo topic:

```bash
cd /usr/local/kafka
bin/kafka-topics.sh --create --topic graylog-input \
  --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1
```

5. Trên Graylog vào System > Inputs, tạo input Syslog Kafka.

Trên web server:

1. Cài Nginx, PHP-FPM và trang web mẫu có lỗ hổng tại `/var/www/simple_web_app`.
2. Thêm `$request_body` vào `log_format` để ghi được dữ liệu POST.
3. Cài Filebeat, đặt output là Kafka rồi khởi động.
4. Trên Graylog tạo JSON extractor cho trường `message`.

## Kịch bản phát hiện

Mỗi Event Definition chạy mỗi 5 phút, tìm trong 5 phút gần nhất.

| Tấn công | Cách thử | Search query |
|---|---|---|
| SQL Injection | Nhập chuỗi chứa `OR` vào form đăng nhập | `message:("SELECT","FROM","WHERE","OR","LIKE","AND","UNION")` |
| Path Traversal | Sửa request thành `GET /../../../../etc/passwd` | `message:("/etc/passwd")` |
| XSS | Chèn thẻ `<script>` vào tham số `name` | `message:("/script")` |

Cả ba kịch bản đều sinh được event trên Graylog.

## Hạn chế

- Luật dựa trên từ khóa đơn giản: dễ báo nhầm (`OR`, `AND`, `FROM`) và dễ bị né bằng encoding.
- Trang web mẫu cố ý có lỗ hổng, chỉ chạy trong mạng lab cô lập.
- Log ghi cả request body nên có thể chứa mật khẩu; môi trường thật cần che trường nhạy cảm.

## Nhóm thực hiện

GVHD: Nguyễn Minh Hải

| Họ tên | MSSV |
|---|---|
| Nguyễn Ngọc Hưng | N20DCAT024 |
| Võ Thanh Phong | N20DCAT041 |
| Bùi Đức Phú | N20DCAT042 |
| Cao Hữu Quốc | N20DCAT046 |
| Viên Ngọc Tân | N20DCAT051 |
| Trần Ngô Gia Tự | N20DCAT055 |
