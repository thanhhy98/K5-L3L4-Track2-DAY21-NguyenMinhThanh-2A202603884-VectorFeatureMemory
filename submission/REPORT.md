# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Minh Thành · MSSV: 2A202603884 · Mã học viên (`--team`): `hv2A202603884`.

Máy đo (theo thông tin người học): A–C, churn đầu và race lượt 1 chạy trên MacBook Air 2017 (MacBookAir7,2), Ubuntu; RAM khả dụng theo hệ thống 7,2 GiB. Churn cuối và race lượt 2 chạy trên desktop AMD Ryzen 5 7600, Windows, Docker. Chưa xác nhận số lõi cấp cho Docker, RAM desktop, phiên bản OS/compose cụ thể. Hai môi trường khác nhau; không quy toàn bộ chênh lệch hiệu năng cho thuật toán. Cần xác nhận quy định lớp về đổi máy đo.

## Phần A: ngân sách SLO

**A1.** Ngân sách đề xuất (ước lượng thiết kế, không phải số đo; yêu cầu 100 ms và 25 ms theo `docs/LAB.md`, A1):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, gateway và xác thực | 15 | Nhận và trả giao dịch |
| Đọc feature và tạo vector | 15 | Chuẩn hóa dữ liệu trước giao dịch |
| Tra vector | 25 | Tìm hàng xóm trong ngân sách p99 |
| Rule engine và model | 20 | Chấm điểm, áp dụng chính sách |
| Quyết định và ghi audit | 15 | Lưu quyết định, trả kết quả |
| Dự phòng | 10 | Jitter và hàng đợi |
| Tổng | 100 | Ngân sách toàn luồng |

p99 phản ánh đuôi độ trễ mà trung bình che khuất; giao dịch chậm vẫn có thể vượt hạn dù trung bình thấp. Cần đo p99 end-to-end, không coi tổng các p99 thành phần là bảo đảm toán học.

**A2.** Exact search: p50 = **18,757 ms**, p99 = **44,2 ms** (`results/fraud.csv`, dòng 2). Ngay tại quy mô khoảng 70.000 dòng PaySim (LAB A2), exact đã vượt ngân sách 25 ms. Với giả định thời gian tăng tuyến tính theo N, ngưỡng ước lượng là 70.000 × 25 / 44,2 ≈ 39.593 dòng; 100 triệu dòng tương ứng khoảng 63,1 giây p99. Đây chỉ là ngoại suy, không phải ngưỡng phổ quát; ANN hoặc phân vùng/thu hẹp tập tìm kiếm là cần thiết ở quy mô lớn.

**A3.** Đầu gối trong `results/ramp.csv` nằm khoảng conc=4–8: QPS tăng từ 514,1 lên 713,0 nhưng p99 tăng từ 24,64 lên 26,81 ms; tại conc=16 QPS giảm còn 629,2, p99 lên 63,96 ms (dòng 4–6). CPU server gần bão hòa (1,91–1,95 core, dòng 5–6). Kiểm Little: tại conc=4, L=514,1×0,00778≈4,00; conc=8, L=713×0,01123≈8,01; conc=16, L=629,2×0,02545≈16,01. Các kết quả khớp số client. Ở conc=64, L≈64,87 (dòng 8), sai lệch nhỏ do cửa sổ đo.

Điểm đo cao nhất còn đạt SLO là 514,1 QPS/replica tại conc=4 (dòng 4). Giả định mỗi giao dịch tra một lần và tải chia đều: ceil(2000/514,1)=**4 replica phục vụ**, cộng 1 dự phòng thành 5 nếu yêu cầu N+1. Bốn replica chỉ có khoảng 2,8% dư công suất; cần kiểm thử open-loop và tải ghi trước khi triển khai.

