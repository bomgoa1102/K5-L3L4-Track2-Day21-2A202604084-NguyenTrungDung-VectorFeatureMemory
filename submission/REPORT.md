# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Trung Dũng · MSSV: 2A202604084 · Mã học viên (`--team`): 2A202604084

Máy đo: Intel Core i5-1135G7, 8 CPU logic, RAM khoảng 15 GiB, Ubuntu 24.04.5 LTS; `compose.yaml`. Các container khác đã dừng khi đo.

## Phần A. Ngân sách SLO

**A1.** Ví dụ phân bổ ngân sách 100 ms: mạng 15 ms, kiểm tra/rule 15 ms, model 20 ms, tra vector 25 ms, ghi log 10 ms, dự phòng 15 ms. Đây là ngân sách thiết kế giả định, không phải số đo hay phép cộng chính xác của các p99 thành p99 toàn luồng. SLO p99 bảo vệ độ trễ đuôi: trung bình thấp có thể che các yêu cầu rất chậm; cần đo p99 toàn luồng riêng.

**A2.** Exact trên PaySim có p50 11,464 ms, p99 14,373 ms (`results/fraud.csv`, index=none); tại khoảng 70.119 hàng và một client, exact nằm trong ngân sách 25 ms. Nếu giả định chi phí tăng tuyến tính theo số hàng, ngưỡng sơ bộ là 70.119 × 25/14,373 ≈ 122.000 hàng; đây chỉ là ngoại suy, không phải ranh giới bắt buộc dùng ANN, vì tải, cache và phần chi phí cố định thay đổi. Cần đo lại ở quy mô và tải thực tế.

**A3.** `results/ramp.csv`, pg-hnsw/ef_search=40: đầu gối khoảng 4–8 client; QPS từ 2.034,9 (4) lên 2.170,9 (8) rồi 2.163,3 (16), trong khi p99 tăng 4,63 → 8,96 → 22,08 ms. Little: tại 8 client, 2.170,9 × 3,68/1.000 ≈ 7,99, gần 8; tại 16, 2.163,3 × 7,40/1.000 ≈ 16,01. Số replica lý thuyết cho 2.000 TPS là ceil(2.000/2.170,9)=1 tại mức 8 client và p99 8,96 ms; không có dự phòng sự cố hay biến thiên, nên chưa đủ để chốt quy mô production.

## Phần B. Index và đánh đổi

**B1.** Các điểm đầu tiên đạt recall ≥ 0,90 theo thứ tự tham số được sweep; cùng 8 client. Nguồn `results/sweep.csv`; biểu đồ `results/pareto.png`. Dung lượng PG là index, Qdrant là dung lượng đĩa collection nên không so trực tiếp.

| Engine | opt | Build s | Dung lượng MB | RAM MB | Tham số | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 77,4 | 371,1 | 880,6 | ef_search=20 | 0,9090 | 3.280,5 |
| pg-vchordrq | mặc định | 15,4 | 394,4 | 897,0 | probes=10 | 0,9089 | 1.929,2 |
| qd-int8 | mặc định | 18,1 | 755,0 | 298,1 | ef=64 | 0,9469 | 2.272,5 |

VectorChord build nhanh hơn 77,4/15,4 ≈ 5,03 lần; ở các điểm trên, QPS thấp hơn, còn độ nén, probes và phân vùng ảnh hưởng trade-off. Không đo halfvec, nên không suy ra mức tiết kiệm thực tế.

**B2.** `qd-int8 ef=64` đo ba lần (`results/sweep.csv`): QPS 2.272,5; 2.302,1; 2.306,1; recall đều 0,9469. Độ trải QPS 33,6 (khoảng 1,47% trung bình); khác biệt cỡ này chưa thuyết phục từ ba lượt. Đây không phải ngưỡng ý nghĩa thống kê tổng quát; cần lặp thêm và ngẫu nhiên hóa thứ tự khi so hai cấu hình.

**B3.** Trích `results/fraud.csv`; HNSW là lần build đầu tương ứng, k=10.

