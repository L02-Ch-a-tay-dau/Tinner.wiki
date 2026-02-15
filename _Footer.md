# Tổng quan Dự án Tinner (Project Overview) 🍔

## 1. Tên dự án (Project Name)
**Tinner**
*(Sự kết hợp giữa "Tinder" và "Dinner")*

---

## 2. Khẩu hiệu (Slogan)
> **"Vuốt là Chốt – Ăn là Ghiền"**
> *(Swipe Right for Bite)*

---

## 3. Mục đích dự án (Purpose)

### Vấn đề (The Problem): "Hôm nay ăn gì?"
Trong cuộc sống bận rộn hiện nay, câu hỏi đơn giản *"Trưa nay ăn gì?"* lại trở thành một nỗi ám ảnh mỗi ngày.
- **Quá tải lựa chọn (Decision Fatigue):** Người dùng bị "ngợp" trước danh sách hàng trăm quán ăn trên các ứng dụng giao đồ ăn (ShopeeFood, GrabFood).
- **Lãng phí thời gian:** Trung bình mỗi người mất từ 15-30 phút chỉ để lướt, tranh luận và cuối cùng chọn đại một món mì gói vì quá mệt mỏi.
- **Nghịch lý của sự lựa chọn:** Càng nhiều lựa chọn, con người càng khó đưa ra quyết định cuối cùng.

### Giải pháp (The Solution): Tinner
**Tinner** là ứng dụng di động giúp giải quyết tình trạng "tê liệt phân tích" (Analysis Paralysis) bằng cách đơn giản hóa quy trình chọn món:
- **Giao diện thẻ bài (Single-View):** Thay vì danh sách dài, Tinner chỉ hiển thị **một món ăn tại một thời điểm**. Người dùng tập trung hoàn toàn vào hình ảnh món ăn đó.
- **Cơ chế Vuốt (Gamification):** Sử dụng thao tác **"Vuốt Trái (Bỏ qua) / Vuốt Phải (Thích)"** quen thuộc, biến việc chọn món thành một trò chơi thú vị, giảm áp lực tâm lý.
- **Hỗ trợ ra quyết định:** Tính năng **"Vòng quay may mắn" (Randomizer)** giúp người dùng chốt đơn ngay lập tức từ danh sách các món đã thích.

---

## 4. Mục tiêu dự án (Project Goals)

Nhóm phát triển xác định các mục tiêu dựa trên tiêu chí SMART (Cụ thể, Đo lường được, Khả thi, Liên quan, Có thời hạn).

### 🎯 Mục tiêu Sản phẩm (Product Goals)
1.  **Tối ưu thời gian:** Giúp người dùng đưa ra quyết định chọn món ăn trong thời gian ngắn **5~10 phút**.
2.  **Trải nghiệm người dùng:** Tạo ra môi trường chọn món không xao nhãng, tập trung vào hình ảnh (Visual-first approach).
3.  **Hoàn thiện MVP:** Xây dựng thành công sản phẩm khả dụng tối thiểu (MVP) với các tính năng cốt lõi:
    - Cơ chế Vuốt (Swipe Logic).
    - Lưu trữ danh sách yêu thích cục bộ (Local Database).
    - Tích hợp Google Maps để xem vị trí quán.
