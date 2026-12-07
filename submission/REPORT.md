# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Đắc Duy (2A202603604) · Máy: Colab T4 (fp16) · Adapter: live do nhóm train (`adapters/n21-lora`)
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-DoDacDuy-2A202603604-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1AswCPc_syp4uu8G-bNQZ62hsVREbS8jh (`n21-lora-adapter.zip`, `n21-Q4_K_M.gguf`) · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra cấu trúc bài nộp, chạy `verify.py`, rà soát số liệu)

## 1 · Mask audit
Chỉ quyết định cuối cùng của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) được tính loss (`37 / 1194` token trên `A-0002` bước 3/4, trung bình `3.08%` trên toàn tập train `34,400 / 1,118,648` token). Toàn bộ system prompt, mô tả tool, tin nhắn user, các lượt trước và đặc biệt là `<tool_response>` đều bị loại khỏi loss (`tool_results_supervised = False`) vì kết quả tool là phản hồi của môi trường, không phải hành động của model; đồng thời prompt lúc inference là prefix khớp hoàn toàn với chuỗi train (`prompt_alignment = True`).

## 2 · Train
Config: `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8`, `max_length=1536`, `seed=21`, contract `tool` (`10,092,544 / 606,142,464` tham số trainable, `1.67%`) · rows: `1040` (từ `1058` trajectories → `782` sau lọc verdict PASS → `727` sau khử trùng, tách theo `task_id`, không trùng `60` task dev) · thời gian: `12.6` phút (`753.3s` trên Tesla T4 fp16, `130` steps).
Training loss giảm mạnh từ `0.6452` (step 5) xuống `0.0044` (step 130), cho thấy adapter khớp tốt chuỗi token đích trên tập train; tuy nhiên không dùng loss để kết luận chất lượng vì loss thấp vẫn có thể overfit hoặc hỏng khi tương tác nhiều bước trên tập dev unseen, nên phải đánh giá bằng `pass^k` trên tập dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (`k = 3`, `60` task/contract, `temperature = 0.7`, tất cả nhãn `live`)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (`base-tool-few`; `zero` chỉ đạt `0.07`) | 0.25 | 13025 |
| adapted | zero (`adapted-tool-zero`) | 0.9833 (`0.98`) | 3406 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.1833 → 0.2833 (`+0.10`) | 1746 → 1398 |

Kết luận: LoRA SFT thắng vượt trội prompt mạnh nhất của base (`base-tool-few`) trên contract `tool`, tăng `pass^3` từ `0.25` lên `0.9833` (đồng thời `pass^1` tăng `0.30 → 0.99`) và giảm chi phí xuống còn `3406` token/task giải được (ít hơn `3.8×` so với `13025`, do bỏ được few-shot prompt `1914 → 1055` prompt tok/call và giảm số lượt hỏng). Trên contract không được train (`sql`), model không bị regression mà còn cải thiện (`pass^3`: `0.1833 → 0.2833`, tỉ lệ đúng format `0.67 → 0.97`).

## 4 · Export (30 dev tasks đầu, `k = 3`, `llama-server --jinja`, RTX 3050 Ti Vulkan)
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 30 task) | — | 0.9667 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.90 |

Export sang `n21-f16.gguf` và lượng tử hóa `n21-Q8_0.gguf` (giảm gần 2× dung lượng) không làm mất điểm so với bản HF trước export (`pass^3 = 1.00` so với `0.9667` trên cùng 30 dev tasks, `format = 1.00`; chênh nhỏ do sampling `temperature = 0.7`); trong khi `n21-Q4_K_M.gguf` (`396.7 MB`) giảm `pass^3` xuống `0.90` (`pass^1 = 0.9556`), nên `Q8_0` là điểm cân bằng tốt nhất. Chat template (`4168` ký tự) đã được nhúng sẵn trong GGUF (`template_in_gguf = true`) và chạy khớp qua `llama-server --jinja`.

## 5 · Điều chúng tôi chưa chắc
Phép đo CP3 thực hiện trên `60` dev task mỗi contract (`30` dev task cho round-trip CP4) với `k = 3` ở một cấu hình sinh (`temperature = 0.7`) và một seed huấn luyện (`seed = 21`) nên chưa đo được phương sai giữa nhiều seed. Quá trình train/compare (CP2–CP3) chạy trên Colab Tesla T4 (`fp16`), còn bước round-trip GGUF (CP4) chạy trên máy local RTX 3050 Ti (Vulkan, `ctx=16384`), và kiểm tra regression mới chỉ phủ contract `sql` của LogiX chứ chưa đo năng lực hội thoại tổng quát ngoài miền.
