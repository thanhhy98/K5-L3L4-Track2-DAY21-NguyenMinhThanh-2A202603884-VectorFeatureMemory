# Báo cáo Lab 21 — Vector, Feature & Memory

Nguyễn Minh Thành · MSSV 2A202603884 · Team `hv2A202603884`

**Môi trường:** A–C ban đầu, churn 1–3 và race 1: MacBook Air 2017 (Ubuntu), RAM hệ thống 7,2 GiB; `docker stats` từng báo giới hạn 1,708 GiB/container (không xác nhận tổng RAM Docker). Churn 4, race 2, B2 và các build B3b bổ sung: desktop Ryzen 5 7600, Windows/Docker. Desktop: `check_setup.py` báo 12 CPU, khuyến nghị `docker compose up -d`. Metadata container đang chạy xác nhận `compose.yaml`, PostgreSQL cpuset 0–3, Qdrant cpuset 4–7 (4 CPU logic mỗi container), CPU quota/NanoCPUs = 0 (không đặt). Đây là cấu hình hiện tại, phù hợp với giả định về các lượt desktop sau này nhưng chưa có metadata tại thời điểm đo để xác nhận từng lượt. Compose và CPU allocation của laptop chưa xác nhận. Không so tốc độ hai máy như hiệu quả tối ưu index.

## CP0 — Chuẩn bị dữ liệu

Kết quả terminal do người học cung cấp (không có log CP0 trong archive CSV/JSON):

| Kiểm tra                               | Kết quả           |
| -------------------------------------- | ----------------- |
| `prepare`: agreement@10                | 1.0               |
| `bank-prepare`: dữ liệu chi nhánh sinh | 200.000 dòng      |
| Fraud rate (sinh / tham chiếu)         | 0.00296 / 0.00297 |
| Transfer share (sinh / tham chiếu)     | 0.1924 / 0.19     |
| KS log-amount (legit / fraud)          | 0.0053 / 0.0324   |

Agreement=1 xác nhận đồng thuận top-10 trong phép kiểm; chênh fraud rate 0,001 điểm %, transfer 0,24 điểm %. KS nhỏ cho thấy phân phối log-amount gần nhau, không chứng minh toàn bộ phân phối đa chiều giống nhau. Cohere đo độ khó vector, PaySim đo catch nghiệp vụ, dữ liệu branch đo lọc/cô lập. Chỉ dùng feature có trước giao dịch để tránh leakage; chia PaySim theo thời gian. 200K dòng sinh khác 180K dòng dùng trong phép thử branch.

## Phần A — Ngân sách SLO (CP1)

**A1.** Ngân sách thiết kế 100 ms: mạng/gateway 15, đọc feature/tạo vector 15, tra vector 25, rule/model 20, quyết định/audit 15, dự phòng 10. p99 kiểm soát đuôi trễ mà trung bình che khuất; cần đo end-to-end, không cộng p99 như bảo đảm toán học.

**A2.** Exact PaySim (`fraud.csv` dòng 2): p50=18,757 ms, p99=44,2 ms, vượt 25 ms ngay tại ~70K dòng. Giả sử tuyến tính theo N: ngưỡng ~39.593 dòng; 100 triệu dòng ~63,1 giây p99. ANN hoặc thu hẹp tập tìm kiếm cần thiết; đây là ngoại suy, không phải số đo.

**A3.** `ramp.csv`, pg-hnsw ef_search=40:

| conc | QPS   | Mean ms | p99 ms | L=X×R |
| ---- | ----- | ------- | ------ | ----- |
| 1    | 255.2 | 3.92    | 10.1   | 1.0   |
| 2    | 440.8 | 4.54    | 11.17  | 2.0   |
| 4    | 514.1 | 7.78    | 24.64  | 4.0   |
| 8    | 713.0 | 11.23   | 26.81  | 8.01  |
| 16   | 629.2 | 25.45   | 63.96  | 16.01 |
| 32   | 668.4 | 48.18   | 140.89 | 32.2  |
| 64   | 480.8 | 134.92  | 523.55 | 64.87 |

