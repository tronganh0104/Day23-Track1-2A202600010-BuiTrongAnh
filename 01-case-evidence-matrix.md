# 01 — Case Evidence Matrix (Cá nhân, Block 2)

## A. Case Evidence Matrix — cá nhân

| Trường                             | Trả lời                                                                                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Case                               | JPMorgan AI usage dashboards (Business Insider reporting)                                                                                                      |
| AI được dùng trong workflow nào?   | Workflow theo dõi mức sử dụng công cụ AI coding trong team kỹ sư (ví dụ Copilot/Claude Code), dashboard phân loại mức độ sử dụng theo cá nhân/nhóm.            |
| Người dùng chính là ai?            | 1) Software engineers, 2) Engineering managers, 3) Ops/leadership theo dõi adoption.                                                                           |
| Họ đo metric gì?                   | Usage metrics: tần suất sử dụng tool AI, mức độ sử dụng theo cá nhân/nhóm, xu hướng sử dụng qua dashboard nội bộ.                                              |
| Metric đó thuộc layer nào?         | Activation/Engagement (activity-level).                                                                                                                        |
| Metric đó chứng minh được gì?      | Có thể cho thấy mức tiếp cận công cụ AI và mức độ hoạt động dùng tool theo team; hữu ích để biết adoption bề mặt.                                              |
| Metric đó chưa chứng minh được gì? | Không chứng minh được productivity thực, quality code, defect/rework rate, tác động business; dễ tạo tâm lý bị giám sát và hành vi đối phó để "chạy số" usage. |
| Thiếu metric nào?                  | 1) PR cycle time, 2) Defect rate sau release, 3) Rework/churn rate, 4) On-time delivery, 5) Dev trust/satisfaction, 6) Feature impact metric.                  |
| Rủi ro lớn nhất                    | Goodhart effect: khi usage trở thành KPI, kỹ sư tối ưu cho số liệu thay vì tối ưu kết quả công việc; giảm trust và động lực thật.                              |
| Bài học cho dashboard nhóm         | Không dùng usage cá nhân làm KPI chính. Cần đo theo workflow outcome và ghép thêm quality/trust guardrail để tránh metric gaming.                              |

## Nguon dung cho case

- Business Insider (JPMorgan AI usage dashboards): https://www.businessinsider.com/jpmorgan-track-software-engineers-ai-use-dashboards-2026-4

## Câu chốt cá nhân

```markdown
Case JPMorgan dạy tôi rằng: usage cao không đồng nghĩa tạo giá trị nếu metric không gắn vào kết quả workflow.

Dashboard có thể đẩy adoption sai hướng nếu tạo áp lực xếp hạng cá nhân.

Vì vậy dashboard nhóm tôi phải đo output + quality + trust, không chỉ đo input activity.
```

## Tự kiểm tra

- [x] Không chỉ kể chuyện case.
- [x] Có nêu metric cụ thể.
- [x] Có nói metric chứng minh được gì và chưa chứng minh được gì.
- [x] Có ít nhất 1 bài học áp dụng vào dashboard nhóm.
