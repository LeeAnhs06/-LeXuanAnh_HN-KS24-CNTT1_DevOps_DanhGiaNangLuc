# Bài làm DevOps – ShopLite

Họ tên: Lê Xuân Anh
Mã sinh viên: 
Lớp: HN-KS24-CNTT1
Repository: LeeAnhs06/-LeXuanAnh_HN-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Compose junior không khởi động hoặc app không kết nối DB; xem `docker compose ps` và `docker compose logs app proxy db` | Compose dùng sai tên DB_HOST (`postgres` thay vì `db`), sai khóa mật khẩu `POSTGRES_PASSWORD`, proxy trỏ sai service `shop-app`, thiếu điều kiện khởi động | Ánh xạ `DB_HOST=db`, dùng cùng `DB_PASSWORD`, proxy trỏ `app:8080`, thêm `depends_on.condition: service_healthy` | `docker compose -f junior/docker-compose.yml up -d --build`; `docker compose -f junior/docker-compose.yml ps`; `curl http://localhost:8080/api/products`; `curl http://localhost:8080/actuator/health` |
| 2 | DB và app không thể chuyển sang trạng thái healthy hoặc khởi động app trước DB | Thiếu healthcheck và app chỉ dùng `depends_on` danh sách | Thêm `pg_isready` cho db; thêm healthcheck actuator cho app; db healthy mới cho app khởi động | `docker compose -f junior/docker-compose.yml ps`; `docker compose -f junior/docker-compose.yml logs db app` |
| 3 | Release bằng branch không chạy khi push tag | `release.yml` trigger nhánh thay vì tag và Gradle/Docker context sai | Dùng trigger `push.tags: release-*`, setup Java 17, test app trước build, build context `./app`, đẩy GHCR | `git tag -a release-1 -m "Phát hành release-1"` + `git push origin release-1`; xem Actions và `docker pull ghcr.io/<tk>/shoplite-km:release-1` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- Đổi trigger sang tag `release-*` thay cho branch `release-*`.
- Pipeline chạy test Java 17 trước khi build/push.
- Build đúng Dockerfile trong thư mục `app`, gắn `APP_VERSION` bằng tên tag và đẩy tag phiên bản cùng `latest` lên GHCR.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Cách chẩn đoán Compose và sửa service, healthcheck | Ánh xạ lại tên DB_HOST và password, trỏ proxy sang `app`, dùng healthcheck `pg_isready` và điều kiện `service_healthy` | Giữ và kiểm chứng; thay đổi đúng tên dịch vụ quy định, không đổi port hoặc tên volume |
| 2 | Cách sửa release workflow để nhận tag và đẩy GHCR | Trigger `push.tags`, setup JDK 17, test trước, build context `./app`, login và push bằng GITHUB_TOKEN | Giữ phần test/build/login; bổ sung metadata để có thêm tag `latest`; APP_VERSION gắn tên tag cho `/api/version` |
