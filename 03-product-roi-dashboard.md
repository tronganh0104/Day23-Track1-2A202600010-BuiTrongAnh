# Day 23 — Worksheet Product ROI Dashboard

## Product: AI trợ lý cuộc họp / buổi học online

---

## 1. Case Comparison

### Tóm tắt bài học từ case study để dùng cho dashboard

| Trường | Case thành công / tín hiệu tốt | Case cảnh báo / thất bại |
|---|---|---|
| Case | Klarna AI Assistant trong customer service | AI meeting summary / note-taking tool tạo recap sai hoặc thiếu ngữ cảnh |
| AI được dùng trong workflow nào? | AI trả lời khách hàng, xử lý yêu cầu hỗ trợ, giảm tải cho nhân viên CSKH. | AI ghi chú, tóm tắt, tạo action items hoặc trả lời dựa trên nội dung cuộc họp/buổi học. |
| Người dùng chính là ai? | Khách hàng cần hỗ trợ và đội ngũ chăm sóc khách hàng. | Người tham gia meeting, người học online, giảng viên, quản lý dự án. |
| Họ đo metric gì? | Số lượng hội thoại AI xử lý, thời gian xử lý giảm, tỷ lệ khách hàng hỏi lại giảm, mức hài lòng khách hàng, tác động đến chi phí/lợi nhuận. | Thường chỉ đo số recap được tạo, số meeting được xử lý, số user dùng AI, số lượt hỏi đáp. |
| Metric đó chứng minh được gì? | Chứng minh AI có thể scale workflow thật, giảm thời gian xử lý và có khả năng tạo giá trị vận hành. | Chứng minh người dùng có thử dùng sản phẩm và AI có tạo output. |
| Metric đó chưa chứng minh được gì? | Chưa chứng minh AI xử lý tốt mọi tình huống phức tạp hoặc giữ được chất lượng dịch vụ dài hạn. | Chưa chứng minh recap/timeline/mind map chính xác, đáng tin, giúp người dùng hiểu tốt hơn hoặc tiết kiệm thời gian thật. |
| Thiếu metric nào? | Thiếu tỷ lệ escalation sang người thật, chất lượng theo từng nhóm vấn đề, tác động dài hạn đến retention/churn. | Thiếu metric về độ chính xác, tỷ lệ người dùng phải sửa output, mức độ tin tưởng, thời gian tiết kiệm, tỷ lệ quay lại xem sau phiên học/họp. |
| Bài học cho dashboard nhóm | Không chỉ đo số lượng output AI tạo ra, phải đo cả productivity, quality, trust và value. | Với AI meeting assistant, nếu chỉ đo “số timeline/mind map được tạo” thì dashboard sẽ đẹp nhưng không chứng minh được giá trị thật. |

### Bài học nhóm sẽ áp dụng vào dashboard

Dashboard của nhóm sẽ không chỉ đo usage như số lượt chat, số timeline được tạo hay số mind map được sinh ra. Nhóm sẽ tập trung vào các metric chứng minh giá trị thật:

- Người dùng có hiểu nội dung buổi học/cuộc họp tốt hơn không.
- Người dùng có tiết kiệm thời gian khi ôn lại hoặc theo dõi meeting không.
- Timeline và mind map có chính xác, dễ hiểu, ít phải sửa không.
- Câu trả lời của AI có bám sát nội dung phiên họp/buổi học không.
- Người dùng có tin tưởng output và quay lại dùng tiếp không.

---

## 2. Part A — Adoption Context

| Trường | Trả lời |
|---|---|
| Product | AI trợ lý cuộc họp/buổi học online |
| Người dùng chính | Người học online, sinh viên, giảng viên/speaker, người tham gia meeting, team làm việc từ xa |
| Bối cảnh sử dụng | Trong các buổi học online, webinar, training nội bộ hoặc cuộc họp nhóm. AI lắng nghe nội dung theo thời gian thực, hỗ trợ hỏi đáp, tạo timeline và tạo mind map để người dùng nắm được diễn biến chính. |
| Mục tiêu kinh doanh / học tập / vận hành | Giúp người dùng theo dõi nội dung tốt hơn, giảm thời gian ghi chú thủ công, hỗ trợ ôn lại sau buổi học/họp, tăng khả năng tiếp thu và giảm bỏ sót thông tin quan trọng. |
| Rào cản ADKAR chính | **Trust + Ability.** Người dùng có thể chưa tin AI ghi đúng nội dung, hoặc chưa biết cách dùng AI trong lúc đang học/họp mà không bị phân tâm. |

