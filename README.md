# Nguyễn Quốc Hải · Data Analyst

Tôi phân tích dữ liệu bán hàng và tài chính bằng SQL Server, Python, Power BI và Excel. Tôi tốt nghiệp ngành Tài chính định lượng tại UFM và từng phân tích doanh thu, chi phí vận hành và dòng tiền tại Phúc Anh.

## Dự án nổi bật

### PIMS · Theo dõi danh mục cổ phiếu và ETF

**Google Sheets · Apps Script · HTML**

PIMS đọc giao dịch và giá đóng cửa từ Google Sheets, tính giá vốn, lãi/lỗ đã thực hiện, lãi/lỗ chưa thực hiện và cổ tức tiền mặt. Dashboard HTML hiển thị số liệu theo mã và toàn danh mục. Báo cáo Gmail theo lịch đưa người dùng về dashboard và hiển thị cảnh báo khi chạm ngưỡng cấu hình.

[Xem ảnh dashboard](assets/pims-dashboard-demo.jpg) · [Xem email cảnh báo mẫu](assets/pims-email-demo.jpg)

<a href="assets/pims-dashboard-demo.jpg"><img src="assets/pims-dashboard-demo.jpg" width="760" alt="PIMS hiển thị lãi lỗ theo ngày và cảnh báo vượt ngưỡng với dữ liệu giả lập"></a>

*Ảnh từ giao diện PIMS, dùng giá và giao dịch giả lập.*

**Tình huống kiểm thử.** Khi sang tháng mới mà chưa có giá đóng cửa, dashboard tiếp tục hiển thị dữ liệu tháng trước. Khi có giá phiên đầu tiên, dashboard chuyển sang tháng mới. Bộ kiểm thử dùng giao dịch giả lập và bao gồm cả trường hợp chuyển năm.

### VN Stock Agents · Đọc dữ liệu cổ phiếu Việt Nam

**Python · Streamlit · SQLite · CrewAI · Ollama**

Ứng dụng hiển thị giá, báo cáo tài chính, dòng tiền và tin tức. Python chuẩn hóa dữ liệu thị trường và tính chỉ số, giá vốn và lãi/lỗ. Agent giải thích số liệu và gợi ý ghép tên cột khi nhập CSV hoặc Excel. Người dùng xác nhận cột, ngày và đơn vị giá trước khi lưu giao dịch vào SQLite.

[Xem kết quả danh mục mẫu](assets/vn-stock-portfolio-demo.jpg) · [Xem bước kiểm tra CSV trước khi lưu](assets/vn-stock-import-demo.jpg)

<a href="assets/vn-stock-portfolio-demo.jpg"><img src="assets/vn-stock-portfolio-demo.jpg" width="760" alt="VN Stock Agents hiển thị giá vốn, số cổ phiếu còn giữ và lãi lỗ đã chốt sau khi nhập giao dịch giả lập"></a>

**Tình huống kiểm thử.** Sau khi nhập 9 giao dịch giả lập, ứng dụng hiển thị 100 cổ phiếu còn lại cho mỗi mã FPT, MBB và HPG, với giá vốn còn lại là 8.703.000 đồng và lỗ đã thực hiện 437.500 đồng. Dự án tham khảo mẫu Financial Analyst DeepSeek của patchy631 và bổ sung luồng dữ liệu Việt Nam cùng bước xác nhận khi nhập giao dịch.

### E-Commerce Online Sales Analysis

**SQL Server · Power BI**

Phân tích 1.000 đơn hàng để theo dõi doanh thu, cơ cấu danh mục và giá trị đơn hàng trung bình theo thành phố. Điện tử đóng góp 78,2% doanh thu trong tập dữ liệu. Dashboard cho phép đối chiếu doanh thu với sản lượng theo sản phẩm và lọc theo tháng.

[Xem ảnh dashboard](https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/blob/main/images/dashboard.png) · [Xem dự án và truy vấn SQL](https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis)

<a href="https://github.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/blob/main/images/dashboard.png"><img src="https://raw.githubusercontent.com/nguyenhaintnh304-ux/E-Commerce-Online-Sales-Analysis/main/images/dashboard.png" width="760" alt="Dashboard Power BI về doanh thu, đơn hàng và sản lượng bán hàng thương mại điện tử"></a>

## Dự án khác

### Shopping Trends and Customer Behaviour

**Python · SQL Server · Power BI**

Chuẩn hóa dữ liệu mua sắm bằng pandas, phân nhóm khách hàng và xây dựng dashboard Power BI. Trong 3.476 khách đã mua hơn 5 lần, 2.518 khách (72,4%) chưa đăng ký thành viên. Đây là nhóm có thể ưu tiên khi thử nghiệm ưu đãi đăng ký.

[Xem ảnh dashboard](https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/blob/main/Images/dashboard.png) · [Xem dự án và quy trình phân tích](https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour)

<a href="https://github.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/blob/main/Images/dashboard.png"><img src="https://raw.githubusercontent.com/nguyenhaintnh304-ux/Shopping-Trends-And-Customer-Behaviour/main/Images/dashboard.png" width="760" alt="Dashboard Power BI về chi tiêu, nhóm tuổi và trạng thái thành viên của khách mua sắm"></a>

### Ổn định tài chính của các ngân hàng thương mại Việt Nam

Nghiên cứu dữ liệu bảng của 18 ngân hàng niêm yết giai đoạn 2015–2024. So sánh các mô hình hồi quy dữ liệu bảng và dùng FGLS để ước lượng mối liên hệ giữa các chỉ số tài chính và Z-score.

## Liên hệ

[nguyenhainth304@gmail.com](mailto:nguyenhainth304@gmail.com)
