# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Tuấn Đăng (cá nhân) · Máy: Colab T4 (CP2, CP3) + Mac M2 8 GB (CP1, CP4) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TranTuanDang-2A202603618-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1NQ8vc700Obw_UCeqSGhPDskxxPXW5a5C?usp=drive_link (adapter: `n21-lora/`; GGUF: `out/n21-f16.gguf` giống hệt bản đã chấm, `out/n21-Q4_K_M.gguf` quantize trên Colab nên khác byte với bản chấm trên Mac; Q8_0 trên Drive bị lỗi khi copy, không dùng, tạo lại bằng `python steps/4_export.py --adapter adapters/n21-lora`) · Công cụ AI đã dùng: Claude (Claude Code), dùng để đọc code, gỡ lỗi Colab (OOM) và soạn nháp nhận xét. Số liệu lấy nguyên từ `results/`.

## 1 · Mask audit
Ở mode `decision`, chỉ 37 / 1194 token (3.1%) mang loss, đúng một lời gọi `assign_vehicle` và `<|im_end|>`. System prompt, câu người dùng, các lượt trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là lời của database chứ không phải của model; train lên nó là dạy model tự bịa observation. Mode `everything` đẩy số token mang loss lên 1194 (100%) và làm tín hiệu của quyết định bị lấn át.

## 2 · Train
Config: r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8, fp16 trên Colab T4 · rows: 1040 (1058 → 782 sau verdict → 727 sau khử trùng → 1040 dòng quyết định, tách theo `task_id`) · thời gian: 11.7 phút (130 step, 10,092,544 tham số train = 1.67%).
Loss giảm từ 0.645 (step 5) xuống 0.0049 (step 130): model đã thuộc định dạng tool call trên dữ liệu train. Nhưng loss chỉ tính trên khoảng 3% token của task train, nên không cho biết model có gọi đúng tool, đúng thứ tự và để lại đúng state DB trên task dev không. Vì vậy không dùng loss để kết luận; câu trả lời là pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.93 | 3492 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.32 | |

(60 dev task tool-call, cùng task IDs cho mọi run; base zero-shot chỉ đạt 0.07 nên few-shot là baseline.)

Kết luận: trên contract tool-call, adapter với prompt zero thắng prompt tốt nhất của base (few-shot, 4 ví dụ): pass^3 0.25 → 0.93, và tốn khoảng 4 lần ít token hơn cho mỗi lượt giải được (prompt 1052 thay vì 1917 token/call, gần như không có lượt hỏng). Cả hai bên đều 100% đúng format, nên base thua ở quyết định (chọn tool, thứ tự, luật vận hành) chứ không ở cú pháp. Contract SQL không được train không bị hỏng mà còn tăng (0.17 → 0.32, format 0.67 → 1.00). Giả thuyết của mình là adapter dạy model trả lời gọn và dừng đúng chỗ, nhưng điều này chưa được kiểm chứng. Cái giá: 11.7 phút train trên T4, và adapter chỉ phục vụ contract này.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

(30 dev task đầu, k = 3, cùng task IDs; HF là `adapted-tool-zero` lọc về đúng 30 task đó.)

Export sang f16 và Q8_0 không làm mất điểm (1.00 so với 0.97, chênh 1 task, nằm trong nhiễu sampling và khác backend). Q4_K_M giảm còn 0.90 (3/30 task có ít nhất một lượt hỏng), đổi lại file nhỏ hơn 3 lần so với f16. Chat template có nằm trong GGUF (4168 ký tự) và `llama-server --jinja` dùng chính template đó; format vẫn 1.00 ở mọi file.

## 5 · Điều chúng tôi chưa chắc
- Chỉ một seed train, 60 dev task, k = 3: chênh 0.15 ở regression SQL tương đương khoảng 9 task, chưa đủ để khẳng định adapter thật sự làm SQL tốt hơn.
- CP3 chạy với `--batch 8` vì batch 16 bị OOM trên T4 ở run few-shot; batch size ảnh hưởng seed sampling, nên số có thể hơi khác người chạy batch 16.
- CP3 chạy trên Colab T4 (HF, fp32), còn CP4 chạy trên Mac M2 (llama.cpp, Metal), chỉ trên 30 task. f16 > HF có thể do khác backend hoặc sampling, không phải export làm model tốt lên.
- Loss train rơi rất sớm về ~0.005, có dấu hiệu model thuộc lòng dữ liệu train; dev vẫn cao, nhưng chưa thử trên task phân phối khác.
- Bộ chấm chỉ tốt bằng checker v3; chưa đọc tay các lượt PASS của adapter.