---

### 2-4 workflow chính

| # | Workflow | AI làm gì? | Con người kiểm tra ở đâu? | Khi AI sai thì xử lý thế nào? |
|---|---|---|---|---|
| 1 | Real-time Q&A | Người dùng hỏi câu hỏi trong lúc học/họp, AI trả lời dựa trên nội dung đã diễn ra trong phiên. | Người dùng kiểm tra câu trả lời bằng cách đối chiếu với nội dung vừa được nói hoặc hỏi lại giảng viên/speaker. | AI hiển thị nguồn/ngữ cảnh liên quan trong timeline; nếu không chắc thì trả lời “chưa đủ dữ liệu trong phiên” thay vì đoán. |
| 2 | Real-time Timeline | AI tự động chia phiên thành các mốc nội dung chính theo thời gian: topic, quyết định, ví dụ, câu hỏi, action item. | Người dùng hoặc host kiểm tra các mốc timeline sau mỗi phần chính hoặc cuối phiên. | Cho phép sửa/xóa/gộp mốc timeline; đánh dấu mốc có độ tin cậy thấp để người dùng review. |
| 3 | Real-time Mind Map | AI tạo sơ đồ tư duy từ nội dung phiên: chủ đề chính, nhánh phụ, khái niệm liên quan, quyết định/action item. | Người dùng kiểm tra mind map ở cuối phiên hoặc khi ôn lại. | Cho phép người dùng kéo thả, đổi nhánh, sửa tên node; AI có thể regenerate một nhánh thay vì toàn bộ mind map. |
| 4 | Post-session Review | Sau phiên, AI giúp người dùng xem lại timeline/mind map và hỏi đáp dựa trên nội dung phiên. | Người dùng kiểm tra bằng việc dùng output để ôn bài, viết recap hoặc chuẩn bị task tiếp theo. | Nếu người dùng đánh dấu sai, hệ thống lưu feedback để cải thiện prompt/evaluation. |

---

### 3 tactic tăng adoption

| Tactic | Nhắm vào rào cản nào? | Áp dụng cho workflow nào? | Người phụ trách |
|---|---|---|---|
| Hiển thị “AI trả lời dựa trên đoạn nào trong phiên” | Trust | Real-time Q&A, Post-session Review | AI pipeline + Frontend |
| Cho phép sửa nhanh timeline/mind map | Ability + Trust | Timeline, Mind Map | Frontend + Product |
| Onboarding bằng 1 buổi demo mẫu 5 phút | Awareness + Knowledge | Tất cả workflow | Product + UX |

---

## 3. Part B — ROI Dashboard

### B.1 Metric toàn product

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---|---|---|---|---|---|
| Activation | % người dùng tạo phiên đầu tiên và dùng ít nhất 1 tính năng AI | 0% ở bản chưa launch | 60% user mới tạo phiên và dùng ít nhất 1 tính năng trong tuần đầu | Product analytics | Product Owner | User mở app nhưng không hiểu phải bắt đầu từ đâu | Onboarding ngắn + template “Start a session” |
| Engagement / Retention | % user quay lại dùng trong phiên học/họp thứ 2 | Chưa có dữ liệu | 35% user quay lại trong 7 ngày | Product analytics | Product Owner | User thử vì tò mò nhưng không thấy giá trị lâu dài | Gửi lại timeline/mind map sau phiên, nhắc người dùng xem lại |
| Trust / Quality / Value | % phiên được đánh giá “hữu ích” từ 4/5 trở lên | Chưa có dữ liệu | 70% phiên có rating ≥ 4/5 | In-app rating sau phiên | Product + UX | Rating chung chung, không biết lỗi nằm ở Q&A, timeline hay mind map | Tách rating theo từng workflow |

---

### B.2 Metric theo workflow

---

