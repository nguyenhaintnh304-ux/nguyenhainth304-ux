# NGUYỄN QUỐC HẢI - DATA ANALYST PORTFOLIO

Tôi là Nguyễn Quốc Hải, tốt nghiệp ngành Tài chính định lượng tại UFM. Trong portfolio này, tôi phân tích dữ liệu bán hàng và hành vi khách hàng, đồng thời xây dựng dashboard tự động theo dõi danh mục cổ phiếu và ETF.

## Công cụ & Kỹ năng

- **Truy vấn và xử lý dữ liệu** — SQL Server, Python (pandas, NumPy), Excel.
- **Báo cáo và trực quan hóa** — Power BI (DAX, Power Query), mô hình hóa dữ liệu và xây dựng dashboard.
- **Phân tích** — Hiệu quả bán hàng, phân khúc khách hàng, dự báo dòng tiền và phân tích dữ liệu bảng.
- **Tự động hóa và AI Agents** — Google Apps Script cho báo cáo theo lịch. CrewAI và Ollama cho giải thích số liệu và gợi ý ghép cột.

## Các Dự Án Tiêu Biểu

### Dự án 1 · E-Commerce Online Sales Analysis

**SQL Server · Power BI**

<a href="https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/blob/main/images/dashboard.png"><img src="https://raw.githubusercontent.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/main/images/dashboard.png" width="760" alt="Dashboard Power BI về doanh thu, đơn hàng và sản lượng bán hàng thương mại điện tử"></a>

**Bối cảnh**  
Dữ liệu bán hàng thương mại điện tử gồm 1.000 đơn hàng, với thông tin về sản phẩm, danh mục và thành phố.

**Mục tiêu**  
Xác định nhóm sản phẩm đóng góp doanh thu chính, so sánh doanh thu với số lượng bán và theo dõi giá trị đơn trung bình theo thị trường.

**Quy trình**  
Nạp dữ liệu vào SQL Server, truy vấn doanh thu và sản lượng theo sản phẩm, rồi xây dựng dashboard Power BI có bộ lọc theo tháng.

**Kết quả & khuyến nghị**  
Điện tử đóng góp 78,2% doanh thu trong tập dữ liệu. Dùng cơ cấu doanh thu và sản lượng để ưu tiên các nhóm sản phẩm cần rà soát tồn kho.

**Liên kết dự án**  
[Xem ảnh dashboard](https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/blob/main/images/dashboard.png) · [Xem dự án và truy vấn SQL](https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis)

---

### Dự án 2 · Shopping Trends and Customer Behaviour

**Python · SQL Server · Power BI**

<a href="https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/blob/main/Images/dashboard.png"><img src="https://raw.githubusercontent.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/main/Images/dashboard.png" width="760" alt="Dashboard Power BI về chi tiêu, nhóm tuổi và trạng thái thành viên của khách mua sắm"></a>

**Bối cảnh**  
Dữ liệu mua sắm bán lẻ ghi nhận lịch sử mua hàng, hình thức giao hàng và trạng thái đăng ký thành viên.

**Mục tiêu**  
Tìm nhóm khách hàng mua lặp lại có thể ưu tiên khi thử nghiệm ưu đãi thành viên.

**Quy trình**  
Chuẩn hóa dữ liệu và phân nhóm tuổi bằng pandas, nạp dữ liệu vào SQL Server để phân tích, rồi xây dựng dashboard Power BI.

**Kết quả & khuyến nghị**  
Trong 3.476 khách đã mua hơn 5 lần, 2.518 khách (72,4%) chưa đăng ký thành viên. Có thể ưu tiên nhóm này trong một thử nghiệm ưu đãi đăng ký.

**Liên kết dự án**  
[Xem ảnh dashboard](https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/blob/main/Images/dashboard.png) · [Xem dự án và quy trình phân tích](https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour)

---

### Dự án 3 · PIMS · Theo dõi danh mục cổ phiếu và ETF

**Google Sheets · Apps Script · HTML**

