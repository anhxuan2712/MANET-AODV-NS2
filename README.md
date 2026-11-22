# Nghiên cứu và Đánh giá Hiệu năng Giao thức Định tuyến AODV trong Mạng MANET sử dụng NS-2

> **Tên tiếng Anh:** Performance Evaluation of AODV Routing Protocol in MANET Using NS-2  
> **Nhóm thực hiện:** 06 thành viên  
> **Công cụ chính:** NS-2.35, NAM 1.14, Bash/AWK, Python 3 (Pandas, Matplotlib, OpenPyXL)  
> **Kho lưu trữ:** https://github.com/anhxuan2712/MANET-AODV-NS2  
> **Trạng thái:** Hoàn thành mô phỏng (12 lượt), phân tích, biểu đồ, báo cáo 5 chương & slide bảo vệ

---

## 1. Mục tiêu và Phạm vi nghiên cứu

Xây dựng mô hình mạng tùy biến di động **MANET (Mobile Ad hoc Network)** trên trình mô phỏng **NS-2.35**, sử dụng giao thức định tuyến phản ứng **AODV (RFC 3561)** và đánh giá định lượng ảnh hưởng của **tốc độ di chuyển tối đa của các nút mạng** đến hiệu năng truyền dữ liệu.

### Câu hỏi nghiên cứu
1. Giao thức AODV hoạt động và duy trì tuyến như thế nào trong mạng MANET?
2. Khi tốc độ di chuyển tối đa tăng (0 → 5 → 10 → 15 m/s), **PDR** và **Packet Loss Ratio (PLR)** thay đổi ra sao?
3. Tốc độ di chuyển ảnh hưởng thế nào đến **Average End-to-End Delay** và **Throughput**?
4. **Routing Overhead** (RREQ, RREP, RERR, HELLO) biến động thế nào khi topology thay đổi liên tục?

### Phạm vi nghiên cứu
- Chỉ đánh giá **một giao thức định tuyến: AODV**; giữ cố định toàn bộ tham số mạng, chỉ thay đổi **một biến độc lập duy nhất: tốc độ di chuyển tối đa**.
- Mô hình di chuyển: **Random Waypoint** (`[1, max]` m/s cho kịch bản động); cùng một `seed`, cả 4 kịch bản dùng chung vị trí khởi đầu và chuỗi điểm đến.
- Lưu lượng ứng dụng: **10 luồng UDP/CBR** (không dùng TCP nhằm tách biệt hoàn toàn cơ chế kiểm soát tắc nghẽn của tầng giao vận khỏi hiệu năng định tuyến AODV).
- Kết quả phản ánh hiệu năng trong bộ tham số mô phỏng đã thiết lập, không suy diễn thành hiệu năng mạng thực tế ngoài mô hình.

---

## 2. Bộ tham số mô phỏng chính thức & Ma trận thực nghiệm

| Tham số | Giá trị chính thức |
| :--- | :--- |
| Trình mô phỏng | NS-2.35 (trên Ubuntu Linux) & NAM 1.14 |
| Giao thức định tuyến | AODV |
| Số nút mạng (Nodes) | 20 nút (đảm bảo liên thông 20/20 nút ở tầm phủ 250 m) |
| Khu vực mô phỏng | 500 m × 500 m |
| Tầng vật lý & Truyền sóng | WirelessPhy / TwoRayGround / OmniAntenna |
| Tầng MAC | IEEE 802.11 |
| Hàng đợi giao diện (IFQ) | `Queue/DropTail/PriQueue` (50 gói) |
| Lưu lượng ứng dụng | 10 luồng UDP/CBR, kích thước gói 512 bytes, `interval = 0.25 s` (4 gói/s/luồng), phát từ 5.0 s → 95.0 s |
| Thời gian mô phỏng | 100.0 giây |
| Mô hình di chuyển | Random Waypoint, `pause time = 5.0 s`, tốc độ tối thiểu `1 m/s` (tránh nút đứng yên ở kịch bản động) |
| Chế độ ghi Trace | `agentTrace ON`, `routerTrace ON`, `macTrace OFF`, `movementTrace OFF` |