### Workflow 1 — Real-time Q&A

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---|---|---|---|---|---|
| Activation | % phiên có ít nhất 1 câu hỏi được hỏi với AI | 0% | 50% phiên active có ít nhất 1 câu hỏi | Chat logs | Product | User không biết có thể hỏi gì | Gợi ý câu hỏi mẫu theo nội dung đang diễn ra |
| Engagement | Số câu hỏi trung bình mỗi phiên active | Chưa có dữ liệu | 3-5 câu hỏi/phiên | Chat logs | AI Owner | Nhiều câu hỏi không đồng nghĩa với hữu ích | Kết hợp với rating câu trả lời |
| Productivity | Thời gian trung bình để người dùng có câu trả lời | Ghi chú/hỏi thủ công: 2-5 phút | AI trả lời dưới 10 giây | System logs | Backend | Trả lời nhanh nhưng sai | Không dùng metric tốc độ riêng lẻ, phải đi kèm accuracy |
| Quality | % câu trả lời được user đánh giá đúng/hữu ích | Chưa có dữ liệu | 75% câu trả lời được vote hữu ích | User feedback | AI Owner | User ít bấm feedback nên dữ liệu lệch | Thêm feedback 1-click: đúng/sai/thiếu |
| Trust | % câu trả lời có kèm đoạn ngữ cảnh/timeline liên quan | 0% | 90% câu trả lời có source context | AI logs | AI Owner | Source context sai hoặc quá dài | Trích ngữ cảnh ngắn, có timestamp |
| Value | % user nói Q&A giúp họ hiểu nội dung hơn | Chưa có dữ liệu | 65% user đồng ý hoặc rất đồng ý | Survey sau phiên | Product | Cảm nhận chủ quan | Kết hợp với quiz/recall test nếu dùng trong lớp học |

---

### Workflow 2 — Real-time Timeline

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---|---|---|---|---|---|
| Activation | % phiên tạo được timeline thành công | 0% | 85% phiên có timeline sau 5 phút đầu | System logs | Backend | Timeline tạo được nhưng rỗng hoặc vô nghĩa | Chỉ tính “timeline hợp lệ” nếu có mốc, timestamp, nội dung |
| Engagement | % user click/xem timeline trong hoặc sau phiên | Chưa có dữ liệu | 60% user xem timeline | Product analytics | Frontend | Click không chứng minh timeline hữu ích | Kết hợp thời gian xem và rating |
| Productivity | Thời gian người dùng tiết kiệm khi xem lại nội dung | Ghi chú thủ công: 15-30 phút | Giảm còn 5-10 phút để nắm ý chính | User survey + task test | Product | Người dùng tự ước lượng có thể sai | Test thực tế: cho user tìm lại 3 ý chính |
| Quality | % mốc timeline không cần sửa | Chưa có dữ liệu | 70% mốc không bị sửa/xóa | Edit logs | Frontend + AI | User không sửa vì lười, không phải vì đúng | Thêm nút “mốc này sai/thiếu” |
| Trust | % mốc timeline có timestamp chính xác | Chưa có dữ liệu | 85% mốc lệch dưới 30 giây | Transcript/timestamp logs | Backend | Timestamp đúng nhưng nội dung sai | Đo thêm accuracy nội dung |
| Value | % user dùng timeline để ôn lại hoặc viết recap/task | Chưa có dữ liệu | 50% phiên có timeline được mở lại sau phiên | Product analytics | Product | Mở lại không có nghĩa là dùng hiệu quả | Hỏi thêm mục đích sử dụng sau khi mở |

---

### Workflow 3 — Real-time Mind Map

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---|---|---|---|---|---|
| Activation | % phiên tạo được mind map | 0% | 75% phiên dài trên 10 phút có mind map | System logs | AI Owner | Phiên quá ngắn vẫn bị ép tạo mind map | Chỉ tạo mind map khi đủ nội dung |
| Engagement | % user tương tác với mind map: zoom, click node, sửa node | Chưa có dữ liệu | 50% user có ít nhất 1 tương tác | Frontend analytics | Frontend | Tương tác do tò mò, không phải hữu ích | Kết hợp với rating usefulness |
| Productivity | Thời gian tạo sơ đồ tư duy so với làm thủ công | Làm thủ công: 20-40 phút | AI tạo bản nháp trong dưới 1 phút | System logs + user survey | Backend | Nhanh nhưng cấu trúc kém | Đo thêm số lần sửa node |
| Quality | % node được giữ lại sau khi user chỉnh sửa | Chưa có dữ liệu | 70% node được giữ lại | Edit logs | AI Owner | User không chỉnh vì không biết cách | Cho chỉnh sửa dễ hơn và hướng dẫn ngắn |
| Trust | % node có thể truy ngược về đoạn timeline/transcript | 0% | 80% node có source | AI logs | AI Owner | Source sai làm giảm niềm tin | Kiểm tra source-link bằng evaluation set |
| Value | % user nói mind map giúp họ hiểu cấu trúc nội dung tốt hơn | Chưa có dữ liệu | 65% rating ≥ 4/5 | Survey sau phiên | Product | Cảm nhận chủ quan | Kết hợp với bài kiểm tra nhớ ý chính |

