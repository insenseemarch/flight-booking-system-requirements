# HỆ THỐNG ĐẶT VÉ MÁY BAY
## Flight Booking System - Requirements Documentation

---

## 📋 Tổng Quan

Dự án này tìm hiểu về một **hệ thống đặt vé máy bay trực tuyến**. Tài liệu bao gồm các yêu cầu chi tiết về kinh doanh, phần mềm, và thiết kế giao diện.

### 🎯 Mục Tiêu Dự Án

- ✅ Giảm thời gian tìm kiếm vé từ **30 phút -> 10 phút**
- ✅ Tăng tỷ lệ chuyển đổi lên **40%**
- ✅ Hỗ trợ **1000+ người dùng** cùng lúc
- ✅ Duy trì **99.9% uptime**
- ✅ Tạo doanh thu thông qua **hoa hồng 2-5%/đặt vé**

---

## 📁 Cấu Trúc Tài Liệu

```
Flight_Booking_System_Documentation/
├── 01_BRD.pdf                    # Tài liệu yêu cầu kinh doanh
├── 02_SRS.pdf                    # Thông số kỹ thuật phần mềm
├── 03_User_Stories.pdf           # 15 user stories chi tiết
├── 04_Diagrams.pdf               # Biểu đồ kiến trúc
└── README.md                     # Tài liệu này
```

---

## 📄 Chi Tiết Tài Liệu

### 1️⃣ BRD (Business Requirements Document) - `01_BRD.pdf`

**Nội dung chính:**
- Tóm tắt điều hành
- 3 User Personas (Sarah - nhân viên công tác, John - du khách, Maria - chủ công ty du lịch)
- 6 Mục tiêu kinh doanh
- 8 Quy tắc kinh doanh
- 7 Use Cases chính

**Trang:** 16 trang

---

### 2️⃣ SRS (Software Requirements Specification) - `02_SRS.pdf`

**Nội dung chính:**

**Yêu Cầu Chức Năng (13 features):**
- FR01: Đăng ký & Đăng nhập
- FR02: Tìm kiếm chuyến bay
- FR03: Lọc & Sắp xếp
- FR04: Xem chi tiết chuyến bay
- FR05: Chọn ghế
- FR06: Nhập thông tin hành khách
- FR07: Xem bảng giá
- FR08: Xử lý thanh toán
- FR09: Xác nhận đặt vé
- FR10: Quản lý đặt vé
- FR11: Sửa đổi đặt vé
- FR12: Hủy đặt vé
- FR13: Thông báo & Nhắc nhở

**Yêu Cầu Phi Chức Năng:**
- **Hiệu suất:** < 3s tìm kiếm, < 2s lọc, 1000+ users
- **Bảo mật:** HTTPS, PCI DSS Level 1, AES-256 encryption
- **Độ tin cậy:** 99.9% uptime, backup 6h
- **Khả năng mở rộng:** Horizontal scaling, CDN, Redis cache
- **Tính khả dụng:** WCAG 2.1 AA, 3 ngôn ngữ (Anh, Việt, Thái)

**Trang:** 16 trang

---

### 3️⃣ User Stories - `03_User_Stories.tex`

**15 User Stories với Acceptance Criteria:**

| ID | Tiêu đề | Độ ưu tiên | Points |
|----|---------|-----------|--------|
| US001 | Tìm kiếm chuyến bay | CRITICAL | 8 |
| US002 | Lọc kết quả tìm kiếm | CRITICAL | 5 |
| US003 | Sắp xếp kết quả | HIGH | 3 |
| US004 | Xem chi tiết chuyến bay | CRITICAL | 5 |
| US005 | Chọn ghế máy bay | HIGH | 8 |
| US006 | Nhập thông tin hành khách | CRITICAL | 8 |
| US007 | Xem bảng giá | CRITICAL | 3 |
| US008 | Thanh toán | CRITICAL | 13 |
| US009 | Nhận xác nhận đặt vé | CRITICAL | 5 |
| US010 | Xem danh sách đặt vé | HIGH | 5 |
| US011 | Xem chi tiết đặt vé | HIGH | 5 |
| US012 | Sửa đổi đặt vé | MEDIUM | 13 |
| US013 | Hủy đặt vé | HIGH | 8 |
| US014 | Nhận thông báo chuyến bay | MEDIUM | 5 |
| US015 | Đặt cảnh báo giá | MEDIUM | 8 |

**Tổng:** 102 Story Points | **Trang:** 13 trang

---

### 4️⃣ Diagrams - `04_Diagrams.tex`

**Bao gồm 8 biểu đồ:**

1. **System Flowchart** - Luồng hoạt động chính từ bắt đầu đến kết thúc
2. **BPMN Diagram** - Sơ đồ quy trình kinh doanh chi tiết
3. **DFD Level 0** - Context diagram (khách hàng ↔ hệ thống ↔ hãng)
4. **DFD Level 1** - 6 processes với 5 data stores
5. **Use Case Diagram** - 9 use cases chính
6. **Wireframe 01** - Giao diện tìm kiếm chuyến bay
7. **Wireframe 02** - Giao diện nhập thông tin & thanh toán
8. **Wireframe 03** - Giao diện xác nhận đặt vé

**Trang:** 10 trang

## 📝 Thứ Tự Đọc Khuyến Nghị

```
1️⃣  README.md (tài liệu này) ← Bắt đầu ở đây
    ↓
2️⃣  01_BRD.tex (Hiểu nhu cầu kinh doanh)
    ↓
3️⃣  02_SRS.tex (Yêu cầu kỹ thuật chi tiết)
    ↓
4️⃣  03_User_Stories.tex (Các chức năng cụ thể)
    ↓
5️⃣  04_Diagrams.tex (Hình ảnh hóa kiến trúc)
```

## 📞 Hỗ trợ & Liên Hệ

- **Công nghệ:** Overleaf, TikZ (diagrams), Draw.io, Figma
- **Ngôn ngữ:** Tiếng Việt
- **Phiên bản:** 1.0
- **Ngày tạo:** Tháng 4, 2026

---

## 📄 License

Tài liệu này được tạo cho mục đích giáo dục và xin việc.