Đầu gối 4–8 client: QPS tăng nhưng p99 vượt 25 ms; conc=16 giảm QPS, CPU gần 1,95 core. Little: 514,1×0,00778≈4; 713×0,01123≈8,01; 629,2×0,02545≈16,01. L gần conc (cửa sổ hữu hạn gây lệch nhỏ). 2.000 giao dịch/s cần ceil(2000/514,1)=4 replica nếu chia đều và mỗi giao dịch tra một lần; 5 nếu N+1. Dư tải 2,82%; kiểm open-loop và ghi trước production. Đồ thị: `results/ramp.png`.

## Phần B — Index và đánh đổi (CP2)

**B1.** Điểm rẻ nhất recall ≥0,90 trên laptop (`sweep.csv`; build mặc định).

| engine      | --opt    | build (s) | dung lượng (MB) | RAM (MB) | --set        | recall |   QPS | p99 (ms) | dòng |
| ----------- | -------- | --------: | --------------: | -------: | ------------ | -----: | ----: | -------: | ---: |
| pg-hnsw     | mặc định |     152.8 |           371.1 |    862.7 | ef_search=20 | 0.9052 | 688.6 |    37.13 |    3 |
| pg-vchordrq | mặc định |      27.7 |           394.5 |    882.9 | probes=10    | 0.9006 | 604.2 |     31.4 |   12 |
| qd-int8     | mặc định |      29.3 |           755.0 |    432.1 | ef=32        | 0.9039 | 739.8 |    21.65 |   16 |

VectorChord build nhanh 5,52×, QPS thấp hơn 12,3%, size/RAM cao hơn 6,3%/2,3%. Hai điểm PG vượt SLO. Qdrant dùng ít RAM; size PG là index, Qdrant là storage, không so ngang. Halfvec tùy chọn chưa đo; float16 giảm phần tọa độ 50%, có thể giảm cache miss. Đồ thị: `results/pareto.png`.

**B2.** Ba lượt desktop `qd-int8 ef=64`, conc=8 (`sweep.csv` dòng 20–22):

| Lượt |    QPS | Recall | p99 ms |
| ---- | -----: | -----: | -----: |
| 1    | 4971.9 | 0.9541 |   3.02 |
| 2    | 4173.9 | 0.9541 |   4.13 |
| 3    | 3153.2 | 0.9541 |   8.51 |

QPS TB 4099.67, range 1818,7 (44,36% TB), SD mẫu 911.62, CV 22.24%; recall range=0 ở độ chính xác CSV. Chênh nhỏ hơn nhiễu này chưa đủ kết luận từ một lần đo; lặp cả hai cấu hình cùng máy, so phân bố và SLO. Không gộp lượt laptop 709,6 QPS.

**B3.** PaySim (`fraud.csv` dòng 2–16; laptop; k=10). Catch tại FPR=1%.

| Index     | Search | Fill   | Recall | Catch  | AUC    | p99 ms |
| --------- | ------ | ------ | ------ | ------ | ------ | ------ |
| exact     | exact  | 1.0    | 1.0    | 0.8915 | 0.9796 | 44.2   |
| HNSW m=16 | 5      | 0.5005 | 0.4801 | 0.8736 | 0.9614 | 3.793  |
| HNSW m=16 | 10     | 1.0    | 0.9555 | 0.8725 | 0.975  | 4.561  |
| HNSW m=16 | 20     | 1.0    | 0.9607 | 0.8765 | 0.9757 | 5.277  |
| HNSW m=16 | 40     | 1.0    | 0.9668 | 0.8818 | 0.9769 | 5.64   |
| HNSW m=16 | 100    | 1.0    | 0.9765 | 0.8909 | 0.9795 | 5.009  |
| HNSW m=4  | 5      | 0.5004 | 0.4247 | 0.8301 | 0.9543 | 3.571  |
| HNSW m=4  | 10     | 1.0    | 0.7575 | 0.844  | 0.9708 | 3.119  |
| HNSW m=4  | 20     | 1.0    | 0.7764 | 0.8606 | 0.9744 | 2.763  |
| HNSW m=4  | 40     | 1.0    | 0.7931 | 0.8659 | 0.9758 | 2.525  |
| IVF 265   | 1      | 0.9997 | 0.8789 | 0.8871 | 0.9766 | 3.308  |
| IVF 265   | 2      | 1.0    | 0.9782 | 0.8906 | 0.9795 | 5.608  |
| IVF 265   | 4      | 1.0    | 0.9983 | 0.8913 | 0.9796 | 3.069  |
| IVF 265   | 8      | 1.0    | 0.9999 | 0.8915 | 0.9796 | 4.21   |
| IVF 265   | 32     | 1.0    | 1.0    | 0.8915 | 0.9796 | 10.052 |

