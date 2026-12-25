# Buổi 7 — Kho tri thức và các cấp ứng dụng AI cao hơn

- Nguồn: [Buổi 7 | Khóa Fullstack Marketing 2027 | VUKP](https://drive.google.com/file/d/1akQCcQMk671iESrYRbaWVpzzUpLg-wYC/view).
- Thời lượng video: **2:18:55**.
- Phạm vi: Bản tổng hợp từ bản chép lời tự động trên Google Drive, đối chiếu slide tổng kết các thành phần của AI Agent. Tên công cụ và thuật ngữ được chuẩn hóa khi có thể xác định từ ngữ cảnh.
- Đây là buổi thứ ba của học phần AI, tiếp nối buổi 5 về giao việc và công cụ, buổi 6 về Instruction, Memory và Skill.

## Mốc xem lại

| Mốc | Nội dung |
| --- | --- |
| 0:00–2:33 | Giới thiệu kho tri thức và các cấp ứng dụng AI |
| 2:33–14:05 | Vì sao hỏi tài liệu dài có thể bị sót; tổ chức tài liệu để tra cứu tốt hơn |
| 14:05–26:13 | Demo NotebookLM, hỏi đáp có nguồn, sơ đồ, quiz và flashcard |
| 26:13–38:59 | Chia sẻ kho hỏi đáp, tài liệu có quan hệ, cập nhật nguồn và dữ liệu bảng |
| 38:59–44:49 | Kết hợp NotebookLM với Gemini; tổng kết các mảnh ghép của Agent |
| 45:34–59:33 | Ý tưởng ứng dụng marketing; frontend, backend và database |
| 1:02:25–1:18:38 | Demo Google Sheets + Apps Script, sửa lỗi cấu trúc và triển khai web app |
| 1:18:42–1:27:20 | Hosting, domain và DNS qua ví dụ minh họa |
| 1:27:35–1:42:45 | Showcase hệ thống vận hành, Ideas Hub và AI xin người phụ trách quyết định |
| 1:43:02–1:52:04 | Chọn việc để giao AI, hiểu nhu cầu cá nhân và tổng kết học phần |
| 1:53:55–2:14:57 | Trò chơi ôn tập kiến thức ba buổi |
| 2:15:31–2:18:47 | Quà tặng, feedback và kết thúc |

## 1. Kho tri thức giúp AI tra cứu tài liệu của mình

Khi đưa tài liệu dài vào một ứng dụng AI, câu trả lời có thể dựa vào những đoạn được tìm và đưa vào ngữ cảnh xử lý. Giảng viên dùng hình ảnh người đi tìm thông tin trong tài liệu để giải thích quá trình này. Một nội dung có thể liên quan đến nhiều phần nhưng kết quả tra cứu chỉ lấy được một số đoạn, dẫn đến câu trả lời thiếu bối cảnh.

Bài học nhấn mạnh việc tổ chức tài liệu và quy tắc đọc. Những mô tả về cách chia đoạn trong lớp là cách giải thích cơ chế tra cứu, cần xét theo ứng dụng và cách xử lý tệp thực tế.

### Làm tài liệu dễ tra cứu

1. **Có mục lục và hệ thống tiêu đề.** Chia chương, phần, mục con theo thứ bậc như 1, 1.1, 1.2.
2. **Chia theo ý nghĩa.** Giữ một đơn vị kiến thức đủ nội dung trước khi ngắt. Tránh tách điều kiện áp dụng khỏi phần giải thích hoặc ngoại lệ.
3. **Tóm tắt ý chính của từng phần.** Giúp tìm đúng chủ đề trước khi đọc chi tiết.
4. **Ghi quan hệ giữa các phần.** Nếu đọc mục này cần xem mục cha hoặc một mục liên quan, nêu rõ liên kết đó.
5. **Có hướng dẫn dùng tài liệu.** Quy định nguồn nào dùng cho việc nào, lúc nào cần đọc thêm và cách giải quyết thông tin có vẻ mâu thuẫn.
6. **Kiểm tra câu trả lời bằng nguồn.** Mở đoạn trích dẫn, kiểm tra điều kiện và những phần liên quan trước khi dùng kết quả.

Với tài liệu có nhiều tầng như quy định, hướng dẫn và các bản cập nhật, cần giữ thông tin về quan hệ, phiên bản và thời điểm áp dụng. Ví dụ trong lớp về tài liệu pháp luật minh họa nhu cầu này. Khi sử dụng thực tế, việc đánh giá hiệu lực và cách áp dụng cần được người có chuyên môn xác nhận.

## 2. NotebookLM trong bài thực hành

NotebookLM được dùng làm nơi tập hợp nguồn và hỏi đáp theo tài liệu. Trong demo, giảng viên đưa nhiều dạng nguồn vào notebook, tìm kiến thức, xem dẫn chứng và tạo các dạng tài liệu học tập.

| Cách dùng trong lớp | Mục đích |
| --- | --- |
| Đưa tài liệu, văn bản và nguồn video vào notebook | Gom nguồn theo chủ đề |
| Hỏi đáp và mở dẫn chứng | Tìm lại nội dung, kiểm tra câu trả lời với tài liệu |
| Sơ đồ tư duy | Nhìn cấu trúc và các nhánh kiến thức |
| Tổng quan bằng âm thanh, video, slide hoặc infographic | Trình bày lại nội dung theo dạng khác |
| Quiz | Tự kiểm tra, xem đáp án và lời giải thích |
| Flashcard | Nhớ lại kiến thức bằng câu hỏi và đáp án |
| Chia sẻ chế độ chat | Cho người khác hỏi đáp theo kho tài liệu đã chuẩn bị |

Giảng viên minh họa bằng tài liệu công ty, sản phẩm, khách hàng và sách toán lớp 5 dạng scan. Với tài liệu scan, cần kiểm tra các chỗ nhận dạng dễ sai như số, công thức và hình. Với quiz, người phụ trách chọn lại câu hỏi và kiểm tra đáp án trước khi dùng để đánh giá.

Ví dụ ứng dụng trong doanh nghiệp là kho hỏi đáp về quy định nội bộ. Nhân sự có thể tự tìm thông tin từ tài liệu đã chuẩn bị. Khi chia sẻ, cần chọn đúng tài liệu và phạm vi người được xem.

### Hai điểm cần chú ý trong demo

- **Cập nhật nguồn.** Giảng viên lưu ý nguồn nhập vào notebook có thể là bản chụp tại thời điểm thêm. Khi tài liệu gốc thay đổi, kiểm tra việc đồng bộ hoặc cập nhật nguồn trước khi dùng câu trả lời.
- **Dữ liệu có cấu trúc.** Với bảng nhiều hàng cần lọc, cộng, tính trung bình hoặc tính chi phí, bài học quay về cách dùng bảng tính, công thức hay mã xử lý. Cần làm sạch dữ liệu và đối chiếu kết quả như phần dashboard ở buổi 6.

Các thao tác, tùy chọn chia sẻ và giới hạn được mô tả theo phiên bản công cụ trong video.

## 3. Kết hợp kho kiến thức với năng lực giải quyết vấn đề

Ví dụ marketing trong lớp kết hợp kiến thức lưu ở NotebookLM với Gemini để viết nội dung hoặc xây lộ trình học. Người dùng chọn notebook làm nguồn, nêu công việc cần giải quyết và yêu cầu AI vận dụng kiến thức liên quan.

Một cách thực hành là đưa tài liệu sản phẩm và kiến thức marketing vào kho, sau đó giao đề bài với mục tiêu, người đọc, thông điệp, định dạng và tiêu chí kiểm tra. Đối chiếu các thông tin sản phẩm trong bản nháp với tài liệu nguồn trước khi dùng.

Slide ở khoảng **43:21** tổng kết năm mảnh ghép.

| Thành phần | Vai trò trong mô hình được dạy |
| --- | --- |
| **Instruction** | Mô tả công việc và quy tắc mặc định |
| **Memory** | Thông tin về người dùng, được gọi khi liên quan |
| **Tools / MCP** | Công cụ giúp trợ lý thực hiện thao tác |
| **Skills** | Quy trình và hướng dẫn làm một loại việc |
| **Knowledge Base** | Sách, tài liệu và nguồn để tra cứu |

Người dùng đưa yêu cầu, Agent xử lý với những thành phần cần thiết rồi trả kết quả. Giảng viên dùng khung này để giải thích cách chuyển giữa các ứng dụng mà vẫn giữ được tư duy tổ chức trợ lý.

## 4. Demo ứng dụng quản lý marketing

Giảng viên mở rộng từ một trợ lý cá nhân sang hệ thống có dữ liệu, giao diện và nhiều người hoặc AI cùng làm việc. Ví dụ được chọn là ứng dụng quản lý ý tưởng, bài đăng và quảng cáo từ Google Sheets.

### Ba phần của ứng dụng

| Phần | Nội dung minh họa |
| --- | --- |
| **Database** | Google Sheets chứa các bảng ý tưởng, bài đăng và quảng cáo |
| **Backend** | Apps Script xử lý yêu cầu, đọc dữ liệu và cập nhật trạng thái |
| **Frontend** | Giao diện người dùng xem tổng quan, mở các mục và thực hiện thao tác |

Bài học còn phân biệt giao diện đẹp với trải nghiệm sử dụng. Người dùng cần kiểm tra nút có dễ tìm, cách thao tác có quen thuộc và phản hồi sau mỗi hành động có rõ hay không.

### Luồng thực hành trong video

1. Chuẩn bị bản sao Google Sheet và xác định các tab, tên cột, dữ liệu đang có.
2. Đưa đúng đường dẫn bảng của mình vào yêu cầu cho AI.
3. Nêu mục tiêu quản lý marketing, những màn hình cần có và dữ liệu mỗi màn hình sử dụng.
4. Yêu cầu tạo hai tệp của demo là **Code.gs** và **Index.html**, kèm hướng dẫn từng bước.
5. Mở Apps Script từ Google Sheets, đặt mã xử lý và mã giao diện vào đúng loại tệp.
6. Nếu mã có hàm khởi tạo như **setup**, đọc hướng dẫn và chạy bước khởi tạo phù hợp, rồi kiểm tra nhật ký thực thi.
7. Triển khai dưới dạng web app với tài khoản và phạm vi truy cập phù hợp.
8. Mở ứng dụng, thử đọc và cập nhật một bản ghi mẫu, đối chiếu thay đổi trong Sheet.

Trong demo có lỗi vì AI tạo mã trước khi đọc đúng cấu trúc bảng. Cách xử lý được nhắc lại là yêu cầu đọc nguồn, xác nhận tên tab và cột, sau đó sửa theo cấu trúc thật. Khi cần hỏi tiếp, cung cấp thông báo lỗi hoặc ảnh màn hình của bước đang vướng.

Đây là mô tả bài thực hành trong lớp. Để dùng với dữ liệu thật, cần kiểm tra quyền truy cập, dữ liệu có thể xem hoặc sửa và kết quả ghi về bảng.

### Hosting, domain và DNS

Giảng viên dùng ví dụ một công trình được mang ra đặt ở nơi có thể truy cập để giải thích hosting, rồi dùng địa chỉ dễ nhớ để giải thích domain. DNS làm nhiệm vụ phân giải tên sang địa chỉ phục vụ truy cập.

Apps Script được dùng để đưa ứng dụng mẫu vào sử dụng nhanh trong lớp. Phần thảo luận tiếp theo nhắc tới các dịch vụ hosting và tên miền riêng khi muốn đưa sản phẩm ra ngoài. Lựa chọn triển khai phụ thuộc vào kiến trúc, quyền truy cập và nhu cầu vận hành.

## 5. Showcase để mở rộng ý tưởng ứng dụng

### Hệ thống vận hành

Giảng viên giới thiệu hệ thống có đơn hàng, khách hàng, sản phẩm, affiliate, hóa đơn và thông tin vận hành. Mục đích của showcase là hình dung dữ liệu và quy trình được tổ chức chung để người cùng AI có thể dùng.

### Ideas Hub

Nỗi đau được nêu là lưu rất nhiều bài hay nhưng hiếm khi mở lại. Quy trình minh họa gồm:

1. Gửi đường dẫn hoặc nội dung vào nơi thu nhận.
2. AI trích xuất nội dung, tóm tắt ý chính, lưu nguồn và phân loại.
3. Tìm lại theo chủ đề hoặc những nội dung có liên quan.
4. Kết nối ý tưởng với content pillar và kế hoạch nội dung.
5. Dùng ý tưởng được chọn để triển khai bài viết và đưa lại vào quy trình duyệt.

Hệ thống còn minh họa các liên kết chéo giữa kiến thức. Giá trị của kho nằm ở khả năng tìm và đưa thông tin đã lưu vào công việc tiếp theo.

### AI báo lại khi cần người quyết định

Ví dụ chatbot gặp câu hỏi hoặc tình huống chưa được hướng dẫn. Hệ thống gửi ngữ cảnh và đề xuất để người phụ trách lựa chọn hoặc chỉ định cách xử lý. Người phụ trách có thể đọc lại cuộc trao đổi trước khi quyết định.

Cách tổ chức này cần xác định những việc AI được làm, tình huống cần báo người và thông tin phải gửi kèm. Đây là ý tưởng từ showcase, cần thêm thiết kế và thử nghiệm để thành hệ thống sử dụng thực tế.

## 6. Các ý được ôn lại trong trò chơi cuối buổi

- Giao việc rõ về bối cảnh, mục đích và đầu ra.
- Kiểm tra câu trả lời và số liệu với nguồn.
- Dùng Instruction cho quy tắc chung, Memory cho thông tin cá nhân liên quan và Skill cho quy trình lặp lại.
- Tổ chức tài liệu dài để tra cứu đủ bối cảnh.
- Dùng kho kiến thức cho nguồn, kết hợp AI giải quyết vấn đề để tạo sản phẩm.
- Dùng công thức hoặc mã cho tính toán dữ liệu bảng, rồi đối chiếu kết quả.
- Chọn công việc giao cho AI dựa trên mục tiêu và khả năng thực tế của công cụ.
- Trong phần quiz, lớp nhắc việc loại tên và số điện thoại khách hàng trước khi đưa review vào công cụ.

## 7. Phần thực hành để tự ôn

Trong bản chép lời đã đọc, phần cuối buổi chủ yếu là tổng kết, trò chơi và feedback. Có thể dùng hai bài thực hành dưới đây để ôn nội dung buổi 7.

**Bài 1 — Kho kiến thức marketing.** Chọn một nhóm tài liệu sản phẩm hoặc kiến thức đã học, tạo notebook, đặt vài câu hỏi cần đọc nhiều phần và đối chiếu trích dẫn. Sau đó dùng nguồn đó cho một bản nháp nội dung có đề bài rõ ràng.

**Bài 2 — Ứng dụng quản lý content.** Dùng bảng mẫu có ý tưởng, bài đăng và quảng cáo. Nhờ AI xác nhận cấu trúc nguồn trước khi tạo giao diện. Thử một luồng thay đổi trạng thái và kiểm tra dữ liệu ghi lại trong Sheet.

Ghi lại kết quả, lỗi gặp phải và điều sẽ sửa để bổ sung vào Skill đã học ở buổi 6.