| index / build | tham số | recall | fill | catch@1% | AUC | p99 ms |
|---|---|---:|---:|---:|---:|---:|
| exact | none | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 14,373 |
| HNSW m=16 | ef=5 | 0,4733 | 0,5004 | 0,8716 | 0,9579 | 0,388 |
| HNSW m=16 | ef=40 | 0,9583 | 1,0000 | 0,8822 | 0,9773 | 0,544 |
| HNSW m=4 | ef=5 | 0,4125 | 0,5006 | 0,8394 | 0,9475 | 0,262 |
| HNSW m=4 | ef=40 | 0,7485 | 1,0000 | 0,8637 | 0,9671 | 0,346 |
| IVFFlat lists=265 | probes=1 | 0,8743 | 1,0000 | 0,8897 | 0,9775 | 0,420 |

**B3a.** ef=5 < k khiến số ứng viên có thể không đủ k, nên fill xấp xỉ 0,5 mà truy vấn vẫn thành công; theo dõi tỷ lệ trả đủ k và phân phối số hàng. **B3b.** So exact với m=16/ef=5, recall giảm 52,67 điểm phần trăm còn catch giảm 1,99 điểm; m=4/ef=10 giảm lần lượt 27,74 và 4,48 điểm ở lần build đầu. Lần hai của m=4/ef=10 cho recall 0,8033 và catch 0,8522, thể hiện dao động build đáng kể; không suy ra quan hệ tuyến tính. Đánh giá cả recall lẫn catch tại FPR cố định: các láng giềng mất đi không ảnh hưởng điểm gian lận như nhau. **B3c.** ANN giảm độ trễ và chi phí tra cứu ở quy mô lớn, đổi lấy sai số và chi phí index. Ngoại suy tuyến tính exact 100 triệu hàng từ phép đo trên cho khoảng 20,5 giây p99, chỉ là ước tính thô, không phải phép đo. **B3d.** Trôi phân bố có thể làm láng giềng cũ kém đại diện và giảm catch; cần đo theo cửa sổ thời gian, theo dõi drift và cập nhật dữ liệu mới. Tươi trong 2 s không tự bảo đảm không có drift.

## Phần C. Lọc chi nhánh và RLS

Nguồn `results/branch.csv`, k=10, ef=40; `foreign_rows=0` ở mọi dòng. Mỗi ô dưới là fill / recall / p99 ms.

| Chi nhánh (tỉ lệ) | Chế độ | Fill / recall / p99 | Planner |
|---|---|---|---|
| 1 (9.78%) | post-filter | 0.388 / 0.3807 / 1.047 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.0 / 0.9577 / 0.943 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.0 / 0.964 / 1.265 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.0 / 1.0 / 10.467 | btree bitmap + sort |
| 1 (9.78%) | rls | 0.388 / 0.3807 / 1.661 | HNSW index scan |
| 1 (9.78%) | rls-iterative | 1.0 / 0.9577 / 1.75 | HNSW index scan |
| 1 (9.78%) | qdrant | 1.0 / 0.9863 / 3.777 | qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors |
| 18 (1.04%) | post-filter | 0.047 / 0.0473 / 0.914 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.0 / 0.9397 / 6.328 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.0 / 0.9687 / 6.03 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.0 / 1.0 / 3.266 | btree bitmap + sort |
| 18 (1.04%) | rls | 0.047 / 0.0473 / 0.923 | HNSW index scan |
| 18 (1.04%) | rls-iterative | 1.0 / 0.9397 / 7.161 | HNSW index scan |
| 18 (1.04%) | qdrant | 1.0 / 1.0 / 2.66 | qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors |
| 95 (0.20%) | post-filter | 0.007 / 0.0067 / 0.61 | HNSW index scan |
| 95 (0.20%) | iterative-strict | 1.0 / 0.9167 / 47.024 | HNSW index scan |
| 95 (0.20%) | iterative-relaxed | 1.0 / 0.975 / 30.173 | HNSW index scan |
| 95 (0.20%) | exact-btree | 1.0 / 1.0 / 0.686 | btree bitmap + sort |
| 95 (0.20%) | rls | 0.007 / 0.0067 / 1.332 | HNSW index scan |
| 95 (0.20%) | rls-iterative | 1.0 / 0.9167 / 42.171 | HNSW index scan |
| 95 (0.20%) | qdrant | 1.0 / 1.0 / 1.976 | qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors |

**C1.** Ước tính đơn giản số ứng viên hợp lệ = 40 × share, sau đó chia k và chặn tại 1: khoảng 0,391; 0,0416; 0,008. Fill post-filter đo tương ứng 0,388; 0,047; 0,007; RLS tương tự. Ở chi nhánh 1%, thường có rất ít hoặc không đủ 10 kết quả. Không có dòng lạ không chứng minh hệ thống hữu ích: kết quả rỗng cũng vượt kiểm tra đó.

**C2.** Chi nhánh nhỏ nhất dùng HNSW với post-filter/RLS; exact-btree dùng bitmap btree + sort, recall 1,0. Ở chi nhánh 10%, exact-btree p99 10,467 ms. Có thể ưu tiên exact theo btree khi số hàng phù hợp nhỏ, ANN iterative cho chi nhánh lớn hơn, nhưng ngưỡng phải đo trên tải thực tế. **C3.** Ở nhánh nhỏ nhất, strict recall 0,9167/p99 47,024 ms; relaxed 0,9750/30,173 ms ở lần đo này. Relaxed có thể trả ứng viên không đúng thứ tự khoảng cách: nếu quên sắp xếp lại bên ngoài bằng khoảng cách thực trước khi lấy top-k, giao diện có thể xếp một giao dịch xa hơn lên trước giao dịch gần hơn; phép LIMIT hoặc xử lý chỉ vài vị trí đầu có thể chọn sai tập top-k và làm sai điểm gian lận. Cần dùng CTE MATERIALIZED để thu ứng viên rồi ORDER BY khoảng cách ở truy vấn ngoài. Một lần đo không đủ chứng minh relaxed luôn nhanh hơn.

**C4.** `results/leak-*.json`: pass nghĩa là kết quả khớp kỳ vọng thử nghiệm, kể cả tình huống cố ý gây rò; không có nghĩa mọi đường đều an toàn.

| Phép thử | Số dòng | Dòng khác chi nhánh | Ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

Bốn đường lách và CI: (1) session pool: dùng `SET LOCAL` trong transaction, reset khi trả connection; CI tái sử dụng kết nối qua hai branch và kiểm không lộ. (2) View owner: dùng `security_invoker=true`, không cấp quyền bypass; CI truy vấn view với analyst ở hai branch và đếm foreign. (3) SECURITY DEFINER: ưu tiên INVOKER, hạn chế quyền owner và audit; CI gọi hàm dưới role thường và xác nhận không có foreign. (4) BYPASSRLS/owner: tách role đặc quyền khỏi đường ứng dụng, `FORCE ROW LEVEL SECURITY` cho owner khi phù hợp; superuser/BYPASSRLS vẫn bypass. CI kiểm role ứng dụng không có bypass, không sở hữu bảng và không thể SET ROLE sang role đặc quyền.

**C5.** Qdrant dùng filtered HNSW ở branch 1 và payload scan exact ở branch 18, 95; `plan` ghi ngưỡng ước khoảng 2.560 vector. Gateway phải xác thực danh tính, tự gắn filter branch từ claim đáng tin và không cho client bỏ hoặc thay filter; cần kiểm mọi đường truy cập, bảo vệ Qdrant khỏi truy cập trực tiếp, và chấp nhận chi phí vận hành, kiểm thử gateway.

## Phần D. Cuộc đua