**B3a.** ef=5 chỉ ~5/10 ứng viên; IVF probes=1 đôi lúc thiếu hàng. Không nhất thiết exception; giám sát fill, tỷ lệ thiếu k, recall theo branch.

**B3b.** Lặp build với ef_search=5; cặp recall/catch lấy từ dòng 3,8,17–20 (lượt 1 laptop; 2–3 desktop):

| Build     | Lượt 1      | Lượt 2      | Lượt 3      | TB recall/catch |
| --------- | ----------- | ----------- | ----------- | --------------- |
| m16/efc64 | .4801/.8736 | .4819/.8749 | .4921/.8895 | .4847/.8793     |
| m4/efc16  | .4247/.8301 | .4507/.8851 | .4710/.8818 | .4488/.8657     |

So exact, recall giảm 51,53/55,12 điểm %, catch giảm 1,22/2,58 điểm %. Giữa hai nhóm lệch 3,59/1,37 điểm %, trong khi range mỗi nhóm recall 1,20/4,63 và catch 1,59/5,50 điểm %. Riêng desktop catch TB .8822/.88345: m4 nhỉnh hơn 0,125 điểm %. Không kết luận m16 luôn bắt tốt hơn; build HNSW ngẫu nhiên, m và efc cùng thay đổi; không gộp timing khác máy. Có thể vài láng giềng gian lận gần nhất chi phối điểm dù mất nhiều láng giềng khác; cần kiểm chứng cụm feature. Đặt cả recall và catch@FPR, kèm fill.

**B3c–d.** Exact 44,2 ms; HNSW ef100 5,009 ms/catch .8909; IVF probes4 3,069 ms/catch .8913. ANN đổi chi phí build/RAM/sai số lấy tốc độ; ở 100M xem A2. Hồ sơ cũ có thể bỏ sót drift gian lận; cập nhật ca mới, theo dõi catch theo thời gian và insert lag ≤2s, chưa đo drift trực tiếp.

## Phần C — Lọc theo chi nhánh và RLS (CP3)

`branch.csv`: mỗi ô fill / recall / p99 ms; foreign_rows=0 ở cả 21 phép đo.

| Mode              | Branch 1 (9,78%)        | Branch 18 (1,04%)     | Branch 95 (0,20%)  | Foreign rows |
| ----------------- | ----------------------- | --------------------- | ------------------ | ------------ |
| post-filter       | 0.389 / 0.3727 / 6.19   | 0.045 / 0.045 / 2.943 | 1.0 / 1.0 / 4.144  | 0 / 0 / 0    |
| iterative-strict  | 1.0 / 0.9353 / 5.176    | 1.0 / 0.9123 / 47.518 | 1.0 / 1.0 / 3.451  | 0 / 0 / 0    |
| iterative-relaxed | 1.0 / 0.939 / 3.725     | 1.0 / 0.944 / 11.393  | 1.0 / 1.0 / 3.187  | 0 / 0 / 0    |
| exact-btree       | 1.0 / 1.0 / 36.385      | 1.0 / 1.0 / 7.185     | 1.0 / 1.0 / 3.316  | 0 / 0 / 0    |
| rls               | 0.389 / 0.3727 / 17.283 | 0.045 / 0.045 / 8.019 | 1.0 / 1.0 / 13.217 | 0 / 0 / 0    |
| rls-iterative     | 1.0 / 0.9353 / 9.33     | 1.0 / 0.9123 / 50.197 | 1.0 / 1.0 / 7.83   | 0 / 0 / 0    |
| qdrant            | 1.0 / 1.0 / 5.573       | 1.0 / 1.0 / 4.934     | 1.0 / 1.0 / 4.623  | 0 / 0 / 0    |

**C1.** min(1,40×share/10) dự báo fill .3912/.0416/.008; post-filter và RLS đo .389/.045/1.0 (branch 95 chọn exact). Chi nhánh 1% chỉ ~0,45 hàng/truy vấn; không rò không có nghĩa đủ kết quả.

**C2.** Branch 95 có 358 điểm, btree bitmap + sort, recall=1, p99=3,316 ms. Exact branch 1% 7,185 ms; 10% 36,385 ms vượt SLO. Đề xuất exact cho tập nhỏ (~1% tại quy mô này), iterative ANN cho tập lớn; hiệu chỉnh theo số hàng, dimension, tải và giữ RLS.

