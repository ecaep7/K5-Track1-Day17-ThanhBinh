# K5-Track1-Day17 — Problem Interview: AI Tutor chấm nhanh bài nộp

Danh sách thành viên: xem [TEAM.md](TEAM.md). Nhóm có một thành viên, nên có một lượt phỏng vấn.

---

## 1. Case đã chọn

**Case 1 — AI Tutor: Chấm nhanh bài nộp.** Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric để chấm sơ bộ theo từng tiêu chí, đánh dấu chỗ chưa đạt, gợi ý cách sửa, rồi cho học viên chọn sửa và nộp lại hoặc giữ bản đã nộp để TA chấm.

---

## 2. Problem Hypothesis Brief

**Capability trung tính:** Học viên biết bài mình đang đáp ứng tiêu chí chấm tới đâu, khi vẫn còn kịp sửa.

**Chuỗi thay đổi kỳ vọng:** Solution → học viên thấy bài lệch tiêu chí ở đâu → học viên sửa và nộp lại → bài cuối khớp yêu cầu hơn, ít mất điểm vì hiểu sai đề.
Nếu học viên chọn giữ bản đã nộp, solution không tạo ra outcome.

**Actor:** học viên (người dùng trực tiếp, đồng thời là người phải đổi hành vi), TA, giảng viên, chương trình. Chọn điều tra học viên trước. TA có thể là người chịu pain lớn hơn, nên giữ làm nhánh dự phòng.

**Situation & Job:** Khi vừa làm xong bài lab và hạn nộp sắp tới, học viên đang cố đảm bảo bài đáp ứng đúng yêu cầu chấm, bằng cách đọc lại đề và rubric, hỏi bạn hoặc dán bài vào công cụ AI bên ngoài.

**JTBD:** Khi tôi vừa làm xong bài và sắp tới hạn, tôi muốn biết chắc bài đã đáp ứng điều giảng viên sẽ chấm, để có thể nộp mà không mất điểm vì hiểu sai yêu cầu.

**Pain A (chọn điều tra trước):** Học viên không có cách đáng tin để đối chiếu bài với tiêu chí chấm trước khi nộp, dẫn đến mất điểm ở lỗi lẽ ra sửa được, hoặc tốn công đi hỏi để tự trấn an.

**Pain B (cạnh tranh):** Học viên bắt đầu làm sát hạn nên không còn thời gian sửa dù biết bài chưa ổn. Nếu B đúng, phản hồi đến lúc bấm nộp là quá muộn.

**Giả thuyết sai nếu:** đa số nộp sát hạn và không kịp sửa (chuyển sang B); học viên không quan tâm điểm lab; workaround hiện tại đã đủ; mất điểm do thiếu kiến thức chứ không phải hiểu sai đề.

**Solution Parking Lot:** (1) AI chấm sơ bộ khi nộp — AI · (2) nộp nháp trước hạn để nhận nhận xét nhanh — AI/TA · (3) rubric kèm ví dụ đạt và chưa đạt — không AI · (4) checklist tự kiểm trước khi nộp — không AI · (5) kênh hỏi đáp đề bài trước hạn — không AI · (6) review chéo — không AI · (7) AI giải thích đề lúc bắt đầu làm — AI

---

## 3. Conversation Guide

**Tuyển người:** đã nộp một bài mà lúc nộp không chắc mình làm đúng yêu cầu, trong vòng 7 ngày gần đây.

**Recruitment check:** "Trong 7 ngày qua bạn có nộp bài nào mà lúc bấm nộp vẫn chưa chắc mình làm đúng yêu cầu không? Bài nào vậy?"

**Mở đầu:** "Mình đang tìm hiểu cách mọi người làm và nộp bài trong khóa học. Không có đúng sai, mình chỉ muốn nghe lại chuyện đã xảy ra thật. Khoảng 10 phút, mình ghi âm lại được không?"

**Story opener:** "Kể mình nghe về lần gần nhất bạn nộp bài đó, từ lúc bắt đầu làm tới lúc bấm nộp?"

