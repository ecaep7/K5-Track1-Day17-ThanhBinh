# Chặng 1 — Problem Hypothesis

Chuỗi: Solution → Change → Actor → Situation & Job → Pain → Evidence.
Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

---

## 1. Solution

**Case đã chọn:** Case 1 — AI Tutor: Chấm nhanh bài nộp

**Solution directive (nguyên văn):**
Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm "Nộp bài", AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: 1. Chấm sơ bộ theo từng tiêu chí của rubric. 2. Đánh dấu những chỗ chưa đạt ngay trong bài. 3. Gợi ý cách sửa cho từng chỗ. 4. Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

**Phần đang mô tả hình thức:** cột AI Tutor, nút "Nộp bài", chấm điểm sơ bộ, đánh dấu inline, AI. Directive cũng ngầm mặc định hai điều: phản hồi phải đến **đúng lúc bấm nộp**, và phản hồi phải ở **dạng điểm số**.

**Capability trung tính:**
Học viên biết bài của mình đang đáp ứng tiêu chí chấm tới đâu, khi vẫn còn kịp sửa, tức là trước khi bài được tính điểm chính thức.

---

## 2. Change

Solution → học viên thấy bài lệch tiêu chí ở đâu → học viên sửa và nộp lại → **Outcome:** bài cuối đạt yêu cầu tốt hơn, ít mất điểm vì hiểu sai đề

**Các thay đổi được kỳ vọng:**
1. **Biết:** học viên biết mình chưa đạt tiêu chí nào trước khi bài được chấm chính thức.
2. **Làm:** học viên bỏ thêm thời gian sửa và nộp lại, thay vì giữ bản cũ.
3. **Trạng thái:** bản nộp cuối khớp rubric hơn; TA ít phải trừ điểm hay trả bài vì lỗi yêu cầu.

**Output và outcome:** output là điểm sơ bộ, chỗ đánh dấu và gợi ý sửa, phần team tạo ra được. Outcome là học viên sửa bài và bài tốt hơn, phần team chỉ ảnh hưởng được. Nếu học viên chọn giữ bản đã nộp, solution không tạo ra outcome. Nếu học viên sửa máy móc theo gợi ý, điểm có thể tăng mà học viên không thực sự hiểu bài.

---

## 3. Actor

| Actor | Họ đang làm gì? | Pain / hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Học viên | Làm và nộp bài trước hạn | Không chắc mình làm đúng yêu cầu, mất điểm vì hiểu sai đề | Sửa kịp trước khi bị chấm, yên tâm hơn khi nộp |
| TA | Chấm bài theo rubric, trả lời câu hỏi về đề | Chấm lặp lại cùng một lỗi cơ bản, bị hỏi "em làm vậy đúng chưa" | Ít bài lỗi yêu cầu; nhưng có rủi ro phải giải thích khi điểm AI khác điểm TA |
| Giảng viên | Viết đề và rubric | Rubric bị hiểu sai, mục tiêu học tập không đạt | Biết tiêu chí nào hay bị hiểu sai để viết lại đề |
| Chương trình / lab coach | Theo dõi tiến độ, tỉ lệ hoàn thành | Học viên nản, chất lượng đầu ra thấp | Tỉ lệ bài đạt cao hơn |

**Actor chọn điều tra trước:** Học viên

**Lý do:** học viên vừa dùng trực tiếp solution, vừa là người phải đổi hành vi (sửa và nộp lại) để outcome xảy ra. TA có thể là người chịu pain lớn hơn, nên giữ làm nhánh dự phòng nếu evidence từ học viên yếu.

---

## 4. Situation & Job

Tình huống bắt đầu: vừa làm xong bài lab, hạn nộp sắp tới
→ User muốn: nộp một bài đúng điều giảng viên thực sự chấm
→ Hiện tại làm: đọc lại đề, dò rubric (nếu có đọc), hỏi nhóm chat hoặc bạn, dán bài vào ChatGPT/Claude, hoặc nộp luôn
→ Điểm vướng: đề và rubric viết chung chung, không biết "đạt" cụ thể trông như thế nào, không ai xác nhận trước hạn

**Mô tả Situation & Job:**
Khi vừa làm xong bài lab và hạn nộp sắp tới, học viên đang cố đảm bảo bài đáp ứng đúng yêu cầu chấm, bằng cách tự đọc lại đề và rubric, hỏi bạn cùng lớp hoặc dán bài vào một công cụ AI bên ngoài.

**JTBD Hypothesis:**
Khi tôi vừa làm xong bài và sắp tới hạn nộp, tôi muốn biết chắc bài mình đã đáp ứng đúng điều giảng viên sẽ chấm, để có thể nộp mà không mất điểm vì hiểu sai yêu cầu và không phải làm lại.

---

## 5. Pain