`results/leaderboard.csv`, lượt duy nhất 2A202604084: qd-int8, build mặc định, ef=64, QPS 1.782,1; p99 21,74 ms; recall 0,9504; ghost 0; write_ratio 0,996; insert lag p99 0,143 s; erasure lag p99 0,148 s; lỗi 0; `slo_met=true`. Xem thêm `results/race-*.json`. Lượt này chưa bảo đảm kết quả khi giảng viên chạy lại.

1. Qdrant int8 tại ef=64 đạt recall 0,9469 trên Cohere (`sweep.csv`), vượt 0,90 trong phép đo đó.
2. Ba lượt sweep ef=64 cho 2.272,5–2.306,1 QPS ở 8 client, cho thấy có dao động (`sweep.csv`).
3. Ramp pg-hnsw cho thấy 16 client p99 22,08 ms, gần ngân sách, nên cần kiểm trực tiếp dưới tải ghi/xóa (`ramp.csv`).
4. Qdrant tại nhánh 1% có fill 1,0 và recall 1,0 trong thử lọc (`branch.csv`), nhưng phải bảo đảm filter ở tầng dịch vụ.
5. HNSW m=16 ef=5 có fill 0,5004 và recall 0,4733 (`fraud.csv`); không thể chọn cấu hình chỉ theo tốc độ. Đây là phép thử PaySim, không chứng minh catch của Qdrant trên Cohere.

## Phần E. Memo kiến trúc cho hội đồng rủi ro — bản dự thảo cần duyệt

**Hướng đề xuất:** kết hợp Postgres làm nguồn dữ liệu và Qdrant làm chỉ mục tra cứu, với kiểm soát phân quyền tại dịch vụ. Lượt race đạt p99 21,74 ms và 1.782,1 QPS ở recall 0,9504; phép branch Qdrant ở chi nhánh 1% đạt fill 1,0. Catch@1% cho cấu hình Qdrant này **chưa được đo**; số 0,8915 là exact trên PaySim, không được gán cho Qdrant. Đây là thiếu bằng chứng so với rubric: lệnh `lab.py fraud` chỉ hỗ trợ none/HNSW/IVFFlat trong Postgres, còn Cohere dùng cho Qdrant là vector văn bản không có nhãn gian lận. Để có số thực sự tương ứng cần một phép đánh giá Qdrant trên cùng tập PaySim có nhãn, cùng chia theo thời gian và cùng cách tính điểm/FPR; bộ lệnh được giao chưa hỗ trợ trực tiếp. Do quy định chỉ `lab.py` sinh `results/`, không tự tạo hoặc sửa số liệu để điền vào báo cáo.

Gateway xác thực branch và bắt buộc filter, chặn truy cập trực tiếp Qdrant. Thử nghiệm đã phơi bày rò qua session pool, view owner, SECURITY DEFINER và BYPASSRLS; cần kiểm thử CI và audit quyền. Vẫn có rủi ro thiếu filter hoặc đồng bộ dữ liệu và xóa giữa hai hệ thống.

Dữ liệu giao dịch thuộc phạm vi dữ liệu nhạy cảm được nêu tại NĐ 356/2025/NĐ-CP Điều 4 khoản 1 điểm k; Luật 91/2025/QH15 Điều 14 quy định các trường hợp và điều kiện xóa. Cần dùng lineage theo customer_id để tìm và xóa trên các bản sao, xác nhận không còn truy vấn thấy. Lượt race đo erasure lag p99 0,148 s, không đo thời gian xử lý toàn bộ yêu cầu hay xóa vật lý khỏi backup; không thể so trực tiếp với thời hạn thủ tục 20 ngày nêu tại NĐ 356 Điều 5 khoản 4. VACUUM/optimizer không tự chứng minh đã xóa an toàn khỏi đĩa và backup. Trong phương án tham khảo, khi chưa có căn cứ giữ lại cụ thể được phê duyệt, áp dụng quy trình xóa cả dữ liệu nguồn và vector liên quan; không tự viện dẫn ngoại lệ để giữ lại. Nếu xuất hiện yêu cầu lưu giữ có căn cứ pháp lý, bộ phận phụ trách phải xác định và ghi nhận điều khoản, phạm vi, thời hạn lưu giữ và quyết định xử lý vector riêng trước khi thực hiện. Đây là giả định thiết kế, không phải kết luận rằng một ngoại lệ lưu giữ cụ thể đang áp dụng.