| Big 3 — điều cần học | Câu hỏi |
|---|---|
| 1. Còn thời gian sửa không (câu có thể lật giả thuyết) | "Bạn bắt đầu làm lúc nào, bấm nộp lúc nào so với hạn? Lúc thấy chưa chắc thì bạn đã làm gì tiếp?" |
| 2. Workaround và công sức | "Trước khi nộp bạn đã làm gì để kiểm tra bài? Mất bao lâu? Cách đó có giúp được không?" |
| 3. Hậu quả thật | "Sau khi có điểm hoặc nhận xét thì chuyện gì xảy ra? Bị trừ ở đâu, vì sao?" |

**Probe:** Lúc đó còn bao lâu tới hạn? · Bạn có mở rubric không? · Bạn hỏi ai, họ trả lời sao? · Việc đó kéo theo gì? · Lần gần nhất trước đó là khi nào?

**Khi lệch:** khen → Deflect · nói chung chung/hứa tương lai → Anchor ("lần gần nhất là khi nào?") · đề xuất tính năng → Dig ("điều đó giúp bạn làm được gì? hiện tại bạn xử lý sao?")

---

## 4. Insight Summary

Dựa trên 1 cuộc phỏng vấn (transcript: `interview/2A202603709-transcript.md`).

| Thành viên | Người dùng đã nói/làm gì (nguyên văn) | Mình hiểu là gì | Với giả thuyết A |
|---|---|---|---|
| Đỗ Thị Thanh Bình | "mình mới chỉ làm được hai phần và mình tốn rất nhiều thời gian để tìm hiểu yêu cầu của bài toán" | Vướng ngay từ bước hiểu đề, không phải ở bước kiểm tra bài trước khi nộp | Bác bỏ |
| | "vẫn còn hai face cuối mình chưa biết phải làm gì tiếp theo" | Lúc gần hạn, bài còn chưa xong nên chưa có gì để đối chiếu với rubric | Bác bỏ |
| | "dù có AI hỗ trợ nhưng mà mình cũng rất loạn và không thể hiểu kịp được" (~30 phút) | Workaround (dùng AI phân tích đề) đã có sẵn nhưng không hiệu quả khi đang hoảng và sát giờ | Ủng hộ B |
| | "thời gian cũng muộn rồi mà, hơi khó để hỏi các bạn" | Lúc sát hạn, kênh hỏi người thật không dùng được | Chưa rõ |
| | "chọn một phương án hơi đi ngược với yêu cầu một chút đó là dùng AI để hỗ trợ hoàn thiện phần còn lại" | Khi bí, AI bị dùng để làm thay chứ không để hiểu bài | Ngoài giả thuyết (bất ngờ) |

**Đối chiếu nhanh:**
- Lặp ở 2 người trở lên: chưa biết, mới có 1 cuộc phỏng vấn.
- Có bằng chứng: Pain B (thiếu thời gian), cùng một barrier mới là **hiểu đề từ đầu**.
- Không ai nhắc tới: rubric, việc đối chiếu bài với tiêu chí, hậu quả về điểm.
- Bất ngờ: học viên đã dùng AI để phân tích đề nhưng không hiểu kịp, rồi chuyển sang để AI làm thay.

**Insight Summary:**
- **Insight 1:** Barrier xuất hiện sớm, ở bước hiểu yêu cầu đề, chứ không phải ở bước kiểm tra trước khi nộp. Bằng chứng: *"tốn rất nhiều thời gian để tìm hiểu yêu cầu của bài toán"*.
- **Insight 2:** Khi sát hạn, có công cụ giải thích đề cũng không giúp được, vì người học không còn đủ thời gian và đầu óc để tiếp nhận. Bằng chứng: *"dù có AI hỗ trợ nhưng mà mình cũng rất loạn và không thể hiểu kịp được"*.
- **Insight 3:** Khi bí và sát giờ, học viên dùng AI để làm thay phần còn lại. Một tính năng đưa sẵn gợi ý sửa lúc nộp bài có thể làm hành vi này mạnh thêm. Bằng chứng: *"dùng AI để hỗ trợ hoàn thiện phần còn lại"*.

**Giả thuyết A:** bị **bác bỏ trong trường hợp này**. Lý do: người dùng chưa làm xong bài nên chưa có gì để đối chiếu, và điểm vướng nằm ở bước hiểu đề, không phải ở bước kiểm tra. Giả thuyết B được ủng hộ một phần. Mới có 1 cuộc phỏng vấn nên chưa đủ để kết luận cho cả nhóm học viên.

