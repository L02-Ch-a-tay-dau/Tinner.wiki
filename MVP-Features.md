# 🍔 Food Tinder - Khám phá Ẩm thực theo phong cách mới

Dự án Bài tập lớn (BTL) tập trung vào việc giải quyết bài toán "Hôm nay ăn gì?" thông qua trải nghiệm vuốt (swipe) và các tính năng hỗ trợ ra quyết định nhóm.

---

## 🚀 Danh sách Tính năng Chính (Core Features)

Hệ thống tích hợp 10 tính năng quan trọng nhằm tối ưu hóa trải nghiệm tìm kiếm và lựa chọn địa điểm ăn uống.

| STT | Tính năng | Mô tả chi tiết | Giá trị mang lại |
|:---:|:---|:---|:---|
| 1 | **Bộ lọc Nâng cao** | Lọc theo bán kính, mức giá, loại ẩm thực (Á, Âu, Chay...) và đánh giá. | Thu hẹp phạm vi tìm kiếm chính xác theo nhu cầu. |
| 2 | **Thẻ thông tin (Info Card)** | Hiển thị hình ảnh món ăn, menu tóm tắt, giờ đóng/mở cửa và review. | Cung cấp cái nhìn tổng quan nhanh chóng. |
| 3 | **Chế độ "Match" Nhóm** | Tạo phòng, mời bạn bè cùng vuốt. Khi tất cả cùng "Like", hệ thống sẽ thông báo Match. | Giải quyết mâu thuẫn khi chọn quán theo nhóm. |
| 4 | **Bản đồ & Chỉ đường** | Xem vị trí quán đã Like hoặc chuyển hướng trực tiếp sang Google/Apple Maps. | Tối ưu hóa lộ trình di chuyển. |
| 5 | **Gợi ý Thông minh (AI)** | Học từ lịch sử vuốt để ưu tiên hiển thị các món ăn phù hợp khẩu vị cá nhân. | Cá nhân hóa trải nghiệm người dùng. |
| 6 | **Vòng quay may mắn** | Spin ngẫu nhiên một trong các quán đã Like để hỗ trợ ra quyết định. | Tăng tính giải trí (Gamification). |
| 7 | **Tích hợp Review API** | Hiển thị điểm số từ Google Places, Foody hoặc TripAdvisor. | Tăng độ tin cậy và khách quan cho dữ liệu. |
| 8 | **Đặt chỗ & Liên hệ** | Nút gọi điện trực tiếp hoặc form đặt bàn đơn giản. | Rút ngắn quy trình từ tìm kiếm đến hành động. |
| 9 | **Lộ trình "Food Tour"** | Gợi ý chuỗi các quán gần nhau (Ăn chính -> Tráng miệng -> Pub/Bar). | Biến bữa tối thành một cuộc khám phá nhỏ. |
| 10 | **Bộ sưu tập (My Tinder)** | Lưu trữ và phân loại các quán đã Like thành danh sách riêng. | Quản lý kho dữ liệu ẩm thực cá nhân. |

---

## 📊 Ma trận Ưu tiên Tính năng (Impact vs Effort Matrix)

Dưới đây là biểu đồ phân tích thứ tự ưu tiên hiện thực các tính năng dựa trên mức độ tác động đến người dùng và nỗ lực phát triển.

```mermaid
quadrantChart
    title Ma trận Tác động - Nỗ lực (Impact vs Effort)
    x-axis "Nỗ lực thấp (Dễ)" --> "Nỗ lực cao (Khó)"
    y-axis "Tác động thấp" --> "Tác động cao"
    quadrant-1 "Dự án Chiến lược"
    quadrant-2 "Thắng nhanh (Quick Wins)"
    quadrant-3 "Tính năng bổ trợ"
    quadrant-4 "Cân nhắc loại bỏ"
    "Thẻ thông tin (Info Card)": [0.3, 0.9]
    "Bộ lọc nâng cao (Filters)": [0.3, 0.8]
    "Vòng quay may mắn (Spin)": [0.2, 0.5]
    "Bản đồ & Chỉ đường (Map)": [0.4, 0.8]
    "Danh sách yêu thích": [0.5, 0.8]
    "Đặt chỗ / Liên hệ (CTA)": [0.3, 0.6]
    "Chế độ Match Nhóm": [0.8, 0.9]
    "Gợi ý thông minh (AI)": [0.9, 0.8]
    "Tích hợp API Review": [0.7, 0.5]
    "Lộ trình Food Tour": [0.9, 0.6]
```

## 🎯 Tầm nhìn sản phẩm & Lý do ưu tiên tính năng (Product Rationale)

Việc lựa chọn các tính năng trên không chỉ dựa trên yếu tố công nghệ mà còn tập trung vào việc giải quyết triệt để các "điểm đau" (pain points) của người dùng trong việc ăn uống hàng ngày.

### 1. Tập trung vào Giá trị Cốt lõi: Khám phá & Quyết định
Trọng tâm của ứng dụng là hỗ trợ hai hành động quan trọng nhất: **Khám phá (Discover)** và **Quyết định (Decide)**. Chúng tôi không xây dựng một danh bạ nhà hàng tĩnh, mà xây dựng một công cụ giúp người dùng tìm ra món ăn mới và kết thúc sự lưỡng lự một cách nhanh chóng.

### 2. Triết lý "Visual-First" (Trải nghiệm thị giác)
> *"Con người ăn bằng mắt trước khi ăn bằng miệng."*

Nếu ứng dụng không cung cấp được hình ảnh món ăn rực rỡ và thông tin minh bạch (giá cả, không gian, sự đa dạng), người dùng sẽ cảm thấy thiếu tin tưởng. Do đó, **Thẻ thông tin nhà hàng** được ưu tiên phát triển để tạo cảm xúc và xây dựng niềm tin ngay từ cái nhìn đầu tiên.



### 3. Giải quyết Nghịch lý của sự lựa chọn (Paradox of Choice)
Nỗi đau lớn nhất hiện nay không phải là "không có gì ăn" mà là **"có quá nhiều thứ để chọn"**. 
* Tính năng **Vòng quay may mắn** và **Match Nhóm** biến việc chọn quán từ một cuộc tranh luận căng thẳng thành một trò chơi (Gamification) vui vẻ. 
* Đây là yếu tố cốt lõi tạo nên sự khác biệt, biến ứng dụng thành một người bạn đồng hành thay vì một công cụ tra cứu khô khan.

### 4. Chiến lược Giữ chân người dùng (Retention Strategy)
Tính năng **Danh sách yêu thích (My Tinder)** đóng vai trò là sợi dây liên kết giữa người dùng và ứng dụng. Khi người dùng đầu tư công sức để lưu lại những quán ăn "ruột", họ đã tạo ra một kho dữ liệu cá nhân giá trị, từ đó tăng tỷ lệ quay lại (Retention Rate) và gắn bó lâu dài với sản phẩm.

### 5. Nâng tầm trải nghiệm với "Food Tour"
Việc tạo ra lộ trình ăn uống nhằm kích thích sự tò mò và hứng thú. Chúng tôi muốn biến một bữa tối bình thường thành một cuộc **khám phá nhỏ (Micro-adventure)**. Điều này giúp tăng thời gian sử dụng app (Time spent on app) và tạo ra giá trị gia tăng mà các đối thủ khác chưa tập trung mạnh.