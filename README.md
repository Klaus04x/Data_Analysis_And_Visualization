# Dashboard Theo Dõi Marketing Funnel

## Thông tin đề tài

**Môn học:** Phân tích và Trực quan hóa Dữ liệu <br/>
**Tên đề tài:** Dashboard theo dõi Marketing Funnel <br/>
**Sinh viên thực hiện:** Nguyễn Tiến Thanh <br/>
**MSV:** 22810310382 <br/>
**Lớp:** D17CNPM6 <br/>
**Mục tiêu:** Kết hợp dữ liệu web analytics và quảng cáo để phân tích hành trình khách hàng từ Nhận biết đến Chuyển đổi <br/>
**Công nghệ sử dụng:** Python (Pandas, Matplotlib, Seaborn, Plotly), Tableau 

---

## Mô tả dự án

Dự án này phân tích và trực quan hóa Marketing Funnel bằng cách kết hợp dữ liệu từ hai nguồn chính:

1. **Dữ liệu Web Analytics** (`web_analytics_data.csv`):
   - Dữ liệu hành vi người dùng trên website
   - 50 bản ghi × 12 cột
   - Bao gồm: ngày, mã phiên, lượt xem trang, thời gian ở lại, thêm giỏ hàng, thanh toán, mua hàng, doanh thu, nguồn truy cập, chiến dịch

2. **Dữ liệu Quảng cáo** (`advertising_data.csv`):
   - Dữ liệu chiến dịch quảng cáo từ các nền tảng
   - 30 bản ghi × 11 cột
   - Bao gồm: ngày, chiến dịch, nền tảng, lượt hiển thị, lượt nhấp, chi phí, tỷ lệ nhấp chuột, chi phí mỗi nhấp, chuyển đổi, tỷ lệ chuyển đổi, hiệu suất chi tiêu

### Marketing Funnel 5 giai đoạn:

1. **Nhận biết (Awareness)**: Số lượt hiển thị quảng cáo
2. **Quan tâm (Interest)**: Số lượt nhấp vào quảng cáo
3. **Cân nhắc (Consideration)**: Người dùng thêm sản phẩm vào giỏ hàng
4. **Ý định (Intent)**: Người dùng bắt đầu thanh toán
5. **Chuyển đổi (Conversion)**: Hoàn tất mua hàng

---

## Cấu trúc thư mục

```
marketing_funnel_dashboard/
│
├── data/                              # Thư mục chứa dữ liệu
│   ├── web_analytics_data.csv         # Dữ liệu web analytics
│   ├── advertising_data.csv           # Dữ liệu quảng cáo
│   ├── tableau_funnel_data.csv        # Export cho Tableau - Funnel metrics
│   ├── tableau_campaign_performance.csv   # Export cho Tableau - Hiệu quả chiến dịch
│   ├── tableau_platform_performance.csv   # Export cho Tableau - Hiệu quả nền tảng
│   ├── tableau_daily_metrics.csv      # Export cho Tableau - Chỉ số theo ngày
│   └── tableau_merged_data.csv        # Export cho Tableau - Dữ liệu đã gộp
│
├── notebooks/                         # Jupyter notebooks
│   └── marketing_funnel_analysis.ipynb    # Notebook phân tích chính
│
├── visualizations/                    # Thư mục chứa biểu đồ HTML xuất ra
│   ├── marketing_funnel.html          # Biểu đồ funnel chính
│   ├── conversion_rates.html          # Tỷ lệ chuyển đổi giữa các giai đoạn
│   ├── campaign_funnels.html          # So sánh funnel theo từng chiến dịch
│   ├── platform_comparison.html       # So sánh hiệu quả các nền tảng
│   ├── daily_trends.html              # Xu hướng theo ngày
│   ├── campaign_roas.html             # Hiệu suất chi tiêu theo chiến dịch
│   └── comprehensive_dashboard.html   # Dashboard tổng hợp
│
├── conda.txt                          # Lệnh cài đặt thư viện bằng Conda
└── README.md                          # File hướng dẫn này
```

