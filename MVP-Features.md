## 🚀 Danh sách Tính năng Chính (Core Features)

Dưới đây là 10 tính năng quan trọng được tích hợp trong hệ thống nhằm tối ưu hóa trải nghiệm tìm kiếm và lựa chọn địa điểm ăn uống theo phong cách "Tinder for Food".

| STT | Tính năng | Mô tả chi tiết | Giá trị mang lại |
|:---:|:---|:---|:---|
| 1 | **Bộ lọc Nâng cao (Smart Filters)** | Lọc theo bán kính (Distance), mức giá ($ - $$$$), loại ẩm thực (Á, Âu, Chay...) và đánh giá (Rating). | Giúp người dùng thu hẹp phạm vi tìm kiếm chính xác theo nhu cầu thực tế. |
| 2 | **Thẻ thông tin (Restaurant Info Card)** | Hiển thị hình ảnh món ăn chủ đạo, menu tóm tắt, giờ đóng/mở cửa và các đoạn review tiêu biểu. | Cung cấp cái nhìn tổng quan nhanh chóng mà không cần chuyển màn hình nhiều lần. |
| 3 | **Chế độ "Match" Nhóm (Group Voting)** | Tạo phòng (Room), mời bạn bè tham gia và cùng "vuốt". Khi tất cả cùng Like một quán, hệ thống sẽ thông báo "It's a Match!". | Giải quyết vấn đề "hôm nay ăn gì" khi đi nhóm, tăng tính tương tác xã hội. |
| 4 | **Tích hợp Bản đồ & Chỉ đường** | Xem vị trí các quán đã Like trên Map hoặc chuyển hướng trực tiếp sang Google Maps/Apple Maps. | Giúp người dùng hình dung khoảng cách và lộ trình di chuyển thuận tiện nhất. |
| 5 | **Gợi ý Thông minh (AI Engine)** | Học từ lịch sử vuốt của người dùng để ưu tiên hiển thị các món ăn/nhà hàng phù hợp với khẩu vị (vd: ưu tiên đồ Nhật nếu hay Like Sushi). | Cá nhân hóa trải nghiệm, giúp người dùng tìm thấy quán ưng ý nhanh hơn theo thời gian. |
| 6 | **Vòng quay may mắn (Decision Maker)** | Tính năng Spin ngẫu nhiên một trong các quán đã Like nếu người dùng vẫn đang phân vân. | Tạo yếu tố vui vẻ (gamification) và hỗ trợ ra quyết định nhanh chóng. |
| 7 | **Tích hợp Review bên thứ 3** | Hiển thị điểm số và đánh giá từ các API uy tín như Google Places, Foody hoặc TripAdvisor. | Tăng độ tin cậy và khách quan cho dữ liệu của ứng dụng. |
| 8 | **Đặt chỗ & Liên hệ (Call to Action)** | Cung cấp nút gọi điện trực tiếp hoặc form đặt bàn đơn giản gửi đến nhà hàng. | Rút ngắn quy trình từ lúc tìm kiếm đến lúc thực hiện hành vi ăn uống. |
| 9 | **Lộ trình "Food Tour"** | Gợi ý chuỗi các quán gần nhau cho một buổi tối (Ăn chính -> Tráng miệng -> Pub/Bar). | Tạo ra trải nghiệm trọn vẹn và gợi ý những địa điểm người dùng có thể chưa biết. |
| 10 | **Bộ sưu tập (My Tinder)** | Lưu trữ và phân loại các quán đã Like thành các danh sách riêng (Hẹn hò, Nhậu cuối tuần, Ăn sáng...). | Giúp người dùng quản lý kho dữ liệu ẩm thực cá nhân một cách khoa học. |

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
---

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