**Ẩn số còn lại:**
- Hậu quả thật về điểm hoặc nhận xét (chưa hỏi được).
- Đây là tình huống lặp lại hay chỉ một lần.
- Người làm xong bài sớm hơn có gặp vấn đề của giả thuyết A không.
- Nếu đề được giải thích rõ ngay đầu buổi (hướng 7 trong Parking Lot) thì học viên có tự làm tiếp được không. Điểm này thử ở ngày 19.

---

## 5. Reflection

**Đỗ Thị Thanh Bình — 2A202603709**

1. **Điều mới mình nhìn ra:** Mình đã nghĩ học viên vướng ở bước cuối, lúc làm xong rồi nhưng không biết bài đã đúng yêu cầu chưa. Thực tế người mình phỏng vấn vướng ngay từ đầu, ở bước hiểu đề, nên đến sát hạn bài còn chưa xong để mà kiểm tra. Bạn ấy cũng đã dùng AI để phân tích đề nhưng vẫn không hiểu kịp, rồi chuyển sang để AI làm thay. Vậy tính năng chấm bài lúc nộp có thể đến quá muộn, và nếu kèm gợi ý sửa sẵn thì còn dễ khiến học viên sửa theo mà không hiểu.
2. **Câu hỏi hiệu quả và chỗ mình làm chưa tốt:** Câu "chỗ nào trong bài khiến bạn chưa chắc" giúp bạn ấy kể ra chi tiết bài có 4 phase mà mới làm được 2. Ở câu hỏi về cách kiểm tra bài, mình liệt kê sẵn các lựa chọn (đọc đề, rubric, hỏi bạn…), như vậy là dẫn dắt. Mình cũng bỏ lỡ hai tín hiệu: chưa hỏi hậu quả về điểm (Big 3 số 3), và không đào tiếp khi bạn ấy nói "hơi đi ngược với yêu cầu". Buổi phỏng vấn kết thúc hơi sớm.
3. **Nếu phỏng vấn lại:** Mình sẽ hỏi câu mở ngắn rồi im lặng để bạn ấy tự kể, không gợi ý đáp án. Mình sẽ hỏi thêm "sau đó bài được chấm thế nào?" và "lần gần nhất trước đó là khi nào?" để biết hậu quả và tình huống có lặp lại không. Mình cũng muốn phỏng vấn thêm một người thường làm xong bài sớm, để xem giả thuyết A có đúng với nhóm đó không.

---

## 6. AI Support Log

| AI đã giúp gì | Ai dùng | Điểm sai / hời hợt | Mình đã tự sửa thế nào |
|---|---|---|---|
| Claude soạn nháp Problem Hypothesis (Chặng 1): capability, actor, JTBD, pain A/B, evidence map | Bình | Bản nháp đặt pain ở bước kiểm tra bài trước khi nộp, chưa tính tới việc học viên có thể vướng ngay từ bước hiểu đề | Giữ thêm giả thuyết cạnh tranh B và dùng phỏng vấn thật để kiểm tra; kết quả phỏng vấn đã bác bỏ A |
| Claude soạn nháp Big 3, Conversation Guide và phiếu phỏng vấn (Chặng 2) | Bình | Bản đầu dùng phiếu tự điền, không hỏi đào sâu được | Chuyển sang phỏng vấn trực tiếp có ghi âm |
| Claude dựng khung repo, README, tách transcript khỏi phần tóm tắt | Bình | Bản tóm tắt AI kèm transcript gốc đọc sai bối cảnh ("đêm muộn" thay vì "trong buổi học") | Chỉ giữ lời thoại gốc làm transcript, bỏ phần tóm tắt AI |
| Claude soạn Insight Summary và nháp Reflection từ transcript | Bình | Dễ kết luận quá mức từ 1 cuộc phỏng vấn | Ghi rõ "bác bỏ trong trường hợp này", không kết luận validated; tự đọc lại và chỉnh reflection theo trải nghiệm của mình |

Phần phỏng vấn và ghi âm do mình tự làm. Transcript tạo bằng công cụ chuyển giọng nói thành chữ, giữ nguyên lời. Không dùng AI để tạo câu trả lời của người được phỏng vấn.