**C3.** Branch 1% strict: 1/.9123/47,518; relaxed: 1/.944/11,393. Relaxed cho phép duyệt không đúng thứ tự; CTE MATERIALIZED + ORDER BY ngoài để xếp lại tập ứng viên, nếu quên có thể sai rank. Một lượt đo không chứng minh mọi trường hợp nhanh hơn.

**C4.** Tám probe (`leak-20261207-165702.json`):

| Probe                                               | Visible | Foreign | Ý nghĩa           |
| --------------------------------------------------- | ------- | ------- | ----------------- |
| analyst + SET LOCAL branch                          | 1864    | 0       | Ngữ cảnh đúng     |
| analyst, quên đặt branch                            | 0       | 0       | Fail-closed       |
| pool: request trước SET (session), request sau quên | 17605   | 17605   | Session cũ rò     |
| view của superuser (security_invoker=false)         | 180000  | 178136  | Owner bypass      |
| view security_invoker=true                          | 1864    | 0       | Invoker an toàn   |
| hàm SECURITY DEFINER (top-k)                        | 10      | 8       | Owner bypass      |
| hàm SECURITY INVOKER (top-k)                        | 2       | 0       | Không rò, thiếu k |
| role BYPASSRLS (etl_job)                            | 180000  | 178136  | ETL đặc quyền     |

Tất cả pass=true là đúng kỳ vọng probe, không phải mọi đường an toàn. Sửa và CI:

- Pool: SET LOCAL trong transaction, reset connection, branch từ identity; CI tái sử dụng connection khác branch, thiếu context phải 0 dòng.
- View: security_invoker=true, kiểm owner/grant; CI analyst branch18 trả đúng branch và foreign=0.
- Hàm: SECURITY INVOKER, thu hồi EXECUTE definer; CI top-k analyst foreign=0, kiểm fill riêng.
- Role: ENABLE/FORCE RLS; app không superuser/BYPASSRLS, tách ETL; CI kiểm pg_roles, membership, SET ROLE, allowlist ETL.

**C5.** Qdrant filtered HNSW branch1 (17.605 điểm); exact branch18 (1.864), branch95 (358), ngưỡng ~2.560. Gateway lấy branch từ JWT đã xác minh, ép filter mọi search/scroll/retrieve/ghi/xóa; chặn truy cập trực tiếp và thiếu branch, CI thử bỏ/giả filter. Đổi lại thêm hop, key, đồng bộ và vận hành; không có RLS gốc.

## Phần D — Race (CP4)

**Cấu hình chọn:** team `hv2A202603884`, engine `qd-int8`, build mặc định (`--opt` trống), `--set ef=64`. Race chạy 60 giây, concurrency=16, 50 insert/s và xóa 4 khách hàng/s. Có 2/3 lượt chính thức theo `results/race-attempts.csv`; chọn lượt 2 ngày 07/12/2026 lúc 19:04:56, score **5500,9**, toàn bộ checks đạt.

| Metric                    | Lượt 1 – laptop | Lượt 2 – desktop | SLO             |
| ------------------------- | --------------: | ---------------: | --------------- |
| QPS                       |           517,4 |           5500,9 | Tối đa hóa      |
| p50 (ms)                  |           29,45 |             2,51 | —               |
| p95 (ms)                  |           50,82 |             4,51 | —               |
| p99 (ms)                  |           66,01 |             6,50 | ≤25: đạt lượt 2 |
| Recall sau churn          |          0,9512 |           0,9569 | ≥0,90: đạt      |
| Ghost hits                |               0 |                0 | 0: đạt          |
| Errors                    |               0 |                0 | 0: đạt          |
| Insert lag p99 (s)        |           0,828 |            0,104 | ≤2: đạt         |
| Erasure lag p99 (s)       |           0,830 |            0,094 | Theo dõi        |
| Insert                    |       2995/3000 |        2995/3000 | ≥95%: đạt       |
| Khách đã xóa              |         239/240 |          239/240 | ≥95%: đạt       |
| Write ratio (leaderboard) |           0,996 |            0,996 | ≥0,95: đạt      |
| RAM (MB)                  |           308,5 |            526,6 | —               |
| size_mb (leaderboard)     |           755,0 |           1807,0 | —               |
| Score                     |               0 |           5500,9 | Lượt 2 thắng    |