### Ma trận thực nghiệm (4 kịch bản × 3 seeds = 12 lượt chạy)

| Mã kịch bản | Tốc độ tối đa | Số lượt chạy (Seeds) | Vai trò |
| :---: | :---: | :---: | :--- |
| **SC01** | 0 m/s (Tĩnh) | 3 (`run01`, `run02`, `run03`) | Mốc đối chiếu (topology cố định) |
| **SC02** | 5 m/s | 3 (`run01`, `run02`, `run03`) | Di chuyển chậm (đi bộ) |
| **SC03** | 10 m/s | 3 (`run01`, `run02`, `run03`) | Di chuyển trung bình (xe đạp / chạy) |
| **SC04** | 15 m/s | 3 (`run01`, `run02`, `run03`) | Di chuyển nhanh (xe cơ giới đô thị) |

---

## 3. Các chỉ số đánh giá & Quy tắc làm sạch dữ liệu

Bộ 5 chỉ số định lượng được thiết kế dựa trên khuyến nghị của **RFC 2501** và các chuẩn thực nghiệm MANET:

| Chỉ số | Công thức / Định nghĩa | Đơn vị |
| :--- | :--- | :---: |
| **PDR** (Packet Delivery Ratio) | $\dfrac{\text{Số gói CBR nhận tại đích (r, AGT)}}{\text{Số gói CBR phát tại nguồn (s, AGT)}} \times 100\%$ | % |
| **PLR** (Packet Loss Ratio) | $\dfrac{\text{Gói gửi} - \text{Gói nhận}}{\text{Gói gửi}} \times 100\% = 100\% - \text{PDR}$ | % |
| **Average End-to-End Delay** | Trung bình $(t_{\text{nhận}} - t_{\text{gửi}})$ của các gói CBR nhận thành công | ms |
| **Throughput** | $\dfrac{\text{Số gói CBR nhận} \times 512 \times 8}{(t_{\text{nhận cuối}} - t_{\text{gửi đầu}}) \times 1000}$ | kbps |
| **Routing Overhead (NRL)** | $\dfrac{\text{Tổng gói điều khiển AODV (RREQ + RREP + RERR + HELLO)}}{\text{Số gói dữ liệu CBR nhận thành công}}$ | gói/gói |

### Quy tắc làm sạch & xử lý trace
1. **Tách 2 mặt phẳng:** Dữ liệu ứng dụng chỉ lọc tầng `AGT` + gói `cbr` (triệt tiêu trùng lặp chuyển tiếp đa chặng ở `RTR`/`MAC`); điều khiển định tuyến chỉ lọc tầng `RTR` + gói `AODV` + sự kiện gửi `s`.
2. **Định danh khóa kép & chuẩn hóa chuỗi:** Sử dụng khóa `packet_id = (flow_id, sequence.strip("[]"))` để phân biệt 10 luồng CBR song song và loại bỏ ngoặc vuông.
3. **Chống tính trùng lặp:** Sử dụng tập hợp `sent & received` khi tính PDR và gọi `del sent_time[packet_id]` ngay sau khi ghép cặp $s \to r$ khi tính Delay; đã kiểm chứng **0 gói gửi trùng, 0 gói nhận trùng, 0 gói mồ côi** trên toàn bộ 12 tệp trace.

---

## 4. Phân công nhân sự & Sản phẩm bàn giao

