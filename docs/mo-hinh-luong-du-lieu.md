# Mô hình luồng phân tích, làm sạch dữ liệu và xuất kết quả

Tài liệu này hệ thống hóa toàn bộ luồng xử lý dữ liệu thực nghiệm trong đề tài: **"Đánh giá hiệu năng giao thức AODV trong MANET bằng NS-2"**, được tổ chức gọn thành **13 script Python** trong thư mục `analysis/` (6 script luồng xử lý chính và 7 script kiểm định / điều tra dị biệt trong `analysis/diagnostics/`).

> 💡 **Xem giao diện tương tác:** Tệp [docs/mo-hinh-luong-du-lieu.html](mo-hinh-luong-du-lieu.html) có thể mở trực tiếp bằng trình duyệt để tra cứu tương tác từng bước và thuật toán lọc của từng script.

---

## 1. Sơ đồ luồng tổng thể (5 giai đoạn)

```mermaid
flowchart LR
    subgraph S1["① Đầu vào thô (TV2 & TV4)"]
        direction TB
        TR["12 tệp Trace NS-2 (.tr)<br/>trace/raw/trace_sc*_run*.tr<br/>SC01–SC04 × 3 seed (0–15 m/s)"]
    end

    subgraph S2["② Làm sạch & Kiểm định (TV5)"]
        direction TB
        F1["Lọc tầng & Tách luồng<br/>• Data: AGT + cbr<br/>• Control: RTR + AODV"]
        F2["Khử trùng khóa kép (flow_id, seq)<br/>diagnostics/kiem_tra_goi_tin.py<br/>diagnostics/kiem_tra_trung_goi_12file.py"]
        F1 --> F2
    end

    subgraph S3["③ Trích xuất 4 chỉ số (TV5)"]
        direction TB
        PDR["PDR & PLR (v2)<br/>phan_tich_PDR_v2.py<br/>→ ket_qua_PDR_v2.csv"]
        DLY["Average Delay (v2)<br/>phan_tich_Delay_v2.py<br/>→ ket_qua_Delay_v2.csv"]
        TPUT["Throughput<br/>phan_tich_Throughput.py<br/>→ ket_qua_Throughput.csv"]
        NRO["Routing Overhead<br/>phan_tich_Routing_Overhead.py<br/>→ ket_qua_Routing_Overhead.csv"]
    end

    subgraph S4["④ Tổng hợp & Chuẩn hóa (TV5)"]
        direction TB
        XLS["Hợp nhất Excel<br/>tao_bang_tong_hop.py<br/>→ Tong_hop_12_lan_chay.xlsx"]
        CSV["Chuẩn hóa TB 4 Kịch bản<br/>→ results/metrics.csv"]
        XLS --> CSV
    end

    subgraph S5["⑤ Trực quan hóa & Báo cáo (TV6)"]
        direction TB
        PLT["5 Biểu đồ 300 DPI<br/>plot_charts.py<br/>→ results/figures/*.png"]
        DOC["Báo cáo & Slide<br/>report/report.docx (5 chương)<br/>slides/MANET_AODV_NS2_Presentation.pptx"]
        PLT --> DOC
    end

    TR --> F1
    F2 --> PDR
    F2 --> DLY
    F2 --> TPUT
    F2 --> NRO
    PDR --> XLS
    DLY --> XLS
    TPUT --> XLS
    NRO --> XLS
    CSV --> PLT
```

---

## 2. Sơ đồ nhánh điều tra điểm dị biệt `SC01_run01` (Trễ 124 ms)

Khi phân tích kết quả lượt chạy `SC01_run01` (kịch bản đứng yên $0\text{ m/s}$), độ trễ đầu cuối ghi nhận mức dị biệt $124\text{ ms}$ (so với $\sim 41,7\text{ ms}$ ở 2 lượt còn lại). Thành viên 5 đã thiết lập chuỗi script điều tra trong `analysis/diagnostics/`:

```mermaid
flowchart TD
    D1["<b>1. Phát hiện dị biệt</b><br/>• diagnostics/kiem_tra_Delay.py<br/>• diagnostics/kiem_tra_delay_lon.py<br/>→ Khoanh vùng 10 flow có trễ lớn trong mốc 8–21 s"] --> D2["<b>2. Bóc tách mốc REPLY</b><br/>• diagnostics/kiem_tra_thoi_diem_REPLY.py<br/>→ Thống kê AODV theo từng giây & liệt kê mốc nhận RREP (8–21 s)"]
    D2 --> D3["<b>3. Đối chiếu CBR ↔ AODV</b><br/>• diagnostics/doi_chieu_AODV_Delay.py<br/>→ Khớp trực tiếp 10 luồng CBR trễ cao với bản tin AODV (8–21 s)"]
    D3 --> D4["<b>4. Kiểm chứng chéo</b><br/>• diagnostics/kiem_tra_SC01_run02_run03.py<br/>→ Khẳng định run02 & run03 không bị nghẽn (~41,7 ms)<br/>→ Kết luận 124 ms là dị biệt cục bộ ở run01"]
```