![Ramp](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Điểm có tham số search thấp nhất đạt recall ≥ 0,90, lấy từ `results/sweep.csv` (dòng ghi ở cột cuối). `--opt` trống nghĩa là build mặc định; không suy diễn tham số thực tế ngoài evidence.

| engine | --opt | build (s) | dung lượng (MB) | RAM (MB) | --set | recall | QPS | p99 (ms) | dòng |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| pg-hnsw | mặc định | 152.8 | 371.1 | 862.7 | ef_search=20 | 0.9052 | 688.6 | 37.13 | 3 |
| pg-vchordrq | mặc định | 27.7 | 394.5 | 882.9 | probes=10 | 0.9006 | 604.2 | 31.4 | 12 |
| qd-int8 | mặc định | 29.3 | 755.0 | 432.1 | ef=32 | 0.9039 | 739.8 | 21.65 | 16 |

VectorChord build nhanh hơn 152,8/27,7≈5,52 lần, nhưng tại điểm trên QPS thấp hơn 12,3%, dung lượng báo cáo lớn hơn 6,3% và RAM lớn hơn 2,3% so với HNSW. Cả hai điểm Postgres đều vượt SLO. Qdrant dùng ít RAM hơn nhưng dung lượng báo cáo lớn hơn; lưu ý `size_mb` của Postgres là index, còn Qdrant là dung lượng lưu trữ theo `results/state.json`, không so như cùng một đại lượng. `halfvec` chưa được đo (tùy chọn); về lý thuyết float16 giảm một nửa phần tọa độ vector so với float32, không đồng nghĩa giảm một nửa toàn index; giảm băng thông bộ nhớ/cache miss có thể tăng QPS.

![Pareto](../results/pareto.png)

**B2.** Chưa có ba lần chạy lại cùng cấu hình. `sweep.csv` chỉ có một dòng cho mỗi engine/setting. Do đó chưa tính được min/max, độ lệch chuẩn hoặc ngưỡng khác biệt đáng tin. Cần lặp cùng cấu hình, concurrency, dữ liệu và điều kiện máy; so khoảng dao động trước khi kết luận ưu thế. Các so sánh B1 chỉ mang tính mô tả.

**B3.** PaySim (`results/fraud.csv`, dòng tương ứng ở cột cuối):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) | dòng |
|---|---|---:|---:|---:|---:|---:|---:|
| none | exact | 1.0 | 1.0 | 0.8915 | 0.9796 | 44.2 | 2 |
| hnsw | m=16,ef_construction=64; hnsw.ef_search=5 | 0.4801 | 0.5005 | 0.8736 | 0.9614 | 3.793 | 3 |
| hnsw | m=16,ef_construction=64; hnsw.ef_search=10 | 0.9555 | 1.0 | 0.8725 | 0.975 | 4.561 | 4 |
| hnsw | m=16,ef_construction=64; hnsw.ef_search=20 | 0.9607 | 1.0 | 0.8765 | 0.9757 | 5.277 | 5 |
| hnsw | m=16,ef_construction=64; hnsw.ef_search=40 | 0.9668 | 1.0 | 0.8818 | 0.9769 | 5.64 | 6 |
| hnsw | m=16,ef_construction=64; hnsw.ef_search=100 | 0.9765 | 1.0 | 0.8909 | 0.9795 | 5.009 | 7 |
| hnsw | m=4,ef_construction=16; hnsw.ef_search=5 | 0.4247 | 0.5004 | 0.8301 | 0.9543 | 3.571 | 8 |
| hnsw | m=4,ef_construction=16; hnsw.ef_search=10 | 0.7575 | 1.0 | 0.844 | 0.9708 | 3.119 | 9 |
| hnsw | m=4,ef_construction=16; hnsw.ef_search=20 | 0.7764 | 1.0 | 0.8606 | 0.9744 | 2.763 | 10 |
| hnsw | m=4,ef_construction=16; hnsw.ef_search=40 | 0.7931 | 1.0 | 0.8659 | 0.9758 | 2.525 | 11 |
| ivfflat | lists=265; ivfflat.probes=1 | 0.8789 | 0.9997 | 0.8871 | 0.9766 | 3.308 | 12 |
| ivfflat | lists=265; ivfflat.probes=2 | 0.9782 | 1.0 | 0.8906 | 0.9795 | 5.608 | 13 |
| ivfflat | lists=265; ivfflat.probes=4 | 0.9983 | 1.0 | 0.8913 | 0.9796 | 3.069 | 14 |
| ivfflat | lists=265; ivfflat.probes=8 | 0.9999 | 1.0 | 0.8915 | 0.9796 | 4.21 | 15 |
| ivfflat | lists=265; ivfflat.probes=32 | 1.0 | 1.0 | 0.8915 | 0.9796 | 10.052 | 16 |