---

### Workflow 4 — Post-session Review

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|---|---|---|---|---|---|---|---|
| Activation | % user mở lại phiên sau khi kết thúc | 0% | 40% user mở lại trong 48 giờ | Product analytics | Product | User mở nhầm hoặc chỉ xem qua | Tính thêm thời gian xem |
| Engagement | Thời gian trung bình user xem lại timeline/mind map | Chưa có dữ liệu | 3-8 phút/phiên review | Product analytics | Frontend | Thời gian dài có thể do khó hiểu | Kết hợp với task completion |
| Productivity | Thời gian tìm lại một ý quan trọng trong phiên | Tìm thủ công: 5-10 phút | Dưới 1 phút | User testing | Product | Test quá dễ | Dùng nhiều loại câu hỏi: topic, quyết định, action item |
| Quality | % câu hỏi post-session được trả lời đúng theo nội dung phiên | Chưa có dữ liệu | 80% đúng trong evaluation set | Human evaluation | AI Owner | Bộ test nhỏ, không đại diện | Tạo evaluation set theo nhiều loại buổi học/họp |
| Trust | % câu trả lời post-session có dẫn lại timestamp/source | 0% | 90% | AI logs | AI Owner | Source có nhưng không đủ rõ | Hiển thị đoạn trích ngắn + timestamp |
| Value | % user nói họ sẽ dùng lại cho buổi tiếp theo | Chưa có dữ liệu | 50% user chọn “có” | Survey sau phiên | Product | Ý định dùng lại chưa chắc thành retention | Kết hợp với retention 7 ngày |

---

## 4. Part C — Dashboard Mock

```text
┌──────────────────────────────────────┐ ┌──────────────────────────────────────┐
│ PRODUCT HEALTH                       │ │ REAL-TIME Q&A                        │
│ Metric: % phiên được rating ≥ 4/5    │ │ Metric: % câu trả lời hữu ích         │
│ Current: TBD                         │ │ Current: TBD                          │
│ Target: 70%                          │ │ Target: 75%                           │
│ Status: Amber                        │ │ Status: Amber                         │
│ Action if red: Tách lỗi theo workflow│ │ Action if red: Thêm source + fallback │
└──────────────────────────────────────┘ └──────────────────────────────────────┘

┌──────────────────────────────────────┐ ┌──────────────────────────────────────┐
│ REAL-TIME TIMELINE                   │ │ QUALITY / TRUST                      │
│ Metric: % mốc timeline không cần sửa │ │ Metric: % output có source/timestamp  │
│ Current: TBD                         │ │ Current: TBD                          │
│ Target: 70%                          │ │ Target: 85-90%                        │
│ Status: Amber                        │ │ Status: Amber                         │
│ Action if red: Review prompt + UI edit│ │ Action if red: Bắt buộc source-link  │
└──────────────────────────────────────┘ └──────────────────────────────────────┘

┌──────────────────────────────────────┐ ┌──────────────────────────────────────┐
│ VALUE                                │ │ DECISION                             │
│ Metric: % user nói tiết kiệm thời gian│ │ Continue / Pivot / Kill: Continue   │
│ Current: TBD                         │ │ Metric mạnh nhất: Rating hữu ích     │
│ Target: 60%                          │ │ Before scale: Kiểm chứng trust/quality│
│ Status: Amber                        │ │                                      │
│ Action if red: Test lại workflow chính│ │                                      │
└──────────────────────────────────────┘ └──────────────────────────────────────┘
```

---

## 5. Part D — Decision Memo

# Decision Memo — AI Meeting / Learning Assistant

## 1. Nhóm khuyến nghị: Continue

Nhóm khuyến nghị tiếp tục phát triển sản phẩm, nhưng chưa scale rộng ngay. Lý do là sản phẩm giải quyết vấn đề thật: người dùng khó theo dõi, ghi nhớ và tổng hợp nội dung trong buổi học/cuộc họp online. Tuy nhiên, trước khi scale cần chứng minh rõ hơn về chất lượng output, độ tin tưởng và giá trị tiết kiệm thời gian.

## 2. Metric mạnh nhất để bảo vệ quyết định là

