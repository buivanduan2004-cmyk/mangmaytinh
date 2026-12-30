# VisionDetect · Phân tích mạng

**Sinh viên:** Bùi Văn Duẫn · **MSSV:** 20223914  
**Lưu ý:** Nội dung phân tích được giữ từ bộ tài liệu đi kèm mã nguồn gốc. Các IP, số liệu đo, ảnh chụp và log là dữ liệu minh họa của lần chạy trước; cần tái hiện và cập nhật bằng kết quả thực tế của bạn trước khi nộp.

**Bùi Văn Duẫn · 20223914** · [Tổng quan dự án](README.md)

[Tuần 1 · HTTP và CORS](#http) · [Tuần 2 · Docker](#docker) · [Tuần 3 · Cloud](#cloud)

Trong môi trường phát triển, trình duyệt gọi API khác cổng. Khi dùng Compose, nginx nhận yêu cầu cùng origin và chuyển tiếp qua bridge. Trên cloud, hai tên miền khác nhau nên trình duyệt lại kiểm tra CORS. Hai bản bắt gói cho thấy sự khác biệt giữa HTTP nội bộ và HTTPS công khai.

Các lệnh dưới đây dùng Bash trong Ubuntu. Thay đường dẫn tệp nếu dùng dữ liệu riêng. Để tái hiện bản bắt gói, đặt ảnh thử có tên `20223914_test.jpg` trong thư mục samples. Các địa chỉ IP, cổng nguồn, TTL và số thứ tự gói mô tả lần đo đã lưu.

```bash
api=http://localhost:8000
web=http://localhost:5173
```

<a id="http"></a>

## Tuần 1: Web app YOLO và Git cơ bản

### Câu 1. HTTP POST và multipart/form-data

**Trình duyệt gửi tệp và trường dữ liệu trong cùng một yêu cầu như thế nào?**

```bash
curl -v -F file=@samples/20223914_test.jpg http://localhost:8000/api/detect/image -o /tmp/detect.json
ss -ltnp | grep 8000
```

[curl và ss](docs/evidence/http.txt). Từ thư mục gốc chạy `curl -v -F file=@samples/test.jpg http://localhost:8000/api/detect/image -o /tmp/detect.json` và `ss -ltnp`. Uvicorn nghe 127.0.0.1:8000. curl thử ::1 rồi kết nối IPv4. Dòng yêu cầu là POST /api/detect/image HTTP/1.1. multipart/form-data cho phép gửi nhiều trường gồm file nhị phân và tham số. Boundary ngăn cách từng phần. Content-Length 45.667 byte gồm cả dữ liệu đóng gói, lớn hơn ảnh 45.469 byte. HTTP 200 trả JSON.

Header Host chỉ máy chủ localhost:8000. Trong [nhật ký](docs/evidence/http.txt), kích thước thân phản hồi là 127.377 byte. Ảnh kết quả được mã hóa Base64 bên trong JSON. Tệp thử ban đầu có tên test.jpg, đổi tên có thể làm thay đổi vài byte của phần đóng gói.

### Câu 2. Same-Origin Policy và CORS

**Vì sao máy chủ trả 200 nhưng JavaScript vẫn báo lỗi?**

```bash
FRONTEND_ORIGIN='' python -m uvicorn main:app --app-dir backend --port 8001
```

Từ Console của trang http://127.0.0.1:8080 chạy `fetch("http://127.0.0.1:8001/health")`. Biến origin rỗng khiến [main.py](backend/main.py) bỏ qua middleware CORS trong lần chạy thử. Dừng bằng Ctrl+C.

Origin gồm giao thức, host và cổng. localhost:5173 khác localhost:8000 do cổng. Để tránh gián đoạn, chạy thêm bản không CORS bằng `FRONTEND_ORIGIN='' python -m uvicorn main:app --port 8001`. Chrome trên localhost:5173 thực hiện GET /health. [Console và log](docs/evidence/cors.txt) cho thấy HTTP 200 nhưng thiếu Access-Control-Allow-Origin nên JavaScript không được đọc phản hồi. Dòng 404 riêng không phải lỗi CORS.

Khi thử lại từ 127.0.0.1:8080 tới 127.0.0.1:8001, [Console](docs/screenshots/week1-cors-error.png) báo thiếu Access-Control-Allow-Origin trong khi [Uvicorn](docs/screenshots/week1-server-error.png) ghi nhận 200 OK. Với GET đơn giản này, trình duyệt gửi yêu cầu rồi chặn JavaScript đọc phản hồi.

### Câu 3. Kiểm tra file và mã trạng thái HTTP

**API phân biệt dữ liệu hỏng, quá lớn và sai loại như thế nào?**

```bash
(cd backend && python -m pytest -q)
```

[Thử file lỗi](docs/evidence/errors.txt). Chuỗi văn bản khai báo image/jpeg và tên fake.jpg không giải mã được nên trả 400. File 6 MiB vượt mức 5 MiB nên 413 được trả trước giải mã. Đuôi hoặc MIME không hỗ trợ trả 415. /health vẫn hoạt động. [pytest](docs/evidence/tests.txt).

### Câu 4. Thời gian upload và xử lý YOLO

**Đường truyền hay xử lý ảnh hưởng nhiều hơn đến tổng độ trễ?**

```bash
curl -sS -D - -o /dev/null -w "total=%{time_total}s" -F file=@samples/test.mp4 http://127.0.0.1:8080/api/detect/video
```

20 MB = 160 Mb, mất 16 giây ở 10 Mb/s hoặc 1,6 giây ở 100 Mb/s nếu bỏ qua overhead. [Đo qua Docker](docs/evidence/proxy.txt) với clip **khác**, 4 giây và 100 khung hình, tổng các lần gọi YOLO là 3,242 giây, xử lý server 5,164 giây và cả yêu cầu 5,182 giây. So với mốc 3,242 giây, upload giả định ở 10 Mb/s lâu hơn, ở 100 Mb/s nhanh hơn. Không suy ra thời gian YOLO cho mọi file 20 MB.

Ước tính dùng công thức thời gian = số bit / tốc độ đường lên. Tệp 20 MB chỉ dùng cho phép tính lý thuyết vì vượt mức nhận 15 MiB của dịch vụ.

<a id="docker"></a>

## Tuần 2: Docker và Docker Compose

### Câu 1. Docker Network và địa chỉ IP private

**Các container thuộc mạng nào và vì sao IP có thể trùng giữa hai máy?**

```bash
docker network inspect visiondetect_default
docker compose ps
```

[docker network inspect và compose ps](docs/evidence/docker.txt). Mạng bridge visiondetect_default dùng 172.18.0.0/16 thuộc dải riêng 172.16.0.0/12. Gateway .1, backend .2, frontend .3. Các bridge trên host độc lập có miền định tuyến riêng nên có thể dùng trùng địa chỉ. IP thay đổi khi tạo lại mạng.

[Ảnh inspect mạng](docs/screenshots/week2-network-inspect.png) ghi địa chỉ theo thứ tự gateway 172.18.0.1, backend 172.18.0.2 và frontend 172.18.0.3.

### Câu 2. Docker DNS và phân giải tên service

**Vì sao nginx dùng được tên backend còn localhost lại trỏ sai nơi?**

```bash
docker compose exec frontend getent hosts backend
docker compose exec frontend cat /etc/resolv.conf
```

[getent hosts backend và resolv.conf](docs/evidence/docker.txt) cho thấy DNS 127.0.0.11 của Docker trả 172.18.0.2. localhost bên trong frontend trỏ về chính nó, nơi nginx nghe cổng 80, không có FastAPI trên 8000.

### Câu 3. React, Nginx và Reverse Proxy

**React chạy ở đâu và nginx giải quyết vấn đề khác origin ra sao?**

```bash
cat frontend/nginx.conf
curl -I http://127.0.0.1:8080/
```

JavaScript chạy trong Chrome. Bản build Docker dùng đường dẫn tương đối /api/ trên cùng origin. Nginx nhận yêu cầu và gọi http://backend:8000 qua mạng riêng. Trình duyệt không phải phân giải tên backend hay gọi khác origin. [Cấu hình](frontend/nginx.conf) và [kết quả](docs/evidence/proxy.txt).

### Câu 4. NAT, DNAT và Port Forwarding

**Docker đổi địa chỉ đích như thế nào? Health check có phản ánh khả năng truy cập từ frontend không?**

```bash
docker compose ps
docker compose exec backend ss -ltnp
docker compose exec frontend wget -qO- http://backend:8000/health
```

[Compose](docs/evidence/docker.txt) và [docker inspect](docs/screenshots/week2-port-forwarding.png) cho thấy chỉ frontend mở cổng trên host. Trong môi trường mạng của Docker Engine, [iptables -t nat -L -n](docs/evidence/nat.txt) ghi nhận luật TCP chuyển đích từ `127.0.0.1:8080` tới `172.18.0.3:80`. Đây là DNAT kèm đổi cổng đích. Khác với PAT chiều đi thường dùng cổng nguồn để phân biệt nhiều máy dùng chung IP, ánh xạ này có đích cố định. Docker Desktop có thêm lớp chuyển tiếp từ Windows vào máy ảo Linux. Nginx mở kết nối TCP riêng tới backend.

[Thử nghiệm với ss và GET /health](docs/evidence/bind.txt) dùng một bản sao backend trong cùng mạng. Khi Uvicorn nghe 127.0.0.1:8000, kiểm tra nội bộ trả 200 nhưng frontend gọi 172.18.0.4:8000 bị từ chối vì loopback chỉ thuộc container đó. Với bản chính nghe 0.0.0.0:8000, frontend gọi backend:8000 thành công. Vì vậy kiểm tra nội bộ thành công chưa đủ để kết luận dịch vụ nhận được kết nối từ container khác.

Trong [môi trường WSL2](docs/screenshots/week2-wsl.png), Ubuntu không thấy trực tiếp bridge. Phép đo dùng `iptables -t nat -L -n` trong môi trường mạng của Docker Engine rồi lọc dòng cổng 8080. [Ảnh kiểm tra cổng](docs/screenshots/week2-port-forwarding.png) cho thấy nginx trả HTTP 200.

### Câu 5. Phân tích file week2.pcapng

**Gói nào thiết lập TCP, chuyển ảnh và trả JSON?**

```bash
tshark -r network/week2.pcapng -d tcp.port==8000,http -Y 'frame.number <= 3 || http.request || http.response'
grep -aoF 20223914_test.jpg network/week2.pcapng
```

[week2.pcapng](network/week2.pcapng) có 39 gói. [Kết quả TShark](docs/screenshots/week2-bridge-analysis.png) cho thấy nginx 172.18.0.3:40522 gửi SYN tới 172.18.0.2:8000 ở gói 1. Backend trả SYN-ACK ở gói 2, nginx gửi ACK ở gói 3. Dòng POST /api/detect/image bắt đầu ở gói 4. TShark ghép đủ yêu cầu chứa JPEG ở gói 14 và phản hồi HTTP/1.1 200 OK, application/json ở gói 35. Có thể đọc tên 20223914_test.jpg trực tiếp vì đoạn kết nối này dùng HTTP.

[Bắt trực tiếp trên br-b506caf8f593](docs/screenshots/week2-bridge-capture.png) bằng tcpdump trong container dùng mạng host của Docker Engine. Bộ lọc `host 172.18.0.3 and host 172.18.0.2 and tcp port 8000` chỉ giữ luồng ứng dụng nên không thể dùng bản này để xác nhận có truy vấn DNS hay không. TShark chuyển dữ liệu sang pcapng.

<a id="cloud"></a>

## Tuần 3: Triển khai Cloud

### Câu 1. DNS, A Record, CNAME và TTL

**DNS trả về những bản ghi nào? Địa chỉ vừa phân giải thuộc thành phần nào?**

```bash
dig +noall +answer <WEB_RENDER_URL_CUA_BAN>
dig +noall +answer <API_RENDER_URL_CUA_BAN>
```

Trong lần đo bằng dig, <WEB_RENDER_URL_CUA_BAN> trỏ qua CNAME gcp-us-west1-1.origin.onrender.com (TTL 300 s), tiếp tới tên miền CDN Cloudflare với hai bản ghi A 216.24.57.16 và 216.24.57.18. Với <API_RENDER_URL_CUA_BAN>, gói 4 cho thấy cùng bí danh đầu tiên, TTL còn 193 s. TCP kết nối tới 216.24.57.18. TTL là thời gian được phép lưu kết quả trong cache. IP biên không cho biết nơi chạy container.

[Lần chạy dig bổ sung](docs/evidence/dns.txt) ghi TTL CNAME còn 61 giây cho frontend và 253 giây cho API, TTL A còn 102 giây. Các lần đọc có thể khác nhau do cache. Hai tên cùng trỏ tới miền CDN Cloudflare và [phản hồi API](docs/screenshots/week3-post.png) có Server: cloudflare. Đây là IP của lớp proxy.

### Câu 2. HTTPS, TLS và chứng chỉ

**Máy khách xác thực dịch vụ và thương lượng giao thức ra sao?**

```bash
curl -v "$api/health"
```

curl -v xác thực thành công chứng chỉ CN=onrender.com do Google Trust Services WE1 cấp. ALPN chọn h2 (HTTP/2). ServerHello ở gói 10 chọn 0x0304 (TLS 1.3). HTTPS bảo vệ nội dung từ client tới điểm kết thúc TLS của Render.

[Nhật ký curl -v](docs/evidence/cloud-check.txt) ghi nhận bộ mã TLS_AES_256_GCM_SHA384, chứng chỉ hiệu lực từ 19/11/2026 21:53:13 đến 17/02/2027 22:53:10 UTC. Khi đã biết IP, kết nối TCP mới cần 1 RTT và bắt tay đầy đủ TLS 1.3 cần thêm 1 RTT trước khi gửi HTTP, tổng khoảng 2 RTT nếu không mất gói và không dùng 0-RTT.

### Câu 3. CORS và Preflight OPTIONS

**Vì sao có OPTIONS trên cloud dù cùng ứng dụng chạy qua nginx cục bộ?**

```bash
curl -i -X OPTIONS "$api/api/detect/image" -H "Origin: $web" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: X-Client"
```

Frontend và API khác hostname nên khác origin. Header X-Client khiến trình duyệt hỏi quyền bằng OPTIONS trước POST. Dùng curl mô phỏng OPTIONS /api/detect/image với Origin http://localhost:5173, phương thức POST và header x-client nhận HTTP/2 200. Allow-Origin khớp đúng frontend, Allow-Methods gồm GET, POST, Allow-Headers có X-Client, Max-Age 600 s.

[Network](docs/screenshots/week3-overview.png) ghi nhận [OPTIONS](docs/screenshots/week3-options.png) 200 trong 208 ms rồi [POST](docs/screenshots/week3-post.png) trả JSON 200. [Timing](docs/screenshots/week3-timing.png) ghi tổng 1,42 s gồm 209,93 ms xếp hàng, 0,96 ms chờ kết nối, 0,63 ms gửi, 1,16 s đợi phản hồi và 44,55 ms tải xuống. Không cộng thêm OPTIONS vào tổng này vì khoảng chờ đã trùng với preflight.

Access-Control-Max-Age cho phép lưu kết quả preflight tối đa 600 giây theo chính sách máy chủ. Khi trình duyệt dùng lại kết quả hợp lệ, có thể chỉ thấy POST.

### Câu 4. Đo độ trễ và Cold Start

**Sau khi dịch vụ nghỉ, độ trễ tăng ở giai đoạn nào?**

```bash
for i in 1 2 3; do
  curl -sS -o /dev/null -w "%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n" "$api/health"
done
```

Để đo, đợi sau một khoảng không gửi yêu cầu rồi chạy ba lần liên tiếp. Trừ mốc DNS khỏi connect để lấy TCP, trừ connect khỏi appconnect để lấy TLS và trừ appconnect khỏi starttransfer để tính khoảng chờ sau TLS.

Đo bằng curl: /health 0,756 s. Ảnh chạy riêng 0,950 s (3 người), khi gửi trong lúc xử lý video 44,951 s. Video 100 khung hình trả HTTP 200 sau 74,574 s, trong đó server xử lý 74,137 s, YOLO 60,131 s. ffprobe xác nhận MP4 có 100 khung hình, tối đa 1 người mỗi khung.

[Ba lần gọi /health liên tiếp](docs/evidence/cloud-check.txt) bằng các tiến trình curl riêng. Các giá trị dưới đây tính bằng mili giây, lấy hiệu giữa hai mốc liên tiếp.

| Lần gọi | DNS | TCP | TLS | Sau TLS tới byte đầu | Tổng |
|---|---:|---:|---:|---:|---:|
| Sau thời gian nghỉ | 47,69 | 27,29 | 50,73 | 43 426,88 | 43 553,26 |
| Ngay sau đó | 15,44 | 24,42 | 38,34 | 94,00 | 172,35 |
| Lần thứ ba | 12,22 | 28,69 | 35,05 | 87,46 | 163,58 |

Chênh lệch tập trung sau TLS, phù hợp với khởi động nguội. Khoảng này còn gồm truyền yêu cầu, proxy và xử lý ứng dụng. Chỉ từ curl không thể xác định riêng thời gian nạp mô hình.

### Câu 5. Kiểm tra giới hạn trên Cloud

**Tệp quá lớn và video quá dài bị từ chối ở lớp nào?**

```bash
head -c 5242881 /dev/zero | curl -i -F "file=@-;filename=large.jpg;type=image/jpeg" "$api/api/detect/image"
ffmpeg -v error -f lavfi -i color=black:s=320x240:r=10 -t 6 -c:v libx264 /tmp/long.mp4
curl -i -F file=@/tmp/long.mp4 "$api/api/detect/video"
```

POST /api/detect/image với 5 MiB + 1 byte dữ liệu giả tên large.jpg nhận 413, tệp file.txt nhận 415. Cả hai phản hồi có thông báo JSON tiếng Việt từ ứng dụng.

[Thử MP4 tổng hợp 6 giây, 320 × 240, 10 FPS](docs/evidence/cloud-check.txt) nhận HTTP/2 413, JSON báo giới hạn 5 giây và 1280 × 720. Header x-render-origin-server ghi uvicorn và nội dung trùng nhánh kiểm tra trong [FastAPI](backend/main.py), cho thấy ứng dụng trả lỗi qua proxy.

### Câu 6. Phân tích file week3.pcapng

**Người quan sát đường truyền còn đọc được gì khi ứng dụng dùng HTTPS?**

```bash
tshark -r network/week3.pcapng -Y 'dns || tcp.flags.syn == 1 || tls.handshake.type == 1 || tls.handshake.type == 2'
```

[week3.pcapng](network/week3.pcapng) ghi riêng phiên curl gửi 20223914_test.jpg tới API trong container thử nghiệm. 235 gói, DNS 1–4, TCP SYN/SYN-ACK/ACK 5–7, ClientHello 8 chứa SNI <API_RENDER_URL_CUA_BAN>. Gói 10 chọn TLS 1.3. Khác tuần 2, không đọc được đường dẫn HTTP, tên tệp hay JSON trực tiếp vì dữ liệu ứng dụng đã mã hóa. Mã 200 lấy từ curl.

[Các khung đã lọc](docs/evidence/tls-frames.txt) cho thấy IP hai đầu và hướng truyền. Bản bắt gói còn cho biết cổng, thời điểm và độ dài gói. Tên ảnh trong lệnh gửi là 20223914_test.jpg. Chỉ có thể xác nhận tên tệp từ phía máy gửi vì tải HTTP nằm trong TLS.