- **B3a.** HNSW ef=5 có fill 0,5005 (m=16) và 0,5004 (m=4), vì danh sách ứng viên nhỏ hơn k=10; IVFFlat probes=1 có fill 0,9997 do tập ứng viên trong cụm đôi khi thiếu hàng (dòng 3, 8, 12). Đây không nhất thiết là exception. Theo dõi `returned_count/k`, tỷ lệ truy vấn thiếu k, recall mẫu và cảnh báo theo chi nhánh.
- **B3b.** So exact (dòng 2) với m=16, ef=5 (dòng 3): recall giảm 51,99 điểm %, catch giảm 1,79 điểm %. Với m=4, ef=5 (dòng 8): recall giảm 57,53 điểm %, catch giảm 6,14 điểm %. Tại cùng ef=5, giảm m làm recall giảm thêm 5,54 điểm %, catch giảm thêm 4,35 điểm %. Ở ef=40, m=4 so m=16 giảm recall 17,37 điểm %, catch giảm 1,59 điểm % (dòng 6, 11). Hàng xóm gần có trọng số cao; mất hàng xóm không quan trọng ít ảnh hưởng hơn mất hàng xóm mang nhãn gian lận gần nhất. Graph thưa làm tìm kiếm khó hơn, nhưng mỗi build có tính ngẫu nhiên; chưa có lặp build nên chưa thể khẳng định quan hệ nhân quả. Đặt cả ngưỡng recall và catch@FPR, vì recall không thay thế metric nghiệp vụ.
- **B3c.** Exact p99=44,2 ms đã vượt SLO. HNSW m=16 ef=100 đạt p99=5,009 ms, recall=0,9765, catch=0,8909 (dòng 7); IVFFlat probes=4 đạt p99=3,069 ms, recall=0,9983, catch=0,8913 (dòng 14). ANN giảm thời gian và CPU đổi lấy chi phí build, RAM và sai số. Ngoại suy 100 triệu dòng như A2 cho thấy không nên quét toàn bộ trên đường phê duyệt; cần benchmark ANN ở quy mô thật.
- **B3d.** Theo LAB B3d, tỷ lệ gian lận thay đổi theo tuần; evidence không có thống kê tuần. Khi mẫu hành vi thay đổi, bộ nhớ cũ có thể bỏ sót mẫu mới, làm catch giảm dù recall vẫn cao. Cần cập nhật nhãn đã xác nhận, theo dõi catch theo thời gian và kiểm insert lag p99 ≤2 s (yêu cầu LAB D), không dùng dữ liệu tương lai.

## Phần C: lọc theo chi nhánh và RLS

Bảng `results/branch.csv` (dòng tương ứng ở cột cuối):

| chi nhánh (tỉ lệ thực) | chế độ | fill | recall | p99 (ms) | foreign_rows | plan | dòng |
|---|---|---:|---:|---:|---:|---|---:|
| 1 (9.78%) | post-filter | 0.389 | 0.3727 | 6.19 | 0 | HNSW index scan | 2 |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9353 | 5.176 | 0 | HNSW index scan | 3 |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.939 | 3.725 | 0 | HNSW index scan | 4 |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 36.385 | 0 | btree bitmap + sort | 5 |
| 1 (9.78%) | rls | 0.389 | 0.3727 | 17.283 | 0 | HNSW index scan | 6 |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9353 | 9.33 | 0 | HNSW index scan | 7 |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 5.573 | 0 | filtered HNSW: 17605 điểm | 8 |
| 18 (1.04%) | post-filter | 0.045 | 0.045 | 2.943 | 0 | HNSW index scan | 9 |
| 18 (1.04%) | iterative-strict | 1.0 | 0.9123 | 47.518 | 0 | HNSW index scan | 10 |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.944 | 11.393 | 0 | HNSW index scan | 11 |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 7.185 | 0 | btree bitmap + sort | 12 |
| 18 (1.04%) | rls | 0.045 | 0.045 | 8.019 | 0 | HNSW index scan | 13 |
| 18 (1.04%) | rls-iterative | 1.0 | 0.9123 | 50.197 | 0 | HNSW index scan | 14 |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 4.934 | 0 | payload exact: 1864 điểm | 15 |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 4.144 | 0 | btree bitmap + sort | 16 |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 3.451 | 0 | btree bitmap + sort | 17 |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 3.187 | 0 | btree bitmap + sort | 18 |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 3.316 | 0 | btree bitmap + sort | 19 |
| 95 (0.20%) | rls | 1.0 | 1.0 | 13.217 | 0 | btree bitmap + sort | 20 |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 7.83 | 0 | btree bitmap + sort | 21 |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 4.623 | 0 | payload exact: 358 điểm | 22 |

