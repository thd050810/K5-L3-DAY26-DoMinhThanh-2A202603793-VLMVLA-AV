# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Đỗ Minh Thành
- MSSV: 2A202603793
- Repo: https://github.com/thd050810/K5-L3-DAY26-DoMinhThanh-2A202603793-VLMVLA-AV

Số đo lấy từ `src/av/results.json` và `src/av/results/*.csv`. Mọi kết quả là mô phỏng trên AI20K-AV-SIM (ToyVLM tiêm lỗi, người lái expert, giao thông kịch bản). Mỗi ô: tới đích / va chạm (trên 5 seed), takeover/lần (trung bình). Tuning và eval mỗi bên 5 seed, n nhỏ nên chênh 1 seed chưa chắc là khác biệt thật.

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | "Mình đoán tau khoảng 0.3-0.4 là hợp lý: tau thấp thì takeover nhiều nhưng an toàn, tau cao thì ít takeover nhưng lỗi confident lọt qua vì các samples đồng thuận, uncertainty gate không bắt được." | Tuning: τ=0,2 → 5/0, 8,4 takeover; τ=0,4 → 4/0 (1 timeout), 7,8; τ=0,6 và τ=∞ → 5/0, 5,6. AUROC `confident` = 0,30. | Một nửa đúng | Phần cơ chế đúng (gate không thấy lỗi `confident`, AUROC 0,30 < 0,5). Phần "τ 0,3–0,4 hợp lý" sai: τ=0,6 gần như trùng τ=∞ (0 trigger uncertainty), và "τ cao thì lọt lỗi" không thành va chạm vì guard đã chặn phía sau. |
| B | "Mình đoán guard chỉ kiểm hợp đồng sẽ để lọt lỗi confident như lane bị chiếm hoặc TTC thấp; thêm lane_occupied và ttc thì va chạm giảm rõ nhưng số takeover tăng." | `contract` 3/2 va chạm, 1,2 takeover; `lane` 5/0, 5,6; `lane_ttc3` 5/0, 5,6; `lane_ttc4.5` 5/0, 6,4. | Phần lớn đúng | Va chạm giảm từ 2 xuống 0 đúng như dự đoán. Takeover tăng (1,2 → 5,6) nhưng chủ yếu do thêm `lane`; thêm TTC gần như không tăng thêm trừ ngưỡng 4,5. |
| C | "Mình đoán latency cao mà không có cổng tuổi thì kế hoạch cũ bị áp dụng và kết quả xấu hơn; cổng stale chặn được kế hoạch cũ nhưng làm takeover tăng." | Độ trễ 2 s: tắt 4/1, bật 5/0. Độ trễ 1 s: tắt 5/0, bật 4/1 (tuning) và 3/0 + 2 timeout (eval), takeover_frac 0,84–0,85. | Đúng một phần | Đúng ở 2 s; ở 1 s cổng bật còn *tệ hơn* tắt vì liên tục từ chối đề xuất cũ → người lái giữ vô lăng 85% số bước. Ở ≤0,5 s hai cột trùng hệt nhau. |
| E | "Mình đoán resume quay lại kế hoạch cũ có thể đã lỗi thời nên rủi ro hơn; replan an toàn hơn nhưng phải chờ VLM nên người giữ lái lâu hơn, takeover_frac cao hơn." | Eval, ép bận: replan 5/0, 7,8 takeover, frac 0,41; resume 5/0, 12,6 takeover, frac 0,48. Vắng: replan 8,4 / 0,44; resume 12,6 / 0,49. | Sai ở vế sau | `resume` *không* làm va chạm nhiều hơn (đều 0) mà gây nhiều takeover hơn và `takeover_frac` cao hơn, ngược dự đoán "replan giữ người lâu hơn". Lý do ở mục 3. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5/0, 5,6 | 5/0, 5,6 | 4/0 (1 timeout), 7,8 | 5/0, 8,4 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 3/2, 0,0 | 3/2, 1,2 | 5/0, 5,6 | 5/0, 5,8 | 5/0, 5,6 | 5/0, 6,4 |

- τ được chọn: 0,6 (rẻ nhất mà vẫn 5/5 ở tuning). Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 7,0.
- Guard được chọn: `lane`. Trên 5 seed eval: tới đích 4/5, va chạm 1/5, takeover/lần 5,6. (Tuning là 5/0 nhưng eval có 1 va chạm: đây là bằng chứng chọn trên 5 seed có thể không khái quát; tôi giữ nguyên lựa chọn đã làm trước khi xem eval, không đổi sau.)
- AUROC của độ bất đồng K mẫu (`tau.info`): chung 0,57; lỗi `unsure` 0,86; lỗi `confident` 0,30. Với `unsure`, các mẫu bất đồng nên `vote_uncertainty` cao → cổng bắt được. Với `confident`, cả K mẫu cùng chọn một hành động sai nên độ bất đồng ≈ 0, thậm chí còn thấp hơn đề xuất bình thường (AUROC < 0,5), nên cổng τ không thể bắt.
- Guard bắt được lỗi `confident` vì nó kiểm *thế giới* thay vì kiểm độ tự tin của VLM: `lane_occupied` thấy xe ở làn đích, `ttc` thấy sắp đâm. Với `contract`/`none` va chạm là 2/5; thêm `lane` còn 0/5 ở tuning.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Mỗi ô: tới đích / va chạm / timeout, takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5/0/0, 7,6 | 5/0/0, 7,6 | 5/0/0, 8,4 | 5/0/0, 8,4 |
| 0,5 s | 4/0/1, 7,8 | 4/0/1, 7,8 | 4/1/0, 7,2 | 4/1/0, 7,2 |
| 1 s | 5/0/0, 4,6 | 4/1/0, 12,8 | 5/0/0, 4,6 | 3/0/2, 16,8 |
| 2 s | 4/1/0, 2,8 | 5/0/0, 1,0 | 4/1/0, 3,2 | 5/0/0, 1,0 |

