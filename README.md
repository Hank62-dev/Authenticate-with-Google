<div align="center">

# 🔐 AuthGG

**Đăng nhập bằng Google với React + ASP.NET Core, dùng OAuth 2.0 phía server và cookie HttpOnly**

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth-2.0-4285F4?logo=google&logoColor=white)

<img src="docs/login.png" alt="Màn hình đăng nhập AuthGG" width="720">

</div>

---

## ✨ Điểm nổi bật

- **OAuth redirect ở backend:** Client Secret không bao giờ xuống trình duyệt.
- **Phiên bằng cookie HttpOnly:** JavaScript không đọc được, không lưu token trong `localStorage`.
- **API gọn:** đăng nhập, lấy thông tin người dùng, đăng xuất.
- **Trả `401` thay vì redirect** khi API cần đăng nhập mà chưa có phiên.
- **Swagger UI** bật sẵn ở môi trường Development.

## 🔄 Luồng đăng nhập

```mermaid
sequenceDiagram
    autonumber
    actor U as Người dùng
    participant W as React (:5173)
    participant A as ASP.NET Core (:8000)
    participant G as Google

    U->>W: Bấm "Đăng nhập bằng Google"
    W->>A: GET /api/auth/google/login
    A-->>U: 302 sang trang đăng nhập Google
    U->>G: Đăng nhập và đồng ý cấp quyền
    G-->>A: Callback kèm authorization code
    A->>G: Đổi code lấy token, lấy hồ sơ
    A-->>U: Set cookie authgg.session, redirect về React
    W->>A: GET /api/auth/me (kèm cookie)
    A-->>W: Thông tin người dùng
```

## 🚀 Chạy thử

### Yêu cầu

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org) 20.19+ hoặc 22.12+
- Một OAuth Client trên Google Cloud

### 1. Tạo OAuth Client

Vào [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials), tạo **OAuth client ID** loại **Web application**:

| Trường | Giá trị |
|---|---|
| Authorized JavaScript origins | `http://localhost:5173` |
| Authorized redirect URIs | `http://localhost:8000/api/auth/google/callback/` |

> [!IMPORTANT]
> Giữ nguyên dấu `/` ở cuối redirect URI, nếu thiếu Google sẽ báo `redirect_uri_mismatch`.

### 2. Backend

**PowerShell**

```powershell
$env:Google__ClientId="YOUR_CLIENT_ID"
$env:Google__ClientSecret="YOUR_CLIENT_SECRET"
dotnet run --project ./AuthGG.Api
```

**Bash / Git Bash**

```bash
export Google__ClientId="YOUR_CLIENT_ID"
export Google__ClientSecret="YOUR_CLIENT_SECRET"
dotnet run --project ./AuthGG.Api
```

API chạy tại `http://localhost:8000`, Swagger tại `http://localhost:8000/swagger`.

### 3. Frontend

```bash
cd AuthGG.Web
npm install
npm run dev
```

Mở `http://localhost:5173`. Nếu backend chạy ở địa chỉ khác, chép `.env.example` thành `.env` và sửa `VITE_API_URL`.

## 📡 API

| Method | Endpoint | Cần đăng nhập | Mô tả |
|---|---|:---:|---|
| `GET` | `/api/auth/google/login` | Không | Chuyển sang Google |
| `GET` | `/api/auth/me` | Có | `subject`, `email`, `name`, `picture` |
| `POST` | `/api/auth/logout` | Không | Xóa cookie phiên, trả `204` |

## 🗂️ Cấu trúc

```text
├── AuthGG.Api/          # ASP.NET Core Web API
│   ├── Controllers/     # AuthController
│   ├── Models/          # AppUser
│   ├── Services/        # UserStore (in-memory)
│   └── Program.cs       # Cookie + Google authentication, CORS
└── AuthGG.Web/          # React + Vite
    └── src/             # main.jsx, styles.css
```

## ⚠️ Trước khi đưa lên production

Đây là bản demo cho môi trường local. Cần làm thêm:

- [ ] Thay `UserStore` bằng database (hiện restart là mất dữ liệu).
- [ ] Chạy HTTPS và đổi `Cookie.SecurePolicy` thành `Always`.
- [ ] Lưu secret bằng biến môi trường hoặc secret manager, không commit.
- [ ] Đưa domain thật vào `Cors:Origins`, `Cors:FrontendUrl` và Google Console.
- [ ] Thêm rate limiting và test.