- **C1.** Với ef=40, k=10, fill kỳ vọng xấp xỉ min(1,ef×share/k): chi nhánh 1 là 0,3912 so đo 0,389; chi nhánh 18 là 0,0416 so đo 0,045; chi nhánh 95 là 0,008 nhưng thực tế 1,0 vì planner dùng btree exact (dòng 2, 6, 9, 13, 16, 20). Ở chi nhánh 1%, trung bình chỉ 0,45 hàng/kết quả, nhiều truy vấn không có hàng. Không rò dòng chưa chứng minh đủ dữ liệu; phải kiểm fill, recall và p99 cùng isolation.
- **C2.** Chi nhánh 95 dùng btree bitmap + sort, chỉ có 358 điểm theo dòng 22; exact đạt recall=1, p99=3,316 ms (dòng 19). Chi nhánh 10% exact-btree p99=36,385 ms (dòng 5), vượt SLO. Chi nhánh 1% exact p99=7,185 ms (dòng 12). Đề xuất exact cho chi nhánh nhỏ (thử ngưỡng khoảng 1% trên tập này), iterative ANN cho chi nhánh lớn; hiệu chỉnh ngưỡng theo số hàng tuyệt đối, dimension và tải, luôn giữ RLS.
- **C3.** Ở chi nhánh 1%, strict có fill=1, recall=0,9123, p99=47,518 ms; relaxed đạt 1/0,944/11,393 ms (dòng 10–11). Relaxed cho phép thứ tự gần đúng để duyệt hiệu quả; phải dùng CTE MATERIALIZED và ORDER BY khoảng cách ở ngoài để trả thứ tự đúng của tập ứng viên. Bỏ sort có thể gây sai thứ tự hiển thị và logic dựa trên hạng. Đây là một lần đo; không khẳng định relaxed luôn nhanh hơn hoặc recall cao hơn.

**C4.** Tám probe trong `results/leak-20261207-165702.json` (thứ tự phần tử 1–8):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | An toàn khi ngữ cảnh đúng |
| analyst, quên đặt branch | 0 | 0 | Fail-closed khi thiếu branch |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | Rò do ngữ cảnh session tồn tại |
| view của superuser (security_invoker=false) | 180000 | 178136 | View dùng quyền owner, bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | View invoker khôi phục RLS |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | Definer bỏ qua RLS |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Invoker không rò nhưng thiếu k |
| role BYPASSRLS (etl_job) | 180000 | 178136 | ETL đặc quyền, cần audit |

Cả tám probe có `pass=true` nghĩa là hành vi đúng kỳ vọng của phép thử, **không** nghĩa là mọi đường đều an toàn. Bốn sửa chữa và kiểm thử CI (đề xuất theo GUIDE 2.4):

1. Pool: dùng transaction với `SET LOCAL` hoặc `set_config(..., true)`, reset connection, lấy branch từ identity đã xác thực. CI tái sử dụng đúng một connection qua hai request khác branch, request thiếu context phải trả 0 dòng.
2. View: đặt `security_invoker=true`, kiểm owner/grant. CI truy vấn view bằng analyst của branch 18, assert foreign_rows=0 và kết quả có dữ liệu đúng branch.
3. Hàm: dùng `SECURITY INVOKER`, thu hồi EXECUTE không cần thiết trên definer. CI gọi top-k dưới analyst, assert không có foreign row; kiểm fill riêng vì invoker đo được chỉ 2 dòng (probe 7).
4. Role: ứng dụng không được là superuser, owner đặc quyền hoặc BYPASSRLS; tách ETL, giới hạn grant và audit. CI kiểm `pg_roles`, membership và quyền SET ROLE, từ chối mọi role ứng dụng có khả năng bypass; chỉ ETL trong allowlist. Bật ENABLE/FORCE RLS nhưng nhớ superuser vẫn bypass.