- Độ trễ nào cổng tuổi bắt đầu đổi kết quả: từ 1 s (với `STALE_S` = 1,5 s thì ở ≤0,5 s hai cột giống hệt nhau, 0 lần từ chối `stale`). Ở 1 s có 12,4 lần `stale` mỗi lượt (tuning).
- Cái giá: `takeover_frac` 0,29 → 0,84 ở 1 s và 0,26 → 0,96 ở 2 s; thời gian tới đích 49,4 s → 58,2 s (1 s), 50,3 s → 56,0 s (2 s). Ở 2 s gần như người lái toàn bộ, 0 lỗi chạy ra đường nhưng VLM thực tế không còn lái.
- Cơ chế: đề xuất được tạo từ quan sát cũ latency giây trước; cộng thời gian chạy plan, tuổi quan sát vượt `STALE_S` nên guard từ chối liên tục, hand-back rồi lại đề xuất mới, lại cũ → vòng lặp takeover. Ở 1 s cổng bật lại tệ hơn tắt vì ngưỡng nằm đúng vùng đề xuất vừa bị coi là cũ, trong khi bản thân đề xuất cũ đó chưa chắc nguy hiểm.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval. Takeover ép 2 s. "bận" = `busy`, "vắng" = `quiet`.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 4/1/0 | 7,2 | 2,2 |
| bận | replan | 5/0/0 | 7,8 | 2,4 |
| bận | resume | 5/0/0 | 12,6 | 8,4 |
| vắng | replan | 5/0/0 | 8,4 | 2,4 |
| vắng | resume | 5/0/0 | 12,6 | 8,2 |

- So `resume` với `replan`, có đối chứng không ép: `resume` tăng takeover 7,8 → 12,6 (bận) và 8,4 → 12,6 (vắng), reject sau hand-back 2,4 → 8,4; `takeover_frac` 0,41 → 0,48. Đối chứng không ép (7,2 takeover, 1 va chạm) cho thấy bản thân việc ép takeover không làm tăng số takeover tự nhiên; chênh là do `handback`. Kết quả an toàn (đích/va chạm) không tách được giữa hai cách với n=5.
- Cơ chế: `resume` trả lại kế hoạch lưu từ *trước* takeover; sau 2 s người lái, thế giới đã đổi nên plan cũ bị guard từ chối (`r_stale` 5,2 mỗi lượt), mỗi lần từ chối là một takeover mới → lặp. `replan` bỏ plan cũ và gọi VLM lại nên ít bị từ chối. Ít takeover hơn chưa chắc an toàn hơn: nó cũng có thể do guard lỏng hơn; ở đây `replan` ít takeover hơn mà an toàn tương đương, nhưng đó là kết luận trên 5 seed.
- Dữ liệu (`frames.csv`): 971 khung, 366 khung takeover (≈ 38%), 7 đoạn. Nhãn `authority` / `is_takeover` có thể dùng làm tín hiệu: khung do người lái là hành vi expert để bắt chước, khung do policy lái và bị người can thiệp thì là ví dụ lỗi; sổ quyền ghi đúng một dòng mỗi bước mô phỏng. Rủi ro: dữ liệu takeover chỉ xuất hiện *sau khi* guard/τ kích hoạt, nên bị lệch chọn (selection bias) theo đúng các luật ta đặt, và học từ chúng có thể dạy policy "nhường" thay vì tránh lỗi.

## 4. Giới hạn

1. Hệ 2 (ToyVLM tiêm lỗi): lỗi `unsure`/`confident`/`contract` do mô phỏng sinh với `fault_rate` đặt sẵn; phân tách lỗi sạch này làm AUROC 0,86 / 0,30 trông rõ hơn so với VLM thật, nơi lỗi tự tin và bất định lẫn nhau.
2. Người lái (expert script): người luôn đúng và nhận lái tức thì, không có thời gian phản ứng, mất tập trung; nên takeover là "miễn phí" về an toàn và các kết luận về `takeover_frac` thấp hơn thực tế.
3. Cảm biến và giao thông kịch bản: giao thông theo kịch bản, cảm biến không nhiễu; guard `lane`/`ttc` đọc trạng thái hoàn hảo nên có thể bắt được lỗi mà guard thật (từ cảm biến nhiễu) bỏ sót.
4. Độ trễ đặt sẵn: độ trễ là hằng số 0,25–2 s, không có đuôi/jitter; điểm lật ở 1 s phụ thuộc vào `STALE_S` = 1,5 s đặt tay và 5 seed mỗi bên, nên không nên coi 1 s là ngưỡng tổng quát.

## Ghi nhận hỗ trợ

Dùng Claude (Claude Code) để hỗ trợ viết code cho các TODO và hỗ trợ viết báo cáo này. Tôi đã đọc, kiểm tra và chịu trách nhiệm về nội dung cuối cùng. Không dùng bạn học hay tài liệu ngoài tài liệu lab.