<a href="assets/pims-dashboard-demo.jpg"><img src="assets/pims-dashboard-demo.jpg" width="760" alt="PIMS hiển thị lãi lỗ theo ngày và cảnh báo vượt ngưỡng với dữ liệu giả lập"></a>

*Ảnh từ giao diện PIMS, dùng giá và giao dịch giả lập.*

**Bối cảnh**  
Giao dịch và giá đóng cửa nằm trong Google Sheets. Người theo dõi danh mục cần xem phần lãi/lỗ theo từng mã mà không phải tổng hợp thủ công.

**Mục tiêu**  
Tự động theo dõi giá vốn, lãi/lỗ đã thực hiện, lãi/lỗ chưa thực hiện và cổ tức tiền mặt.

**Quy trình**  
Apps Script tính số liệu từ giao dịch và giá đóng cửa. Dashboard HTML hiển thị theo mã và toàn danh mục. Báo cáo Gmail chạy theo lịch và đánh dấu khoản lỗ vượt ngưỡng cấu hình.

**Kết quả & kiểm thử**  
Khi tháng mới chưa có giá đóng cửa, dashboard tiếp tục hiển thị tháng trước. Khi có giá phiên đầu tiên, dashboard chuyển sang tháng mới. Bộ kiểm thử dùng dữ liệu giả lập và bao gồm cả chuyển năm.

**Liên kết dự án**  
[Xem kho dự án trên GitHub](https://github.com/nguyenhaintnh304-ux/portfolio-monitor) · [Xem ảnh dashboard](assets/pims-dashboard-demo.jpg) · [Xem email cảnh báo mẫu](assets/pims-email-demo.jpg)

---

### Dự án 4 · VN Stock Agents · Đọc dữ liệu cổ phiếu Việt Nam

**Python · Streamlit · SQLite · CrewAI · Ollama**

<a href="assets/vn-stock-portfolio-demo.jpg"><img src="assets/vn-stock-portfolio-demo.jpg" width="760" alt="VN Stock Agents hiển thị giá vốn, số cổ phiếu còn giữ và lãi lỗ đã chốt sau khi nhập giao dịch giả lập"></a>

**Bối cảnh**  
Ứng dụng hỗ trợ người dùng đọc giá, báo cáo tài chính, dòng tiền và tin tức, đồng thời theo dõi giao dịch cá nhân.

**Mục tiêu**  
Giúp người dùng hiểu số liệu và nhập giao dịch từ CSV hoặc Excel với bước xác nhận trước khi lưu.

**Quy trình**  
Python chuẩn hóa dữ liệu và tính chỉ số, giá vốn và lãi/lỗ. Agent chạy cục bộ để giải thích số liệu và gợi ý ghép cột. Người dùng kiểm tra cột, ngày và đơn vị giá trước khi lưu vào SQLite.

**Kết quả & kiểm thử**  
Sau khi nhập 9 giao dịch giả lập, còn 100 cổ phiếu cho mỗi mã FPT, MBB và HPG. Giá vốn còn lại là 8.703.000 đồng và lỗ đã thực hiện là 437.500 đồng. Dự án tham khảo Financial Analyst DeepSeek của patchy631 và bổ sung luồng dữ liệu Việt Nam cùng bước xác nhận giao dịch.

**Liên kết dự án**  
[Xem kho dự án trên GitHub](https://github.com/nguyenhaintnh304-ux/vn-stock-agents) · [Xem kết quả danh mục mẫu](assets/vn-stock-portfolio-demo.jpg) · [Xem bước kiểm tra CSV trước khi lưu](assets/vn-stock-import-demo.jpg)

## Dự án khác

### Ổn định tài chính của các ngân hàng thương mại Việt Nam

Nghiên cứu dữ liệu bảng của 18 ngân hàng niêm yết giai đoạn 2015–2024. So sánh các mô hình hồi quy dữ liệu bảng và dùng FGLS để ước lượng mối liên hệ giữa các chỉ số tài chính và Z-score.

## Liên hệ

[nguyenhainth304@gmail.com](mailto:nguyenhainth304@gmail.com)