| Mã | Họ và tên | Vai trò chính | Sản phẩm bàn giao đã nghiệm thu |
| :---: | :--- | :--- | :--- |
| **TV1** | **Nguyễn Anh Xuân** | Nhóm trưởng, điều phối, nội dung nền tảng & kiểm định chất lượng | Project Charter, đề cương, biên bản nghiệm thu (`docs/meeting-notes.md`), rà soát tổng thể báo cáo & slide |
| **TV2** | **Nguyễn Thành Đạt** | Môi trường NS-2.35/NAM & chạy thực nghiệm 12 lượt | Hướng dẫn cài đặt (`docs/setup-ns2-ubuntu.md`), 12 trace gốc (Google Drive), 12 log chạy (`trace/logs/`), 4 ảnh Terminal & NAM (`screenshots/`) |
| **TV3** | **Nguyễn Phúc Vượng** | Xây dựng mã mô phỏng Tcl | Script chuẩn hóa `tcl/manet_aodv_base.tcl`, `tcl/run_simulation.sh`, `tcl/README.md` |
| **TV4** | **Nguyễn Minh Trí** | Thiết kế kịch bản di chuyển & lưu lượng | Script `scenarios/gen_scenarios.sh`, 16 file mobility/traffic (`SC01`–`SC04`), `scenarios/README.md` |
| **TV5** | **Kiều Đức Dương** | Phân tích trace, làm sạch dữ liệu & điều tra dị biệt | 12 script Python (`analysis/`, `analysis/diagnostics/`), 4 CSV chi tiết, `results/tong_hop_12_lan_chay.xlsx`, `results/metrics.csv`, báo cáo chuyên đề TV5 & đối chiếu cấu hình |
| **TV6** | **Lê Tuấn Anh** | Trực quan hóa dữ liệu, biên tập báo cáo & slide | `analysis/plot_charts.py`, 5 biểu đồ 300 DPI (`results/figures/`), `report/report.docx` (5 chương), `slides/MANET_AODV_NS2_Presentation.pptx` |

---

## 5. Toàn bộ quá trình thực hiện dự án