**C5.** Qdrant dùng filtered HNSW ở branch 1 (17.605 điểm), exact payload scan ở branch 18 (1.864) và 95 (358), do ngưỡng khoảng 2.560 điểm (branch.csv dòng 8, 15, 22). Cơ chế tương tự chọn exact cho tập lọc nhỏ. Tạo payload index trước khi nạp; chỉ cho gateway nội bộ truy cập Qdrant, lấy branch từ JWT đã xác minh và ép filter trong search, scroll, retrieve và ghi/xóa theo quyền; từ chối request không có branch. CI thử bỏ filter và giả mạo branch. Chi phí: thêm hop, vận hành gateway, quản lý key, đồng bộ dữ liệu, kiểm thử đường truy cập; không có RLS gốc như Postgres.

## Phần D: cuộc đua giờ cao điểm

**Cấu hình chọn:** team `hv2A202603884`, engine `qd-int8`, build mặc định (`--opt` trống), `--set ef=64`. Race chạy 60 giây, concurrency=16, 50 insert/s và xóa 4 khách hàng/s. Có 2/3 lượt chính thức theo `results/race-attempts.csv`; chọn lượt 2 ngày 07/12/2026 lúc 19:04:56, score **5500,9**, toàn bộ checks đạt.

| Metric | Lượt 1 – laptop | Lượt 2 – desktop | SLO |
|---|---:|---:|---|
| QPS | 517,4 | 5500,9 | Tối đa hóa |
| p50 (ms) | 29,45 | 2,51 | — |
| p95 (ms) | 50,82 | 4,51 | — |
| p99 (ms) | 66,01 | 6,50 | ≤25: đạt lượt 2 |
| Recall sau churn | 0,9512 | 0,9569 | ≥0,90: đạt |
| Ghost hits | 0 | 0 | 0: đạt |
| Errors | 0 | 0 | 0: đạt |
| Insert lag p99 (s) | 0,828 | 0,104 | ≤2: đạt |
| Erasure lag p99 (s) | 0,830 | 0,094 | Theo dõi |
| Insert | 2995/3000 | 2995/3000 | ≥95%: đạt |
| Khách đã xóa | 239/240 | 239/240 | ≥95%: đạt |
| Write ratio (leaderboard) | 0,996 | 0,996 | ≥0,95: đạt |
| RAM (MB) | 308,5 | 526,6 | — |
| size_mb (leaderboard) | 755,0 | 1807,0 | — |
| Score | 0 | 5500,9 | Lượt 2 thắng |

Bằng chứng: `results/leaderboard.csv` (dòng 2–3), `results/race-hv2A202603884-qd-int8-20261207-172757.json` và `results/race-hv2A202603884-qd-int8-20261207-190456.json`. Lượt 1 chỉ fail p99, do đó score=0 dù recall đạt. Lượt 2 có cả sáu `checks` bằng true; 330.054 truy vấn thành công, Little L≈5500,9×0,00291≈16,01. p99 còn dư 18,5 ms so ngân sách. Write ratio là min(2995/3000,239/240)≈0,9958. `size_mb` từ leaderboard không đồng nhất với `stats_after.disk_mb` (406 MB ở lượt 2); không dùng hai trường thay thế nhau.

### Churn và lựa chọn tham số

| Máy | ef | QPS | p99 (ms) | Recall sau churn | Insert lag p99 (s) | Erasure lag p99 (s) | Ghost |
|---|---:|---:|---:|---:|---:|---:|---:|
| Laptop | 64 | 450,1 | 53,04 | 0,9527 | 0,385 | 0,609 | 0 |
| Laptop | 40 | 466,9 | 38,71 | 0,9255 | 0,944 | 1,038 | 0 |
| Laptop | 32 | 539,4 | 31,46 | 0,9090 | 0,206 | 0,211 | 0 |
| Desktop | 64 | 4322,6 | 4,00 | 0,9566 | 0,104 | 0,081 | 0 |

Nguồn theo thứ tự: `results/churn-qd-int8-20261207-172512.json`, `churn-qd-int8-20261207-173208.json`, `churn-qd-int8-20261207-173737.json`, `churn-qd-int8-20261207-185908.json`. Các churn đều conc=8, không phải race conc=16. Trên laptop giảm ef=64 xuống 32 giúp p99 giảm 40,7% nhưng recall chỉ còn dư 0,9 điểm phần trăm và vẫn fail p99. Churn ef=32 có p99 tăng từ 21,91 ms ở cửa sổ 5s lên 51,86 ms ở 45s; có thể do cạnh tranh tài nguyên hoặc nhiệt, chưa chứng minh nguyên nhân. Desktop ef=64 giữ p99 từng cửa sổ 5s trong khoảng 3,00–4,50 ms. Giữ ef=64 để có dư recall thay vì tiếp tục giảm ef.

