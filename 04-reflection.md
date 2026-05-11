# Reflection — Day 23

Sau khi đọc toàn bộ các file, điều mình rút ra rõ nhất là: một dashboard tốt không phải dashboard có nhiều số liệu nhất, mà là dashboard trả lời đúng câu hỏi sản phẩm đang cần. Cả ba file đều dẫn về cùng một ý: nếu chỉ đo usage hoặc activity, mình mới nhìn thấy bề mặt adoption; còn để biết sản phẩm thật sự có giá trị hay không, phải đo thêm outcome, quality, trust và value.

## 1. Bài học lớn nhất từ các case

Case JPMorgan cho mình một cảnh báo rất mạnh: usage cao không đồng nghĩa với giá trị cao. Dashboard theo dõi mức dùng AI của cá nhân hoặc team có thể hữu ích cho việc quan sát adoption, nhưng nó dễ biến thành KPI tạo áp lực và dẫn đến Goodhart effect. Khi đó, người dùng tối ưu để “trông có vẻ dùng nhiều”, thay vì tối ưu hiệu quả công việc thật.

Case Morgan Stanley và Klarna cho mình thêm một lớp so sánh thực tế. Morgan Stanley thành công vì AI hỗ trợ knowledge retrieval trong một workflow rõ ràng, còn con người vẫn giữ vai trò quyết định. Klarna lại là ví dụ cảnh báo vì metric volume và cost savings không phản ánh đầy đủ customer value dài hạn. Bài học ở đây là: cùng là AI, nhưng nếu scope khác nhau và metric đo khác nhau, kết quả kinh doanh cũng có thể đi theo hai hướng hoàn toàn khác.

## 2. Điều mình hiểu rõ hơn về metric

Trước đây mình dễ nghĩ metric tốt là metric đo được nhiều hoạt động nhất. Sau khi làm các file này, mình hiểu rằng metric phải được nối với mục tiêu thật của workflow.

Mình thấy có ba tầng rất quan trọng:

- Activation/Engagement cho biết người dùng có bắt đầu dùng hay không.
- Quality/Trust cho biết output có đáng tin và có cần sửa nhiều không.
- Value cho biết sản phẩm có giúp người dùng tiết kiệm thời gian, hiểu tốt hơn hoặc làm việc tốt hơn hay không.

Nếu thiếu một trong ba tầng này, dashboard có thể đẹp nhưng vẫn đánh lừa quyết định. Đây là lý do mình sửa tư duy từ “đo số lượng output AI tạo ra” sang “đo output đó có được giữ lại, có hữu ích và có tạo giá trị hay không”.

## 3. Bài học khi thiết kế product dashboard

File Product ROI Dashboard giúp mình chuyển từ nhìn case sang thiết kế thực tế cho một sản phẩm cụ thể: AI trợ lý cuộc họp / buổi học online. Điểm quan trọng nhất không còn là AI có tạo được timeline hay mind map hay không, mà là những output đó có giúp người dùng hiểu nội dung tốt hơn, ôn lại nhanh hơn, và tin tưởng được hay không.

Mình học được rằng dashboard nên đi theo workflow, không nên gộp tất cả vào một con số chung. Với từng workflow, cần có:

- Vai trò của AI.
- Điểm con người kiểm tra.
- Failure path khi AI sai.
- Metric quality và trust đi kèm metric usage.

Cách làm này giúp dashboard không chỉ đo “AI đang chạy”, mà đo được “AI đang giúp gì cho người dùng”.

## 4. Điều mình sẽ giữ lại cho các bài sau

Nếu làm lại từ đầu, mình sẽ tiếp tục giữ ba nguyên tắc này:

- Không dùng usage cá nhân làm KPI chính nếu chưa gắn với outcome.
- Luôn có ít nhất một metric Quality, Trust hoặc Value cho mỗi workflow quan trọng.
- Sau mỗi metric phải trả lời được hai câu: metric này chứng minh được gì, và chưa chứng minh được gì.

Ba câu hỏi đó giúp mình tránh viết dashboard theo kiểu mô tả cho vui, mà buộc phải nghĩ như người ra quyết định.

## 5. Kết luận

Toàn bộ bài làm cho mình một nhận thức khá rõ: dashboard không phải công cụ để khoe adoption, mà là công cụ để giảm rủi ro ra quyết định sai. Một dashboard tốt phải giúp nhóm biết nên tiếp tục, sửa gì, hoặc dừng ở đâu. Với mình, đó là giá trị lớn nhất rút ra từ cả ba file.
