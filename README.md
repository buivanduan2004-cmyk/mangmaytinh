# VisionDetect – Web phát hiện đối tượng bằng YOLO

**Học phần:** Mạng máy tính – Đại học Bách khoa Hà Nội  
**Sinh viên:** Bùi Văn Duẫn  
**MSSV:** 20223914

> Đây là bản project được cá nhân hóa từ mã nguồn ZIP được cung cấp. Trước khi nộp, sinh viên cần tự chạy lại, chụp minh chứng trên máy của mình và hiểu các phần mã nguồn; các ảnh/log đo đạc có sẵn trong `docs/` là tư liệu của bản gốc, không phải kết quả thực nghiệm mới của sinh viên.

## 1. Mục tiêu

Xây dựng ứng dụng web nhận ảnh JPEG/PNG hoặc video MP4, gửi dữ liệu từ trình duyệt tới API bằng HTTP `multipart/form-data`, chạy mô hình YOLOv8n để phát hiện đối tượng và trả kết quả có khung bao, nhãn và độ tin cậy.

## 2. Công nghệ

- Frontend: React, Vite, HTML/CSS/JavaScript.
- Backend: Python, FastAPI, Uvicorn.
- AI/thị giác máy tính: Ultralytics YOLOv8n, OpenCV, NumPy, Pillow.
- Giao tiếp: HTTP, REST API, multipart/form-data, CORS.
- Đóng gói: Docker, Docker Compose, nginx.

## 3. Chạy nhanh trên Windows (khuyên dùng Docker)

### Bước 1 – Cài phần mềm

1. Cài **Docker Desktop** cho Windows và bật chế độ Linux containers/WSL2.
2. Mở Docker Desktop, chờ trạng thái Engine đang chạy.
3. Giải nén thư mục `visiondetect_bui_van_duan` vào nơi dễ tìm.

### Bước 2 – Khởi động

Mở thư mục project, nhấn đúp `START_WINDOWS.cmd`, hoặc mở PowerShell tại thư mục có `compose.yaml` và chạy:

```powershell
docker compose up --build -d
```

Lần đầu cần Internet để tải các image, thư viện và mô hình YOLO; có thể mất vài phút.

### Bước 3 – Mở ứng dụng

- Web: http://127.0.0.1:8080
- API docs: API chỉ nằm trong mạng Docker; nếu muốn mở Swagger trực tiếp, dùng cách chạy phát triển ở mục 4.
- Kiểm tra container:

```powershell
docker compose ps
docker compose logs --tail=80
```

Chọn ảnh JPG/PNG hoặc video MP4, điều chỉnh ngưỡng tin cậy rồi nhấn **Nhận diện đối tượng**. Ảnh/video đầu ra sẽ hiển thị trên trang; có thể tải kết quả.

### Dừng ứng dụng

```powershell
docker compose down
```

Muốn chạy lại sau khi đã dừng:

```powershell
docker compose up -d
```

Nếu sửa mã nguồn và muốn build lại:

```powershell
docker compose up --build -d
```

## 4. Chạy không dùng Docker (chế độ phát triển)

Cần Python 3.11, Node.js 22 và FFmpeg có hỗ trợ H.264. Mô hình `yolov8n.pt` cần được đặt tại `~/models/yolov8n.pt` theo cấu hình backend.

**Terminal 1 – Backend** (PowerShell):

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m uvicorn main:app --reload
```

Nếu PowerShell chặn kích hoạt môi trường ảo, chạy một lần:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

**Terminal 2 – Frontend:**

```powershell
cd frontend
npm ci
npm run dev
```

Mở:
- Web: http://localhost:5173
- Swagger API: http://localhost:8000/docs
- Health check: http://localhost:8000/health

Lưu ý: Backend tải mô hình từ đường dẫn `~/models/yolov8n.pt`; nếu chưa có file mô hình thì cần tải YOLOv8n từ nguồn phát hành chính thức của Ultralytics và đặt đúng vị trí. Với video, FFmpeg phải có encoder `libx264`.

## 5. Các API chính

| Phương thức | Endpoint | Chức năng |
|---|---|---|
| GET | `/` | Kiểm tra API |
| GET | `/health` | Kiểm tra backend và trạng thái mô hình |
| POST | `/api/detect/image` | Nhận ảnh và trả JSON kết quả |
| POST | `/api/detect/video` | Nhận MP4 và trả video đã vẽ khung |

Hai API POST nhận trường `file` và trường tùy chọn `conf` (0–1) qua `multipart/form-data`.

## 6. Kiến trúc mạng

```mermaid
flowchart LR
  A[Trình duyệt React] -->|HTTP POST multipart/form-data| B[nginx]
  B -->|HTTP qua Docker bridge| C[FastAPI]
  C --> D[YOLOv8n]
  D --> C
  C --> B
  B --> A
```

Trong Docker Compose, trình duyệt truy cập nginx tại cổng `8080`. nginx phục vụ frontend và chuyển tiếp đường dẫn `/api/` tới backend qua mạng bridge nội bộ. Backend xử lý tệp và gọi YOLO; kết quả được gửi ngược về trình duyệt. Cách proxy cùng origin này giúp tránh lỗi CORS khi dùng Docker.

## 7. Nội dung cần trình bày khi bảo vệ

1. Luồng xử lý: chọn tệp → tạo `FormData` → HTTP POST → FastAPI kiểm tra tệp → YOLO dự đoán → API trả kết quả → React hiển thị.
2. HTTP: phương thức GET/POST, URL, status code, header, request body.
3. `multipart/form-data`: cho phép gửi tệp nhị phân và tham số trong cùng request.
4. CORS: cơ chế trình duyệt kiểm soát truy cập tài nguyên giữa các origin khác nhau.
5. Docker bridge và DNS: các container giao tiếp bằng tên service, ví dụ `backend`, không dùng `localhost` từ container frontend để gọi backend.
6. YOLO: mô hình phát hiện đối tượng, trả về nhãn, độ tin cậy và bounding box.

## 8. Cấu trúc thư mục

- `backend/`: FastAPI, xử lý ảnh/video và kiểm thử.
- `frontend/`: giao diện React.
- `compose.yaml`: cấu hình chạy nhiều container.
- `NETWORK.md`: nội dung phân tích các khái niệm mạng máy tính.
- `docs/`: ảnh chụp/log minh họa được lưu trong bản ZIP gốc; cần thay bằng minh chứng tự chạy lại trước khi nộp.
- `experiments/`: các script thử nghiệm.

## 9. Xử lý lỗi thường gặp

- **Docker daemon is not running:** mở Docker Desktop và chờ Engine khởi động.
- **Port 8080 already allocated:** đóng ứng dụng đang dùng cổng 8080 hoặc sửa ánh xạ `8080:80` trong `compose.yaml`.
- **Web mở được nhưng nhận diện lỗi:** xem `docker compose logs --tail=100 backend`.
- **Lần đầu khởi động lâu:** Docker cần tải model và các gói phụ thuộc; kiểm tra Internet.
- **Video không xử lý được:** dùng MP4 ngắn, tối đa 5 giây, độ phân giải không quá 1280×720 và kiểm tra FFmpeg.
- **Không kết nối được API khi chạy dev:** chạy backend trước, kiểm tra `http://localhost:8000/health`.

## 10. Thông tin sinh viên

**Bùi Văn Duẫn – 20223914**  
Đại học Bách khoa Hà Nội – Học phần Mạng máy tính
"# VisionDetect-20223914" 
"# mangmaytinh" 