**% phiên được người dùng đánh giá hữu ích từ 4/5 trở lên, kết hợp với % output có source/timestamp rõ ràng.**

Metric này mạnh hơn số lượt chat hay số mind map được tạo, vì nó đo được cả cảm nhận giá trị của người dùng và mức độ đáng tin của AI.

## 3. Metric hoặc giả định nhóm đã sửa sau red-team là

**V1:**  
Nhóm ban đầu định đo số lượng timeline, mind map và câu hỏi được tạo ra.

**V2:**  
Nhóm sửa thành đo:

- % timeline/mind map được giữ lại mà không cần sửa nhiều.
- % câu trả lời có source/timestamp.
- % user đánh giá output hữu ích.
- Thời gian người dùng tiết kiệm khi xem lại nội dung.

**Vì sao sửa này tốt hơn:**  
V1 chỉ chứng minh AI có tạo output. V2 chứng minh output có đúng, hữu ích, đáng tin và tạo giá trị thực tế cho người dùng.

## 4. Trước khi scale, nhóm phải

1. Tạo evaluation set gồm nhiều loại phiên: buổi học, meeting nhóm, training, webinar.  
2. Đo riêng chất lượng của từng workflow: Q&A, timeline, mind map, post-session review.  
3. Thêm cơ chế source/timestamp và feedback 1-click để phát hiện lỗi AI nhanh hơn.  

---

## 6. Red-team và sửa v2

### Nhóm mình đi red-team nhóm khác

| Vai nhóm được giao | Nhóm bị phản biện | 3 câu hỏi / rủi ro nhóm mình nêu |
|---|---|---|
| CFO / User / Risk / Workflow Owner | Nhóm khác | 1. Metric này có chứng minh người dùng nhận được giá trị thật không, hay chỉ chứng minh họ có dùng? 2. Nếu AI trả lời sai thì ai chịu trách nhiệm và user phát hiện bằng cách nào? 3. Chi phí AI inference có vượt quá giá trị tiết kiệm thời gian không? |

---

### Nhóm mình bị red-team

| Red-team risk | Metric / giả định bị chất vấn | Nhóm sửa gì ở v2? |
|---|---|---|
| Dashboard quá tập trung vào usage | Số lượt chat, số timeline/mind map được tạo | Thêm metric quality/value: rating hữu ích, output không cần sửa, thời gian tiết kiệm |
| AI có thể hallucinate trong Q&A | Giả định AI trả lời đúng dựa trên transcript | Thêm source/timestamp cho câu trả lời và fallback “chưa đủ dữ liệu” |
| Timeline/mind map nhìn đẹp nhưng sai | Giả định output được tạo ra là có giá trị | Đo tỷ lệ người dùng sửa/xóa node hoặc mốc timeline |

---

### Ít nhất 2 thay đổi cụ thể từ v1 sang v2

| # | V1 có vấn đề gì? | V2 sửa thành gì? | Vì sao sửa này tốt hơn? |
|---|---|---|---|
| 1 | Chỉ đo số lượng output AI tạo ra | Đo tỷ lệ output được giữ lại, ít bị sửa, có rating cao | Chứng minh chất lượng thật, không chỉ chứng minh AI chạy được |
| 2 | Q&A chỉ đo số câu hỏi và tốc độ trả lời | Đo thêm % câu trả lời có source/timestamp và % câu trả lời hữu ích | Giảm rủi ro AI trả lời nhanh nhưng sai |
| 3 | Mind map chỉ đo có tạo được hay không | Đo % node được giữ lại và % node có thể truy ngược về nội dung gốc | Chứng minh mind map có cấu trúc đúng và đáng tin |

---

## 7. Checklist trước khi nộp

- [x] Có 1 product cụ thể, không chọn “AI cho cả công ty”.
- [x] Có 2-4 workflow chính.
- [x] Mỗi workflow có vai trò AI, human review và failure path.
- [x] Có rào cản ADKAR chính.
- [x] Dashboard có metric toàn product và metric theo workflow.
- [x] Không chỉ đo usage: login, prompt count, DAU/MAU.
- [x] Có baseline, target, data source và owner cho các metric chính.
- [x] Có ít nhất 1 metric Quality, Trust hoặc Value.
- [x] Có Red-team risk và Fix.
- [x] Có ít nhất 2 thay đổi rõ từ v1 sang v2.
- [x] Decision Memo có continue / pivot / kill.
