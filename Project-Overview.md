# Tổng quan Dự án (Project Overview) 

---

## 1. Tên dự án (Project Name)
# **Tinner**
*(Tên gọi là sự kết hợp giữa **"Tinder"** - cơ chế vuốt, và **"Dinner"** - bữa ăn)*

---

## 2. Khẩu hiệu (Slogan)
> **"Swipe Right for Bite – Vuốt là Chốt, Ăn là Ghiền"**

---

## 3. Mục đích dự án (Project Purpose)

### Vấn đề (The Pain Point)
Trong nhịp sống hiện đại, câu hỏi *"Hôm nay ăn gì?"* đã trở thành một nỗi ám ảnh (Decision Fatigue) đối với sinh viên và nhân viên văn phòng:
* **Ma trận lựa chọn:** Các ứng dụng giao đồ ăn hiện tại (ShopeeFood, Grab) hiển thị danh sách hàng trăm quán ăn dạng liệt kê, khiến người dùng bị "ngợp" thông tin.
* **Tốn thời gian:** Trung bình người dùng mất 15-20 phút chỉ để lướt và tranh luận, dẫn đến việc chọn đại một món không ưng ý hoặc bỏ bữa.
* **Nghịch lý của sự lựa chọn (Paradox of Choice):** Càng nhiều lựa chọn, con người càng khó đưa ra quyết định và càng ít hài lòng với quyết định đó.

### Giải pháp của Tinner (The Solution)
**Tinner** giải quyết bài toán "tê liệt phân tích" (Analysis Paralysis) bằng cách đơn giản hóa tối đa quy trình ra quyết định:
* **Giao diện Tập trung (Single-View):** Chỉ hiển thị **một món ăn** tại một thời điểm. Người dùng không bị phân tâm bởi các lựa chọn khác.
* **Trải nghiệm Game hóa (Gamification):** Áp dụng cơ chế **"Vuốt Trái (Bỏ qua) - Vuốt Phải (Thích)"**. Biến việc chọn món căng thẳng thành một trò chơi thú vị.
* **Công cụ chốt đơn (Decision Maker):** Tính năng **"Vòng quay định mệnh"** giúp chọn ngẫu nhiên 1 quán từ danh sách người dùng đã thích, giúp chốt đơn trong tích tắc.

---

## 4. Mục tiêu dự án (Project Goals)

Dự án được xây dựng với các mục tiêu cụ thể theo tiêu chí SMART, chia làm hai khía cạnh: Sản phẩm và Kỹ thuật.

### Mục tiêu Sản phẩm (Product Goals)
1.  **Tối ưu thời gian:** Giúp người dùng đi từ lúc mở App đến lúc quyết định được món ăn trong vòng **dưới 2 phút**.
2.  **MVP Release:** Hoàn thiện phiên bản khả dụng tối thiểu (MVP) với các tính năng cốt lõi:
    * Authentication (Đăng nhập/Đăng ký).
    * Swipe Logic (Cơ chế vuốt mượt mà).
    * Local Favorites (Lưu quán yêu thích offline).
    * Map Integration (Xem vị trí và chỉ đường).
3.  **Trải nghiệm người dùng (UX):** Xây dựng giao diện "Visual-first" (ưu tiên hình ảnh), trực quan và dễ sử dụng cho người không rành công nghệ.

### Mục tiêu Kỹ thuật & Học thuật (Technical Goals)
1.  **Kiến trúc Android:** Áp dụng thành thạo mô hình **MVVM (Model-View-ViewModel)** để đảm bảo code sạch (Clean Code) và dễ bảo trì.
2.  **Công nghệ cốt lõi:**
    * **Room Database:** Quản lý dữ liệu cục bộ (Caching).
    * **Retrofit:** Xử lý Networking và API call.
    * **Coroutines/Flow:** Xử lý tác vụ bất đồng bộ hiệu quả.
3.  **Quy trình phát triển phần mềm:**
    * Thực hành **Scrum Framework** thông qua GitHub Projects.
    * Quản lý phiên bản chặt chẽ với **Git Flow**.
    * Thiết lập CI/CD cơ bản (nếu thời gian cho phép).
