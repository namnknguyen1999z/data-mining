# Dữ liệu đầu vào

Gói starter bao gồm `data/raw/hour.csv` **dữ liệu mô phỏng, được tạo bằng scripts/generate_data.py** (seed=2026, 17.544 quan sát theo giờ trong 2011-2012). Dữ liệu được thiết kế để chạy thực hành ngoại tuyến và có trường tương tự UCI Bike Sharing; không phải dữ liệu khảo sát thực tế.

Muốn thay bằng dữ liệu thật: truy cập https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset, tải file ZIP và chép `hour.csv` vào `data/raw/hour.csv`; giữ nguyên tên, không chạy generate_data.py --force sau đó. Phải ghi nguồn:
Fanaee-T, H. (2013). Bike Sharing [Dataset]. UCI Machine Learning Repository. DOI: 10.24432/C5W894. License: CC BY 4.0.

File `lake/scale_demo` là dữ liệu bản sao, chỉ để test khả năng xử lý chứ không phải 175.440 quan sát độc lập.

## Lựa chọn của học viên (dùng nhất quán cho Lab 1–4)

| Mục | Giá trị |
| --- | --- |
| Nguồn | Phương án A — dữ liệu synthetic có sẵn trong Starter |
| Tạo bởi | `scripts/generate_data.py`, seed = 2026 (không chạy lại `--force`) |
| Đường dẫn | `data/raw/hour.csv` |
| Số dòng / cột | 17.544 dòng × 17 cột (2011-01-01 đến 2012-12-31, theo giờ) |
| Ngày nhận / kiểm tra | 2026-12-11 |
| Thay đổi đã thực hiện | Không có; dùng nguyên tệp trong Starter |
| Giấy phép | Dữ liệu sinh từ mã của Starter; schema tham chiếu UCI Bike Sharing (CC BY 4.0) |
| Kiểm tra | `cnt = casual + registered` đúng ở toàn bộ 17.544 dòng |
