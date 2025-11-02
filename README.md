**# Hướng dẫn chạy demo thanh toán Zalo Pay bằng NodeJS
**

## 0. Demo sản phẩm (Luồng thanh toán Zalo Pay)

### 1️⃣ Bắt đầu thanh toán (Frontend gọi API)
<img src="./assets/01.png" alt="Bắt đầu thanh toán" width="500"/>

<img src="./assets/02.png" alt="Bắt đầu thanh toán" width="500"/>

---

### 2️⃣ Chuyển sang cổng thanh toán Zalo Pay
<img src="./assets/03.png" alt="Chuyển sang cổng Zalo Pay" width="500"/>

<img src="./assets/04.png" alt="Chuyển sang cổng Zalo Pay" width="500"/>
---

### 3️⃣ Người dùng mở App Zalo Pay và xác nhận thanh toán
<img src="./assets/06.jpg" alt="Vào App Zalo Pay thanh toán" width="500"/>

<img src="./assets/05.jpg" alt="Vào App Zalo Pay thanh toán" width="500"/>

---

### 4️⃣ Zalo Pay redirect về Server và Client
<img src="./assets/07.png" alt="Zalo Pay trả kết quả về backend" width="500"/>

<img src="./assets/08.png" alt="Zalo Pay trả kết quả về backend" width="500"/>


# 1. Luồng xử lý

```
┌────────────────────┐
│   Người dùng (UI) │
│  ────────────────  │
│  Nhập số tiền +    │
│  mô tả + sản phẩm  │
│  → nhấn "Thanh toán"│
└─────────┬──────────┘
          │  (axios POST /order)
          ▼
┌────────────────────────────┐
│        Node.js Server      │
│        (routes/order.js)   │
│                            │
│ 1️⃣ Nhận payload từ client  │
│ 2️⃣ Sinh app_trans_id, mac  │
│ 3️⃣ Gửi request đến         │
│    ZaloPay API (CREATE_URL)│
└─────────┬──────────────────┘
          │ (Response JSON)
          ▼
┌────────────────────────────┐
│   ZaloPay Sandbox Server   │
│                            │
│  ✅ Trả về zp_trans_token   │
│  ✅ Trả về order_url        │
└─────────┬──────────────────┘
          │
          ▼
┌────────────────────┐
│   Frontend (UI)    │
│                    │
│  Nhận token →      │
│  redirect sang     │
│  ZaloPay Sandbox   │
└─────────┬──────────┘
          │
          ▼
┌────────────────────────────┐
│     Cổng thanh toán Zalo   │
│                            │
│ Người dùng xác nhận thanh  │
│ toán trên app ZaloPay      │
│                            │
│ ➜ Sau khi thanh toán:      │
│   • Gọi CALLBACK_URL (server) │
│   • Redirect RETURN_URL (UI)  │
└─────────┬──────────────────┘
          │
          ├──► **CALLBACK_URL (server)**  
          │       → Server xác thực mac  
          │       → Lưu trạng thái "PAID"
          │
          └──► **RETURN_URL (client)**  
                  → Redirect đến `/success.html`
                  → Hiển thị thông tin đơn hàng

```
## 2.🧭 Sơ đồ luồng tổng thể hệ thống ZaloPay

```mermaid
sequenceDiagram
    participant User as 👤 Người dùng
    participant Frontend as 💻 Frontend (HTML + JS)
    participant Backend as 🖥️ Backend (Node.js)
    participant ZaloPay as 💰 ZaloPay API

    User->>Frontend: Nhập số tiền, mô tả, sản phẩm
    Frontend->>Backend: POST /order (amount, description, items)
    Backend->>ZaloPay: Tạo đơn hàng (appid, mac, embeddata...)
    ZaloPay-->>Backend: Trả về (return_code, zp_trans_token, order_url)
    Backend-->>Frontend: Gửi lại kết quả đơn hàng
    Frontend->>User: Hiển thị thông tin giao dịch
    Frontend->>ZaloPay: Redirect đến order_url (Thanh toán)
    ZaloPay->>User: Giao diện xác nhận thanh toán
    ZaloPay-->>Frontend: Redirect về success.html (trang hiển thị kết quả)
    ZaloPay-->>Backend: Gửi callback /callback (xác nhận thanh toán)
    Backend-->>ZaloPay: Trả về { return_code: 1, return_message: "OK" }
    Backend->>DB: Cập nhật trạng thái đơn hàng (PAID)
    User->>Frontend: Xem trang success.html (thành công)
```

## 3. 🧩 Giải thích luồng hoạt động
```text
1️⃣ Người dùng nhập thông tin thanh toán → Frontend gửi POST /order.
2️⃣ Backend sinh app_trans_id, tạo payload, ký MAC → gửi request đến ZaloPay API.
3️⃣ ZaloPay phản hồi zp_trans_token và order_url → Backend trả về cho Frontend.
4️⃣ Frontend redirect người dùng sang giao diện thanh toán của ZaloPay.
5️⃣ Sau khi thanh toán xong, ZaloPay:
    🔹 Gửi callback đến /order/callback của Backend (dùng KEY2 để xác minh MAC).
    🔹 Redirect người dùng về trang success.html (RETURN_URL).
6️⃣ Backend kiểm tra chữ ký, cập nhật trạng thái đơn hàng thành PAID.
7️⃣ Người dùng thấy thông báo “Thanh toán thành công”.
```
---


Cảm ơn bạn đã quan tâm & chúc bạn học tập hiệu quả! Have a nice day <3!!