Nguồn: `leaderboard.csv` dòng 2–3 và race JSON `172757`, `190456` (07/12/2026). Lượt 1 fail p99; lượt 2 sáu checks true, 330.054 queries, L≈16,01; dư p99 18,5 ms. Write ratio=min(2995/3000,239/240)=.9958. Size leaderboard không đồng nhất disk_mb. CPU server/throttle desktop null.

**Churn (conc=8, 60s; không tính lượt race):**

| Máy     |  ef |    QPS | p99 (ms) | Recall sau churn | Insert lag p99 (s) | Erasure lag p99 (s) | Ghost |
| ------- | --: | -----: | -------: | ---------------: | -----------------: | ------------------: | ----: |
| Laptop  |  64 |  450,1 |    53,04 |           0,9527 |              0,385 |               0,609 |     0 |
| Laptop  |  40 |  466,9 |    38,71 |           0,9255 |              0,944 |               1,038 |     0 |
| Laptop  |  32 |  539,4 |    31,46 |           0,9090 |              0,206 |               0,211 |     0 |
| Desktop |  64 | 4322,6 |     4,00 |           0,9566 |              0,104 |               0,081 |     0 |

Nguồn: churn JSON `172512`, `173208`, `173737`, `185908`. Laptop giảm ef64→32: p99 giảm 40,7% nhưng recall chỉ dư 0,9 điểm %, vẫn fail. Desktop ef64 p99 từng cửa sổ 3–4,5 ms; giữ ef64. Hai race cùng cấu hình nhưng khác máy: QPS 10,63×, p99 giảm 90,15%, không quy cho index.

**Ghi/xóa và bảo trì.** Race 2: 95.000+2995−656=97.339 live rows; 2 segment green, indexed=95K; ghost=0 không chứng minh xóa vật lý. Churn desktop disk 402→422 MB, RAM 702,9→527,6 MB, maintenance 0,26s, recall trước/sau .9566, restore 2,01s. Laptop ef40 từng yellow/4 segment rồi green/2; giám sát optimizer/backlog/disk/p99.

**Năm lý do chọn:** (1) ramp PG conc16 p99 63,96 ms sau đầu gối; (2) sweep qd-int8 ef64 709,6 QPS/.9513/20,79 ms, race desktop xác nhận 5500,9/.9569/6,5 ms; (3) RAM sweep Qdrant 432,1 MB vs PG HNSW 862,7 MB; (4) PaySim cho thấy recall và catch không tuyến tính, giữ dư recall thay vì ef32; (5) Qdrant branch1% fill=1, recall=1, p99=4,934 ms, cần gateway. Không dùng lượt 3; giảng viên chạy lại trên máy chung; chưa xác nhận riêng về đổi máy.

## Phần E — Memo hội đồng rủi ro (CP5)

**Lựa chọn có điều kiện:** kết hợp PostgreSQL làm nguồn dữ liệu chuẩn và Qdrant làm index phục vụ tra cứu; race desktop đã đạt SLO lab, nhưng chưa đủ để phê duyệt production.

