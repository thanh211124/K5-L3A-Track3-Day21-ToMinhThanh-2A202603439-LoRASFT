# LAB 21 · Báo cáo (1 trang)

- Nhóm: Tô Minh Thành (cá nhân, 2A202603439) · Máy: laptop RTX 3050 4GB (train + eval HF trên GPU, llama-server trên CPU) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen3-0.6B
- Repo: K5-L3A-Track3-Day21-ToMinhThanh-2A202603439-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
- Link adapter / GGUF: https://huggingface.co/thanh143/lab21-qwen3-0.6b-logix-lora
https://huggingface.co/thanh143/lab21-qwen3-0.6b-logix-gguf
- Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): dựng môi trường, chạy script, soạn nháp nhận xét

## 1 · Mask audit
Ở mode `decision`, chỉ 37 / 1194 token (3.1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng. System prompt, câu hỏi của user, các tool call trước đó và mọi `<tool_response>` bị loại (label = -100). Tool result là output của database chứ không phải của model, nên nếu tính loss trên nó thì model sẽ học tự bịa observation. Prompt lúc inference là prefix của text train (True). Còn nếu render cả trajectory thì chỉ 1/4 lượt có prefix đúng, vì template Qwen3 bỏ `<think></think>` ở các lượt assistant cũ. Đó là lý do mỗi quyết định được tách thành một dòng.

## 2 · Train
Config: r=16, α=32, all-linear (10.09M tham số train, 1.67%), lr 2e-4 cosine, 10 warmup steps, 1 epoch, effective batch 8 (batch 1 × accum 8, vì batch 2 tràn VRAM 4GB), bf16, seed 21 · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định, split theo `task_id`, dev không vào train) · thời gian: 16.7 phút.
Loss giảm từ 0.68 (step 5) xuống khoảng 0.002–0.006 ở cuối. Loss thấp như vậy chỉ cho thấy model đã thuộc định dạng của 3.1% token được supervise trên dữ liệu train. Nó không nói model có gọi đúng tool, đúng thứ tự trên task dev chưa thấy hay không, nên tôi không dùng loss để kết luận mà dùng pass^k ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, temperature 0.7, cùng task IDs cho mọi run.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13706 |
| adapted | zero | 0.95 | 3450 |
| regression: contract còn lại (SQL) | base → adapted | 0.15 → 0.40 | |

(base zero-shot: pass^k 0.08, 14468 tokens / solved.)

Kết luận: trên contract A (tool-call), adapter zero-shot thắng rõ prompt mạnh nhất của base (few-shot): pass^3 tăng từ 0.27 lên 0.95. Số token cho mỗi task giải được giảm khoảng 4 lần, vì prompt không còn ví dụ (1055 so với 1918 token/call) và ít lượt hỏng hơn. Lỗi còn lại của adapted chủ yếu là không đổi trạng thái xe (3/180 lượt). Ở base few, lỗi phổ biến nhất cũng là không đổi trạng thái xe (23 lượt), sau đó là chưa huỷ lô và huỷ mà không gọi `get_shipment` trước.
Regression: contract B (SQL, không được train) không bị hỏng mà còn tăng 0.15 → 0.40. Theo `results/*-sql-few.json`, phần lớn mức tăng đến từ định dạng: base hỏng format ở 60/180 lượt (format 0.67), adapted có format 1.00. Tôi đoán adapter làm model bỏ thói quen "suy nghĩ" dài và trả lời gọn đúng một khối, nhưng tôi chưa kiểm chứng giả thuyết này. Trên các câu SQL đúng format, độ chính xác ngữ nghĩa vẫn thấp (nhiều lượt lệch kết quả), nên không thể nói adapter dạy được SQL.

## 4 · Export
Chạy lại 30 task dev đầu tiên, k = 3, `llama-server --jinja` (build b12977, CPU).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.93 |

f16 và Q8_0 giữ nguyên điểm so với trước export. Q4_K_M mất một ít (pass^1 0.98, pass^k 0.93), tức có task hỏng ở ít nhất một trong 3 lượt sau khi lượng tử hoá 4-bit. Chat template nằm trong GGUF (4168 ký tự, `template_in_gguf: true`) và đã gửi `enable_thinking=false`. Prompt token/call qua llama-server (1033) hơi khác HF (1055), cho thấy template trong GGUF render không giống hệt từng token, nhưng không làm mất điểm.

## 5 · Điều chúng tôi chưa chắc
- Chỉ một seed train (21), một lần chạy eval mỗi cấu hình, k = 3, 60 task mỗi contract. Chênh 0.27 → 0.95 đủ lớn để tin, nhưng chênh nhỏ (ví dụ Q4_K_M 0.93 so với 1.00 trên 30 task, tức 2 task) có thể chỉ là nhiễu sampling ở temperature 0.7.
- Export chỉ đo 30 task đầu, nên điểm "trước export" ở đó là 1.00 chứ không phải 0.95 như trên cả 60 task.
- Dev task cùng phân phối sinh với train (cùng thế giới LogiX, cùng 5 luật), nên 0.95 đo khả năng tổng quát trong phân phối chứ không phải ngoài phân phối.
- Kết quả regression SQL tăng là do định dạng; tôi chưa tách riêng để xem adapter có thay đổi độ chính xác SQL khi format đã đúng hay không.
- HF eval chạy trên GPU (bf16), GGUF chạy trên CPU, nên tốc độ và một phần số token không so trực tiếp được.