| Giai đoạn | Thời gian | Nội dung đã thực hiện & Kết quả đạt được | Tài liệu / Mã nguồn tương ứng |
| :--- | :---: | :--- | :--- |
| **GĐ 1: Khởi động & Chốt thiết kế** | 14/11/2026 | Thống nhất đề tài, 4 câu hỏi nghiên cứu, bộ tham số cố định, ma trận SC01–SC04, phân công 6 thành viên và quy tắc Git (không commit file `.tr`/`.nam` lớn). | `docs/project-charter.md`, `docs/outline-report.md`, `.gitignore` |
| **GĐ 2: Thiết lập môi trường NS-2 & NAM** | 14–16/11/2026 | Cài đặt NS-2.35 trên Ubuntu VMware; khắc phục lỗi biên dịch bằng GCC-4.8/G++-4.8, vá lỗi `this->erase` trong `linkstate/ls.h`; cài gói `nam_1.14_amd64.deb` xử lý triệt để lỗi Segmentation Fault của NAM 1.15. | `docs/setup-ns2-ubuntu.md` |
| **GĐ 3: Xây dựng kịch bản & Chuẩn hóa Tcl** | 16/11/2026 | TV4 sinh 12 file Random Waypoint (3 seed, cùng vị trí đầu & waypoint giữa 4 tốc độ, liên thông 20/20 nút) và 10 luồng UDP/CBR chuẩn hóa. Chuẩn hóa `tcl/manet_aodv_base.tcl` nhận cờ động (`-sc/-speed/-seed/-mob/-traffic`), tắt `macTrace`/`movementTrace` giảm dung lượng trace xuống ~1,5–2,5 MB/file. | `scenarios/gen_scenarios.sh`, `scenarios/SC01..SC04/`, `tcl/manet_aodv_base.tcl`, `tcl/run_simulation.sh` |
| **GĐ 4: Chạy thực nghiệm 12 lượt mô phỏng** | 17/11/2026 | Chạy trọn vẹn `./run_simulation.sh 1 2 3` (4 kịch bản × 3 seeds = 12 lượt), tất cả hoàn tất 100.0 s không lỗi. Lưu 12 trace gốc lên Google Drive, commit đủ 12 log terminal và 4 ảnh minh chứng Terminal/NAM. | `trace/logs/log_sc01..sc04_run01..03.txt`, `screenshots/terminal/`, `screenshots/nam/` |
| **GĐ 5: Làm sạch, Phân tích Trace & Giám định dị biệt** | 17–20/11/2026 | TV5 kiểm định toàn vẹn 0 trùng lặp khóa kép trên 12 file; viết 4 script trích xuất chỉ số và script hợp nhất Excel 3 sheet + `metrics.csv`; lập báo cáo thẩm định cấu hình độc lập. Điều tra chuyên sâu phát hiện nguyên nhân dị biệt trễ `124,04 ms` tại `SC01_run01` (10 luồng CBR bị giữ trong hàng đợi khung 8–21 s chờ bản tin AODV `REPLY`, trong khi `run02`/`run03` chỉ ~41,7 ms). | `analysis/phan_tich_*.py`, `analysis/diagnostics/*.py`, `analysis/tao_bang_tong_hop.py`, `results/`, `docs/bang-doi-chieu-cau-hinh-tv5.docx`, `report/Bao_cao_phan_tich_trace_TV5.docx` |
| **GĐ 6: Trực quan hóa, Báo cáo & Slide bảo vệ** | 20–21/11/2026 | TV6 vẽ 5 biểu đồ đường 300 DPI chuẩn khoa học từ `results/metrics.csv`; hoàn thiện báo cáo học thuật 5 chương (11 bảng, 9 hình, mục lục tự động); xây dựng sơ đồ luồng xử lý dữ liệu tương tác (Markdown + HTML) và bộ slide thuyết trình 22 trang chuẩn 16:9. | `analysis/plot_charts.py`, `results/figures/*.png`, `report/report.docx`, `docs/mo-hinh-luong-du-lieu.{md,html}`, `slides/MANET_AODV_NS2_Presentation.pptx` |
| **GĐ 7: Rà soát, Tái cấu trúc & Chuẩn hóa cuối cùng** | 22/11/2026 | Rà soát toàn bộ repo: tách `analysis/` (6 script luồng chính) và `analysis/diagnostics/` (7 script kiểm định/điều tra); loại bỏ bản v1 cũ, khung rỗng và file rác; chuyển toàn bộ đường dẫn cứng `D:\trace` sang đường dẫn tương đối đa nền tảng; chuẩn hóa đặt tên `snake_case` đồng bộ 100% từ code, CSV, Excel, docs đến báo cáo Word và Slide. | Toàn bộ repository (đồng bộ trên nhánh `main`) |

---

## 6. Tóm tắt kết quả thực nghiệm chính

Bảng trung bình 3 lần chạy (`run01`, `run02`, `run03`) trích từ [`results/metrics.csv`](results/metrics.csv):

| Kịch bản | Tốc độ (m/s) | PDR (%) | PLR (%) | Avg Delay (ms) | Throughput (kbps) | Routing Overhead (gói/gói) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SC01** | 0 | 99,9905 | 0,0095 | 69,1117* | 160,0442 | 0,0593 |
| **SC02** | 5 | 99,7531 | 0,2469 | 42,9276 | 159,6485 | 0,1053 |
| **SC03** | 10 | 99,4682 | 0,5318 | 54,6609 | 159,1614 | 0,1674 |
| **SC04** | 15 | 99,2687 | 0,7313 | 62,3239 | 158,8556 | 0,2086 |

*\*Ghi chú SC01 Delay:* Giá trị trung bình `69,11 ms` bị kéo lên bởi điểm dị biệt cục bộ tại `SC01_run01` (`124,04 ms` do chờ khởi tạo tuyến RREP trong khung 8–21 s); hai lượt đối chứng `run02` (`40,44 ms`) và `run03` (`42,86 ms`) có độ trễ thấp ổn định (~41,65 ms).