### Ghi/xóa, bảo trì và tính nhất quán

Lượt 2 thêm 2995 vector và xóa 656 vector thuộc 239 khách: 95.000 + 2995 − 656 = 97.339 live rows, đúng `stats_after.live_rows`. Hai segment, status green trước/sau race; indexed=95.000 không đồng nghĩa mọi vector mới đã nhập HNSW. Ghost=0 và recall sau churn=0,9569 cho thấy tìm kiếm trên tập sống hoạt động trong phạm vi bài đo, không chứng minh xóa vật lý an toàn toàn bộ bản sao. Churn desktop có disk 402→422 MB, RAM 702,9→527,6 MB, optimizer auto vacuum/merge 0,26 s; recall trước/sau maintenance đều 0,9566; restore maintenance 2,01 s (`churn-qd-int8-20261207-185908.json`). Churn laptop ef=40 từng chuyển yellow, 4 segment rồi green, 2 segment sau maintenance; cần theo dõi optimizer, backlog, disk và tail latency khi ghi liên tục.

### Năm lý do chọn cấu hình cuối

1. Ramp pg-hnsw conc=16 đạt p99=63,96 ms (ramp.csv dòng 6), vượt SLO; qd-int8 ef=64 là ứng viên hợp lý từ sweep.
2. Sweep qd-int8 ef=64 đạt recall=0,9513, QPS=709,6, p99=20,79 ms (sweep.csv dòng 17); race desktop xác nhận mixed workload đạt 5500,9 QPS, p99=6,5 ms, recall=0,9569.
3. RAM Qdrant 432,1 MB so HNSW 862,7 MB trong sweep (dòng 17 và 3); cần kiểm chứng lại ở cùng môi trường production. Race desktop dùng 526,6 MB RAM theo leaderboard.
4. PaySim cho thấy giảm recall có thể giảm catch không tuyến tính (fraud.csv dòng 2, 3, 8); ef=64 giữ recall cao hơn ef=32, nhưng chưa đo catch riêng cho qd-int8.
5. Qdrant filter ở branch 1% đạt fill=1, recall=1, p99=4,934 ms (branch.csv dòng 15); kết hợp gateway ép filter, không coi đó là bằng chứng cách ly tự động.

So với lượt 1, lượt 2 QPS cao hơn 10,63 lần, p99 giảm 90,15%. Cấu hình index giống nhau nhưng phần cứng, OS và môi trường Docker khác nhau; không thể tách riêng tác động CPU, cache, RAM hoặc OS từ hai lượt. CPU server và throttled_pct của desktop là null. Không dùng lượt 3 vì lượt 2 đã đạt tất cả checks. Việc chấp nhận đổi máy cần xác nhận với giảng viên; nếu yêu cầu đồng nhất phần cứng thì cần đo lại các phần liên quan theo quy định.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn có điều kiện:** kết hợp PostgreSQL làm nguồn dữ liệu chuẩn và Qdrant làm index phục vụ tra cứu; race desktop đã đạt SLO lab, nhưng chưa đủ để phê duyệt production.

