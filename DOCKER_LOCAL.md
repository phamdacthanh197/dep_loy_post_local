# Chạy Infipost bằng Docker Compose local

Bộ cài dùng [`docker-compose.local.yaml`](docker-compose.local.yaml) để chạy image `phamdacthanh/infipost-core:latest` cùng PostgreSQL, Redis và Temporal. Cấu hình Temporal đã có trong file Compose.

## 1. Chuẩn bị

- Cài và mở Docker Desktop, hoặc khởi động Docker Engine có Docker Compose **2.23.1 trở lên**. Docker cần chạy được Linux containers. Image core hiện dùng `linux/amd64`.
- Kết nối Internet ở lần chạy đầu để tải image và các gói Prisma dùng khi khởi tạo cơ sở dữ liệu.
- Mở terminal ở thư mục chứa `docker-compose.local.yaml` và file env đã chọn.

```bash
docker compose version
```

## 2. Chạy trên máy của bạn

Đặt `.env.local` cạnh file Compose. Giữ dòng `INFIPOST_LOCAL_ENV_FILE=.env.local` để Compose truyền các cấu hình trong file này vào core.

```bash
docker compose --env-file .env.local -f docker-compose.local.yaml config --quiet
docker compose --env-file .env.local -f docker-compose.local.yaml up -d --wait
```

Khi lệnh `up` chạy xong, mở [http://localhost:4007](http://localhost:4007) và đăng ký tài khoản. Nếu cổng `4007` đang được dùng, đặt `INFIPOST_LOCAL_PORT=4008` trong `.env.local`, chạy lại `up` rồi mở [http://localhost:4008](http://localhost:4008).

### Nếu chưa có `.env.local`

Tạo `.env.local` với các dòng sau và thay hai giá trị trong dấu `< >` bằng hai chuỗi ngẫu nhiên khác nhau. Có thể chạy `openssl rand -hex 32` hai lần để tạo chúng.

```dotenv
INFIPOST_LOCAL_ENV_FILE=.env.local
INFIPOST_LOCAL_PORT=4007
IS_GENERAL=true
JWT_SECRET=<chuỗi ngẫu nhiên cho JWT>
INFIPOST_POSTGRES_PASSWORD=<mật khẩu PostgreSQL dạng hex>
```

Giữ `JWT_SECRET` và mật khẩu PostgreSQL khi dùng lại dữ liệu của bộ cài. Mật khẩu trong file env phải khớp với mật khẩu đã khởi tạo trong volume PostgreSQL.

## 3. Chạy trên máy khách với bộ hai file

Chép `docker-compose.local.yaml` và file bàn giao `deploy/local/.env` vào cùng một thư mục trên máy khách. Giữ tên `.env`, rồi chạy từ thư mục đó.

```bash
docker compose -f docker-compose.local.yaml config --quiet
docker compose -f docker-compose.local.yaml up -d --wait
```

Mở [http://localhost:4007](http://localhost:4007) trên máy khách. Khi dùng bộ bàn giao, bỏ phần `--env-file .env.local` trong các lệnh bên dưới.

## 4. Bật thêm tính năng

- **Kênh mạng xã hội** dùng client ID, secret hoặc bot token của từng nền tảng. Nếu nhà cung cấp yêu cầu HTTPS, cấu hình reverse proxy trỏ vào cổng local. Đặt `INFIPOST_LOCAL_PUBLIC_URL=https://ten-mien-cua-ban` với tên miền thật, để `INFIPOST_LOCAL_NOT_SECURED=` trống và đăng ký callback theo tên miền đó.
- **Copilot và viết nội dung** dùng `OPENAI_API_KEY`. Đặt thêm `OPENAI_BASE_URL` và `OPENAI_MODEL` khi dùng gateway tương thích hoặc muốn chọn model.
- **Tạo ảnh qua FAL** dùng `FAL_KEY` và cho phép chọn model bằng `FAL_IMAGE_MODEL`. Giao diện tạo ảnh dùng cấu hình OpenAI để soạn prompt, nên điền cả cấu hình OpenAI khi dùng FAL từ giao diện.

Sau khi sửa file env, chạy lại `up -d --wait` bằng lệnh ở bước 2 hoặc bước 3 để áp dụng cấu hình mới.

### Tạo Super Admin nếu cần

Sau khi stack chạy, điền `ADMIN_EMAIL` và `ADMIN_PASSWORD` trong file env. Chọn email chưa đăng ký, sau đó chạy lệnh dưới đây.

```bash
docker compose --env-file .env.local -f docker-compose.local.yaml run --rm --no-deps seed-admin
```

## 5. Xem trạng thái, log và dừng

```bash
docker compose --env-file .env.local -f docker-compose.local.yaml ps
docker compose --env-file .env.local -f docker-compose.local.yaml logs --tail=100 core postgres redis temporal
```

Khi chạy bình thường, `core`, `postgres`, `redis` và `temporal` đều báo `healthy`. Nếu Compose báo thiếu `.env`, kiểm tra tên file và dòng `INFIPOST_LOCAL_ENV_FILE=.env.local` khi dùng cách chạy ở bước 2.

Để dừng, chạy lệnh dưới đây. Dữ liệu trong các Docker volume được giữ lại để dùng cho lần chạy sau.

```bash
docker compose --env-file .env.local -f docker-compose.local.yaml stop
```