---

## Đặc điểm nổi bật

✅ **7 biểu đồ HTML interactive:**
- Mỗi biểu đồ được lưu file riêng
- Có thể mở bằng trình duyệt
- Hỗ trợ zoom, pan, hover

✅ **Phân tích toàn diện:**
- Phân tích funnel tổng thể
- So sánh hiệu quả từng chiến dịch (lời/lỗ)
- So sánh các nền tảng quảng cáo
- Xu hướng theo thời gian
- Traffic tự nhiên (organic & direct)

✅ **Tóm tắt tự động:**
- Tự động xác định chiến dịch lời/lỗ
- Tự động xác định nền tảng hiệu quả nhất
- Tự động phát hiện điểm nghẽn trong funnel

---

## Hướng dẫn cài đặt

### 1. Yêu cầu hệ thống
- **Python 3.12** (hoặc 3.8 trở lên)
- **Anaconda** hoặc Miniconda (khuyến nghị cho Windows)
- Jupyter Notebook hoặc JupyterLab

### 2. Cài đặt thư viện

**Sử dụng Conda (Khuyến nghị):**
```bash
cd marketing_funnel_dashboard

# Chạy lệnh trong file conda.txt
conda install pandas numpy matplotlib seaborn plotly jupyter notebook ipykernel openpyxl xlsxwriter -y
```

**Lưu ý:**
- Dự án này sử dụng **Conda** để quản lý thư viện
- Conda cung cấp pre-compiled binary, tránh lỗi compiler trên Windows
- Không cần Microsoft C++ Build Tools
- File `conda.txt` chứa lệnh cài đặt đầy đủ

### 3. Khởi động Jupyter Notebook

```bash
jupyter notebook
```

Sau đó mở file `notebooks/marketing_funnel_analysis.ipynb`

---

## Hướng dẫn sử dụng

### Chạy phân tích trong Notebook

1. Mở file `marketing_funnel_analysis.ipynb`
2. Chạy từng cell theo thứ tự (hoặc chọn **Cell → Run All**)
3. Các biểu đồ interactive sẽ hiển thị trực tiếp trong notebook
4. **7 file HTML** sẽ được tự động lưu trong thư mục `visualizations/`
5. **5 file CSV** sẽ được tự động lưu trong thư mục `data/`

### Xem kết quả

**📊 Biểu đồ HTML Interactive:**
- Mở các file `.html` trong thư mục `visualizations/` bằng trình duyệt web
- Các biểu đồ Plotly cho phép:
  - Zoom in/out
  - Pan (kéo thả)
  - Hover để xem chi tiết
  - Tải về dưới dạng PNG

**📁 Tableau Integration:**
- Import các file CSV từ thư mục `data/` (có prefix `tableau_`) vào Tableau
- Sử dụng các file này để tạo dashboard tùy chỉnh trong Tableau Desktop/Public
- Tất cả file đã encoding UTF-8-BOM để hiển thị đúng tiếng Việt

---

## Nội dung phân tích (10 phần chính)

### 1. Import thư viện cần thiết
- Import Pandas, Numpy, Matplotlib, Seaborn, Plotly
- Cấu hình hiển thị và style

### 2. Load và khám phá dữ liệu
- Load 2 file CSV với tên cột tiếng Việt
- Hiển thị kích thước dữ liệu (50×12 và 30×11)
- Phân bố nguồn truy cập và chiến dịch
- Xử lý NaN cho traffic tự nhiên (organic/direct)

### 3. Xử lý và làm sạch dữ liệu
- Kiểm tra dữ liệu thiếu
- Kiểm tra dữ liệu trùng lặp
- Thống kê mô tả (chỉ cột số, làm tròn 2 chữ số)