---

## 3. Bảng phân loại 13 Script trong `analysis/`

### 3.1. Luồng xử lý chính (`analysis/` — 6 script)

| STT | Nhóm chức năng | Tệp Script Python | Đầu vào | Quy tắc xử lý cốt lõi / Đầu ra | Phụ trách |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 1 | **Tính chỉ số** | `phan_tich_PDR_v2.py` | 12 tệp `.tr` | Lọc `AGT + cbr`, `strip("[]")`, phép giao `sent & received` → `results/ket_qua_PDR_v2.csv` | TV5 |
| 2 | **Tính chỉ số** | `phan_tich_Delay_v2.py` | 12 tệp `.tr` | Ghép cặp `s-r`, gọi `del sent_time` chống tính trùng → `results/ket_qua_Delay_v2.csv` | TV5 |
| 3 | **Tính chỉ số** | `phan_tich_Throughput.py` | 12 tệp `.tr` | Tính `duration = last_receive - first_send`, cỡ 512 B → `results/ket_qua_Throughput.csv` | TV5 |
| 4 | **Tính chỉ số** | `phan_tich_Routing_Overhead.py` | 12 tệp `.tr` | Bóc tách 4 loại bản tin AODV ở `RTR` (`event='s'`) → `results/ket_qua_Routing_Overhead.csv` | TV5 |
| 5 | **Tổng hợp bảng** | `tao_bang_tong_hop.py` | 4 CSV kết quả | Hợp nhất dữ liệu xuất `results/Tong_hop_12_lan_chay.xlsx` (Sheet 1: 12 lượt, Sheet 2: TB kịch bản) | TV5 |
| 6 | **Trực quan hóa** | `plot_charts.py` | `results/metrics.csv` | Xuất 5 biểu đồ 300 DPI vào `results/figures/` | TV6 |

### 3.2. Kiểm định dữ liệu & Điều tra dị biệt (`analysis/diagnostics/` — 7 script)

| STT | Nhóm chức năng | Tệp Script Python | Đầu vào | Mục đích kiểm chứng | Phụ trách |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 7 | **Kiểm định toàn vẹn** | `diagnostics/kiem_tra_goi_tin.py` | 12 tệp `.tr` | Đếm gói gửi/nhận trùng và kiểm tra gói nhận mồ côi | TV5 |
| 8 | **Kiểm định toàn vẹn** | `diagnostics/kiem_tra_trung_goi_12file.py` | 12 tệp `.tr` | Khẳng định 0 gói trùng khóa kép `(flow_id, seq)` trên toàn bộ 12 tệp | TV5 |
| 9 | **Điều tra SC01_run01** | `diagnostics/kiem_tra_Delay.py` | `trace_sc01_run01.tr` | Liệt kê top 10 gói CBR có độ trễ lớn nhất kèm thời điểm gửi/nhận | TV5 |
| 10 | **Điều tra SC01_run01** | `diagnostics/kiem_tra_delay_lon.py` | `trace_sc01_run01.tr` | Trích xuất top 5 gói trễ cao kèm node gửi và node nhận | TV5 |
| 11 | **Điều tra SC01_run01** | `diagnostics/kiem_tra_thoi_diem_REPLY.py` | `trace_sc01_run01.tr` | Thống kê AODV theo từng giây (8–21 s) và liệt kê toàn bộ sự kiện REPLY | TV5 |
| 12 | **Điều tra SC01_run01** | `diagnostics/doi_chieu_AODV_Delay.py` | `trace_sc01_run01.tr` | Đối chiếu trực tiếp 10 luồng CBR trễ cao với bản tin AODV trong khung 8–21 s | TV5 |
| 13 | **Kiểm chứng chéo** | `diagnostics/kiem_tra_SC01_run02_run03.py` | `sc01_run02.tr`, `run03.tr` | Đối chiếu top 10 gói trễ lớn nhất trên 2 lượt chạy đối chứng | TV5 |