1. **Số đo:** race desktop qd-int8 ef=64 đạt 5500,9 QPS, p99 6,5 ms, recall 0,9569, ghost=0 và score 5500,9 (leaderboard.csv dòng 3). Sweep laptop qd-int8 ef=64: p99 20,79 ms, QPS 709,6, recall 0,9513 (sweep.csv dòng 17); Qdrant ở branch 1% fill=1 (branch.csv dòng 15). Catch qd-int8 chưa đo; mốc nghiệp vụ tham chiếu HNSW ef=100 là 0,8909 (fraud.csv dòng 7), không chuyển mốc này thành kết quả Qdrant.
2. **Cô lập:** Postgres FORCE RLS + role thường + ngữ cảnh transaction; Qdrant qua gateway ép filter. Probe C4 phát hiện pool, view, definer và BYPASSRLS; cần CI kiểm sửa chữa, gateway và đường truy cập trực tiếp. Rủi ro còn lại là cấu hình sai, quyền đặc biệt và đồng bộ trễ.
3. **Dữ liệu và xóa:** vector liên kết customer_id phải coi là dữ liệu nhạy cảm (NĐ 356/2025 Điều 4 khoản 1 điểm k, khoản 2); Luật 91/2025 Điều 4 khoản 1 điểm d và Điều 14 khoản 1–3, 5 quy định quyền xóa, ngoại lệ và xóa an toàn. NĐ 356 Điều 5 khoản 4: phản hồi trong 2 ngày làm việc, xử lý trong 20 ngày (30 ngày khi cần bên thứ ba). Dùng lineage customer_id→point IDs, tombstone chặn tra cứu ngay, outbox xóa idempotent ở mọi replica/cache và kiểm ghost; áp dụng lại tombstone khi restore. Erasure lag p99 race desktop là 0,094 s, ghost=0; đây là đo kỹ thuật trong lab, không đồng nghĩa hoàn thành toàn bộ nghĩa vụ xóa theo luật. VACUUM/optimizer dọn dữ liệu vật lý theo tiến trình, không tự bảo đảm chống khôi phục; cần chính sách backup, mã hóa và hủy an toàn. Chỉ giữ hồ sơ khi có căn cứ pháp luật (Điều 14 khoản 2, Điều 19, ví dụ phòng chống tội phạm), thông báo nếu không xóa vì lý do chính đáng; cách ly hồ sơ và loại vector khỏi index phục vụ thông thường nếu không còn căn cứ xử lý ở đó.
4. **Phân loại cấp độ an toàn hệ thống:** Đề xuất thiết kế theo yêu cầu tối thiểu của cấp độ 3, với giả định hệ thống tra cứu vector là thành phần của luồng phê duyệt giao dịch thẻ phục vụ khách hàng 24/7 và không chấp nhận gián đoạn ngoài kế hoạch (Điều 5 khoản 4 điểm c, Thông tư 09/2020/TT-NHNN). Tuy nhiên, nếu hệ thống phục vụ từ 10 triệu khách hàng trở lên, cần xem xét cấp độ 4 theo khoản 5 điểm b. Theo khoản 7, hệ thống gồm nhiều thành phần phải lấy cấp độ cao nhất của các thành phần. Do lab chưa cung cấp quy mô khách hàng và phân loại chính thức của hệ thống ngân hàng, cấp độ 3 chỉ là giả định thiết kế, không phải kết luận pháp lý. Cần xác minh hiệu lực hiện hành của thông tư và các văn bản sửa đổi trước khi triển khai production. Xếp vector là thông tin cá nhân và hạn chế truy cập (Điều 4, 8), mã hóa khi lưu/truyền, chống thất thoát; Điều 22 yêu cầu backup, lưu ngoài địa điểm và diễn tập restore; Điều 26 yêu cầu log tập trung, chống sửa; Điều 28/30 yêu cầu tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu và kiểm soát admin. Thêm Qdrant đồng nghĩa bổ sung inventory, phân cấp, monitoring, backup/restore, audit, đánh giá tác động và quy trình xử lý sự cố. Đối chiếu bản hiện hành trước triển khai.
5. **Rollback:** giữ đường Postgres/logic cũ đã kiểm chứng, shadow/canary, feature flag chuyển về baseline khi catch hoặc SLO giảm; đồng bộ tombstone cả hai đường. Mục tiêu đề xuất chuyển cờ dưới một phút, chưa diễn tập nên chưa có thời gian thực đo; không dùng exact toàn tập nếu vượt SLO.
6. **Giới hạn:** PaySim mô phỏng, Cohere là proxy văn bản; tập dữ liệu nhỏ vừa RAM, closed-loop che bớt đuôi latency. B2 đã lặp ba lượt desktop; B3b có ba build mỗi nhóm nhưng chỉ hai build mỗi nhóm cùng môi trường desktop. Chưa đo catch Qdrant và kiểm thử production; các phép đo A–C ban đầu và race cuối khác môi trường; không ngoại suy thành cam kết production.

Nguồn pháp lý: Luật 91/2025/QH15, NĐ 356/2025, TT 09/2020/TT-NHNN, `docs/LEGAL_NOTES.md`. Chưa rà soát đầy đủ mọi sửa đổi của thông tư và nghĩa vụ lưu trữ hồ sơ chuyên ngành.

## Ghi chú dùng AI 
ChatGPT và GitHub Copilot được sử dụng để hỗ trợ tổng hợp kết quả, tính toán, phân tích và chỉnh sửa báo cáo. Người học đã đọc, đối chiếu các số liệu với kết quả thực nghiệm và chịu trách nhiệm về nội dung báo cáo.