### 4. Phân tích Marketing Funnel
**4.1** Định nghĩa 5 giai đoạn funnel
**4.2** Trực quan hóa funnel chính + tỷ lệ chuyển đổi
**4.3** Phân tích funnel theo chiến dịch (5 chiến dịch riêng biệt)
**4.4** Phân tích theo nền tảng (Google Ads, Facebook Ads, Instagram Ads) + traffic tự nhiên riêng

### 5. Phân tích thời gian (Time Series)
- Xu hướng theo ngày (10 ngày)
- Biểu đồ 3 tầng: Hiển thị/Nhấp, Giỏ hàng/Thanh toán, Mua hàng/Doanh thu

### 6. Phân tích Hiệu suất chi tiêu và Lợi nhuận
- Tổng quan tài chính
- Xếp hạng chiến dịch theo hiệu suất chi tiêu
- Phân tích lời/lỗ từng chiến dịch
- Biểu đồ hiệu suất chi tiêu

### 7. Dashboard tổng hợp
- 6 biểu đồ trong 1 dashboard
- Funnel, ROAS, Platform, Revenue, Conversion, Cost vs Revenue

### 8. Insights và Khuyến nghị
- Tự động phân tích và đưa ra khuyến nghị
- Xác định chiến dịch tốt nhất/cần cải thiện
- Xác định giai đoạn có tỷ lệ rời bỏ cao nhất

### 9. Export dữ liệu cho Tableau
- 5 file CSV cho Tableau
- Tổng kết tất cả file đã tạo (7 HTML + 5 CSV)

### 10. Tóm tắt kết quả phân tích
- Hiệu suất funnel tổng thể
- Phân tích tài chính (lời/lỗ)
- Chi tiết từng chiến dịch (lời/lỗ)
- Nền tảng hiệu quả nhất
- Xu hướng theo thời gian
- Traffic tự nhiên
- Kết luận chung

---

## Metrics và KPIs

### Chỉ số cốt lõi:
- **Lượt hiển thị**: Số lượt hiển thị quảng cáo
- **Lượt nhấp**: Số lượt nhấp vào quảng cáo
- **Tỷ lệ nhấp chuột**: Lượt nhấp / Lượt hiển thị × 100%
- **Tỷ lệ thêm giỏ hàng**: Người thêm giỏ / Tổng người truy cập
- **Tỷ lệ thanh toán**: Người thanh toán / Người thêm giỏ
- **Tỷ lệ chuyển đổi**: Mua hàng / Lượt hiển thị × 100%
- **Tỷ lệ mua hàng**: Mua hàng / Lượt nhấp × 100%

### Chỉ số tài chính:
- **Chi phí**: Tổng chi phí quảng cáo
- **Doanh thu**: Tổng doanh thu
- **Hiệu suất chi tiêu**: Doanh thu / Chi phí
- **Lợi nhuận thuần**: (Doanh thu - Chi phí) / Chi phí × 100%
- **Chi phí mỗi lượt mua**: Tổng chi phí / Tổng mua hàng
- **Giá trị đơn hàng trung bình**: Tổng doanh thu / Tổng mua hàng

---

## Kết quả đạt được

Sau khi chạy notebook, chúng ta sẽ có:

### 📊 7 Biểu đồ HTML Interactive:
1. `marketing_funnel.html` - Biểu đồ funnel chính
2. `conversion_rates.html` - Tỷ lệ chuyển đổi giữa các giai đoạn
3. `campaign_funnels.html` - So sánh 5 chiến dịch
4. `platform_comparison.html` - So sánh 3 nền tảng
5. `daily_trends.html` - Xu hướng 10 ngày
6. `campaign_roas.html` - Hiệu suất chi tiêu theo chiến dịch
7. `comprehensive_dashboard.html` - Dashboard 6 trong 1

### 📁 5 File CSV cho Tableau:
1. `tableau_funnel_data.csv` - Dữ liệu funnel tổng thể
2. `tableau_campaign_performance.csv` - Hiệu quả các chiến dịch
3. `tableau_platform_performance.csv` - Hiệu quả các nền tảng
4. `tableau_daily_metrics.csv` - Chỉ số theo ngày
5. `tableau_merged_data.csv` - Dữ liệu đã gộp