**Pain Hypothesis A — thiếu tín hiệu kiểm tra trước hạn:**
Khi vừa làm xong bài sát hạn, học viên gặp khó khăn trong việc nộp một bài đúng yêu cầu, vì không có cách đáng tin để đối chiếu bài với tiêu chí chấm trước khi nộp (rubric chung chung, TA không phản hồi trước hạn), dẫn đến mất điểm ở những lỗi lẽ ra sửa được trong vài phút, hoặc tốn thời gian đi hỏi để tự trấn an.

**Pain Hypothesis B — vấn đề là thời gian, không phải thông tin:**
Khi bắt đầu làm bài sát hạn, học viên gặp khó khăn trong việc nộp một bài đúng yêu cầu, vì không còn thời gian để sửa dù đã biết bài chưa ổn, dẫn đến nộp đại cho kịp hạn và chấp nhận mất điểm.
→ Nếu B đúng, phản hồi đến lúc bấm nộp đã quá muộn, và directive gần như không tạo ra outcome.

**Giả thuyết chọn điều tra trước:** A

**Lý do:** A là logic mà directive đang ngầm tin; kiểm tra A trước giúp xác nhận hoặc bác bỏ chính directive. Evidence cho B (bắt đầu làm lúc nào, nộp lúc nào) lộ ra trong cùng buổi phỏng vấn nên không tốn thêm công.

---

## 6. Evidence

| Cần kiểm tra | Evidence làm tin hơn | Evidence làm nghi ngờ / bác bỏ |
|---|---|---|
| Situation có thật | Kể được một bài cụ thể trong 7 ngày, chỉ ra được chỗ không chắc lúc nộp | Nói chung chung "thỉnh thoảng", không nhớ bài nào, hoặc thấy đề luôn rõ |
| Pain có ý nghĩa | Từng bị trừ điểm hoặc trả bài vì hiểu sai yêu cầu; coi điểm lab là quan trọng | Coi lab là "nộp cho có", không quan tâm điểm |
| Workaround tồn tại | Hỏi nhóm chat, nhắn TA, dán bài vào ChatGPT, dò rubric; mất 15–30 phút trở lên | Không làm gì, nộp luôn; hoặc workaround hiện tại đã đủ tốt |
| Consequence tồn tại | Bị trừ điểm ở một tiêu chí cụ thể, phải nộp lại, nhận xét "chưa đúng yêu cầu" | Điểm không bị ảnh hưởng, hoặc lỗi chỉ là hình thức |
| Pattern có lặp | Xảy ra ở nhiều bài, nhiều người kể giống nhau | Chỉ một lần, do một đề viết tệ |

Dấu hiệu nghiêng về **B**: bắt đầu làm sát hạn, nộp phút chót, nói "biết là chưa ổn nhưng không kịp sửa".

---

## Chốt Problem Hypothesis và park solution

**Problem Hypothesis mang sang Chặng 2:**
Học viên làm xong bài sát hạn không có cách đáng tin để đối chiếu bài với tiêu chí chấm trước khi nộp, nên mất điểm ở những lỗi lẽ ra sửa được, hoặc tốn công đi hỏi để tự trấn an.

**Điều gì phải đúng để giả thuyết đứng vững:**
- Người được phỏng vấn kể được một lần gần đây không chắc bài mình đúng yêu cầu.
- Lúc đó họ còn thời gian và sẵn lòng sửa nếu biết sai ở đâu.
- Lỗi khiến họ mất điểm là lỗi lệch yêu cầu/rubric, không phải thiếu kiến thức nền.
- Workaround hiện tại tốn công hoặc không đáng tin.

**Điều gì có thể khiến sửa hoặc bác bỏ:**
- Nộp sát hạn, không còn thời gian sửa (chuyển sang B).
- Học viên không quan tâm điểm lab.
- Hỏi AI bên ngoài hoặc hỏi bạn đã giải quyết đủ.
- Mất điểm chủ yếu do thiếu kiến thức, không phải hiểu sai đề.
- Pain thực ra nằm ở TA, không phải học viên.

**Solution Parking Lot:**

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | AI chấm sơ bộ theo rubric khi bấm nộp (directive gốc) | AI |
| 2 | Cho nộp bản nháp trước hạn vài giờ để nhận nhận xét nhanh | AI hoặc TA |
| 3 | Rubric kèm ví dụ bài đạt và chưa đạt cho từng tiêu chí | Không AI |
| 4 | Checklist tự kiểm hiện ra trước khi bấm nộp | Không AI |
| 5 | Kênh hỏi đáp đề bài hoặc giờ TA trực trước hạn | Không AI |
| 6 | Học viên review chéo bài nhau theo rubric trước hạn | Không AI |
| 7 | AI giải thích đề và rubric ngay lúc bắt đầu làm (phục vụ nhánh B) | AI |
