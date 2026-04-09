# Note Research: Refactoring từ Rule-based sang Agentic Architecture (LangGraph)

Trong quá trình xây dựng Prototype (M2 -> M3), nhóm đã mắc kẹt ở kiến trúc ban đầu. Tài liệu này ghi chép lại lý do đằng sau quyết định tái cấu trúc toàn diện (Refactoring) lõi AI của bot Triage sang sử dụng thư viện LangGraph.

## 1. Nỗi đau của hệ thống Rule-based (Sequential Chains) ban đầu
Lúc đầu, em xây dựng Chatbot bằng chuỗi if/else thông thường của LangChain:
```python
symptom = input()
if check_red_flag(symptom):
    return "CẤP CỨU"
else:
    dept = lmm.predict(symptom)
    return dept
```
**Vấn đề thực tế nảy sinh:**
- Người bệnh rất vòng vo. "Tôi đau bụng" -> (AI hỏi: đau thế nào?) -> "Từ từ đã, nếu tôi khám thì đi viện nào ở quận 2?".
- Hệ thống Rule-based lập tức sụp đổ vì nó đang chờ biến `symptom_detail`, chứ không được dạy cách phản ứng với câu hỏi cắt ngang về địa điểm. Nó ép người dùng quay lại ngữ cảnh cũ một cách ngu ngốc.

## 2. Giải pháp: Tại sao lại là LangGraph?
LangGraph xử lý AI theo dạng State Machine có tính quay vòng (Cyclic Graph) kết hợp với năng lực Function Calling (Gọi Tool) tự trị của LLM.
- **Node (Nút):** Các trạng thái chức năng (vd: Nút thu thập triệu chứng, Nút dò tìm bản đồ, Nút check Red Flag).
- **Edge (Cạnh/Nhánh rẽ):** Conditional Routing. Mô hình AI dựa vào LLM Router để đọc tin nhắn và tự vạch đường:
  - Nếu thấy thông tin địa điểm rác -> rẽ nhánh sang Tool `Search Nearest Clinic`.
  - Xong Tool Clinic -> Cập nhật vào kho lưu trữ (State) -> Vòng lại hỏi triệu chứng.

**Mô hình tư duy đã thay đổi:**
Thay vì viết một dòng chảy tĩnh (Static Flow), em tạo ra một "mạng lưới các công cụ" (Web of Tools) và thả LLM vào giữa như một não bộ trung tâm. Nó sẽ đọc tin nhắn và tự quyết định:
*"À, bà này đang khai bệnh nhưng đá sang hỏi địa chỉ. Cất bệnh án tạm vào State, nhảy vào nhánh gọi Tool Map, báo bản đồ xong, lôi bệnh án từ State ra khai thác tiếp."*

## 3. Quá trình cấu trúc State (Kho lưu trữ Phiên)
Trong LangGraph, đây là bộ xương TriageState mà em đã thiết kế để chạy xuyên suốt các Node:
```python
from typing import TypedDict, Annotated, List
from langgraph.graph.message import add_messages

class TriageState(TypedDict):
    messages: Annotated[List[BaseMessage], add_messages]
    current_intent: str      # Triệu chứng hay Địa chỉ
    symptom_extracted: str   # Đã đủ data chưa? -> Nếu đủ rồi thì sang bước suggest khoa.
    location_known: bool     # Flag để nhắc AI lân la hỏi vị trí (Location-based clinic match)
```

## 4. Kết luận cho Sản Phẩm
Việc ứng dụng LangGraph không chỉ giải quyết mượt mà vấn đề lắt léo của con người trong giao tiếp Y khoa, mà còn trở thành lợi điểm công nghệ (Moat) sâu của nhóm khi đem ra Demo Day so với các nhóm chỉ nhét prompt đơn giản vào một LLM giao diện text suông.