### Kết luận rút ra
1. **Routing Overhead là chỉ số nhạy nhất với tính di động:** tăng khoảng **3,5 lần** từ `0,0593` (0 m/s) lên `0,2086` (15 m/s) do liên kết đứt thường xuyên phát sinh `RERR` và tái phát quảng bá `RREQ`. (`HELLO = 0` vì AODV trong NS-2 dùng cơ chế link-layer feedback).
2. **Độ tin cậy suy giảm có quy luật:** PDR giảm nhẹ từ `99,99%` xuống `99,27%`, nhưng nhìn từ phía tổn thất, **PLR tăng khoảng 77 lần** (từ `0,0095%` lên `0,7313%`).
3. **Delay (nhóm di động) và Throughput:** Trong dải di động 5 → 15 m/s, Delay tăng đều (`42,93` → `54,66` → `62,32 ms`); Throughput giảm nhẹ (`160,04` → `158,86 kbps`) cùng xu hướng với PDR do tải đầu vào CBR là hằng số.

---

## 7. Cấu trúc thư mục dự án

```text
MANET-AODV-NS2/
├── README.md                              # Tài liệu tổng quan, quá trình thực hiện & hướng dẫn vận hành
├── .gitignore                             # Loại trừ file trace lớn (*.tr, *.nam), cache, file tạm Office
├── .gitattributes                         # Chuẩn hóa ký tự xuống dòng (LF/CRLF)
│
├── docs/                                  # Tài liệu quản lý, cài đặt và sơ đồ luồng dữ liệu
│   ├── project-charter.md                 # Điều lệ dự án, phạm vi và phân công 6 thành viên
│   ├── setup-ns2-ubuntu.md                # Hướng dẫn cài đặt NS-2.35, GCC-4.8 và NAM 1.14 trên Ubuntu
│   ├── outline-report.md                  # Đề cương chi tiết báo cáo 5 chương
│   ├── meeting-notes.md                   # Biên bản họp và nghiệm thu từng đợt
│   ├── references.md                      # Danh mục tài liệu tham khảo (RFC 3561, NS-2 Manual, IEEE 802.11)
│   ├── bang-doi-chieu-cau-hinh-tv5.docx   # Báo cáo đối chiếu cấu hình mô phỏng (TV5)
│   ├── mo-hinh-luong-du-lieu.md           # Sơ đồ Mermaid 5 giai đoạn xử lý & 13 script phân tích
│   └── mo-hinh-luong-du-lieu.html         # Giao diện tương tác sơ đồ luồng dữ liệu
│
├── tcl/                                   # Mã nguồn mô phỏng NS-2
│   ├── manet_aodv_base.tcl                # Script Tcl cốt lõi (20 node, 500×500m, AODV, IEEE 802.11)
│   ├── run_simulation.sh                  # Chạy tự động 4 kịch bản × 3 seed (12 lượt)
│   └── README.md                          # Hướng dẫn chạy Tcl và tham số dòng lệnh
│
├── scenarios/                             # Kịch bản di chuyển Random Waypoint & lưu lượng UDP/CBR
│   ├── gen_scenarios.sh                   # Script tự động sinh mobility (3 seed) và traffic (10 luồng CBR)
│   ├── README.md                          # Mô tả kịch bản SC01–SC04
│   ├── SC01_speed_0/                      # Tĩnh (0 m/s): mobility_sc01_run01..03.txt, traffic_cbr.txt
│   ├── SC02_speed_5/                      # Chậm (1–5 m/s): mobility_sc02_run01..03.txt, traffic_cbr.txt
│   ├── SC03_speed_10/                     # Trung bình (1–10 m/s): mobility_sc03_run01..03.txt, traffic_cbr.txt
│   └── SC04_speed_15/                     # Nhanh (1–15 m/s): mobility_sc04_run01..03.txt, traffic_cbr.txt
│
├── trace/                                 # Dữ liệu vết mô phỏng và nhật ký chạy
│   ├── raw/                               # Chứa *.tr, *.nam sinh ra khi chạy (gitignored, bản gốc trên Drive)
│   └── logs/                              # 12 tệp log terminal (log_sc01_run01.txt .. log_sc04_run03.txt)
│
├── analysis/                              # Bộ công cụ Python bóc tách dữ liệu, tổng hợp và vẽ biểu đồ
│   ├── requirements.txt                   # Thư viện Python (pandas, matplotlib, seaborn, numpy, openpyxl)
│   ├── phan_tich_pdr.py                   # [1] Tính PDR & PLR (12 lượt) → results/ket_qua_pdr.csv
│   ├── phan_tich_delay.py                 # [2] Tính Average End-to-End Delay → results/ket_qua_delay.csv
│   ├── phan_tich_throughput.py            # [3] Tính Throughput → results/ket_qua_throughput.csv
│   ├── phan_tich_routing_overhead.py      # [4] Bóc tách AODV (RREQ/RREP/RERR/HELLO) → results/ket_qua_routing_overhead.csv
│   ├── tao_bang_tong_hop.py               # [5] Ghép 4 CSV → results/tong_hop_12_lan_chay.xlsx
│   ├── plot_charts.py                     # [6] Vẽ 5 biểu đồ 300 DPI từ results/metrics.csv
│   └── diagnostics/                       # Nhóm 7 script kiểm định toàn vẹn & điều tra dị biệt SC01_run01
│       ├── kiem_tra_goi_tin.py            # Kiểm tra gói trùng & gói nhận mồ côi (12 file)
│       ├── kiem_tra_trung_goi_12file.py   # Xác minh 0 gói trùng khóa kép (12 file)
│       ├── kiem_tra_delay.py              # Top 10 gói delay lớn nhất (SC01_run01)
│       ├── kiem_tra_delay_lon.py          # Chi tiết top 5 gói trễ cao kèm node gửi/nhận
│       ├── kiem_tra_thoi_diem_reply.py    # Thống kê AODV theo từng giây & sự kiện REPLY (8–21 s)
│       ├── doi_chieu_aodv_delay.py        # Đối chiếu 10 luồng CBR trễ cao với AODV (8–21 s)
│       └── kiem_tra_sc01_run02_run03.py   # Kiểm chứng chéo trên SC01_run02 & SC01_run03
│
├── results/                               # Bảng số liệu định lượng và biểu đồ chất lượng cao
│   ├── metrics.csv                        # Bảng trung bình 4 kịch bản (đầu vào trực tiếp của plot_charts.py)
│   ├── tong_hop_12_lan_chay.xlsx          # Bảng tính tổng hợp 12 lượt chạy, trung bình kịch bản & biểu đồ
│   ├── ket_qua_pdr.csv                    # Chi tiết PDR & Packet Loss (12 lượt)
│   ├── ket_qua_delay.csv                  # Chi tiết Average Delay (12 lượt)
│   ├── ket_qua_throughput.csv             # Chi tiết Throughput (12 lượt)
│   ├── ket_qua_routing_overhead.csv       # Chi tiết phân rã gói AODV (12 lượt)
│   └── figures/                           # 5 biểu đồ khoa học 300 DPI (fig_pdr, fig_delay, fig_throughput, ...)
│
├── screenshots/                           # Ảnh minh chứng thực nghiệm
│   ├── terminal/                          # Ảnh chạy mô phỏng thực tế trên Ubuntu Terminal
│   └── nam/                               # 3 ảnh trực quan hóa mạng trên NAM (SC01 tĩnh, SC04 di động)
│
├── report/                                # Báo cáo học thuật
│   ├── report.docx                        # Báo cáo tổng thể 5 chương (đầy đủ bảng, biểu đồ, mục lục)
│   └── Bao_cao_phan_tich_trace_TV5.docx   # Báo cáo chuyên đề phân tích trace (TV5)
│
└── slides/                                # Tài liệu thuyết trình bảo vệ
    └── MANET_AODV_NS2_Presentation.pptx   # Bộ slide trình chiếu 22 trang (16:9)
```

