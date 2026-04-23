
# Day 16 Submission — Phạm Minh Trí

**Họ tên:** Phạm Minh Trí

**Mã học viên:** 2A202600264

---

## 1. Idea reframed

Original idea:
> Xây dựng hệ thống AI giúp số hóa nội dung từ ảnh chụp bảng trắng.

Reframed as a product opportunity:
> Hiện nay sinh viên và nhân viên thường chụp ảnh bảng trắng nhưng không thể tìm kiếm, chỉnh sửa hay tái sử dụng nội dung hiệu quả. Khoảng trống nằm ở việc thiếu một công cụ hiểu được cả chữ viết tay, công thức và sơ đồ trên bảng. Chúng tôi tin rằng với sự phát triển của OCR + Computer Vision, có thể chuyển toàn bộ nội dung bảng trắng thành dữ liệu có cấu trúc. Đây là cơ hội để tạo ra một “AI note-taking layer” cho môi trường học tập và làm việc.

---

## 2. Customer / Segment Card

- **Segment name:** Học sinh, sinh viên, giáo viên và nhân viên văn phòng sử dụng bảng trắng
- **Operational context:** Lớp học, phòng họp, brainstorming session
- **Recurring workflow:** Viết bảng → chụp ảnh → lưu → chép lại (hiếm khi)
- **Pain moment:** Không đọc lại được, không search được, mất thời gian nhập lại
- **Why now:** AI OCR + CV đã đủ tốt, nhu cầu học online tăng
- **Access path:** Mobile app / Web upload

One-sentence description:
> Người thường xuyên chụp ảnh bảng trắng nhưng không thể biến nó thành tài liệu usable.

---

## 3. Need Map (2–3 needs)

### Need #1 (priority)
- **Statement (JTBD):** Khi kết thúc một tiết học hoặc cuộc họp, tôi muốn chuyển nội dung trên bảng trắng thành văn bản/ghi chú có thể chỉnh sửa, để tôi có thể sử dụng lại và tìm kiếm sau này.
- **Current workaround:** Chụp ảnh và lưu, hoặc ghi chép lại thủ công
- **Pain signal:** Người dùng ít khi mở lại ảnh, hoặc phải hỏi lại nội dung
- **Evidence / proxy evidence:** Sinh viên chụp bảng cuối giờ nhưng không dùng lại; nhân viên mất ý tưởng sau họp
- **Why underserved:** OCR hiện tại không tốt với chữ viết tay và bố cục bảng

### Need #2
- **Statement (JTBD):** Khi tôi vẽ sơ đồ hoặc đồ thị lên bảng, tôi muốn chúng được chuyển đổi thành dữ liệu có cấu trúc để tôi có thể chỉnh sửa hoặc sử dụng lại.
- **Current workaround:** Vẽ lại bằng PowerPoint / draw.io
- **Pain signal:** Tốn nhiều thời gian recreate diagram
- **Evidence / proxy evidence:** Nhân viên thường phải vẽ lại flowchart sau họp
- **Why underserved:** Chưa có giải pháp Graph OCR tốt trong consumer tools

### Need #3 (optional)
- **Statement (JTBD):** Khi xem lại những ghi chú cũ, tôi muốn nhanh chóng tìm kiếm những ý chính để không lãng phí thời gian xem lại hình ảnh.
- **Current workaround:** Lướt ảnh thủ công
- **Pain signal:** Không tìm được thông tin đã ghi
- **Evidence / proxy evidence:** Ảnh note không có giá trị lâu dài
- **Why underserved:** Ảnh không có semantic structure

---

## 4. Strategy Statement

For học sinh, sinh viên, giáo viên và nhân viên văn phòng  
who struggle with việc không thể sử dụng lại nội dung bảng trắng,  
our product helps them chuyển ảnh bảng thành tài liệu có cấu trúc và tìm kiếm được  
through AI pipeline (image processing + OCR + structuring),  
unlike Google Lens hay camera thường,  
because we can leverage domain-specific models cho handwritten + diagram understanding.

---

## 5. Moat Hypothesis

**Moat mechanism:** Data flywheel từ handwritten + whiteboard context

If we deploy 1000+ lần trong môi trường lớp học và văn phòng, the following improve:
1. Accuracy của handwritten OCR
2. Hiểu bố cục bảng (heading, bullet, diagram)
3. Khả năng nhận diện graph / flowchart

Why competitors cannot easily replicate this:
> Dataset handwritten + whiteboard rất khó thu thập và cần domain-specific tuning theo context thực tế.

---

## 6. Initial TAM / SAM / SOM view

| Layer | Estimate | Key assumptions | Confidence |
|---|---|---|---|
| TAM | $500M–$1B/năm | Toàn bộ sinh viên và người làm việc trí óc trên toàn cầu | thấp |
| SAM | $50M–$150M | Nhóm người dùng sẵn sàng trả tiền cho công cụ tăng năng suất | trung bình |
| SOM | $1M–$5M (12–24 tháng) | Người dùng early adopters (sinh viên, team tech, startup) | thấp |

**Top 3 unknowns requiring further research:**
1. Độ chính xác OCR với chữ viết tay thực tế
2. Người dùng có willing to pay không
3. Use case nào mạnh nhất (education vs business)

**Judgment:**
- [x] Worth pursuing now
- [ ] Worth pursuing but not now (need to validate [...] first)
- [ ] Not worth pursuing as currently framed

---

## 7. Positioning Note (2 sentences)

**What we are:**
> AI tool giúp biến bảng trắng thành tài liệu số có thể chỉnh sửa và tìm kiếm.

**What we are not / not yet:**
> Không chỉ là OCR cơ bản, và chưa phải full note-taking platform như Notion.

---

## 8. Self-assessment before Day 17

Trong 6 mắt xích (Idea → Customer → Need → Strategy → Moat → Market Size), mắt xích yếu nhất:

> Market Size (chưa validate rõ willingness to pay và phân khúc mạnh nhất)

Open questions tôi muốn khám phá thêm ở Day 17:
1. Nên focus vào student hay business?
2. Feature nào tạo khác biệt rõ nhất (OCR vs Graph OCR)?
3. UX tốt nhất: scan realtime hay upload ảnh?
```

