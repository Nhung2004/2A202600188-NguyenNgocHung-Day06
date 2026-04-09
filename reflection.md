# Individual reflection — Nguyễn Ngọc Hưng (2A202600188)

## 1. Role cụ thể
**AI Engineer & System Architect**. Trong nhóm, em chịu trách nhiệm chính về kiến trúc hạ tầng cho hệ thống trí tuệ nhân tạo (Thiết kế luồng Agentic) và kết nối mượt mà từ lõi suy luận của AI ra giao diện người dùng. Đồng thời, đóng vai trò đồng kiến tạo (Co-author) cho các nền tảng đánh giá định lượng (Eval Metrics) của bản SPEC.

## 2. Phần phụ trách cụ thể
- **Thiết kế kiến trúc AI sơ tuyển (LangGraph Agentic Architecture):** Đập bỏ hoàn toàn luồng chatbot if/else tuyến tính cũ để thiết kế luồng Agentic, trong đó định nghĩa các Nodes (Tác vụ) và Edges (Điều kiện rẽ nhánh) linh hoạt. Giúp bot tự có khả năng "suy luận" khi nào cần hỏi thêm triệu chứng, khi nào cần gọi tool dò bản đồ. Yêu cầu kỹ thuật cao nhất trong team.
- **Phát triển tính năng Location-Based AI Triage (Backend & Frontend):** Xử lý luồng chẩn đoán có bối cảnh vị trí. Yêu cầu model không chỉ trả độ tự tin (Confidence score) mà còn truy xuất đúng địa chỉ cơ sở Vinmec gần nhất. Tích hợp dữ liệu từ Backend đẩy thẳng ra giao diện UI (Address Display Column) để người dùng có thể nhấp vào dễ dàng. Đóng gói chức năng thành dạng Tools có thể gọi tự động bởi Agent.
- **Xây dựng bộ Đánh giá chất lượng (Mục 3 SPEC - Eval metrics + threshold):** Viết kỹ thuật số liệu cho bản SPEC, ấn định tính bắt buộc của Recall đối với nghiệp vụ Y tế (đặc biệt là nhóm Cấp Cứu) thay vì tối ưu Precision chung chung.

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?
- **Phần mạnh nhất:** Mục "Top 3 Failure Modes" và "Eval metrics". Lý do: Đi thẳng vào trọng tâm sống còn của y tế - không được phép bỏ lọt Red Flags (Các trường hợp cấp cứu khẩn cấp). Sự liên kết giữa Failure Mode (bệnh nhân giấu bệnh, mô tả sai) và Metric (Recall bắt buộc 100%) tạo thành một hệ thống biện luận sắc bén, chứng tỏ nhóm không chỉ nhìn từ góc độ công nghệ mà thực sự hiểu sâu về quản lý rủi ro lâm sàng.
- **Phần yếu nhất:** Mục "ROI 3 kịch bản" (Mục 5). Lý do: Cả 3 kịch bản Conservative, Realistic và Optimistic chủ yếu chỉ khác nhau về con số tỷ lệ chuyển đổi và số lượng user. Chưa có chiều sâu khi đánh giá mức độ phình to (scalability) của các chi phí hạ tầng thực sự như LLM Inference Cost, vector database lưu trữ, hay đặc biệt là rủi ro tiềm ẩn đòi bồi thường bảo hiểm nếu AI Triage sai lầm trong các ca phức tạp khi mass-rollout. Gốc nhìn về cost vẫn còn khá ngây thơ.

## 4. Đóng góp cụ thể khác
- **Test Prompt & Red Teaming:** Em chủ động đóng vai "Bệnh nhân gây rối" (Jailbreaker) ném hơn 30 edge-cases (ví dụ: dùng thơ lục bát tả bệnh, chửi thề, ép bot tư vấn thuốc độc, ép bot quên nhiệm vụ) để gỡ rối và củng cố thêm Guardrails vào System Prompt.
- **Hỗ trợ Code (Fixing Bugs):** Trong ngày cuối, em giúp các bạn trong nhóm fix lỗi infinite loop (vòng lặp vô hạn) - một lỗi cực kỳ phổ biến và khó lường do AI chạy tự trị (Autonomous) trong LangGraph gây ra (Bot lặp lại quyết định gọi tool liên tục không chịu kết thúc luồng).

## 5. 1 điều học được trong hackathon mà trước đó chưa biết
Từ góc độ sản phẩm, em hiểu ra: **Metric (đơn vị đo lường) là một Quyết định Sản phẩm (Product decision), không phải quyết định kỹ thuật**. Giữa Precision (đúng) và Recall (đủ), đối với y tế thì "Thà AI nhạy cảm quá mức báo nhầm đau dạ dày thành cấp cứu, còn hơn bỏ sót một ca nhồi máu cơ tim" (Trade-off). 
Từ góc độ kỹ thuật: Việc phó thác quyền gọi hàm cho Agent (Function Calling trong LangGraph) tuy cung cấp một mức độ linh hoạt tuyệt đỉnh, nhưng đồng thời đánh đổi đi sự an toàn, chắc chắn (Deterministic) của Code rẽ nhánh truyền thống. 

## 6. Nếu làm lại, đổi gì?
Thay vì phải ngồi viết giao diện chat web rồi gõ từng câu bằng tay để test độ nhạy của Bot (tốn 3-4 phút/test case), em sẽ dành 2 tiếng ngày đầu dể xây một file `eval_script.py` nhỏ. Chỉ cần load 50 ca bệnh giả định từ file CSV, bấm nút để AI tự xử lý đồng loạt và chấm điểm Accuracy (%) trên terminal. Khung test tự động (Automated Benchmarking) này sẽ rút ngắn thời gian optimize System Prompt từ vài tiếng xuống còn vài phút, tăng tốc chu kỳ vòng lặp (iteration) cực nhanh.

## 7. AI giúp gì? AI sai/mislead ở đâu?
- **AI giúp (Mặt tích cực):** Các công cụ AI (Gemini/Cursor) đóng vai trò Vibe-coding sinh boilerplate code cho bộ xương LangGraph cực nhanh, giảm tải 70% công sức gõ code những hàm tẻ nhạt. AI cũng rất sáng tạo khi giúp brainstorm hàng tá Failure Modes oái oăm (vd: Prompt injection, bệnh nhân khai lẫn lộn) mà trong thời gian ngắn não người khó nghĩ ra đủ.
- **AI sai/mislead (Mặt tiêu cực):** Do LangGraph cập nhật liên tục, kiến thức của LLM bị cũ (outdated) và hallucinate (bịa) ra những cách quản trị state API của phiên bản `v0.0.x` cũ mèm. Kết quả, em copy đoạn code của AI và loay hoay 4-5 tiếng đồng hồ với hàng loạt lỗi "Type Error" hoặc vòng lặp vô hạn không hiểu nguyên nhân, thay vì chỉ cần lên trang chủ đọc tài liệu chuẩn. Đồng thời bot liên tục "xúi giục" nhóm code thêm tính năng thừa như booking thẳng vào database HIS (Scope Creep) suýt làm nhóm bể tiến độ.