### 🎯 Insights tự động:
- Chiến dịch nào lời/lỗ bao nhiêu
- Nền tảng nào hiệu quả nhất
- Giai đoạn nào có tỷ lệ rời bỏ cao nhất
- Ngày nào có doanh thu cao nhất
- Khuyến nghị cụ thể để tối ưu

### 💡 Kỹ năng đạt được:
- Xử lý dữ liệu tiếng Việt
- Làm sạch và chuẩn hóa dữ liệu
- Merge nhiều nguồn dữ liệu
- Tạo biểu đồ interactive với Plotly
- Phân tích funnel marketing
- Tính toán ROI/ROAS
- Export dữ liệu cho Tableau

---

## Troubleshooting

### Lỗi thường gặp:

**1. Lỗi ModuleNotFoundError:**
```bash
# Kiểm tra đã cài đặt đủ thư viện chưa
conda list | grep pandas
conda list | grep plotly

# Cài đặt lại bằng lệnh trong conda.txt
conda install pandas numpy matplotlib seaborn plotly jupyter notebook ipykernel openpyxl xlsxwriter -y
```

**2. File CSV không hiển thị đúng tiếng Việt trong Excel:**
- Mở bằng Excel: Chọn **Data → From Text/CSV** → Chọn encoding **UTF-8**
- Hoặc mở trực tiếp bằng Google Sheets (tự động nhận UTF-8)

**3. Plotly charts không hiển thị trong Jupyter:**
```bash
# Cài đặt thêm bằng Conda
conda install plotly nbformat -y

# Restart Jupyter kernel
```

**4. Lỗi "DtypeWarning" hoặc "FutureWarning":**
- Đây là cảnh báo, không ảnh hưởng kết quả
- Đã được tắt bằng `warnings.filterwarnings('ignore')` trong notebook

**5. Không tìm thấy file CSV:**
```python
# Kiểm tra đường dẫn
import os
print(os.getcwd())  # Xem thư mục hiện tại

# Đảm bảo chạy notebook từ thư mục notebooks/
# File CSV phải ở ../data/
```

---

## Mở rộng dự án

Các hướng phát triển tiếp theo:

### 1. Machine Learning:
- Dự đoán conversion probability
- Customer lifetime value prediction
- Phân loại khách hàng theo hành vi

### 2. Advanced Analytics:
- RFM Analysis (Recency, Frequency, Monetary)
- Cohort analysis theo thời gian
- Attribution modeling (First/Last/Multi-touch)
- Customer journey mapping

### 3. Thêm nguồn dữ liệu:
- Email marketing data
- Social media engagement
- Customer feedback/reviews
- CRM data

### 4. Real-time Dashboard:
- Xây dựng web app với Streamlit/Dash
- Tự động cập nhật dữ liệu
- Cảnh báo anomaly detection
- Mobile-responsive dashboard

---

## Tài liệu tham khảo

### Python Libraries:
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Plotly Python](https://plotly.com/python/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html)

### Marketing Analytics:
- [Google Analytics Funnel Analysis](https://support.google.com/analytics/)
- [Marketing Funnel Guide](https://www.hubspot.com/marketing-statistics)
- [ROAS và ROI Calculation](https://www.wordstream.com/blog/ws/2016/03/31/roas)

### Tableau:
- [Tableau Public](https://public.tableau.com/)
- [Tableau Learning Resources](https://www.tableau.com/learn/training)

---

## Liên hệ và Hỗ trợ

Nếu có thắc mắc về dự án, vui lòng liên hệ:
- **Email**: thanh04xx@gmail.com
- **GitHub**: [github.com/Klaus04x](https://github.com/Klaus04x)

---

## License

Dự án này được tạo cho mục đích học tập. Dữ liệu được tạo ngẫu nhiên chỉ để minh họa, không phải dữ liệu thực tế.

---

**🎉 Chúc bạn phân tích dữ liệu thành công! 🎉**