Về quy trình yêu cầu xóa, theo ghi chú lab về Luật 91/2025 Điều 14 và NĐ 356/2025 Điều 5 khoản 4: tiếp nhận và xác minh yêu cầu, phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày; nếu cần bên xử lý hoặc bên thứ ba tham gia thì 30 ngày, và được gia hạn tối đa một lần không quá 20 ngày có nêu lý do. Luật Điều 14 khoản 2 dẫn các trường hợp xử lý không cần đồng ý tại Điều 19, trong đó có phòng chống tội phạm và vi phạm pháp luật; không thể suy ra mọi hồ sơ gian lận hoặc vector đều được giữ. Phải đánh giá điều kiện cụ thể, ghi nhận căn cứ và phạm vi; nếu không xóa được vì lý do chính đáng thì thông báo cho chủ thể theo Điều 14 khoản 5. Khi xóa, Điều 14 khoản 3 yêu cầu biện pháp an toàn ngăn khôi phục trái phép: kiểm tra cả chỉ mục, bản sao và backup theo chính sách. Các văn bản gốc: [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) và [NĐ 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160); diễn giải chi tiết trong bài dựa trên `docs/LEGAL_NOTES.md`.

Theo ghi chú lab về TT 09/2020/TT-NHNN, cần xét phân loại thông tin và cấp độ hệ thống (Điều 4–5), kiểm soát lưu trữ (Điều 8), sao lưu/khôi phục (Điều 22), log (Điều 26), tài khoản và phân quyền (Điều 28, 30); triển khai hệ thống mới phải có kiểm thử, phê duyệt thay đổi và phương án khôi phục. Phương án tham khảo giả định vector vẫn có thể liên kết với khách hàng, nên xử lý như thông tin cá nhân về giao dịch, áp dụng kiểm soát truy cập, mã hóa khi lưu và khi truyền, và audit truy cập. Giả định bước tra cứu thuộc hệ thống phê duyệt thẻ phục vụ khách hàng liên tục 24/7, không chấp nhận ngừng ngoài kế hoạch; theo tiêu chí tóm tắt tại Điều 5 khoản 4 điểm c, thiết kế theo tối thiểu cấp độ 3. Cấp độ thực tế phải được xác định cho toàn hệ thống và có thể cao hơn. Theo các yêu cầu cấp độ 3 được nêu trong ghi chú lab: sao lưu tự động trong 24 giờ, đưa bản sao ra nơi khác chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục hằng năm; log tập trung 3 tháng trực tuyến và sao lưu 1 năm; kiểm soát tài khoản dịch vụ và quản trị, phân quyền tối thiểu, kiểm thử và phê duyệt trước khi đưa thêm Qdrant vào production. Đây là giả định cho bài tập; hiệu lực và các sửa đổi của Thông tư 09/2020 chưa được kiểm chứng trong bài.

Rollback dự kiến: chuyển gateway về đường truy vấn trước đó, ngừng ghi vào index mới sau khi đảm bảo đồng bộ và đối soát. Thời gian rollback chưa được đo; cần diễn tập và đặt mục tiêu riêng theo yêu cầu nghiệp vụ. Mốc tối đa 4 giờ trong ghi chú lab liên quan hệ thống dự phòng thay hệ thống chính, không phải số đo hay cam kết thời gian rollback chỉ mục. Giới hạn: PaySim mô phỏng; Cohere là proxy Wikipedia, không phải giao dịch; closed loop có thể che độ trễ hàng đợi; 100K vector phù hợp RAM không đại diện quy mô thực.

## Ghi chú dùng AI

Đã dùng Codex (OpenAI) chạy các lệnh đo, tổng hợp kết quả và soạn dàn ý bài report. Người làm đã đối chiếu lại số liệu, lập luận và căn cứ pháp lý