---

## 8. Hướng dẫn tái lập nhanh (Quick Start)

### Bước 1: Sinh kịch bản & Chạy mô phỏng NS-2 (trên Ubuntu đã cài NS-2.35)
```bash
# (Tùy chọn) Sinh lại kịch bản nếu thư mục scenarios/ trống
cd scenarios && chmod +x gen_scenarios.sh && ./gen_scenarios.sh

# Chạy toàn bộ 4 kịch bản × 3 seeds = 12 lượt mô phỏng
cd ../tcl && chmod +x run_simulation.sh && ./run_simulation.sh 1 2 3
```
*(Kết quả `.tr`/`.nam` được lưu vào `trace/raw/` và log thực thi vào `trace/logs/`.)*

### Bước 2: Phân tích trace & Vẽ biểu đồ (macOS / Linux / Windows)
```bash
# Cài đặt thư viện Python cần thiết
pip install -r analysis/requirements.txt

# 1. Kiểm định toàn vẹn dữ liệu trên các tệp trace trong trace/raw/
python3 analysis/diagnostics/kiem_tra_goi_tin.py
python3 analysis/diagnostics/kiem_tra_trung_goi_12file.py

# 2. Trích xuất 4 chỉ số chi tiết ra results/ket_qua_*.csv
python3 analysis/phan_tich_pdr.py
python3 analysis/phan_tich_delay.py
python3 analysis/phan_tich_throughput.py
python3 analysis/phan_tich_routing_overhead.py

# 3. Hợp nhất bảng tổng hợp Excel & vẽ lại 5 biểu đồ 300 DPI
python3 analysis/tao_bang_tong_hop.py
python3 analysis/plot_charts.py
```

