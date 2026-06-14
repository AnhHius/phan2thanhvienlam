# Hệ Thống Quản Lý Đặt Phòng Khách Sạn (Hotel Booking System)

Dự án sử dụng **NestJS** kết hợp với **TypeORM** để quản lý các thực thể trong hệ thống khách sạn bao gồm Khách hàng, Đặt phòng, Phòng, Nhân viên và Hóa đơn.

---

## 🚀 Tính năng CRUD đã triển khai

### 1. Quản lý Đặt phòng (Booking Module)
* **Create**: Tạo mới lượt đặt phòng với trạng thái mặc định là `pending`.
* **Read**: 
  * Lấy danh sách toàn bộ lượt đặt phòng (kèm thông tin khách hàng, phòng, nhân viên).
  * Lấy chi tiết một mã đặt phòng (kèm thông tin hóa đơn).
  * Lọc đặt phòng theo trạng thái (`status`).
* **Update**: Cập nhật thông tin phòng, ngày check-in/check-out, tổng tiền hoặc trạng thái đặt phòng.
* **Delete**: Hủy/Xóa lượt đặt phòng ra khỏi hệ thống.

## 📊 Lưu đồ hoạt động (Activity Diagrams)

### Quy trình hoạt động của Booking CRUD
```mermaid
graph TD
    A([Bắt đầu]) --> B{Chọn thao tác CRUD}
    B -->|Create| C1[Nhận CreateBookingDto] --> C2[Lưu vào DB] --> C3([Thành công])
    B -->|Read| R1{Tất cả hay Chi tiết?}
    R1 -->|Tất cả| R2[Lấy danh sách + Relations]
    R1 -->|Chi tiết| R3[Tìm theo ID] --> R4{Tồn tại?}
    R4 -->|Không| R5[NotFoundException]
    R4 -->|Có| R6[Trả về dữ liệu + Invoices]
    R2 --> R7([Kết thúc])
    R6 --> R7
    B -->|Update| U1[Tìm theo ID] --> U2{Tồn tại?}
    U2 -->|Có| U4[Object.assign dữ liệu mới] --> U5[Lưu DB] --> U6([Thành công])
    U2 -->|Không| U3[NotFoundException]
    B -->|Delete| D1[Tìm theo ID] --> D2{Tồn tại?}
    D2 -->|Có| D4[Xóa khỏi DB] --> D5([Thông báo xóa thành công])
    D2 -->|Không| D3[NotFoundException]