1. **Số đo:** race desktop qd-int8 ef=64 đạt 5500,9 QPS, p99 6,5 ms, recall 0,9569, ghost=0 và score 5500,9 (leaderboard.csv dòng 3). Sweep laptop qd-int8 ef=64: p99 20,79 ms, QPS 709,6, recall 0,9513 (sweep.csv dòng 17); Qdrant ở branch 1% fill=1 (branch.csv dòng 15). Catch qd-int8 chưa đo; mốc nghiệp vụ tham chiếu HNSW ef=100 là 0,8909 (fraud.csv dòng 7), không chuyển mốc này thành kết quả Qdrant.
2. **Cô lập:** Postgres FORCE RLS + role thường + ngữ cảnh transaction; Qdrant qua gateway ép filter. Probe C4 phát hiện pool, view, definer và BYPASSRLS; cần CI kiểm sửa chữa, gateway và đường truy cập trực tiếp. Rủi ro còn lại là cấu hình sai, quyền đặc biệt và đồng bộ trễ.
3. **Dữ liệu và xóa:** vector liên kết customer_id phải coi là dữ liệu nhạy cảm (NĐ 356/2025 Điều 4 khoản 1 điểm k, khoản 2); Luật 91/2025 Điều 4 khoản 1 điểm d và Điều 14 khoản 1–3, 5 quy định quyền xóa, ngoại lệ và xóa an toàn. NĐ 356 Điều 5 khoản 4: phản hồi trong 2 ngày làm việc, xử lý trong 20 ngày (30 ngày khi cần bên thứ ba). Dùng lineage customer_id→point IDs, tombstone chặn tra cứu ngay, outbox xóa idempotent ở mọi replica/cache và kiểm ghost; áp dụng lại tombstone khi restore. Erasure lag p99 race desktop là 0,094 s, ghost=0; đây là đo kỹ thuật trong lab, không đồng nghĩa hoàn thành toàn bộ nghĩa vụ xóa theo luật. VACUUM/optimizer dọn dữ liệu vật lý theo tiến trình, không tự bảo đảm chống khôi phục; cần chính sách backup, mã hóa và hủy an toàn. Chỉ giữ hồ sơ khi có căn cứ pháp luật (Điều 14 khoản 2, Điều 19, ví dụ phòng chống tội phạm), thông báo nếu không xóa vì lý do chính đáng; cách ly hồ sơ và loại vector khỏi index phục vụ thông thường nếu không còn căn cứ xử lý ở đó.
4. **Vận hành:** đề xuất tối thiểu cấp độ 3 vì phê duyệt 24/7; đánh giá cấp cao hơn theo Điều 5 TT 09/2020/TT-NHNN và cấp cao nhất của thành phần. Xếp vector là thông tin cá nhân và hạn chế truy cập (Điều 4, 8), mã hóa khi lưu/truyền, chống thất thoát; Điều 22 yêu cầu backup, lưu ngoài địa điểm và diễn tập restore; Điều 26 yêu cầu log tập trung, chống sửa; Điều 28/30 yêu cầu tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu và kiểm soát admin. Thêm Qdrant đồng nghĩa bổ sung inventory, phân cấp, monitoring, backup/restore, audit, đánh giá tác động và quy trình xử lý sự cố. Đối chiếu bản hiện hành trước triển khai.
5. **Rollback:** giữ đường Postgres/logic cũ đã kiểm chứng, shadow/canary, feature flag chuyển về baseline khi catch hoặc SLO giảm; đồng bộ tombstone cả hai đường. Mục tiêu đề xuất chuyển cờ dưới một phút, chưa diễn tập nên chưa có thời gian thực đo; không dùng exact toàn tập nếu vượt SLO.
6. **Giới hạn:** PaySim mô phỏng, Cohere là proxy văn bản; tập dữ liệu nhỏ vừa RAM, closed-loop che bớt đuôi latency. Thiếu lặp benchmark cùng cấu hình/máy, catch Qdrant và kiểm thử production; các phần A–C và race cuối khác môi trường; không ngoại suy thành cam kết production.

Nguồn pháp lý: [Luật 91/2025/QH15](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Luat-Bao-ve-du-lieu-ca-nhan-2025-so-91-2025-QH15-625628.aspx), [NĐ 356/2025 Điều 5](https://vanban.org/van-ban/nghi-dinh-356-2025-nd-cp-luat-bao-ve-du-lieu-ca-nhan/dieu-5), [TT 09/2020/TT-NHNN (Công báo)](https://congbao.chinhphu.vn/tai-ve-van-ban-so-09-2020-tt-nhnn-32321-33063?format=pdf), `docs/LEGAL_NOTES.md`. Chưa rà soát đầy đủ mọi sửa đổi của thông tư và nghĩa vụ lưu trữ hồ sơ chuyên ngành.

## Ghi chú dùng AI

Sử dụng ChatGPT để đọc CSV/JSON, tổng hợp bảng, tính tỷ lệ và soạn báo cáo theo LAB/GUIDE/LEGAL_NOTES. Các số thực nghiệm lấy từ evidence, các ước lượng và đề xuất được ghi rõ. Người học cần đối chiếu lại từng dòng, bổ sung cấu hình máy, xác nhận quy định đổi máy, lặp benchmark còn thiếu; chưa xác nhận đã tự kiểm lại các nội dung này.
