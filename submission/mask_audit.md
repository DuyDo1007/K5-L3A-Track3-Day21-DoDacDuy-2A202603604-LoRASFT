# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mẫu `A-0002` (quyết định 3/4), toàn bộ system prompt, định nghĩa tool, yêu cầu người dùng, các lượt gọi tool trước đó, toàn bộ khối `<tool_response>...</tool_response>` và thẻ `<think>\n\n</think>` đều bị loại khỏi loss; chỉ đúng quyết định cuối cùng `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>` được tính loss (`37 / 1194` token, chiếm `3.1%`). Tool result tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ môi trường/hệ thống chứ không phải hành động do model sinh ra — nếu tính loss lên tool result, model sẽ học thuộc hoặc tự bịa đầu ra của môi trường thay vì học cách gọi tool dựa trên ngữ cảnh. Khi dùng chế độ `everything`, cả `1194 / 1194` token (bao gồm prompt hệ thống và tool response) đều mang loss nên tín hiệu học trên quyết định thực sự bị pha loãng rất mạnh (`37` token bị lấn át bởi `1157` token ngữ cảnh). Ngoài ra, tách mỗi quyết định thành một dòng đảm bảo prompt lúc inference luôn là prefix khớp hoàn toàn với text huấn luyện (`prompt_alignment = True`), tránh lệch phân phối giữa train và eval.