### Bước 3: Xem sơ đồ luồng dữ liệu tương tác
Mở trực tiếp tệp [`docs/mo-hinh-luong-du-lieu.html`](docs/mo-hinh-luong-du-lieu.html) bằng trình duyệt web để tra cứu tương tác 5 giai đoạn xử lý, nhánh điều tra dị biệt `SC01_run01` và bản đồ 13 script.

---

## 9. Checklist nghiệm thu

- [x] Cài đặt thành công NS-2.35 & NAM 1.14 trên Ubuntu (`docs/setup-ns2-ubuntu.md`).
- [x] Xây dựng mô hình Tcl chuẩn hóa 20 nút, 500×500 m, AODV, IEEE 802.11, 10 luồng UDP/CBR.
- [x] Chạy đủ 4 kịch bản SC01–SC04 × 3 seeds = 12 lượt, lưu đủ log & ảnh Terminal/NAM.
- [x] Làm sạch, kiểm định 0 trùng lặp khóa kép và giải trình điểm dị biệt `SC01_run01` (`124,04 ms`).
- [x] Xuất đầy đủ 4 file CSV chi tiết, bảng Excel tổng hợp, `results/metrics.csv` và 5 biểu đồ 300 DPI.
- [x] Hoàn thiện báo cáo 5 chương (`report/report.docx`), sơ đồ luồng dữ liệu và slide bảo vệ 22 trang (`slides/MANET_AODV_NS2_Presentation.pptx`).
- [x] Rà soát, tái cấu trúc thư mục và chuẩn hóa đồng bộ tên tệp toàn dự án.

---

## 10. Tài liệu tham khảo chính

- **RFC 3561** — Perkins, C., Belding-Royer, E., & Das, S. (2003). *Ad hoc On-Demand Distance Vector (AODV) Routing*: https://www.rfc-editor.org/rfc/rfc3561
- **RFC 2501** — Corson, S., & Macker, J. (1999). *Mobile Ad hoc Networking (MANET): Routing Protocol Performance Issues and Evaluation Considerations*: https://www.rfc-editor.org/rfc/rfc2501
- **The ns Manual** — Fall, K., & Varadhan, K. *The VINT Project (NS-2 Documentation)*: https://www.isi.edu/nsnam/ns/doc/
- Xem danh mục đầy đủ tại [`docs/references.md`](docs/references.md).
