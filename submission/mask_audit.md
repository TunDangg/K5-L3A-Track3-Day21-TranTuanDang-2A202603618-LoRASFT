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

Ở mode `decision`, chỉ 37 / 1194 token (3.1%) mang loss: đúng một lời gọi `assign_vehicle` cùng `<|im_end|>`, còn system prompt, câu của người dùng, các lượt `get_shipment` / `find_vehicles` trước đó và mọi `<tool_response>` đều chỉ là context. Tool result bị loại vì đó là dữ liệu database trả về, không phải thứ model cần sinh ra; nếu tính loss lên nó, model sẽ học cách tự bịa danh sách xe hay trạng thái lô hàng thay vì gọi tool để hỏi. Token `<|im_end|>` phải nằm trong phần được tính loss để model học cách dừng sau tool call, nhường lượt cho môi trường. Nếu dùng mode `everything`, số token mang loss tăng lên 1194 (100%), phần lớn là system prompt và JSON do tool trả về, nên tín hiệu của quyết định thật (37 token) bị lấn át và model còn bị dạy chép lại observation. Kiểm tra render cả trajectory cho thấy chỉ 1/4 lượt có prompt inference là prefix của text train, vì template Qwen3 chỉ thêm khối `<think></think>` rỗng vào lượt assistant cuối; đó là lý do mỗi quyết định được tách thành một dòng kết thúc tại chính quyết định đó.
