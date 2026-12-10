# 1 Thiết kế và quy mô dữ liệu

## 1.1 Phạm vi dữ liệu

Nghiên cứu tập trung vào đánh giá dịch máy từ tiếng Anh sang tiếng Việt hiện đại. Đơn vị dữ liệu là một câu hoàn chỉnh hoặc một lượt hội thoại, có thể đi kèm ngữ cảnh của đoạn văn chứa câu đó.

Mỗi mẫu dữ liệu bao gồm các thành phần:

| Thành phần | Nội dung |
|---|---|
| Source | Câu nguồn tiếng Anh |
| Reference | Bản dịch tham chiếu do con người thực hiện và kiểm chứng |
| Context | Ngữ cảnh cần thiết để hiểu câu nguồn |
| Hypothesis | Bản dịch cần đánh giá |
| Human Evaluation | Kết quả đánh giá theo bộ tiêu chí tiếng Việt phát triển từ LQM |
| Metric Scores | Kết quả đánh giá của các metric tự động |

Nghiên cứu sử dụng LQM làm framework nền tảng để xây dựng bộ tiêu chí đánh giá phù hợp với tiếng Việt, không sử dụng nguyên bản LQM như một chuẩn đánh giá tuyệt đối.

## 1.2 Phân chia tập dữ liệu

Dữ liệu được chia thành ba tập, tương ứng với ba mục đích nghiên cứu khác nhau.

| Tập dữ liệu | Quy mô câu nguồn | Mục đích |
|---|---:|---|
| Tập đánh giá thử (Development Set) | 10 | Hoàn thiện bộ tiêu chí đánh giá tiếng Việt |
| Tập dữ liệu tự nhiên (Natural Test Set) | 240 | Đánh giá hiệu quả của các metric trong điều kiện thực tế |
| Tập dữ liệu thử thách (Challenge Test Set) | Xác định sau | Kiểm chứng khả năng đánh giá từng hiện tượng ngôn ngữ trong điều kiện có kiểm soát |

Ba tập sử dụng các câu nguồn riêng biệt và không trùng lặp về văn bản gốc. Kết quả của từng tập được sử dụng đúng với mục đích thiết kế, không gộp chung để đưa ra kết luận tổng thể.

## 1.3 Tập đánh giá thử (Development Set)

**Quy mô:** 10 câu nguồn, tương ứng với 30 bản dịch tự nhiên.

Tập đánh giá thử được sử dụng để hoàn thiện bộ tiêu chí đánh giá tiếng Việt trước khi tiến hành đánh giá chính thức.

Sau khi nghiên cứu LQM và xây dựng bộ tiêu chí ban đầu, cả ba thành viên đánh giá độc lập tập dữ liệu này để xác định:

- Những tiêu chí có định nghĩa chưa rõ ràng.
- Những tiêu chí có phạm vi chồng chéo.
- Những lỗi tiếng Việt chưa được bao phủ.
- Sự khác biệt trong cách xác định mức độ nghiêm trọng của lỗi.
- Những trường hợp có nhiều cách diễn đạt hợp lệ.

Các thành viên thảo luận kết quả, sửa đổi tiêu chí và thống nhất phương pháp đánh giá.

Việc sử dụng một tập dữ liệu riêng giúp tránh thay đổi tiêu chí trong quá trình đánh giá chính thức, đảm bảo toàn bộ dữ liệu chính thức được đánh giá bằng cùng một phương pháp.

Tập đánh giá thử chỉ chứa các bản dịch tự nhiên mà nhóm chưa biết trước lỗi. Không sử dụng dữ liệu thử thách do nhóm tự xây dựng vì các thành viên đã biết trước những lỗi được tạo ra.

Quy mô 30 bản dịch phục vụ việc thống nhất phương pháp ban đầu, không nhằm chứng minh độ tin cậy thống kê của bộ tiêu chí. Nếu phát hiện những tiêu chí chưa rõ ràng, nhóm bổ sung các ví dụ cần thiết trước khi cố định phương pháp đánh giá.

## 1.4 Tập dữ liệu tự nhiên (Natural Test Set)

**Quy mô:** 240 câu nguồn thuộc sáu lĩnh vực, tương ứng với 800 bản dịch cần đánh giá.

Đây là tập dữ liệu chính của nghiên cứu. Các câu nguồn được thu thập từ văn bản thực tế và dịch bằng các mô hình dịch máy. Đầu ra của mô hình được giữ nguyên, không chủ động sửa lỗi hoặc tạo thêm lỗi.

Tập dữ liệu tự nhiên gồm hai điều kiện thực nghiệm.

### 1.4.1 Dịch không có ngữ cảnh

Toàn bộ 240 câu nguồn được dịch trong điều kiện mô hình chỉ nhận câu cần dịch, không được cung cấp các câu xung quanh, thông tin người nói, người nghe hoặc bản dịch tham chiếu.

**Quy mô:** 720 bản dịch.

Thiết lập này tạo ra dữ liệu phản ánh cách các hệ thống dịch máy xử lý câu độc lập, đồng thời cung cấp nhiều mức độ chất lượng và nhiều dạng lỗi khác nhau để kiểm chứng các metric.

### 1.4.2 Dịch có ngữ cảnh

Sử dụng lại 80 câu thuộc lĩnh vực hội thoại và kể chuyện trong tập 240 câu nguồn. Các câu này được dịch thêm một lần bằng Qwen3-8B với thông tin ngữ cảnh.

**Quy mô:** 80 bản dịch bổ sung.

Ngữ cảnh bao gồm các câu hoặc lượt hội thoại xung quanh, thông tin người nói, người nghe và quan hệ xã hội nếu có thể xác định từ văn bản gốc.

Ví dụ:

| Thành phần | Nội dung |
|---|---|
| Câu nguồn | I'll help you tomorrow. |
| Ngữ cảnh | Người con đang nói chuyện với mẹ |
| Bản dịch không ngữ cảnh | Ngày mai tôi sẽ giúp bạn. |
| Bản dịch có ngữ cảnh | Ngày mai con sẽ giúp mẹ. |

Thiết lập này kiểm chứng hai vấn đề:

- Việc cung cấp ngữ cảnh ảnh hưởng như thế nào đến chất lượng dịch tiếng Việt.
- Các metric tự động có nhận biết được sự thay đổi chất lượng giữa hai điều kiện dịch hay không.

Khi đánh giá các bản dịch, con người được cung cấp cùng một ngữ cảnh. Những metric không hỗ trợ ngữ cảnh được phân tích riêng về giới hạn thông tin đầu vào.

### 1.4.3 Ý nghĩa của tập dữ liệu tự nhiên

Tập dữ liệu tự nhiên phục vụ các mục tiêu chính của nghiên cứu:

- Khảo sát những lỗi thực tế xuất hiện trong dịch máy Anh – Việt.
- Kiểm chứng tính nhất quán khi áp dụng bộ tiêu chí đánh giá tiếng Việt.
- Đo mức độ phù hợp giữa các metric tự động và đánh giá của con người.
- Phân tích hiệu quả của metric trên các lĩnh vực và hiện tượng ngôn ngữ khác nhau.
- Khảo sát ảnh hưởng của ngữ cảnh đến chất lượng dịch và khả năng đánh giá.

Hạn chế của tập dữ liệu tự nhiên là không kiểm soát được loại lỗi, số lượng lỗi và sự xuất hiện đồng thời của nhiều lỗi trong một bản dịch.

Đây là cơ sở để xây dựng thêm tập dữ liệu thử thách.

## 1.5 Tập dữ liệu thử thách (Challenge Test Set)

Tập dữ liệu thử thách được xây dựng nhằm kiểm chứng khả năng đánh giá của các metric đối với từng hiện tượng ngôn ngữ trong điều kiện có kiểm soát.

Khác với dữ liệu tự nhiên, nhóm chủ động xây dựng các cặp bản dịch có sự khác biệt về một hiện tượng ngôn ngữ cụ thể, đồng thời giữ nguyên tối đa những thành phần không liên quan.

### 1.5.1 Lý do xây dựng tập dữ liệu thử thách

Tập dữ liệu tự nhiên tồn tại ba hạn chế chính.

**Thứ nhất, khó cô lập ảnh hưởng của từng loại lỗi.** Một bản dịch có thể đồng thời mắc lỗi ngữ nghĩa, cú pháp và xưng hô. Khi metric đánh giá bản dịch đó, rất khó xác định loại lỗi nào thực sự ảnh hưởng đến điểm số.

**Thứ hai, sự phân bố lỗi không đồng đều.** Những hiện tượng quan trọng đối với tiếng Việt như xưng hô, hàm ý hoặc từ chỉ loại có thể xuất hiện với số lượng quá ít để đưa ra kết luận riêng biệt.

**Thứ ba, khó kiểm tra khả năng chấp nhận nhiều cách dịch hợp lệ.** Metric có thể phạt một bản dịch chỉ vì cách diễn đạt khác với bản dịch tham chiếu, mặc dù bản dịch không mắc lỗi.

Tập dữ liệu thử thách bổ sung bằng chứng có kiểm soát để giải quyết những hạn chế trên.

### 1.5.2 Phân loại dữ liệu thử thách

Tập dữ liệu thử thách gồm ba loại kiểm thử.

| Loại kiểm thử | Tỷ lệ định hướng | Mục đích |
|---|---:|---|
| Bản dịch đúng – sai | 75% | Kiểm tra khả năng nhận biết lỗi |
| Bản dịch đúng – đúng | 12,5% | Kiểm tra khả năng chấp nhận các cách diễn đạt hợp lệ |
| Bản dịch có lỗi nhẹ – lỗi nặng | 12,5% | Kiểm tra khả năng phản ánh mức độ nghiêm trọng |

**A. Bản dịch đúng – sai**

Mỗi cặp gồm một bản dịch đúng và một bản dịch chứa lỗi có chủ đích.

Ví dụ:

- Source: The company did not increase prices.
- A: Công ty không tăng giá.
- B: Công ty tăng giá.

Metric được kỳ vọng đánh giá A tốt hơn B.

Nhóm này chiếm tỷ trọng lớn nhất vì khả năng nhận biết từng loại lỗi là trọng tâm của nghiên cứu.

**B. Bản dịch đúng – đúng**

Mỗi cặp gồm hai bản dịch đều hợp lệ nhưng có cách diễn đạt khác nhau.

Ví dụ:

- Source: She returned home after work.
- A: Cô ấy trở về nhà sau giờ làm việc.
- B: Tan làm, cô ấy về nhà.

Metric được kỳ vọng không phạt quá mức một bản dịch chỉ vì nó khác bản dịch tham chiếu về mặt từ ngữ hoặc cấu trúc.

Nhóm này giúp phân biệt một metric thực sự nhận biết lỗi với một metric chỉ nhạy cảm với sự khác biệt văn bản.

**C. Bản dịch có lỗi nhẹ – lỗi nặng**

Mỗi cặp gồm hai bản dịch có lỗi nhưng mức độ ảnh hưởng khác nhau.

Ví dụ:

- Source: The temperature increased significantly.
- A: Nhiệt độ tăng đáng kễ.
- B: Nhiệt độ giảm đáng kể.

Metric được kỳ vọng đánh giá A tốt hơn B vì lỗi chính tả trong A ít ảnh hưởng đến nội dung hơn lỗi làm đảo ngược thông tin trong B.

Tỷ lệ 6 : 1 : 1 phản ánh thứ tự ưu tiên của ba mục tiêu kiểm thử. Đây là định hướng phân bổ ban đầu, không phải tỷ lệ được quy định bởi LQM hoặc được chứng minh tối ưu bằng thống kê.

### 1.5.3 Phương pháp xác định số lượng mẫu

Số lượng mẫu thử thách được xác định sau khi hoàn thiện bộ tiêu chí đánh giá tiếng Việt và khảo sát sự phân bố lỗi trong dữ liệu tự nhiên.

**Bước 1 — Xác định các loại lỗi cần kiểm chứng**

Các loại lỗi được lựa chọn dựa trên:

- Mức độ liên quan đến đặc trưng ngôn ngữ tiếng Việt.
- Mức độ ảnh hưởng đến chất lượng dịch.
- Số lượng trường hợp xuất hiện trong dữ liệu tự nhiên.
- Khả năng tạo ra lỗi có kiểm soát.

Không bắt buộc mọi loại lỗi trong bộ tiêu chí đều có tập thử thách riêng.

**Bước 2 — Xác định mức độ chi tiết của kết luận**

Nhóm xác định phạm vi kết luận ở cấp độ nhóm lỗi hoặc loại lỗi cụ thể.

Ví dụ, kết luận về khả năng đánh giá ngữ dụng nói chung có yêu cầu dữ liệu khác với việc đưa ra kết luận riêng cho hàm ý, mỉa mai và lời yêu cầu gián tiếp.

Mức độ chi tiết của kết luận càng cao thì số lượng mẫu cần thiết càng lớn.

**Bước 3 — Xác định số mẫu cho từng loại lỗi**

Nếu mục tiêu là ước lượng tỷ lệ metric xếp hạng đúng các cặp bản dịch, số lượng mẫu có thể được tính từ công thức ước lượng tỷ lệ:

n = z² × p(1 − p) / e²

Trong đó:

- n: số cặp cần thiết.
- z: hệ số tương ứng với mức tin cậy.
- p: tỷ lệ đánh giá đúng dự kiến.
- e: biên sai số chấp nhận được.

Với mức tin cậy 95% và lựa chọn thận trọng p = 0,5, số lượng mẫu tham khảo như sau:

| Biên sai số mục tiêu | Số cặp cho mỗi loại lỗi |
|---|---:|
| ±25 điểm phần trăm | 16 |
| ±20 điểm phần trăm | 25 |
| ±15 điểm phần trăm | 43 |
| ±10 điểm phần trăm | 97 |
| ±5 điểm phần trăm | 385 |

Công thức này chỉ cung cấp ước tính cỡ mẫu dưới giả định các mẫu được lấy độc lập từ một phân bố xác định.

Do dữ liệu thử thách được xây dựng có chủ đích, các con số trên được sử dụng để định hướng quy mô và độ chính xác, không đảm bảo khả năng khái quát kết quả sang toàn bộ dữ liệu dịch máy thực tế.

Nếu mục tiêu là chứng minh sự khác biệt giữa hai metric, cỡ mẫu được xác định bằng phương pháp thống kê dành cho dữ liệu ghép cặp.

**Bước 4 — Xác định tổng số mẫu**

Tổng số cặp đúng – sai bằng tổng số cặp được phân bổ cho từng loại lỗi đã lựa chọn.

Số cặp đúng – đúng và lỗi nhẹ – lỗi nặng được xác định dựa trên mục tiêu phân tích riêng của hai nhóm, sử dụng tỷ lệ 6 : 1 : 1 làm định hướng ban đầu.

Trong trường hợp nguồn lực không đủ, nhóm thu hẹp phạm vi các loại lỗi cần đưa ra kết luận riêng biệt thay vì phân bổ quá ít mẫu cho tất cả các loại lỗi.

Toàn bộ số lượng mẫu, loại lỗi và kết quả kỳ vọng được thống nhất trước khi xem kết quả của các metric tự động.

### 1.5.4 Kiểm soát chất lượng dữ liệu thử thách

Các thành viên kiểm tra chéo trong quá trình xây dựng để đảm bảo:

- Lỗi được tạo ra thực sự tồn tại.
- Không xuất hiện thêm lỗi ngoài ý muốn.
- Bản dịch có tính tự nhiên và lỗi tương tự những lỗi có thể xuất hiện trong thực tế.
- Bản dịch đúng không mặc định sao chép nguyên văn bản dịch tham chiếu.
- Các mẫu có sự đa dạng về nội dung và cấu trúc.

Không thực hiện lại toàn bộ quá trình đánh giá độc lập sau khi cả nhóm đã thống nhất nhãn lỗi và kết quả kỳ vọng.

Kết quả trên tập dữ liệu thử thách được báo cáo riêng với dữ liệu tự nhiên và không được sử dụng để suy ra tần suất mắc lỗi thực tế của các mô hình dịch.

## 1.6 Tổng hợp quy mô dữ liệu

Gọi N là số cặp dữ liệu thử thách được xác định sau khi hoàn thiện bộ tiêu chí đánh giá.

| Tập dữ liệu | Câu nguồn riêng biệt | Bản dịch cần đánh giá |
|---|---:|---:|
| Đánh giá thử | 10 | 30 |
| Tự nhiên – không ngữ cảnh | 240 | 720 |
| Tự nhiên – có ngữ cảnh | Tái sử dụng 80 câu | 80 |
| Thử thách | N | 2N |
| **Dữ liệu chính thức** | **240 + N** | **800 + 2N** |
| **Toàn bộ nghiên cứu** | **250 + N** | **830 + 2N** |

Mỗi câu nguồn có một bản dịch tham chiếu được con người thực hiện và kiểm chứng. Bản dịch tham chiếu không được tính vào số bản dịch cần đánh giá.

Dữ liệu khảo sát bên ngoài được lựa chọn từ tập dữ liệu chính thức, không hình thành một tập dữ liệu mới.

---

# 2 Phân phối dữ liệu

## 2.1 Nguyên tắc phân phối

Dữ liệu được phân phối theo bốn chiều:

| Chiều phân phối | Mục đích |
|---|---|
| Lĩnh vực nội dung | Đảm bảo đa dạng loại văn bản |
| Hiện tượng ngôn ngữ | Bao phủ những đặc trưng cần nghiên cứu |
| Độ dài và cấu trúc câu | Đảm bảo đa dạng độ phức tạp |
| Ngữ cảnh | Bao phủ những hiện tượng không thể đánh giá đầy đủ bằng câu độc lập |

Các chiều phân phối có thể giao nhau. Một câu thuộc lĩnh vực hội thoại có thể đồng thời chứa hiện tượng xưng hô, phủ định và cấu trúc câu điều kiện.

Việc phân phối dữ liệu phục vụ mục tiêu nghiên cứu có chủ đích, không nhằm tái hiện chính xác tỷ lệ sử dụng dịch máy trong thực tế.

## 2.2 Phân phối theo lĩnh vực

Tập dữ liệu tự nhiên gồm 240 câu nguồn, được phân bổ đồng đều giữa sáu lĩnh vực.

| Lĩnh vực | Số câu | Tỷ lệ |
|---|---:|---:|
| Tin tức – kinh tế | 40 | 16,67% |
| Khoa học – công nghệ | 40 | 16,67% |
| Hướng dẫn – đời sống | 40 | 16,67% |
| Hội thoại | 40 | 16,67% |
| Kể chuyện – văn hóa | 40 | 16,67% |
| Hành chính – trang trọng | 40 | 16,67% |
| **Tổng** | **240** | **100%** |

### Tin tức – kinh tế

Tập trung vào số liệu, tên riêng, thời gian, địa điểm, quan hệ nhân quả, ý phủ định và tính chính xác của thông tin.

Lĩnh vực này phục vụ việc đánh giá khả năng bảo toàn nội dung và phát hiện những lỗi làm sai lệch thông tin thực tế.

### Khoa học – công nghệ

Tập trung vào thuật ngữ chuyên ngành, từ đa nghĩa, định nghĩa, cấu trúc câu phức và quan hệ giữa các khái niệm.

Lĩnh vực này kiểm tra khả năng đánh giá độ chính xác của bản dịch trong những văn bản có yêu cầu cao về nội dung và tính logic.

### Hướng dẫn – đời sống

Tập trung vào trình tự hành động, điều kiện, ngoại lệ, số lượng, đơn vị đo và mức độ bắt buộc.

Lĩnh vực này đặc biệt phù hợp để khảo sát mức độ nghiêm trọng của lỗi vì những thay đổi nhỏ trong bản dịch có thể làm thay đổi hành động mà người đọc cần thực hiện.

### Hội thoại

Tập trung vào đại từ nhân xưng, vai vế, quan hệ xã hội, phép lịch sự, hàm ý, cảm xúc và mục đích giao tiếp.

Đây là lĩnh vực quan trọng đối với nghiên cứu tiếng Việt vì nhiều đặc trưng ngôn ngữ không thể được đánh giá đầy đủ nếu thiếu thông tin về người nói và người nghe.

### Kể chuyện – văn hóa

Tập trung vào tham chiếu nhân vật, thành ngữ, sắc thái, văn phong và những cách diễn đạt phụ thuộc ngữ cảnh.

Lĩnh vực này giúp kiểm tra khả năng metric chấp nhận nhiều cách dịch hợp lệ và nhận biết những lỗi không thể xác định bằng sự tương đồng từ vựng đơn thuần.

### Hành chính – trang trọng

Tập trung vào nghĩa vụ, điều kiện, mức độ bắt buộc, mức độ chắc chắn, thuật ngữ hành chính và tính trang trọng.

Lĩnh vực này phục vụ việc kiểm tra khả năng bảo toàn nội dung chính xác đồng thời duy trì phong cách giao tiếp phù hợp.

## 2.3 Phân phối theo hiện tượng ngôn ngữ

Sáu cấp độ ngôn ngữ học của LQM được sử dụng làm cơ sở ban đầu để xác định những hiện tượng cần bao phủ trong dữ liệu.

| Cấp độ | Hiện tượng cần khảo sát | Mức độ ưu tiên |
|---|---|---|
| Ngôn ngữ học xã hội (Sociolinguistics) | Xưng hô, vai vế, quan hệ xã hội, mức độ trang trọng, phương ngữ | Cao |
| Ngữ dụng (Pragmatics) | Hàm ý, ý định giao tiếp, thành ngữ, mỉa mai, sắc thái | Cao |
| Ngữ nghĩa (Semantics) | Phủ định, số liệu, đa nghĩa, thêm hoặc bỏ ý, quan hệ logic | Cao |
| Hình thái – cú pháp (Morphosyntax) | Từ chỉ loại, trật tự từ, hư từ, thời – thể, cấu trúc câu | Cao |
| Chính tả (Orthography) | Dấu thanh, dấu phụ, viết hoa, dấu câu | Trung bình |
| Biểu diễn ký tự (Graphetics) | Ký tự bất thường, lỗi mã hóa văn bản | Thấp |

Danh sách trên phục vụ thiết kế và lựa chọn dữ liệu, không phải danh sách tiêu chí đánh giá tiếng Việt cuối cùng.

**Đối với dữ liệu tự nhiên:** lựa chọn các câu nguồn chứa những hiện tượng ngôn ngữ đa dạng, không áp đặt trước số lượng lỗi mà các mô hình phải mắc.

**Đối với dữ liệu thử thách:** phân bổ số lượng mẫu theo những loại lỗi được lựa chọn sau khi hoàn thiện bộ tiêu chí đánh giá và khảo sát dữ liệu tự nhiên.

Ưu tiên các hiện tượng đặc trưng của tiếng Việt, những lỗi có ảnh hưởng lớn đến chất lượng dịch và những lỗi khó phân tích riêng biệt trên dữ liệu tự nhiên.

Biểu diễn ký tự không phải trọng tâm của nghiên cứu. Các lỗi thuộc nhóm này vẫn được ghi nhận nếu xuất hiện trong dữ liệu tự nhiên, nhưng không bắt buộc xây dựng tập thử thách riêng.

## 2.4 Phân phối theo độ dài

Tập 240 câu nguồn tự nhiên được phân phối theo số từ trong câu tiếng Anh.

| Độ dài | Số câu | Tỷ lệ |
|---|---:|---:|
| 1–5 từ | 12 | 5% |
| 6–15 từ | 72 | 30% |
| 16–30 từ | 96 | 40% |
| 31–50 từ | 48 | 20% |
| 51–80 từ | 12 | 5% |
| **Tổng** | **240** | **100%** |

Phần lớn dữ liệu tập trung vào các câu có độ dài từ 6 đến 30 từ.

Các câu ngắn phục vụ việc kiểm tra hội thoại, hàm ý và sắc thái giao tiếp. Các câu dài phục vụ việc kiểm tra khả năng bảo toàn nội dung, cấu trúc cú pháp và quan hệ logic.

Bên cạnh độ dài, dữ liệu bao phủ nhiều dạng cấu trúc như câu đơn, câu ghép, câu phức, câu điều kiện, câu phủ định, câu bị động và câu chứa mệnh đề phụ.

Độ dài không được xem là thước đo duy nhất của độ khó. Một câu hội thoại ngắn vẫn có thể khó dịch nếu phụ thuộc nhiều vào ngữ cảnh hoặc quan hệ xã hội.

## 2.5 Phân phối theo ngữ cảnh

Tập dữ liệu tự nhiên được chia thành hai nhóm phục vụ thiết lập thực nghiệm.

| Nhóm | Lĩnh vực | Số câu | Tỷ lệ |
|---|---|---:|---:|
| Nhóm đánh giá chủ yếu ở cấp câu | Tin tức, khoa học, hướng dẫn, hành chính | 160 | 66,67% |
| Nhóm thực nghiệm có ngữ cảnh | Hội thoại, kể chuyện | 80 | 33,33% |
| **Tổng** | | **240** | **100%** |

### Nhóm đánh giá chủ yếu ở cấp câu

Các câu được lựa chọn sao cho chứa đủ thông tin để đánh giá nội dung và chất lượng dịch ở cấp câu. Những trường hợp cần ngữ cảnh nhưng không có đủ thông tin để xác định bản dịch phù hợp được loại bỏ.

### Nhóm thực nghiệm có ngữ cảnh

Các câu được lựa chọn sao cho ngữ cảnh có giá trị thực sự đối với việc xác định bản dịch phù hợp.

Thông tin ngữ cảnh bao gồm:

- Các câu hoặc lượt hội thoại trước và sau câu cần dịch.
- Người nói và người nghe.
- Quan hệ xã hội giữa các nhân vật.
- Tình huống và mục đích giao tiếp.
- Đối tượng hoặc sự kiện được tham chiếu.

Không bắt buộc mọi mẫu có đầy đủ tất cả các trường trên. Thông tin được lưu dựa trên những gì có thể xác định từ văn bản gốc, không tự suy diễn quan hệ hoặc tình huống không có căn cứ.

Việc phân chia theo ngữ cảnh giúp nghiên cứu khả năng xử lý những đặc trưng ngôn ngữ tiếng Việt phụ thuộc vào thông tin ngoài câu, đồng thời phân biệt hạn chế của metric với hạn chế do thiếu thông tin đầu vào.

# 3 Mô hình dịch và thiết lập thực nghiệm

## 3.1 Mục đích lựa chọn mô hình

Nghiên cứu sử dụng các mô hình dịch máy nhằm tạo ra những bản dịch đa dạng về chất lượng, cách diễn đạt và loại lỗi để kiểm chứng khả năng đánh giá của các metric tự động.

Việc chỉ sử dụng một mô hình có thể khiến dữ liệu bị giới hạn bởi những đặc điểm riêng của mô hình đó.

Do đó, nhóm lựa chọn các mô hình có phương thức huấn luyện, kiến trúc và cách thực hiện nhiệm vụ dịch khác nhau.

Mục tiêu của nghiên cứu không phải xác định mô hình dịch tốt nhất mà là xác định các metric có đánh giá đúng sự khác biệt về chất lượng giữa các bản dịch hay không.

## 3.2 Các mô hình được lựa chọn

| Mô hình | Kiến trúc | Vai trò trong nghiên cứu |
|---|---|---|
| EnViT5 | Encoder–Decoder | Đại diện mô hình chuyên biệt cho dịch Anh – Việt |
| NLLB-200 Distilled 600M | Encoder–Decoder | Đại diện mô hình dịch máy đa ngôn ngữ |
| Qwen3-8B | Decoder-only | Đại diện mô hình ngôn ngữ lớn có khả năng dịch theo hướng dẫn và ngữ cảnh |

### EnViT5

Được lựa chọn để khảo sát các bản dịch từ một mô hình tập trung vào cặp ngôn ngữ Anh – Việt.

### NLLB-200

Được lựa chọn để bổ sung dữ liệu từ một mô hình dịch máy được huấn luyện trên nhiều ngôn ngữ, có phương thức học biểu diễn khác với mô hình chuyên biệt.

### Qwen3-8B

Được lựa chọn vì có khả năng thực hiện nhiệm vụ dịch thông qua hướng dẫn bằng ngôn ngữ tự nhiên và tiếp nhận thông tin ngữ cảnh.

Mô hình này đồng thời được sử dụng để thực hiện thí nghiệm đối chứng giữa dịch có và không có ngữ cảnh.

Việc lựa chọn ba mô hình không hàm ý mô hình nào có chất lượng cao hơn. Do mỗi nhóm chỉ có một mô hình đại diện, nghiên cứu không đưa ra kết luận khái quát về toàn bộ các mô hình cùng kiến trúc.

## 3.3 Thiết lập dịch không có ngữ cảnh

Ký hiệu: S0 – Sentence-only.

Đây là điều kiện dịch chính, được áp dụng cho toàn bộ 240 câu nguồn tự nhiên.

Mô hình chỉ nhận câu tiếng Anh cần dịch, không nhận các thông tin bổ sung như:

- Những câu hoặc lượt hội thoại xung quanh.
- Thông tin về người nói và người nghe.
- Quan hệ xã hội giữa các nhân vật.
- Bản dịch tham chiếu.
- Kết quả của các mô hình khác.

Các mô hình được yêu cầu tạo bản dịch tiếng Việt, bảo toàn nội dung câu nguồn và không bổ sung thông tin không có căn cứ.

Thiết lập này phản ánh quá trình dịch ở cấp câu, đồng thời tạo điều kiện quan sát những hạn chế khi mô hình không được cung cấp đầy đủ ngữ cảnh.

## 3.4 Thiết lập dịch có ngữ cảnh

Ký hiệu: S1 – Context-aware.

Áp dụng cho Qwen3-8B trên 80 câu nguồn thuộc lĩnh vực hội thoại và kể chuyện.

Ngoài câu cần dịch, mô hình được cung cấp:

- Tối đa hai câu hoặc lượt hội thoại trước câu nguồn.
- Tối đa hai câu hoặc lượt hội thoại sau câu nguồn.
- Thông tin người nói, người nghe và quan hệ xã hội nếu xác định được từ văn bản gốc.

Tổng độ dài ngữ cảnh tiếng Anh không vượt quá 160 từ. Những trường hợp không thể xác định thông tin về nhân vật được giữ ở trạng thái chưa xác định, không tự suy diễn.

Mô hình chỉ dịch câu nguồn, không dịch lại toàn bộ phần ngữ cảnh.

### Nguyên tắc đối chứng

Hai điều kiện S0 và S1 sử dụng cùng mô hình, phiên bản checkpoint, câu nguồn, bản dịch tham chiếu và cấu hình sinh văn bản.

Thông tin ngữ cảnh là yếu tố thực nghiệm chính được thay đổi.

Người đánh giá được cung cấp cùng một ngữ cảnh khi đánh giá bản dịch của cả hai điều kiện.

Mục đích là xác định:

- Ngữ cảnh có giúp cải thiện chất lượng dịch hay không.
- Những loại lỗi nào có thể được giảm bớt khi cung cấp ngữ cảnh.
- Các metric có nhận biết được những thay đổi về chất lượng dịch hay không.

Kết quả chỉ phản ánh ảnh hưởng của ngữ cảnh đối với mô hình được thực nghiệm, không mặc định khái quát cho mọi mô hình dịch.

## 3.5 Nguyên tắc thiết lập thực nghiệm

Cấu hình cụ thể của từng mô hình, phương pháp giải mã, prompt và môi trường chạy sẽ được xác định sau khi nhóm nghiên cứu và kiểm tra khả năng hoạt động của các mô hình.

Các nguyên tắc chung gồm:

- Không fine-tuning trên dữ liệu nghiên cứu.
- Không sử dụng bản dịch tham chiếu làm đầu vào cho mô hình.
- Không cung cấp trước danh sách lỗi cần kiểm chứng.
- Không sinh nhiều bản dịch rồi lựa chọn bản tốt nhất.
- Cố định cấu hình trước khi chạy dữ liệu chính thức.
- Lưu phiên bản checkpoint, thư viện và thông số thực nghiệm để hỗ trợ tái lập kết quả.

Không bắt buộc ba mô hình sử dụng cùng một cấu hình sinh văn bản vì mỗi mô hình có phương thức hoạt động khác nhau.

Riêng hai điều kiện S0 và S1 của Qwen3 phải sử dụng cùng cấu hình, nhằm hạn chế ảnh hưởng của các biến số ngoài ngữ cảnh.

## 3.6 Nguyên tắc xử lý đầu ra

Bản dịch được giữ nguyên nhằm phản ánh đúng hành vi của mô hình.

Chỉ loại bỏ những thành phần kỹ thuật được xác định trước, chẳng hạn token đặc biệt hoặc tiền tố ngôn ngữ.

Không sửa chính tả, điều chỉnh cách diễn đạt, sửa lỗi dịch hoặc loại bỏ bản dịch chỉ vì chất lượng thấp.

Những trường hợp mô hình sinh sai ngôn ngữ, lặp nội dung, bổ sung giải thích hoặc không hoàn thành bản dịch được ghi nhận như một phần kết quả thực nghiệm.

Phân biệt lỗi của mô hình với lỗi kỹ thuật của môi trường chạy. Chỉ thực hiện lại quá trình sinh khi xảy ra lỗi kỹ thuật, sử dụng cùng cấu hình đã xác định.

Lưu đồng thời đầu ra nguyên bản và đầu ra sau khi loại bỏ các thành phần kỹ thuật để đảm bảo khả năng kiểm chứng.

# 4 Phương pháp đánh giá nội bộ

## 4.1 Mục đích

Đánh giá nội bộ nhằm xác định chất lượng bản dịch dựa trên bộ tiêu chí tiếng Việt được phát triển từ LQM.

Kết quả đánh giá của con người được sử dụng làm chuẩn đối chiếu thực nghiệm cho các metric tự động.

Việc có nhiều người đánh giá độc lập giúp hạn chế sự phụ thuộc vào nhận định chủ quan của từng thành viên, đồng thời kiểm chứng khả năng áp dụng nhất quán của bộ tiêu chí.

## 4.2 Số người đánh giá

| Tập dữ liệu | Phương pháp đánh giá |
|---|---|
| Development Set | Ba thành viên đánh giá độc lập |
| Natural Test Set | Hai thành viên đánh giá độc lập mỗi bản dịch |
| Challenge Test Set | Kiểm tra chéo và thống nhất trong quá trình xây dựng |

Đối với dữ liệu tự nhiên, hai người đánh giá có vai trò ngang nhau. Không phân biệt người đánh giá chính và người đánh giá bổ sung.

Thành viên thứ ba tham gia giải quyết những trường hợp bất đồng.

Các vai trò được luân phiên giữa ba thành viên nhằm cân bằng khối lượng công việc và hạn chế ảnh hưởng của một cá nhân đối với kết quả cuối cùng.

Đối với dữ liệu thử thách, không thực hiện lại toàn bộ quá trình đánh giá độc lập vì loại lỗi và kết quả kỳ vọng đã được kiểm tra và thống nhất trong quá trình xây dựng.

## 4.3 Thông tin cung cấp cho người đánh giá

| Thông tin | Nhóm đánh giá cấp câu | Nhóm thực nghiệm ngữ cảnh |
|---|---|---|
| Câu nguồn tiếng Anh | Có | Có |
| Bản dịch cần đánh giá | Có | Có |
| Bản dịch tham chiếu | Có thể đối chiếu | Có thể đối chiếu |
| Ngữ cảnh bổ sung | Không bắt buộc | Có |

Bản dịch tham chiếu chỉ đóng vai trò hỗ trợ. Người đánh giá không mặc định bản dịch khác với reference là bản dịch sai.

Trong quá trình đánh giá độc lập, người đánh giá không được cung cấp:

- Tên mô hình tạo bản dịch.
- Điều kiện dịch S0 hoặc S1.
- Điểm của các metric tự động.
- Kết quả của người đánh giá khác.
- Các bản dịch khác của cùng câu nguồn.

Thứ tự bản dịch được xáo trộn nhằm hạn chế thiên lệch theo mô hình và thứ tự đánh giá.

Không thể đảm bảo người đánh giá hoàn toàn không nhận ra câu nguồn hoặc đặc điểm riêng của từng mô hình. Việc ẩn thông tin chỉ nhằm giảm thiểu ảnh hưởng của những yếu tố này.

## 4.4 Ví dụ về kết quả đánh giá

**Source:** Only five students passed the examination.

**Hypothesis:** Có năm mươi sinh viên vượt qua kỳ thi.

| Vị trí | Loại lỗi dự kiến | Mức độ dự kiến |
|---|---|---|
| năm mươi | Sai số lượng | Major |
| Thiếu nội dung tương ứng với “only” | Bỏ sót ý nghĩa hạn định | Major |

Nếu hai lỗi được xác định là độc lập và sử dụng trọng số đề xuất tại phần 3, tổng điểm phạt là 10.

Danh sách lỗi và mức độ nghiêm trọng trong ví dụ chỉ mang tính minh họa, phụ thuộc vào bộ tiêu chí cuối cùng.

## 4.5 Đo độ đồng thuận

Độ đồng thuận được tính trên kết quả đánh giá độc lập, trước khi các thành viên thảo luận hoặc giải quyết bất đồng.

Nghiên cứu xem xét ba khía cạnh của độ đồng thuận.

### 4.5.1 Đồng thuận về sự tồn tại của lỗi

Kiểm tra hai người đánh giá có cùng nhận định bản dịch chứa lỗi hay không.

Sử dụng tỷ lệ đồng thuận trực tiếp và Krippendorff's Alpha cho dữ liệu phân loại.

Krippendorff's Alpha cho phép xem xét mức độ đồng thuận sau khi tính đến sự trùng hợp ngẫu nhiên và phù hợp với thiết kế không phải mọi thành viên đều đánh giá mọi mẫu.

### 4.5.2 Đồng thuận về loại lỗi

Sử dụng chỉ số Jaccard để đo mức độ trùng khớp giữa các tập hợp loại lỗi được hai người phát hiện.

J(A, B) = |A ∩ B| / |A ∪ B|

Ví dụ:

- Người A phát hiện lỗi ngữ nghĩa, ngữ dụng và cú pháp.
- Người B phát hiện lỗi ngữ nghĩa, cú pháp và chính tả.

Hai người đồng thuận ở hai trong tổng số bốn nhóm lỗi khác nhau. Jaccard bằng 0,5.

Chỉ số có thể được tính ở cấp độ nhóm lỗi và loại lỗi cụ thể.

Những bản dịch được cả hai xác định không có lỗi được báo cáo riêng, không đưa vào phép tính Jaccard khi cả hai tập hợp đều rỗng.

Jaccard chỉ phản ánh sự trùng khớp của tập hợp nhãn lỗi, không trực tiếp đo sự đồng thuận về số lượng hoặc vị trí lỗi.

### 4.5.3 Đồng thuận về mức độ nghiêm trọng

Sử dụng Weighted Cohen's Kappa để đánh giá mức độ đồng thuận giữa Minor, Major và Critical đối với những lỗi được xác định là cùng một lỗi.

Tính kết quả riêng cho từng cặp thành viên.

Những lỗi chỉ được một người phát hiện không được đưa vào phép đo đồng thuận về mức độ nghiêm trọng, nhưng được ghi nhận trong phân tích bất đồng về phát hiện lỗi.

Phương thức ghép các lỗi tương ứng và trọng số của Kappa cần được thống nhất trước khi tính toán.

### 4.5.4 Ý nghĩa của các chỉ số

Ba khía cạnh đồng thuận trả lời những câu hỏi khác nhau:

| Khía cạnh | Câu hỏi cần trả lời |
|---|---|
| Phát hiện lỗi | Hai người có cùng nhận thấy bản dịch có vấn đề không? |
| Phân loại lỗi | Hai người có hiểu vấn đề theo cùng một tiêu chí không? |
| Mức độ nghiêm trọng | Hai người có đánh giá tương đồng về ảnh hưởng của lỗi không? |

Không sử dụng một chỉ số duy nhất để kết luận về độ tin cậy của toàn bộ bộ tiêu chí.

Độ đồng thuận cao cũng không mặc nhiên chứng minh kết quả đánh giá là chính xác, vì các thành viên vẫn có thể cùng bỏ sót một loại lỗi.

## 4.6 Giải quyết bất đồng

Các bất đồng được chia thành bốn dạng chính.

| Dạng bất đồng | Nội dung |
|---|---|
| Phát hiện lỗi | Một người phát hiện, người còn lại không phát hiện |
| Phân loại lỗi | Cùng nhận thấy vấn đề nhưng gán loại lỗi khác nhau |
| Mức độ nghiêm trọng | Thống nhất lỗi nhưng khác nhau về mức độ |
| Số lượng lỗi | Không thống nhất một vấn đề là một lỗi hay nhiều lỗi độc lập |

Thành viên thứ ba xem xét bản dịch và câu nguồn, hình thành nhận định ban đầu trước khi đọc kết quả của hai người đánh giá.

Sau đó, đối chiếu các nhận định với bộ tiêu chí và đưa ra quyết định kèm lý do.

Không mặc định giải quyết bất đồng bằng cách lấy trung bình điểm số hoặc bỏ phiếu đa số.

Nếu không đủ căn cứ để xác định lỗi, giữ trạng thái chưa xác định thay vì buộc phải đưa ra một kết luận.

## 4.7 Tổng hợp kết quả cuối cùng

Kết quả đánh giá cuối cùng được xác định từ danh sách lỗi đã thống nhất sau quá trình giải quyết bất đồng.

Điểm chất lượng được tính từ danh sách lỗi cuối cùng theo phương pháp tại phần 3.

Nghiên cứu lưu đồng thời:

- Kết quả đánh giá độc lập ban đầu.
- Những bất đồng giữa các thành viên.
- Quyết định và lý do phân xử.
- Danh sách lỗi cuối cùng.
- Điểm chất lượng cuối cùng.

Việc lưu kết quả ban đầu giúp đo độ đồng thuận một cách độc lập với quá trình phân xử.

## 4.8 Kiểm soát chất lượng

Bộ tiêu chí được cố định trước khi đánh giá dữ liệu chính thức.

Những lỗi chưa được bao phủ được ghi nhận bằng nhãn Other/Unmapped. Những trường hợp không đủ căn cứ xác định lỗi được ghi nhận bằng nhãn Uncertain.

Không mặc định những bản dịch có lỗi chưa xác định là bản dịch hoàn toàn đúng hoặc có điểm phạt bằng 0.

Kết quả của các metric tự động và khảo sát bên ngoài không được sử dụng để điều chỉnh nhận định trong quá trình đánh giá nội bộ.

Nếu phát hiện vấn đề cần xem xét lại sau khi đối chiếu với các nguồn đánh giá khác, nhóm lưu kết quả hậu kiểm riêng, không ghi đè kết quả thực nghiệm ban đầu.

# 5 Thiết kế khảo sát bên ngoài

## 5.1 Mục đích khảo sát

Đánh giá nội bộ phản ánh nhận định của ba thành viên dựa trên bộ tiêu chí tiếng Việt được phát triển từ LQM. Tuy nhiên, kết quả này có thể chịu ảnh hưởng bởi cách hiểu và quan điểm của nhóm nghiên cứu.

Khảo sát bên ngoài nhằm thu thập thêm những nhận định độc lập từ người đọc để:

- Kiểm chứng mức độ phù hợp giữa đánh giá của nhóm và đánh giá của người đọc.
- Khảo sát cảm nhận về độ chính xác, độ tự nhiên và sự phù hợp của bản dịch trong ngữ cảnh.
- Thu thập thứ tự ưu tiên của người đọc đối với các bản dịch khác nhau.
- Phát hiện những khía cạnh chất lượng mà bộ tiêu chí nội bộ có thể chưa phản ánh đầy đủ.

Người tham gia không cần nghiên cứu LQM hoặc học bộ tiêu chí đánh giá tiếng Việt của nhóm.

Khảo sát đóng vai trò bổ trợ cho đánh giá nội bộ, không thay thế quá trình phân tích lỗi của nhóm nghiên cứu.

## 5.2 Đối tượng tham gia

Khảo sát hướng đến những người có khả năng đọc hiểu tiếng Việt và tiếng Anh, không yêu cầu có chuyên môn về ngôn ngữ học hoặc dịch thuật.

Trước khi thực hiện khảo sát, người tham gia tự đánh giá khả năng đọc hiểu tiếng Anh và kinh nghiệm dịch thuật của mình. Thông tin này được sử dụng để hỗ trợ phân tích sự khác biệt giữa các nhóm người tham gia.

Do mỗi biểu mẫu chứa nhiều dạng câu hỏi, trong đó có những câu yêu cầu đối chiếu với câu nguồn tiếng Anh, nhóm ưu tiên người có khả năng đọc hiểu cả hai ngôn ngữ.

Những người không tự tin về khả năng đọc hiểu tiếng Anh vẫn có thể trả lời các câu hỏi về độ tự nhiên của tiếng Việt. Tuy nhiên, những phản hồi này không được sử dụng để đánh giá độ chính xác nội dung.

## 5.3 Quy mô khảo sát

### 5.3.1 Số lượng câu hỏi và biểu mẫu

Khảo sát được tổ chức thành sáu biểu mẫu cố định, mỗi biểu mẫu gồm 10 câu hỏi.

| Thành phần | Số lượng |
|---|---:|
| Biểu mẫu khảo sát | 6 |
| Câu hỏi mỗi biểu mẫu | 10 |
| Tổng số câu hỏi riêng biệt | 60 |
| Người hoàn thành mục tiêu mỗi biểu mẫu | 8–10 |
| Tổng số người tham gia dự kiến | 48–60 |
| Tổng số phản hồi mục tiêu | 480–600 |

Mỗi người tham gia nhận một trong sáu biểu mẫu. Những người nhận cùng một biểu mẫu sẽ trả lời cùng một bộ câu hỏi.

Nhóm không cần xây dựng một biểu mẫu riêng cho từng người.

### 5.3.2 Mối quan hệ giữa khảo sát và dữ liệu nghiên cứu

Khảo sát sử dụng một tập con của Natural Test Set và Challenge Test Set.

Mỗi câu hỏi tương ứng với một câu nguồn riêng biệt, nhưng có thể chứa một, hai hoặc ba bản dịch của câu nguồn đó.

| Hình thức khảo sát | Câu nguồn | Câu hỏi | Bản dịch được khảo sát |
|---|---:|---:|---:|
| Đánh giá một bản dịch tự nhiên | 30 | 30 | 30 |
| Xếp hạng bản dịch của ba mô hình | 10 | 10 | 30 |
| So sánh có và không có ngữ cảnh | 10 | 10 | 20 |
| Kiểm chứng dữ liệu thử thách | 10 | 10 | 20 |
| **Tổng** | **60** | **60** | **100** |

Như vậy, khảo sát sử dụng:

- 50 trong tổng số 240 câu nguồn tự nhiên.
- 80 trong tổng số 800 bản dịch tự nhiên.
- 10 cặp bản dịch từ tập dữ liệu thử thách.

Một câu hỏi xếp hạng ba bản dịch vẫn được tính là một câu hỏi. Khi một người trả lời câu hỏi đó, nhóm thu được một phản hồi chứa thông tin về thứ hạng của cả ba bản dịch.

### 5.3.3 Lý do lựa chọn quy mô này

Nếu khảo sát toàn bộ dữ liệu, nhóm cần huy động một số lượng lớn người tham gia hoặc yêu cầu mỗi người thực hiện quá nhiều câu hỏi.

Trong khi đó, toàn bộ dữ liệu tự nhiên đã được đánh giá chi tiết thông qua quy trình đánh giá nội bộ.

Do vậy, khảo sát bên ngoài ưu tiên thu thập nhiều nhận định độc lập trên một tập dữ liệu nhỏ hơn, thay vì cố gắng bao phủ toàn bộ dữ liệu.

Sáu biểu mẫu giúp cân bằng giữa độ bao phủ dữ liệu, số phản hồi trên mỗi mẫu và khả năng tổ chức khảo sát.

Quy mô này được lựa chọn dựa trên tính khả thi của nghiên cứu, không phải cỡ mẫu được chứng minh tối ưu bằng thống kê.

## 5.4 Phân phối câu hỏi khảo sát

### 5.4.1 Phân phối theo hình thức đánh giá

Khảo sát gồm bốn hình thức chính.

| Hình thức | Số câu hỏi | Tỷ lệ |
|---|---:|---:|
| Đánh giá một bản dịch | 30 | 50% |
| Xếp hạng ba bản dịch | 10 | 16,67% |
| So sánh có và không có ngữ cảnh | 10 | 16,67% |
| Kiểm chứng dữ liệu thử thách | 10 | 16,67% |
| **Tổng** | **60** | **100%** |

Đánh giá một bản dịch chiếm tỷ trọng lớn nhất vì có thể khảo sát riêng từng khía cạnh chất lượng mà không yêu cầu người tham gia đọc quá nhiều văn bản.

Xếp hạng và so sánh các bản dịch cung cấp thông tin về sự khác biệt chất lượng, bổ sung cho những nhận định riêng lẻ.

### 5.4.2 Phân phối theo dạng câu hỏi

| Dạng câu hỏi | Số câu |
|---|---:|
| Đánh giá độ chính xác nội dung | 8 |
| Đánh giá độ tự nhiên | 8 |
| Đánh giá sự phù hợp với ngữ cảnh | 7 |
| Phát hiện vấn đề trong bản dịch | 7 |
| Xếp hạng chất lượng tổng thể | 10 |
| So sánh có và không có ngữ cảnh | 10 |
| Phân biệt lỗi và cách diễn đạt hợp lệ | 9 |
| So sánh mức độ nghiêm trọng của lỗi | 1 |
| **Tổng** | **60** |

Trong chín câu hỏi phân biệt lỗi và cách diễn đạt hợp lệ, dự kiến sử dụng bảy cặp đúng – sai và hai cặp đúng – đúng.

Phân phối 10 câu hỏi Challenge mang tính định hướng và được xác nhận lại sau khi hoàn thiện tập dữ liệu thử thách.

Do chỉ có một câu hỏi về mức độ nghiêm trọng, kết quả của dạng câu hỏi này mang tính minh họa, không đủ để đưa ra kết luận riêng về toàn bộ các mức độ lỗi.

### 5.4.3 Phân phối theo lĩnh vực

Đối với 30 câu hỏi đánh giá một bản dịch, dữ liệu được phân phối đồng đều giữa sáu lĩnh vực.

| Lĩnh vực | Số câu hỏi |
|---|---:|
| Tin tức – kinh tế | 5 |
| Khoa học – công nghệ | 5 |
| Hướng dẫn – đời sống | 5 |
| Hội thoại | 5 |
| Kể chuyện – văn hóa | 5 |
| Hành chính – trang trọng | 5 |
| **Tổng** | **30** |

Đối với 10 câu hỏi xếp hạng, mỗi lĩnh vực có từ một đến hai câu hỏi.

Đối với 10 câu hỏi so sánh có và không có ngữ cảnh, sử dụng năm câu hội thoại và năm câu kể chuyện.

Dữ liệu thử thách được lựa chọn theo hiện tượng ngôn ngữ cần kiểm chứng, không bắt buộc phân phối đồng đều theo lĩnh vực.

### 5.4.4 Phân phối theo mô hình

30 câu hỏi đánh giá đơn được phân phối đồng đều giữa ba mô hình.

| Mô hình | Số câu hỏi đánh giá đơn |
|---|---:|
| EnViT5 | 10 |
| NLLB-200 | 10 |
| Qwen3-8B | 10 |
| **Tổng** | **30** |

Mỗi câu hỏi xếp hạng chứa đầy đủ bản dịch của ba mô hình trên cùng một câu nguồn.

Mỗi câu hỏi so sánh ngữ cảnh chứa hai bản dịch của Qwen3, tương ứng với điều kiện có và không có ngữ cảnh.

Tên mô hình không được hiển thị cho người tham gia.

## 5.5 Thiết kế các dạng câu hỏi

### Dạng 1 — Đánh giá độ chính xác nội dung

**Câu nguồn:** The company might increase prices next year.

**Bản dịch:** Công ty chắc chắn sẽ tăng giá vào năm tới.

**Câu hỏi:** Bản dịch giữ đúng và đầy đủ nội dung của câu tiếng Anh đến mức nào?

Lựa chọn:

- Đúng và đầy đủ.
- Sai hoặc thiếu một phần nhỏ.
- Sai hoặc thiếu nội dung quan trọng.
- Hầu như không đúng nội dung.
- Không chắc chắn.

**Mục đích:** Kiểm tra khả năng bảo toàn nội dung, thông tin và sắc thái ý nghĩa của câu nguồn.

### Dạng 2 — Đánh giá độ tự nhiên

**Bản dịch:** Cô ấy đã đưa ra một sự quyết định để trở về nhà.

**Câu hỏi:** Nếu đọc câu này như một câu tiếng Việt thông thường, bạn thấy câu có tự nhiên và dễ hiểu không?

Lựa chọn:

- Rất tự nhiên.
- Khá tự nhiên.
- Hơi gượng nhưng vẫn hiểu được.
- Khó hiểu hoặc thiếu tự nhiên rõ rệt.
- Không chắc chắn.

**Mục đích:** Đánh giá cách diễn đạt tiếng Việt mà không phụ thuộc vào khả năng đọc hiểu tiếng Anh của người tham gia.

### Dạng 3 — Đánh giá sự phù hợp với ngữ cảnh

**Ngữ cảnh:** Người con đang nói chuyện với mẹ.

**Câu nguồn:** I'll call you when I get home.

**Bản dịch:** Tôi sẽ gọi cho bạn khi về đến nhà.

**Câu hỏi:** Cách xưng hô trong bản dịch có phù hợp với tình huống giao tiếp không?

Lựa chọn:

- Phù hợp.
- Chưa hoàn toàn phù hợp.
- Không phù hợp.
- Không chắc chắn.

**Mục đích:** Kiểm tra những đặc trưng tiếng Việt phụ thuộc vào quan hệ xã hội và tình huống giao tiếp.

### Dạng 4 — Phát hiện vấn đề

**Câu nguồn:** Only five students passed the examination.

**Bản dịch:** Có năm mươi sinh viên vượt qua kỳ thi.

**Câu hỏi:** Bạn nhận thấy những vấn đề nào trong bản dịch?

Lựa chọn:

- Không nhận thấy vấn đề.
- Sai hoặc thiếu nội dung.
- Dùng từ hoặc cấu trúc câu không tự nhiên.
- Xưng hô hoặc sắc thái không phù hợp.
- Sai chính tả hoặc dấu câu.
- Vấn đề khác.
- Không chắc chắn.

Người tham gia có thể chọn nhiều loại vấn đề. Lựa chọn không nhận thấy vấn đề hoặc không chắc chắn được chọn riêng.

**Mục đích:** Khảo sát những lỗi mà người đọc có thể nhận biết mà không cần sử dụng hệ thống phân loại lỗi chuyên sâu.

### Dạng 5 — Xếp hạng chất lượng tổng thể

**Câu nguồn:** The government introduced new measures to reduce pollution.

**Bản dịch A:** Chính phủ đưa ra các biện pháp mới nhằm giảm ô nhiễm.

**Bản dịch B:** Chính phủ giới thiệu các phép đo mới để giảm sự ô nhiễm.

**Bản dịch C:** Chính phủ triển khai những biện pháp mới để hạn chế ô nhiễm.

**Câu hỏi:** Hãy xếp hạng ba bản dịch từ tốt nhất đến kém nhất, dựa trên độ chính xác và sự tự nhiên.

Người tham gia có thể xếp hạng riêng biệt hoặc cho phép các bản dịch đồng hạng nếu nhận thấy chúng có chất lượng tương đương. Ngoài ra, người tham gia có thể chọn không đủ căn cứ để xếp hạng.

Ví dụ về kết quả:

A = C > B

Kết quả này thể hiện A và C có chất lượng tương đương và đều tốt hơn B.

**Mục đích:** Thu thập thứ tự ưu tiên của người đọc đối với bản dịch từ cả ba mô hình trên cùng một câu nguồn.

Xếp hạng phản ánh chất lượng tương đối. Bản dịch đứng đầu không nhất thiết là bản dịch hoàn toàn đúng.

### Dạng 6 — So sánh có và không có ngữ cảnh

**Ngữ cảnh:** Người cháu đang hỏi ông của mình.

**Câu nguồn:** Have you eaten yet?

**Bản dịch A:** Bạn ăn cơm chưa?

**Bản dịch B:** Ông ăn cơm chưa ạ?

**Câu hỏi:** Bản dịch nào phù hợp hơn với tình huống giao tiếp?

Lựa chọn:

- Bản dịch A.
- Bản dịch B.
- Hai bản tương đương và đều phù hợp.
- Cả hai đều không phù hợp.
- Không chắc chắn.

**Mục đích:** Kiểm chứng liệu người đọc có nhận thấy sự khác biệt chất lượng giữa hai điều kiện dịch có và không có ngữ cảnh hay không.

### Dạng 7 — Phân biệt lỗi và cách diễn đạt hợp lệ

**Câu nguồn:** She returned home after work.

**Bản dịch A:** Cô ấy trở về nhà sau giờ làm việc.

**Bản dịch B:** Tan làm, cô ấy về nhà.

**Câu hỏi:** Hai bản dịch có truyền đạt đúng nội dung của câu nguồn không?

Lựa chọn:

- Cả hai bản dịch đều đúng.
- Chỉ bản dịch A đúng.
- Chỉ bản dịch B đúng.
- Cả hai bản dịch đều có vấn đề.
- Không chắc chắn.

**Mục đích:** Kiểm chứng khả năng phân biệt lỗi thực sự với sự khác biệt hợp lệ trong cách diễn đạt.

Sử dụng cùng hình thức câu hỏi cho cả cặp đúng – sai và đúng – đúng để không gợi ý trước kết quả kỳ vọng. Nội dung câu hỏi có thể điều chỉnh theo hiện tượng đang được kiểm chứng, chẳng hạn chính tả, ngữ pháp hoặc ngữ cảnh.

### Dạng 8 — So sánh mức độ nghiêm trọng

**Câu nguồn:** Do not turn off the device during the update.

**Bản dịch A:** Không tắt thiết bị trong quá trình cập nhât.

**Bản dịch B:** Hãy tắt thiết bị trong quá trình cập nhật.

**Câu hỏi:** Vấn đề trong bản dịch nào ảnh hưởng nghiêm trọng hơn đến việc hiểu và thực hiện đúng nội dung?

Lựa chọn:

- Bản dịch A.
- Bản dịch B.
- Hai bản có mức ảnh hưởng tương đương.
- Không nhận thấy vấn đề đáng kể.
- Không chắc chắn.

**Mục đích:** Khảo sát cách người đọc nhìn nhận mức độ ảnh hưởng và hậu quả thực tế của lỗi dịch.

## 5.6 Phương pháp lựa chọn dữ liệu khảo sát

Các câu hỏi được lựa chọn từ dữ liệu chính thức theo phân phối đã xác định tại phần 5.4.

Mỗi câu nguồn chỉ được sử dụng trong một câu hỏi khảo sát nhằm tăng độ bao phủ dữ liệu.

Đối với từng dạng câu hỏi, nhóm xác định những mẫu đáp ứng điều kiện cần thiết, sau đó lựa chọn ngẫu nhiên trong nhóm dữ liệu phù hợp.

Sử dụng random seed 42 để hỗ trợ tái lập quá trình lấy mẫu.

Việc lựa chọn cần đảm bảo:

- Đa dạng về lĩnh vực, mô hình và hiện tượng ngôn ngữ.
- Cung cấp đủ thông tin để người tham gia đưa ra nhận định.
- Không chỉ lựa chọn những bản dịch có lỗi rõ ràng.
- Không lựa chọn mẫu dựa trên kết quả của các metric tự động.

Câu hỏi từ dữ liệu tự nhiên được lựa chọn trước khi xem kết quả đánh giá nội bộ và điểm metric.

Câu hỏi từ Challenge được lựa chọn sau khi hoàn thiện tập dữ liệu thử thách nhưng trước khi xem điểm metric.

## 5.7 Tổ chức các biểu mẫu khảo sát

### 5.7.1 Cấu trúc của sáu biểu mẫu

Mỗi biểu mẫu gồm 10 câu hỏi và bao phủ cả bốn hình thức đánh giá.

| Biểu mẫu | Đánh giá đơn | Xếp hạng | So sánh ngữ cảnh | Challenge | Tổng |
|---|---:|---:|---:|---:|---:|
| Biểu mẫu 1 | 5 | 2 | 2 | 1 | 10 |
| Biểu mẫu 2 | 5 | 2 | 1 | 2 | 10 |
| Biểu mẫu 3 | 5 | 1 | 2 | 2 | 10 |
| Biểu mẫu 4 | 5 | 2 | 2 | 1 | 10 |
| Biểu mẫu 5 | 5 | 2 | 1 | 2 | 10 |
| Biểu mẫu 6 | 5 | 1 | 2 | 2 | 10 |
| **Tổng** | **30** | **10** | **10** | **10** | **60** |

Các biểu mẫu chứa những câu hỏi khác nhau nhưng có cấu trúc, khối lượng đọc và mức độ phức tạp tương đối tương đồng.

Không có câu hỏi trùng lặp giữa các biểu mẫu.

### 5.7.2 Phân phối biểu mẫu cho người tham gia

Nhóm chuẩn bị sáu biểu mẫu cố định. Mỗi người tham gia được phân vào một biểu mẫu.

Trong số các biểu mẫu còn thiếu phản hồi, ưu tiên biểu mẫu có ít người hoàn thành nhất. Nếu nhiều biểu mẫu có cùng số người hoàn thành, lựa chọn ngẫu nhiên giữa các biểu mẫu đó.

Ví dụ:

| Biểu mẫu | Số người hoàn thành hiện tại |
|---|---:|
| Biểu mẫu 1 | 10 |
| Biểu mẫu 2 | 8 |
| Biểu mẫu 3 | 5 |
| Biểu mẫu 4 | 7 |
| Biểu mẫu 5 | 9 |
| Biểu mẫu 6 | 6 |

Trong trường hợp này, nhóm ưu tiên gửi biểu mẫu 3 cho người tham gia tiếp theo.

Cách tổ chức này chỉ yêu cầu quản lý sáu biểu mẫu, không cần xây dựng hệ thống phân phối riêng từng câu hỏi.

### 5.7.3 Đảm bảo phân phối phản hồi

Phân phối dữ liệu được kiểm soát thông qua hai bước:

1. Xây dựng sáu biểu mẫu có tổng số câu hỏi đúng với phân phối đã xác định.
2. Thu thập số lượng phản hồi tương đối đồng đều giữa sáu biểu mẫu.

Nếu mỗi biểu mẫu có 10 người hoàn thành, mỗi câu hỏi sẽ nhận được 10 phản hồi độc lập.

Không yêu cầu mỗi người phải đánh giá toàn bộ lĩnh vực, mô hình hoặc hiện tượng ngôn ngữ. Sự cân bằng được đảm bảo ở cấp độ toàn bộ khảo sát.

Trong trường hợp người tham gia chỉ hoàn thành một phần biểu mẫu, nhóm ghi nhận các phản hồi hợp lệ đã thu được và theo dõi số phản hồi thực tế trên từng câu hỏi.

Nếu không đạt được phân phối dự kiến, nhóm báo cáo mức độ mất cân bằng thực tế thay vì giả định mọi câu hỏi đều có số phản hồi bằng nhau.

### 5.7.4 Nguyên tắc tham gia

Người tham gia không có nghĩa vụ hoàn thành toàn bộ khảo sát.

Mỗi người có thể thực hiện một biểu mẫu hoặc tiếp tục thực hiện biểu mẫu khác nếu muốn. Tuy nhiên, không cho phép cùng một người trả lời lại cùng một biểu mẫu để tăng số phản hồi một cách giả tạo.

Các câu hỏi so sánh và xếp hạng được xáo trộn vị trí bản dịch A, B và C nếu nền tảng khảo sát hỗ trợ.

Nội dung câu hỏi không thay đổi giữa những người nhận cùng một biểu mẫu.

## 5.8 Số lượng người tham gia và thời gian khảo sát

### 5.8.1 Số lượng người tham gia

| Người hoàn thành mỗi biểu mẫu | Tổng người tham gia | Tổng phản hồi |
|---:|---:|---:|
| 5 | 30 | 300 |
| 8 | 48 | 480 |
| 10 | 60 | 600 |
| 15 | 90 | 900 |
| 20 | 120 | 1.200 |

Mục tiêu ban đầu là tám đến mười người hoàn thành mỗi biểu mẫu, tương ứng với 48–60 người tham gia.

Bảng trên giả định mỗi người hoàn thành một biểu mẫu và tất cả phản hồi đều hợp lệ.

Nếu một người thực hiện nhiều biểu mẫu, số người riêng biệt có thể thấp hơn, nhưng mỗi câu hỏi vẫn cần nhận phản hồi từ những người khác nhau.

### 5.8.2 Thời gian khảo sát

Thời gian trả lời phụ thuộc vào số bản dịch và mức độ phức tạp của câu hỏi.

| Hình thức | Thời gian giả định |
|---|---:|
| Đánh giá một bản dịch | 1 phút |
| So sánh hai bản dịch | 2 phút |
| Xếp hạng ba bản dịch | 3 phút |

Với 10 câu hỏi, mỗi biểu mẫu dự kiến mất khoảng 16–17 phút.

Đây là giả định ban đầu. Thời gian thực tế được đo trong quá trình thử nghiệm biểu mẫu.

Nếu thời gian quá dài, nhóm ưu tiên đơn giản hóa câu hỏi và cách trình bày trước khi xem xét giảm số câu từ 10 xuống 8.

## 5.9 Kiểm soát chất lượng khảo sát

### Thử nghiệm biểu mẫu

Trước khi triển khai chính thức, thử nghiệm khảo sát với khoảng sáu người tự nguyện, sử dụng dữ liệu từ Development Set.

Mục đích là kiểm tra:

- Người tham gia có hiểu đúng câu hỏi không.
- Các lựa chọn trả lời có rõ ràng không.
- Hình thức xếp hạng và đồng hạng có dễ sử dụng không.
- Thông tin ngữ cảnh có đầy đủ không.
- Thời gian hoàn thành có phù hợp không.

Kết quả từ lần thử nghiệm này không được đưa vào kết quả khảo sát chính thức.

### Kiểm tra phản hồi

Nhóm kiểm tra và loại bỏ phản hồi trùng lặp hoặc không hợp lệ theo những quy tắc đã xác định trước.

Có thể sử dụng câu kiểm tra chú ý đơn giản, nhưng không tự động loại toàn bộ phản hồi của một người chỉ vì họ trả lời sai một câu kiểm tra.

Không loại bỏ phản hồi vì người tham gia đưa ra nhận định khác với nhóm nghiên cứu.

Người tham gia có thể giải thích lý do lựa chọn hoặc chỉ ra phần có vấn đề trong bản dịch. Phần giải thích không bắt buộc.

## 5.10 Tổng hợp kết quả khảo sát

Các dạng câu hỏi được phân tích riêng vì chúng phản ánh những khía cạnh khác nhau của chất lượng dịch.

| Dạng câu hỏi | Kết quả thu được |
|---|---|
| Độ chính xác | Phân bố nhận định về mức độ bảo toàn nội dung |
| Độ tự nhiên | Phân bố nhận định về chất lượng diễn đạt |
| Sự phù hợp ngữ cảnh | Tỷ lệ nhận định phù hợp và không phù hợp |
| Phát hiện vấn đề | Tỷ lệ người nhận thấy từng nhóm vấn đề |
| Xếp hạng | Thứ tự ưu tiên giữa ba bản dịch |
| So sánh ngữ cảnh | Tỷ lệ ưu tiên từng điều kiện dịch |
| Phân biệt lỗi | Nhận định về tính hợp lệ của các bản dịch |
| Mức độ nghiêm trọng | Nhận định về mức độ ảnh hưởng của lỗi |

Đối với các câu hỏi xếp hạng ba bản dịch, kết quả có thể được chuyển thành quan hệ so sánh từng cặp.

Ví dụ:

A = C > B

Kết quả này chứa ba quan hệ:

- A tốt hơn B.
- C tốt hơn B.
- A và C có chất lượng tương đương.

Ba quan hệ này được suy ra từ cùng một phản hồi, không được tính là ba đánh giá độc lập.

Không gộp tất cả các dạng câu hỏi thành một điểm chất lượng chung.

Những lựa chọn không chắc chắn được báo cáo riêng, không mặc định tương đương với không có lỗi hoặc hai bản dịch có chất lượng bằng nhau.

## 5.11 Mối quan hệ giữa khảo sát và đánh giá nội bộ

| Khía cạnh | Đánh giá nội bộ | Khảo sát bên ngoài |
|---|---|---|
| Người đánh giá | Thành viên nhóm nghiên cứu | Người đọc tự nguyện |
| Phạm vi | Toàn bộ dữ liệu tự nhiên | Tập con của dữ liệu chính thức |
| Phương pháp | Phân tích lỗi theo bộ tiêu chí tiếng Việt | Đánh giá đơn, so sánh và xếp hạng |
| Mức độ chi tiết | Loại lỗi, vị trí, mức độ nghiêm trọng | Cảm nhận và nhận định của người đọc |
| Vai trò | Chuẩn đối chiếu thực nghiệm chính | Bằng chứng bổ sung độc lập |

Nếu kết quả khảo sát phù hợp với đánh giá nội bộ, đây là bằng chứng bổ sung cho tính hợp lý của phương pháp đánh giá.

Nếu kết quả khác nhau, nhóm cần xem xét nguyên nhân xuất phát từ bộ tiêu chí, năng lực ngôn ngữ, thông tin được cung cấp hoặc sự khác biệt trong cách nhìn nhận chất lượng dịch.

Không mặc định đánh giá nội bộ hoặc đánh giá bên ngoài luôn đúng.

Do khảo sát sử dụng một tập con dữ liệu và người tham gia tự nguyện, kết luận cần giới hạn trong phạm vi mẫu và nhóm người tham gia thực tế.

# 6 Nguồn dữ liệu và quy trình xây dựng dữ liệu

## 6.1 Tổng quan quy trình

Quá trình xây dựng dữ liệu được chia thành các bước:

1. Xác định nguồn văn bản phù hợp với sáu lĩnh vực.
2. Thu thập văn bản gốc.
3. Tiền xử lý và tách câu.
4. Lọc dữ liệu không đạt yêu cầu.
5. Lấy mẫu theo phân phối đã xác định.
6. Xây dựng và kiểm tra bản dịch tham chiếu.
7. Cố định tập đánh giá thử và tập dữ liệu tự nhiên.
8. Sinh bản dịch bằng các mô hình.
9. Hoàn thiện bộ tiêu chí và đánh giá dữ liệu tự nhiên.
10. Xây dựng tập dữ liệu thử thách.
11. Lựa chọn dữ liệu và xây dựng biểu mẫu khảo sát.
12. Kiểm tra, lưu trữ và quản lý phiên bản dữ liệu.

Các bước được tổ chức nhằm đảm bảo dữ liệu có nguồn gốc rõ ràng, đáp ứng phân phối nghiên cứu và hạn chế việc lựa chọn mẫu dựa trên kết quả thực nghiệm.

## 6.2 Nguyên tắc lựa chọn nguồn dữ liệu

### 6.2.1 Sử dụng văn bản tiếng Anh thực tế

Dữ liệu được thu thập trực tiếp từ những văn bản tiếng Anh đã tồn tại, thay vì yêu cầu mô hình ngôn ngữ lớn tạo toàn bộ câu nguồn.

Cách tiếp cận này giúp duy trì tính tự nhiên của nội dung, sự đa dạng về cấu trúc câu và những hiện tượng ngôn ngữ xuất hiện trong các văn bản thực tế.

Không sử dụng LLM để viết lại câu nguồn nhằm cố tình làm cho bản dịch trở nên khó hơn.

### 6.2.2 Không sử dụng trực tiếp tập dữ liệu huấn luyện của mô hình

Các tập dữ liệu song ngữ như MTet và PhoMT đã được sử dụng để huấn luyện EnViT5.

Nếu sử dụng lại những tập dữ liệu này để đánh giá, một phần câu nguồn hoặc bản dịch tham chiếu có thể đã xuất hiện trong quá trình huấn luyện mô hình.

Điều này có thể khiến dữ liệu thu được không phản ánh đầy đủ hành vi của mô hình trên những văn bản chưa từng gặp.

Do đó, nghiên cứu lựa chọn văn bản tiếng Anh từ các nguồn độc lập và xây dựng bản dịch tham chiếu riêng.

Phương pháp này giúp giảm nguy cơ trùng lặp với dữ liệu huấn luyện đã được công bố, nhưng không đảm bảo loại bỏ hoàn toàn khả năng mô hình đã tiếp xúc với văn bản trong quá trình pretraining.

### 6.2.3 Thu thập văn bản có ngữ cảnh

Không thu thập trực tiếp những câu tiếng Anh rời rạc mà không biết xuất xứ.

Nhóm thu thập toàn bộ bài viết, chương sách, đoạn truyện hoặc tài liệu gốc trước khi tách câu.

Việc giữ văn bản gốc giúp:

- Xác định chính xác ý nghĩa của câu.
- Kiểm tra các đối tượng được tham chiếu.
- Xác định tình huống giao tiếp và quan hệ giữa các nhân vật.
- Xây dựng bản dịch tham chiếu phù hợp.
- Kiểm chứng lại dữ liệu khi phát hiện vấn đề.

## 6.3 Nguồn dữ liệu

### 6.3.1 Tổng hợp nguồn dữ liệu đề xuất

| Lĩnh vực | Nguồn chính | Loại văn bản | Phương thức thu thập |
|---|---|---|---|
| Tin tức – kinh tế | English Wikinews | Bài báo và tin tức | MediaWiki API |
| Khoa học – công nghệ | English Wikibooks | Sách giáo khoa và tài liệu giải thích | MediaWiki API |
| Hướng dẫn – đời sống | Wikibooks Cookbook và các sách hướng dẫn | Công thức, chỉ dẫn, quy trình | MediaWiki API |
| Hội thoại | Pratham Books | Hội thoại giữa các nhân vật trong truyện | Git repository |
| Kể chuyện – văn hóa | Pratham Books | Đoạn kể chuyện và mô tả | Git repository |
| Hành chính – trang trọng | Federal Register | Thông báo và văn bản hành chính | REST API |

Các nguồn được lựa chọn dựa trên khả năng tiếp cận văn bản gốc, thông tin xuất xứ, ngữ cảnh và điều kiện sử dụng dữ liệu.

Đây là danh sách nguồn đề xuất chính thức trong thiết kế. Khả năng truy cập và số lượng mẫu đạt yêu cầu cần được kiểm tra trước khi tiến hành thu thập toàn bộ.

### 6.3.2 Tin tức – kinh tế

**Nguồn:** [English Wikinews](https://en.wikinews.org/)

Wikinews cung cấp các bài viết về những sự kiện thực tế thuộc nhiều lĩnh vực như kinh tế, xã hội, khoa học và chính trị.

Ưu tiên thu thập các bài có nội dung:

- Hoạt động kinh tế và thương mại.
- Sự kiện xã hội.
- Số liệu và thống kê.
- Chính sách và quyết định.
- Quan hệ nguyên nhân – kết quả.

Nguồn này phù hợp với việc khảo sát những lỗi liên quan đến số liệu, tên riêng, thời gian, phủ định và bảo toàn nội dung.

Ưu tiên bài viết được xuất bản từ ngày 17/12/2024 trở đi để thống nhất điều kiện sử dụng theo giấy phép CC BY 4.0, ngoại trừ những nội dung có quy định riêng.

Wikinews chuyển sang trạng thái chỉ đọc từ ngày 4/5/2026. Vì vậy, cần kiểm tra khả năng truy cập API hoặc bản lưu trữ chính thức trước khi triển khai.

**Hạn chế:** Wikinews không đại diện đầy đủ cho toàn bộ văn phong báo chí chuyên nghiệp và báo chí kinh tế.

### 6.3.3 Khoa học – công nghệ

**Nguồn:** [English Wikibooks](https://en.wikibooks.org/)

Các sách ưu tiên:

- [General Biology](https://en.wikibooks.org/wiki/General_Biology)
- [Computer Programming](https://en.wikibooks.org/wiki/Computer_Programming)
- [Programming Fundamentals](https://en.wikibooks.org/wiki/Programming_Fundamentals)

Lựa chọn những đoạn văn giải thích khái niệm, mô tả hiện tượng hoặc trình bày quan hệ giữa các thành phần trong một hệ thống.

Không sử dụng đoạn mã nguồn, công thức toán học đứng riêng, bảng thông số hoặc danh sách thuật ngữ không tạo thành câu hoàn chỉnh.

Nguồn này phù hợp để khảo sát:

- Thuật ngữ chuyên ngành.
- Từ đa nghĩa.
- Cấu trúc câu phức.
- Quan hệ logic.
- Định nghĩa và giải thích.

**Hạn chế:** Văn bản từ Wikibooks chủ yếu mang tính giáo dục, không đại diện đầy đủ cho văn phong bài báo khoa học chuyên sâu.

### 6.3.4 Hướng dẫn – đời sống

**Nguồn:** [Wikibooks Cookbook](https://en.wikibooks.org/wiki/Cookbook) và các sách hướng dẫn phù hợp trên Wikibooks.

Ưu tiên thu thập những câu chứa:

- Chỉ dẫn thực hiện hành động.
- Trình tự thực hiện.
- Điều kiện và ngoại lệ.
- Số lượng và đơn vị đo.
- Cảnh báo.
- Mức độ bắt buộc.

Ví dụ, một câu hướng dẫn có thể yêu cầu thực hiện hành động chỉ khi một điều kiện nhất định được đáp ứng.

Những thay đổi nhỏ trong cách dịch từ chỉ điều kiện, phủ định hoặc đơn vị đo có thể làm thay đổi đáng kể ý nghĩa của chỉ dẫn.

Không lấy danh sách nguyên liệu hoặc các bước rời rạc không đủ thông tin để hình thành một đơn vị dịch hoàn chỉnh.

**Hạn chế:** Nếu sử dụng quá nhiều dữ liệu từ Cookbook, lĩnh vực hướng dẫn – đời sống có thể bị thiên lệch về nội dung nấu ăn. Do đó, cần mở rộng sang những sách hướng dẫn sinh hoạt và thực hành khác nếu cần.

### 6.3.5 Hội thoại

**Nguồn:** [Pratham Books Source Repository](https://github.com/global-asp/pb-source)

Repository cung cấp các truyện có giấy phép mở dưới định dạng Markdown, trong đó có văn bản tiếng Anh.

Nhóm lựa chọn các lượt hội thoại giữa những nhân vật trong các tình huống như gia đình, trường học, bạn bè và sinh hoạt thường ngày.

Đối với mỗi câu hội thoại, lưu thông tin:

- Người nói.
- Người nghe.
- Quan hệ giữa hai nhân vật.
- Tình huống giao tiếp.
- Những lượt hội thoại trước và sau.

Chỉ ghi nhận thông tin có thể xác định từ văn bản gốc.

Nguồn này đặc biệt phù hợp với nghiên cứu những đặc trưng tiếng Việt như xưng hô, vai vế, sắc thái, phép lịch sự và ý định giao tiếp.

**Hạn chế:** Đây là hội thoại được viết trong truyện, phần lớn hướng đến độc giả nhỏ tuổi, không phải bản ghi hội thoại tự nhiên giữa những người đang giao tiếp ngoài thực tế.

Kết quả nghiên cứu cần được diễn giải phù hợp với đặc điểm này.

### 6.3.6 Kể chuyện – văn hóa

**Nguồn:** [Pratham Books Source Repository](https://github.com/global-asp/pb-source)

Sử dụng những đoạn kể chuyện, mô tả nhân vật, cảm xúc, hành động và sự kiện.

Không sử dụng các lượt hội thoại làm câu nguồn cho lĩnh vực này.

Tập kể chuyện và tập hội thoại được lấy từ những truyện khác nhau để hạn chế sự phụ thuộc giữa hai nhóm dữ liệu.

Nguồn này phục vụ việc khảo sát:

- Tham chiếu giữa các nhân vật.
- Sắc thái cảm xúc.
- Thành ngữ và cách diễn đạt.
- Văn phong.
- Ý nghĩa phụ thuộc ngữ cảnh.

**Hạn chế:** Dữ liệu có thể tập trung vào một số bối cảnh văn hóa và nhóm độc giả nhất định, không đại diện cho toàn bộ văn học hoặc truyện kể tiếng Anh.

### 6.3.7 Hành chính – trang trọng

**Nguồn:** [Federal Register](https://www.federalregister.gov/)

Federal Register cung cấp các thông báo và văn bản của các cơ quan liên bang Hoa Kỳ.

Ưu tiên các văn bản liên quan đến:

- Giáo dục.
- Dịch vụ công.
- Môi trường.
- Quy trình hành chính.
- Thông báo chính thức.
- Quy định và điều kiện thực hiện.

Ưu tiên văn bản được xuất bản từ năm 2025 trở đi.

Nhóm lựa chọn những câu chứa các hiện tượng như nghĩa vụ, mức độ bắt buộc, mức độ chắc chắn, điều kiện và văn phong trang trọng.

Hạn chế những đoạn văn sử dụng quá nhiều thuật ngữ pháp lý chuyên biệt hoặc yêu cầu kiến thức chuyên môn ngoài phạm vi nghiên cứu.

**Hạn chế:** Văn bản hành chính Hoa Kỳ có những đặc điểm riêng về hệ thống pháp luật và cách trình bày, không đại diện cho toàn bộ văn bản hành chính tiếng Anh.

## 6.4 Kiểm tra giấy phép và quyền sử dụng

Trước khi thu thập dữ liệu, nhóm kiểm tra điều kiện sử dụng của từng nguồn.

| Nguồn | Điều kiện cần kiểm tra |
|---|---|
| Wikinews | Giấy phép của từng bài viết và nội dung bên thứ ba |
| Wikibooks | Giấy phép CC BY-SA tương ứng và yêu cầu ghi công |
| Pratham Books | Giấy phép của từng truyện, ưu tiên CC BY 4.0 |
| Federal Register | Quyền sử dụng đối với từng tài liệu và nội dung do bên thứ ba cung cấp |

Các thông tin cần lưu bao gồm tên tác giả hoặc tổ chức, URL nguồn, giấy phép, phiên bản văn bản và thời điểm thu thập.

Không mặc định mọi nội dung trên một website đều sử dụng chung một giấy phép.

Đối với Federal Register, không mặc định mọi tài liệu xuất hiện trên website của chính phủ Hoa Kỳ đều được phép sử dụng hoặc phân phối lại không giới hạn ở mọi quốc gia.

Cần phân biệt quyền truy cập, quyền lưu trữ, quyền tạo bản dịch và quyền phát hành lại dữ liệu.

Nếu không xác định được quyền tạo bản dịch hoặc lưu trữ phục vụ nghiên cứu, loại tài liệu khỏi tập ứng viên.

Khi phát hành dữ liệu, các thành phần phải tuân thủ giấy phép tương ứng của nguồn gốc. Không gộp toàn bộ dữ liệu thành một giấy phép chung nếu điều kiện của các nguồn khác nhau.

## 6.5 Quy trình thu thập dữ liệu

### 6.5.1 Quy mô thu thập ban đầu

Nhóm không thu thập đúng 240 câu rồi sử dụng trực tiếp.

Cần xây dựng một tập ứng viên lớn hơn để có đủ dữ liệu cho quá trình lọc và lựa chọn theo phân phối.

| Lĩnh vực | Số câu ứng viên tối thiểu sau lọc cơ bản | Số câu chính thức |
|---|---:|---:|
| Tin tức – kinh tế | 100 | 40 |
| Khoa học – công nghệ | 100 | 40 |
| Hướng dẫn – đời sống | 100 | 40 |
| Hội thoại | 100 | 40 |
| Kể chuyện – văn hóa | 100 | 40 |
| Hành chính – trang trọng | 100 | 40 |
| **Tổng** | **600** | **240** |

Ngoài 240 câu nguồn tự nhiên, tập ứng viên còn phục vụ việc lựa chọn 10 câu nguồn đánh giá thử.

Con số 600 là quy mô thu thập ban đầu, không phải giới hạn tối đa.

Nếu chưa đủ số câu đạt yêu cầu, tiếp tục thu thập thêm theo từng lô khoảng 50 câu ứng viên trong lĩnh vực còn thiếu.

Dữ liệu Challenge được bổ sung riêng sau khi xác định những hiện tượng cần kiểm chứng.

### 6.5.2 Thu thập Wikinews và Wikibooks

Sử dụng MediaWiki Action API thay vì trực tiếp cào toàn bộ giao diện website.

API endpoint:

- Wikinews: https://en.wikinews.org/w/api.php
- Wikibooks: https://en.wikibooks.org/w/api.php

Quy trình thu thập:

1. Tìm kiếm danh sách bài viết hoặc trang theo lĩnh vực.
2. Thu thập tiêu đề, page ID và thông tin phiên bản.
3. Tải nội dung bài viết hoặc chương sách.
4. Lưu văn bản gốc trước khi xử lý.
5. Trích xuất phần nội dung chính.
6. Lưu thông tin nguồn và giấy phép.

Sử dụng các chức năng API:

| Chức năng | Mục đích |
|---|---|
| action=query | Tìm kiếm và truy xuất danh sách trang |
| list=search | Tìm trang theo từ khóa |
| list=categorymembers | Lấy trang theo danh mục |
| prop=links | Lấy danh sách chương hoặc bài con |
| action=parse | Lấy nội dung đã được phân tích từ trang |
| oldid | Truy xuất phiên bản cụ thể của văn bản |

Đối với Wikinews, kiểm tra ngày xuất bản thực tế thay vì sử dụng ngày chỉnh sửa gần nhất.

Đối với Wikibooks, loại bỏ những thành phần điều hướng, bảng biểu và mã nguồn không thuộc nội dung văn bản cần dịch.

Giới hạn tốc độ thu thập ban đầu ở mức một yêu cầu mỗi giây cho mỗi máy chủ, đồng thời tuân thủ giới hạn do nguồn cung cấp quy định.

Khi gặp lỗi truy cập tạm thời, thực hiện lại yêu cầu với khoảng thời gian chờ tăng dần. Không vượt giới hạn truy cập hoặc tìm cách bỏ qua các biện pháp kiểm soát của website.

Nếu Wikinews API không khả dụng, xem xét bản lưu trữ chính thức sau khi kiểm tra phiên bản và giấy phép.

### 6.5.3 Thu thập Pratham Books

Tải repository `global-asp/pb-source` và lưu commit SHA tại thời điểm thu thập.

Ưu tiên đọc các tệp Markdown trong thư mục tiếng Anh `en/`.

Quy trình:

1. Đọc danh sách truyện.
2. Kiểm tra giấy phép và thông tin xuất bản.
3. Tách nội dung truyện khỏi hình ảnh, thông tin tác giả và metadata.
4. Giữ nguyên thứ tự trang, đoạn văn và lượt hội thoại.
5. Xác định các câu thuộc hội thoại hoặc kể chuyện.
6. Ghi nhận ngữ cảnh cần thiết cho từng câu.

Các dấu phân trang trong Markdown không được xem mặc nhiên là dấu kết thúc câu.

Không cập nhật repository giữa quá trình xây dựng dữ liệu nếu phiên bản đã được sử dụng để lấy mẫu.

Việc cố định commit giúp đảm bảo nhóm có thể truy xuất lại đúng văn bản đã sử dụng.

### 6.5.4 Thu thập Federal Register

Sử dụng [Federal Register REST API](https://www.federalregister.gov/developers/documentation/api/v1).

API endpoint dự kiến:

https://www.federalregister.gov/api/v1/documents.json

Thiết lập truy vấn ban đầu:

| Tham số | Giá trị dự kiến |
|---|---|
| Ngày xuất bản | Từ 01/01/2025 |
| Loại tài liệu | NOTICE |
| Số tài liệu mỗi trang | 100 |
| Phương thức phân trang | Theo kết quả trả về của API |

Thông tin cần thu thập:

- Mã tài liệu.
- Tiêu đề.
- Ngày xuất bản.
- Cơ quan ban hành.
- Phần tóm tắt.
- URL văn bản.
- URL nội dung XML nếu có.

Ưu tiên lấy câu từ phần tóm tắt vì nội dung thường ngắn gọn và tương đối độc lập.

Nếu số lượng câu không đủ, tiếp tục lấy các đoạn phù hợp từ nội dung đầy đủ của văn bản.

Ưu tiên XML hoặc văn bản có cấu trúc thay vì PDF để hạn chế sai sót trong quá trình trích xuất.

Không lấy bình luận của cá nhân, tài liệu đính kèm hoặc trích dẫn của bên thứ ba nếu chưa xác định được quyền sử dụng.

Các tham số và trường dữ liệu trả về cần được kiểm tra bằng một lượt truy vấn nhỏ trước khi chạy thu thập chính thức.

## 6.6 Tiền xử lý dữ liệu

### 6.6.1 Chuẩn hóa văn bản

Văn bản được chuẩn hóa nhằm loại bỏ những thành phần kỹ thuật không liên quan đến nội dung.

Các thao tác gồm:

- Chuẩn hóa định dạng UTF-8 và Unicode NFC.
- Chuẩn hóa khoảng trắng.
- Loại bỏ thẻ HTML và Markdown không thuộc nội dung.
- Loại bỏ ký tự điều khiển không mang thông tin.
- Loại bỏ phần điều hướng website.
- Tách nội dung văn bản khỏi bảng biểu và hình ảnh.

Không tự ý sửa ngữ pháp, thay đổi từ ngữ, loại bỏ dấu câu có ý nghĩa hoặc viết lại câu nguồn.

Lưu đồng thời văn bản nguyên bản và văn bản đã chuẩn hóa.

### 6.6.2 Tách câu

Sử dụng spaCy với mô hình tiếng Anh `en_core_web_sm` làm công cụ tách câu ban đầu.

Sau khi tách tự động, kiểm tra những trường hợp dễ xảy ra sai sót:

- Từ viết tắt.
- Số thập phân.
- Dấu ngoặc kép.
- Lời thoại.
- Dấu chấm trong tên riêng.
- Danh sách và tiêu đề.

Đối với hội thoại, một lượt phát ngôn ngắn có ý nghĩa hoàn chỉnh có thể được sử dụng làm đơn vị dữ liệu.

Không gộp lời nói của nhiều nhân vật thành cùng một câu nguồn.

Mỗi câu lưu vị trí trong đoạn văn và tài liệu gốc để có thể kiểm tra lại khi cần thiết.

### 6.6.3 Kiểm tra ngôn ngữ

Sử dụng fastText Language Identification (`lid.176.bin`) để sàng lọc những câu không phải tiếng Anh.

Ngưỡng dự kiến ban đầu là xác suất nhận diện tiếng Anh từ 0,80 trở lên.

Các câu ngắn hoặc có nhiều tên riêng có thể nhận điểm thấp dù vẫn là tiếng Anh. Những trường hợp này được kiểm tra thủ công thay vì loại bỏ tự động.

Công cụ nhận diện ngôn ngữ chỉ hỗ trợ lọc dữ liệu, không thay thế kiểm tra của con người.

Đối với bản dịch do mô hình tạo ra, việc sinh sai ngôn ngữ được ghi nhận là một lỗi của mô hình, không phải lý do để tự động xóa bản dịch khỏi dữ liệu thực nghiệm.

### 6.6.4 Loại bỏ dữ liệu trùng lặp

Dữ liệu có thể xuất hiện nhiều lần do bài viết được đăng lại, nhiều trang chứa cùng nội dung hoặc các tài liệu có đoạn văn tương tự.

Thực hiện hai hình thức kiểm tra.

| Hình thức | Phương pháp |
|---|---|
| Trùng lặp hoàn toàn | So sánh SHA-256 của câu sau khi chuẩn hóa phục vụ kiểm tra trùng lặp |
| Gần trùng lặp | So sánh Jaccard trên tập hợp word 5-gram |

Đối với câu đủ dài, sử dụng ngưỡng Jaccard từ 0,80 để phát hiện những trường hợp cần kiểm tra.

Các câu ngắn được kiểm tra riêng vì so sánh 5-gram có thể không phù hợp.

Những câu trùng lặp hoặc gần trùng lặp được nhóm lại trước khi phân chia các tập dữ liệu.

Không để các câu thuộc cùng một nhóm trùng lặp xuất hiện ở Development Set và tập dữ liệu chính thức.

Không áp dụng quy tắc loại bỏ gần trùng lặp giữa hai bản dịch của cùng một cặp Challenge, vì sự tương đồng này là chủ đích của thiết kế thực nghiệm.

### 6.6.5 Lọc chất lượng câu nguồn

Loại bỏ các trường hợp:

- Câu bị cắt hoặc thiếu nội dung.
- Tiêu đề không tạo thành đơn vị dịch có nghĩa.
- Mã nguồn hoặc công thức đứng riêng.
- Danh sách từ hoặc cụm từ rời rạc.
- URL, nội dung điều hướng hoặc quảng cáo.
- Câu không thể hiểu do thiếu ngữ cảnh.
- Nội dung không xác định được quyền sử dụng.
- Câu vượt quá giới hạn độ dài đã xác định.

Các câu không đạt giới hạn đầu vào của mô hình được loại bỏ trước khi cố định dữ liệu, không cắt ngắn câu để phù hợp với mô hình.

Giới hạn token cụ thể được xác định sau khi nhóm chốt cấu hình tại phần 3.

### 6.6.6 Ghi nhận hiện tượng ngôn ngữ

Trước khi sinh bản dịch, nhóm ghi nhận những hiện tượng có thể quan sát trong câu nguồn, chẳng hạn:

- Phủ định.
- Số liệu.
- Từ đa nghĩa.
- Điều kiện.
- Đại từ nhân xưng.
- Quan hệ xã hội.
- Hàm ý.
- Thành ngữ.
- Cấu trúc câu phức.

Một câu có thể chứa nhiều hiện tượng.

Những thông tin này chỉ mô tả đặc điểm câu nguồn, không phải nhãn lỗi của bản dịch.

Ví dụ, một câu có chứa phủ định không có nghĩa là mô hình sẽ mắc lỗi phủ định.

Việc ghi nhận hiện tượng từ trước giúp nhóm lựa chọn dữ liệu đa dạng mà không cần dựa vào kết quả của mô hình hoặc metric.

## 6.7 Xây dựng và phân chia các tập dữ liệu

### 6.7.1 Phân chia theo văn bản gốc

Development Set, Natural Test Set và Challenge Test Set sử dụng các câu nguồn riêng biệt.

Không sử dụng cùng một bài viết, truyện hoặc đoạn hội thoại cho nhiều tập dữ liệu.

Các câu gần trùng lặp cũng cần được phân vào cùng một nhóm tài liệu trước khi lựa chọn.

Mục đích là hạn chế việc những mẫu đã được sử dụng để hoàn thiện bộ tiêu chí xuất hiện lại dưới hình thức tương tự trong tập đánh giá chính thức.

### 6.7.2 Lựa chọn Development Set

Chọn 10 câu nguồn trước khi lựa chọn tập dữ liệu tự nhiên chính thức.

Tập này cần bao phủ cả sáu lĩnh vực, ưu tiên những câu chứa hiện tượng ngôn ngữ đa dạng và những trường hợp có thể gây khó khăn khi áp dụng bộ tiêu chí.

Không yêu cầu phân phối đồng đều tuyệt đối vì quy mô tập chỉ gồm 10 câu.

Dữ liệu đánh giá thử không được lựa chọn dựa trên điểm của các metric tự động.

### 6.7.3 Lựa chọn Natural Test Set

Chọn 240 câu nguồn theo các điều kiện đã xác định tại phần 2.

Các điều kiện bắt buộc:

- Mỗi lĩnh vực có 40 câu.
- Tổng phân phối độ dài đạt số lượng đã xác định.
- Có 80 câu thuộc hội thoại và kể chuyện với ngữ cảnh phù hợp.
- Không trùng với Development Set.
- Không chứa những câu trùng lặp không cần thiết.

Mỗi lĩnh vực sử dụng ít nhất 20 tài liệu gốc riêng biệt. Mỗi tài liệu cung cấp tối đa hai câu nguồn cho Natural Test Set.

Quy định này nhằm hạn chế việc dữ liệu bị chi phối bởi văn phong, chủ đề hoặc từ vựng của một số ít tài liệu.

### 6.7.4 Phương pháp lấy mẫu

Sử dụng phương pháp lấy mẫu phân tầng có ràng buộc (Constrained Stratified Sampling).

Lấy mẫu phân tầng giúp duy trì số lượng câu theo từng lĩnh vực. Các ràng buộc bổ sung đảm bảo phân phối độ dài, ngữ cảnh và số câu tối đa từ mỗi tài liệu.

Quy trình:

1. Sắp xếp danh sách câu ứng viên theo mã định danh ổn định.
2. Xác định những câu đáp ứng điều kiện của từng nhóm.
3. Sử dụng random seed 42 để tạo thứ tự lựa chọn.
4. Lựa chọn câu theo các ràng buộc về lĩnh vực, độ dài và tài liệu gốc.
5. Kiểm tra toàn bộ phân phối sau khi lấy mẫu.
6. Bổ sung dữ liệu ứng viên nếu chưa thể đáp ứng đủ điều kiện.

Có thể sử dụng OR-Tools CP-SAT nếu việc lựa chọn đồng thời theo nhiều ràng buộc trở nên phức tạp.

Không lấy mẫu hoàn toàn ngẫu nhiên trên toàn bộ 600 câu ứng viên vì phương pháp này không đảm bảo phân phối đã xác định.

Không tự ý thay đổi số lượng câu giữa các lĩnh vực chỉ vì một lĩnh vực khó thu thập hơn.

Nếu không thể tìm đủ dữ liệu từ nguồn đã lựa chọn, ghi nhận vấn đề và thống nhất nguồn thay thế trước khi cố định tập dữ liệu.

## 6.8 Xây dựng và lưu trữ ngữ cảnh

### 6.8.1 Ngữ cảnh của tập dữ liệu tự nhiên

Đối với 80 câu thuộc hội thoại và kể chuyện, nhóm xây dựng một gói ngữ cảnh thống nhất phục vụ quá trình dịch và đánh giá.

Gói ngữ cảnh gồm:

| Thành phần | Nội dung |
|---|---|
| Context before | Tối đa hai câu hoặc lượt hội thoại trước câu nguồn |
| Context after | Tối đa hai câu hoặc lượt hội thoại sau câu nguồn |
| Speaker | Người nói nếu xác định được |
| Listener | Người nghe nếu xác định được |
| Social relationship | Quan hệ giữa các nhân vật nếu có căn cứ |
| Context evidence | Phần văn bản gốc hỗ trợ việc xác định ngữ cảnh |

Tổng độ dài ngữ cảnh tiếng Anh không vượt quá 160 từ, theo thiết lập tại phần 3.

### 6.8.2 Kiểm tra chất lượng ngữ cảnh

Ngữ cảnh được lựa chọn phải có giá trị thực sự đối với việc hiểu hoặc dịch câu nguồn.

Ví dụ:

Câu nguồn: I'll help you tomorrow.

Nếu đoạn truyện xác định người nói là một người con và người nghe là mẹ, thông tin này có thể ảnh hưởng đến cách lựa chọn đại từ nhân xưng trong tiếng Việt.

Nếu văn bản không xác định được quan hệ giữa hai nhân vật, không được tự bổ sung quan hệ để tạo ra một đáp án duy nhất.

Những mẫu phụ thuộc ngữ cảnh nhưng không có đủ thông tin trong phạm vi ngữ cảnh đã xác định cần được thay thế trước khi cố định dữ liệu.

Đối với 160 câu còn lại, nhóm vẫn lưu tài liệu gốc và vị trí của câu để kiểm chứng, nhưng không yêu cầu cung cấp ngữ cảnh bổ sung trong điều kiện thực nghiệm chính.

## 6.9 Xây dựng bản dịch tham chiếu

### 6.9.1 Vai trò của bản dịch tham chiếu

Bản dịch tham chiếu (Reference) là một bản dịch tiếng Việt hợp lệ do con người tạo ra và kiểm tra.

Reference được sử dụng làm đầu vào cho những metric yêu cầu bản dịch tham chiếu và hỗ trợ người đánh giá khi cần đối chiếu.

Reference không phải đáp án duy nhất của câu nguồn.

Một bản dịch khác reference về từ ngữ, cấu trúc hoặc cách diễn đạt vẫn có thể hoàn toàn đúng.

### 6.9.2 Quy trình xây dựng

Mỗi bản dịch tham chiếu được thực hiện theo ba bước.

**Bước 1 — Dịch độc lập**

Một thành viên dịch câu nguồn sang tiếng Việt mà không xem bản dịch của các mô hình hoặc điểm metric.

Đối với dữ liệu phụ thuộc ngữ cảnh, người dịch được cung cấp đầy đủ gói ngữ cảnh.

**Bước 2 — Kiểm tra bản dịch**

Một thành viên khác đối chiếu bản dịch tham chiếu với câu nguồn và ngữ cảnh.

Kiểm tra:

- Nội dung có được bảo toàn đầy đủ không.
- Số liệu và tên riêng có chính xác không.
- Cách diễn đạt có tự nhiên không.
- Xưng hô và sắc thái có phù hợp không.
- Có thông tin nào bị thêm hoặc bỏ không.
- Có lỗi chính tả hoặc ngữ pháp không.

**Bước 3 — Xử lý bất đồng**

Nếu hai thành viên không thống nhất về một cách dịch, thành viên thứ ba tham gia xem xét.

Bản dịch tham chiếu chỉ được sử dụng sau khi những vấn đề đã được giải quyết.

### 6.9.3 Nguyên tắc dịch tham chiếu

Bản dịch tham chiếu phải:

- Bảo toàn nội dung và mục đích giao tiếp.
- Sử dụng tiếng Việt hiện đại, tự nhiên.
- Không dịch từng từ một cách máy móc.
- Không tự diễn giải hoặc bổ sung thông tin.
- Tôn trọng những biến thể tiếng Việt hợp lệ.
- Phù hợp với ngữ cảnh khi ngữ cảnh có ảnh hưởng đến ý nghĩa.

Không sử dụng bản dịch từ các mô hình đang được nghiên cứu làm reference.

Không lựa chọn bản dịch mô hình tốt nhất rồi chỉnh sửa thành reference vì điều này có thể làm thiên lệch kết quả của các metric dựa trên bản dịch tham chiếu.

### 6.9.4 Quy mô bản dịch tham chiếu

| Tập dữ liệu | Số bản dịch tham chiếu |
|---|---:|
| Development Set | 10 |
| Natural Test Set | 240 |
| Challenge Test Set | N |
| **Tổng** | **250 + N** |

Reference của mỗi câu nguồn chỉ được tạo một lần.

Hai điều kiện dịch có và không có ngữ cảnh của cùng một câu nguồn sử dụng chung reference, được xây dựng dựa trên ý nghĩa của câu trong ngữ cảnh thực tế.

## 6.10 Sinh bản dịch tự nhiên

Sau khi hoàn thành và kiểm tra câu nguồn, ngữ cảnh và bản dịch tham chiếu, nhóm tiến hành sinh bản dịch theo phần 3.

| Tập dữ liệu | Số bản dịch |
|---|---:|
| Development Set | 30 |
| Natural Test Set – không ngữ cảnh | 720 |
| Natural Test Set – có ngữ cảnh | 80 |
| **Tổng** | **830** |

Tập Development Set được sinh và đánh giá trước để hoàn thiện bộ tiêu chí.

Đối với Natural Test Set, cấu hình sinh bản dịch được cố định trước khi chạy chính thức.

Không loại bỏ bản dịch vì chất lượng thấp, chứa lỗi hoặc giống với bản dịch của một mô hình khác.

Nếu mô hình không thể tạo bản dịch do lỗi kỹ thuật, ghi nhận trạng thái và nguyên nhân. Không âm thầm loại mẫu khỏi dữ liệu.

Toàn bộ đầu ra được lưu cùng mã câu nguồn, mô hình, điều kiện thực nghiệm và phiên bản cấu hình.

## 6.11 Xây dựng Challenge Test Set

### 6.11.1 Thời điểm xây dựng

Challenge Test Set được xây dựng sau khi:

- Bộ tiêu chí tiếng Việt đã được hoàn thiện.
- Các bản dịch tự nhiên đã được đánh giá.
- Nhóm đã khảo sát sự phân bố lỗi thực tế.

Việc xác định loại lỗi và số lượng mẫu tuân theo phương pháp tại phần 1.

Không sử dụng điểm số của các metric tự động để quyết định những lỗi nào được đưa vào Challenge.

### 6.11.2 Lựa chọn hiện tượng cần kiểm chứng

Ưu tiên những hiện tượng:

- Đặc trưng đối với tiếng Việt.
- Có ảnh hưởng đáng kể đến chất lượng bản dịch.
- Ít xuất hiện trong dữ liệu tự nhiên.
- Khó phân tích riêng do thường xuất hiện cùng những loại lỗi khác.
- Có thể tạo ra sự khác biệt được kiểm soát giữa các bản dịch.

Danh sách loại lỗi được lựa chọn và số lượng mẫu tương ứng cần được thống nhất trước khi xây dựng toàn bộ Challenge.

### 6.11.3 Lựa chọn câu nguồn

Câu nguồn được lấy từ văn bản thực tế hoặc tập ứng viên chưa sử dụng.

Không sử dụng lại câu nguồn thuộc Development Set hoặc Natural Test Set.

Câu nguồn phải có đủ thông tin để xác định bản dịch hợp lệ và có thể tạo biến thể phù hợp với hiện tượng cần kiểm chứng.

Nếu lỗi phụ thuộc vào ngữ cảnh, lưu thông tin ngữ cảnh theo nguyên tắc tại phần 6.8.

### 6.11.4 Xây dựng cặp đúng – sai

Mỗi cặp gồm một bản dịch đúng và một bản dịch chứa lỗi có chủ đích.

Ưu tiên thay đổi ít nhất có thể để cô lập hiện tượng cần kiểm chứng.

Ví dụ:

| Thành phần | Nội dung |
|---|---|
| Source | The company did not increase prices. |
| Reference | Công ty đã không nâng giá. |
| Bản dịch đúng | Công ty không tăng giá. |
| Bản dịch sai | Công ty tăng giá. |
| Hiện tượng | Sai ý phủ định |
| Kết quả kỳ vọng | Bản đúng được đánh giá cao hơn bản sai |

Không đồng thời thay đổi số liệu, thời gian, chủ thể hoặc các thành phần không liên quan nếu mục tiêu chỉ là kiểm tra phủ định.

### 6.11.5 Xây dựng cặp đúng – đúng

Mỗi cặp gồm hai bản dịch đều hợp lệ nhưng có cách diễn đạt khác nhau.

Ví dụ:

| Thành phần | Nội dung |
|---|---|
| Source | She returned home after work. |
| Reference | Cô ấy về nhà sau khi tan sở. |
| Bản dịch A | Cô ấy trở về nhà sau giờ làm việc. |
| Bản dịch B | Tan làm, cô ấy về nhà. |
| Hiện tượng | Đa dạng cách diễn đạt |
| Kết quả kỳ vọng | Cả hai bản dịch được công nhận là hợp lệ |

Không mặc định hai bản dịch đúng phải nhận điểm metric hoàn toàn bằng nhau.

Mục đích là kiểm tra liệu metric có phạt quá mức sự khác biệt hợp lệ hay không.

Bản dịch đúng không được mặc định sao chép nguyên văn reference, tránh tạo lợi thế cho metric dựa trên mức độ trùng khớp văn bản.

### 6.11.6 Xây dựng cặp lỗi nhẹ – lỗi nặng

Mỗi cặp gồm hai bản dịch đều có lỗi nhưng mức độ ảnh hưởng khác nhau.

Ưu tiên sử dụng cùng một loại lỗi để hạn chế ảnh hưởng của những khác biệt ngoài mức độ nghiêm trọng.

Ví dụ:

| Thành phần | Nội dung |
|---|---|
| Source | The event begins on Tuesday and admission is free. |
| Reference | Sự kiện bắt đầu vào thứ Ba và khách tham dự không mất phí. |
| Bản dịch A | Sự kiện bắt đầu vào thứ Ba và miễn phí. |
| Bản dịch B | Sự kiện bắt đầu vào thứ Năm và miễn phí. |

Trong ví dụ này, bản A vẫn có thể được xem là bản dịch hợp lệ. Vì vậy, đây chưa phải một cặp lỗi nhẹ – lỗi nặng đạt yêu cầu.

Nhóm cần kiểm tra cẩn thận để không nhầm sự khác biệt trong cách diễn đạt với lỗi nhẹ.

Một cặp lỗi nhẹ – lỗi nặng chỉ được chấp nhận khi cả hai bản thực sự có lỗi và có đủ căn cứ xác định sự khác biệt về mức độ ảnh hưởng theo bộ tiêu chí đã thống nhất.

Nếu sử dụng hai loại lỗi khác nhau, chỉ được diễn giải kết quả như khả năng phản ánh chất lượng tương đối giữa hai mức độ lỗi, không được khẳng định đã cô lập riêng tác động của mức độ nghiêm trọng.

### 6.11.7 Kiểm tra chéo

Một thành viên xây dựng cặp bản dịch. Hai thành viên còn lại kiểm tra chất lượng và kết quả kỳ vọng.

Các nội dung kiểm tra:

- Câu nguồn có đủ thông tin không.
- Loại lỗi được tạo có thực sự tồn tại không.
- Nhãn lỗi có phù hợp với bộ tiêu chí không.
- Có xuất hiện lỗi ngoài ý muốn không.
- Bản dịch có tự nhiên và giống những trường hợp có thể xuất hiện trong thực tế không.
- Quan hệ chất lượng giữa hai bản dịch có đủ căn cứ không.

Nếu chưa đạt yêu cầu, sửa hoặc thay thế mẫu trước khi cố định tập dữ liệu.

Sau khi cả nhóm thống nhất, không cần thực hiện thêm một vòng đánh giá độc lập toàn bộ Challenge.

### 6.11.8 Cố định dữ liệu thử thách

Mỗi cặp lưu các thông tin:

- Câu nguồn và reference.
- Hai bản dịch.
- Hiện tượng cần kiểm chứng.
- Loại lỗi.
- Mức độ nghiêm trọng nếu có.
- Nội dung đã được thay đổi.
- Kết quả kỳ vọng.
- Kết quả kiểm tra chéo.

Toàn bộ Challenge Test Set được cố định trước khi xem kết quả metric.

Không sửa hoặc thay thế cặp bản dịch chỉ vì metric cho kết quả khác với kỳ vọng của nhóm.

## 6.12 Xây dựng dữ liệu khảo sát

Dữ liệu khảo sát được lựa chọn từ Natural Test Set và Challenge Test Set theo phương pháp tại phần 5.

| Nguồn dữ liệu | Số câu nguồn | Số bản dịch |
|---|---:|---:|
| Đánh giá một bản dịch | 30 | 30 |
| Xếp hạng ba mô hình | 10 | 30 |
| So sánh có và không có ngữ cảnh | 10 | 20 |
| Challenge | 10 | 20 |
| **Tổng** | **60** | **100** |

Câu hỏi khảo sát không được tạo bằng cách thay đổi nội dung của các bản dịch đã có.

Các câu hỏi được chia thành sáu biểu mẫu cố định, mỗi biểu mẫu gồm 10 câu.

Mỗi câu hỏi và biểu mẫu lưu mã câu nguồn, mã bản dịch và thứ tự hiển thị để có thể đối chiếu kết quả với dữ liệu nghiên cứu.

Không hiển thị tên mô hình, điểm metric hoặc nhận định của nhóm nghiên cứu cho người tham gia.

Các câu hỏi Natural được lựa chọn trước khi xem kết quả đánh giá nội bộ. Việc hoàn thiện toàn bộ sáu biểu mẫu chỉ diễn ra sau khi Challenge Test Set đã sẵn sàng.

Dữ liệu khảo sát không làm tăng số lượng câu nguồn hoặc bản dịch của tập dữ liệu chính thức.

## 6.13 Lưu trữ và quản lý dữ liệu

Dữ liệu được lưu thành các nhóm riêng biệt thay vì gộp toàn bộ thành một tệp duy nhất.

| Nhóm dữ liệu | Nội dung |
|---|---|
| Văn bản gốc | Bài báo, chương sách, truyện và tài liệu chưa xử lý |
| Câu ứng viên | Những câu được trích xuất trước khi lấy mẫu |
| Câu nguồn chính thức | Câu nguồn đã lựa chọn và ngữ cảnh |
| Reference | Bản dịch tham chiếu và trạng thái kiểm tra |
| Hypothesis | Bản dịch của mô hình và các biến thể Challenge |
| Human Evaluation | Kết quả đánh giá độc lập và kết quả sau phân xử |
| Metric Scores | Kết quả đánh giá tự động |
| Survey | Biểu mẫu và phản hồi khảo sát |
| Metadata | Thông tin nguồn, phiên bản, giấy phép và cấu hình |

Có thể sử dụng JSONL làm định dạng lưu trữ chính và Parquet để phục vụ quá trình phân tích.

Các nhóm dữ liệu được liên kết thông qua mã định danh ổn định của câu nguồn và bản dịch.

Ví dụ, hai bản dịch có và không có ngữ cảnh của cùng một câu nguồn sử dụng chung mã câu nguồn nhưng có mã bản dịch khác nhau.

Lưu thông tin phiên bản và SHA-256 của những tập dữ liệu đã hoàn thiện để kiểm tra khả năng tái lập.

Không ghi đè dữ liệu nguyên bản khi thực hiện tiền xử lý, sửa bản dịch tham chiếu hoặc xử lý bất đồng.

## 6.14 Kiểm soát chất lượng trước thực nghiệm

Trước khi sử dụng dữ liệu, nhóm kiểm tra các điều kiện sau.

| Hạng mục | Điều kiện cần đáp ứng |
|---|---|
| Nguồn gốc | Có URL, thông tin tài liệu và giấy phép rõ ràng |
| Câu nguồn | Đúng ngôn ngữ, không bị cắt hoặc chứa nội dung kỹ thuật ngoài ý muốn |
| Phân phối | Đủ 240 câu tự nhiên và đúng phân phối đã xác định |
| Development Set | 10 câu nguồn riêng biệt, không trùng tập chính thức |
| Ngữ cảnh | 80 câu thực nghiệm có thông tin phù hợp và có căn cứ |
| Reference | Được tạo và kiểm tra độc lập bởi con người |
| Bản dịch tự nhiên | Có đủ bản ghi cho 800 bản dịch chính thức hoặc trạng thái lỗi kỹ thuật rõ ràng |
| Challenge | Đủ số cặp đã thống nhất và được kiểm tra chéo |
| Khảo sát | Sáu biểu mẫu đúng phân phối, không trùng câu nguồn giữa các biểu mẫu |
| Phiên bản | Có thông tin cấu hình, mã định danh và dữ liệu gốc để kiểm chứng |

Nếu dữ liệu chưa đạt yêu cầu, nhóm xử lý ở bước tương ứng trước khi chuyển sang bước tiếp theo.

Không xem việc có đủ số lượng mẫu là điều kiện duy nhất để dữ liệu đạt chất lượng.

## 6.15 Cố định dữ liệu và hạn chế thiên lệch

Việc cố định dữ liệu được thực hiện theo từng giai đoạn.

| Giai đoạn | Nội dung cần cố định |
|---|---|
| Trước đánh giá thử | Câu nguồn và reference của Development Set |
| Trước sinh bản dịch chính thức | 240 câu nguồn, reference, ngữ cảnh và cấu hình mô hình |
| Trước đánh giá nội bộ chính thức | Bộ tiêu chí tiếng Việt và hướng dẫn đánh giá |
| Trước chạy metric trên Challenge | Các cặp thử thách và kết quả kỳ vọng |
| Trước triển khai khảo sát | Sáu biểu mẫu và phương pháp tổng hợp phản hồi |

Việc cố định theo từng giai đoạn cho phép nhóm hoàn thiện những thành phần cần thiết mà không thay đổi dữ liệu đã sử dụng để đưa ra kết luận.

Những thay đổi sau khi cố định phải được ghi nhận rõ nguyên nhân, phiên bản và ảnh hưởng đến thực nghiệm.

Không lựa chọn, loại bỏ hoặc sửa dữ liệu chỉ nhằm cải thiện kết quả của một metric hoặc củng cố giả thuyết nghiên cứu.

Nếu phát hiện lỗi trong dữ liệu sau khi đã chạy thực nghiệm, nhóm ghi nhận riêng, báo cáo ảnh hưởng và thực hiện phân tích bổ sung nếu cần.

Không âm thầm thay thế dữ liệu hoặc ghi đè kết quả ban đầu.

# 7 Nguồn lực và tính khả thi

## 7.1 Mục đích

Phần này xác định khối lượng công việc và tài nguyên cần thiết để triển khai nghiên cứu.

Các ước tính được sử dụng để xem xét tính khả thi của thiết kế thực nghiệm, không nhằm xác định thời hạn thực hiện hoặc phân công công việc cho từng thành viên.

Những thông số chưa có kết quả thực nghiệm được giữ dưới dạng giả định ban đầu và được cập nhật sau khi đánh giá thử.

## 7.2 Khối lượng đánh giá nội bộ

Theo phương pháp đã xác định tại phần 4, cả ba thành viên đánh giá độc lập tập đánh giá thử, trong khi mỗi bản dịch thuộc tập dữ liệu tự nhiên được hai thành viên đánh giá độc lập.

Giả định thời gian trung bình cho mỗi lượt đánh giá là 4 phút.

| Tập dữ liệu | Số bản dịch | Người đánh giá mỗi bản | Tổng lượt đánh giá | Giờ công |
|---|---:|---:|---:|---:|
| Development Set | 30 | 3 | 90 | 6 |
| Natural Test Set | 800 | 2 | 1.600 | 106,7 |
| **Tổng** | **830** | | **1.690** | **112,7** |

Trung bình, mỗi thành viên cần khoảng 37,6 giờ đánh giá độc lập nếu khối lượng công việc được phân bổ đều.

Tập Challenge không được tính vào bảng trên vì chất lượng và nhãn lỗi của các bản dịch đã được kiểm tra trong quá trình xây dựng dữ liệu.

Thời gian thảo luận, hoàn thiện bộ tiêu chí và giải quyết bất đồng cũng được tính riêng.

### 7.2.1 Xác định thời gian đánh giá thực tế

Thời gian 4 phút mỗi lượt chỉ là giả định để dự trù nguồn lực.

Trong quá trình đánh giá thử, nhóm ghi nhận thời gian đánh giá từng bản dịch để ước tính khối lượng công việc chính xác hơn.

| Thời gian trung bình mỗi lượt | Tổng giờ đánh giá độc lập |
| ----------------------------- | ------------------------: |
| 2 phút                        |                  56,3 giờ |
| 3 phút                        |                  84,5 giờ |
| 4 phút                        |                 112,7 giờ |
| 5 phút                        |                 140,8 giờ |
| 6 phút                        |                   169 giờ |

Thời gian trung bình được sử dụng để ước tính tổng khối lượng công việc. Trung vị và phân bố thời gian được sử dụng để xác định những trường hợp cần nhiều thời gian đánh giá hơn.

## 7.3 Khối lượng giải quyết bất đồng

Trong tập dữ liệu tự nhiên, thành viên thứ ba chỉ tham gia đánh giá những bản dịch có bất đồng giữa hai người đánh giá ban đầu.

Do chưa biết mức độ đồng thuận thực tế, không thể xác định trước chính xác khối lượng công việc này.

Gọi:

- D: tỷ lệ bản dịch cần phân xử, biểu diễn từ 0 đến 1.
- T: thời gian trung bình để giải quyết một bản dịch có bất đồng, tính bằng phút.

Tổng giờ công phân xử được ước tính bằng:

H_adjudication = 800 × D × T / 60

Ví dụ, nếu mỗi trường hợp cần trung bình 4 phút để giải quyết:

| Tỷ lệ bản dịch có bất đồng | Số bản dịch | Giờ công bổ sung |
|---|---:|---:|
| 10% | 80 | 5,3 |
| 20% | 160 | 10,7 |
| 30% | 240 | 16 |
| 40% | 320 | 21,3 |
| 50% | 400 | 26,7 |

Tỷ lệ bất đồng và thời gian phân xử được ước tính lại sau khi hoàn thành tập đánh giá thử.

## 7.4 Khối lượng xây dựng bản dịch tham chiếu

Mỗi câu nguồn riêng biệt cần một bản dịch tham chiếu do con người thực hiện và kiểm chứng.

Gọi N là số cặp dữ liệu thử thách.

| Tập dữ liệu | Số bản dịch tham chiếu |
|---|---:|
| Development Set | 10 |
| Natural Test Set | 240 |
| Challenge Test Set | N |
| **Tổng** | **250 + N** |

Giả định thời gian thực hiện:

| Công việc | Thời gian trung bình |
|---|---:|
| Tạo bản dịch tham chiếu | 5 phút |
| Kiểm tra bản dịch tham chiếu | 3 phút |
| **Tổng** | **8 phút** |

Đối với 250 câu nguồn đã xác định, tổng thời gian dự kiến là 33,3 giờ.

Phần dữ liệu thử thách cần thêm:

H_reference_challenge = 8N / 60 giờ.

Thời gian trên chưa bao gồm những trường hợp cần thảo luận hoặc sửa đổi nhiều lần.

## 7.5 Khối lượng xây dựng dữ liệu thử thách

Việc xây dựng một cặp dữ liệu thử thách bao gồm:

- Lựa chọn câu nguồn phù hợp với hiện tượng cần kiểm chứng.
- Xây dựng hai bản dịch.
- Xác định loại lỗi và kết quả kỳ vọng.
- Kiểm tra chéo giữa các thành viên.
- Sửa đổi hoặc thay thế những mẫu chưa đạt yêu cầu.

Thời gian tạo bản dịch tham chiếu được tính riêng tại phần 7.4.

Gọi:

- N: số cặp dữ liệu thử thách.
- Tc: tổng số phút công của các thành viên để xây dựng và kiểm tra một cặp.

Tổng giờ công xây dựng dữ liệu thử thách:

H_challenge = N × Tc / 60

| Số cặp Challenge | 10 phút/cặp | 20 phút/cặp | 30 phút/cặp |
|---:|---:|---:|---:|
| 40 | 6,7 giờ | 13,3 giờ | 20 giờ |
| 80 | 13,3 giờ | 26,7 giờ | 40 giờ |
| 160 | 26,7 giờ | 53,3 giờ | 80 giờ |
| 240 | 40 giờ | 80 giờ | 120 giờ |

Các số lượng trên chỉ minh họa ảnh hưởng của quy mô dữ liệu thử thách đến nguồn lực, không phải số lượng mẫu đã được lựa chọn.

Sau khi hoàn thiện bộ tiêu chí đánh giá tiếng Việt, nhóm xây dựng thử một số cặp đại diện để xác định thời gian thực tế cần thiết cho từng dạng kiểm thử.

Kết quả này được sử dụng cùng với phương pháp xác định cỡ mẫu tại phần 1 để quyết định quy mô Challenge cuối cùng.

## 7.6 Nguồn lực khảo sát bên ngoài

### 7.6.1 Quy mô khảo sát

| Thành phần | Số lượng |
|---|---:|
| Biểu mẫu cố định | 6 |
| Câu hỏi mỗi biểu mẫu | 10 |
| Tổng câu hỏi riêng biệt | 60 |
| Người hoàn thành mục tiêu mỗi biểu mẫu | 8–10 |
| Tổng người tham gia dự kiến | 48–60 |
| Tổng phản hồi mục tiêu | 480–600 |

Số người tham gia dự kiến được tính trong điều kiện mỗi người hoàn thành một biểu mẫu.

### 7.6.2 Thời gian đóng góp của người tham gia

Các hình thức khảo sát có khối lượng đọc khác nhau.

| Hình thức | Số câu hỏi | Thời gian giả định mỗi câu |
|---|---:|---:|
| Đánh giá một bản dịch | 30 | 1 phút |
| So sánh hai bản dịch | 20 | 2 phút |
| Xếp hạng ba bản dịch | 10 | 3 phút |

Tổng thời gian cần thiết để trả lời toàn bộ 60 câu hỏi một lần là:

30 × 1 + 20 × 2 + 10 × 3 = 100 phút.

Nếu mỗi câu hỏi nhận được từ 8 đến 10 phản hồi, tổng thời gian đóng góp của người tham gia là:

| Số phản hồi mỗi câu | Tổng thời gian đóng góp |
|---|---:|
| 8 | 13,3 giờ |
| 10 | 16,7 giờ |

Trung bình, mỗi biểu mẫu cần khoảng 16–17 phút để hoàn thành.

Thời gian thực tế được xác định lại trong quá trình thử nghiệm biểu mẫu.

### 7.6.3 Nguồn lực tổ chức khảo sát

Ngoài thời gian đóng góp của người tham gia, nhóm cần thực hiện:

- Lựa chọn dữ liệu khảo sát.
- Xây dựng 60 câu hỏi.
- Thiết kế sáu biểu mẫu.
- Thử nghiệm và điều chỉnh câu hỏi.
- Phân phối biểu mẫu.
- Kiểm tra và tổng hợp phản hồi.

Do sử dụng sáu biểu mẫu cố định, nhóm không cần xây dựng hệ thống tự động phân phối riêng từng câu hỏi cho từng người.

Khảo sát bên ngoài là nguồn bằng chứng bổ trợ. Việc không đạt đủ số phản hồi dự kiến không làm mất hiệu lực của tập đánh giá nội bộ.

## 7.7 Tài nguyên tính toán

Nghiên cứu sử dụng các mô hình dịch và mô hình đánh giá đã được huấn luyện. Không yêu cầu huấn luyện hoặc fine-tuning mô hình mới.

Tài nguyên tính toán cần thiết phụ thuộc vào checkpoint, cấu hình sinh văn bản và các mô hình đánh giá được lựa chọn.

Các nguyên tắc triển khai:

- Kiểm tra khả năng chạy thực tế trước khi xác định cấu hình chính thức.
- Chạy các mô hình tuần tự để hạn chế yêu cầu bộ nhớ GPU.
- Lưu kết quả theo từng lô để có thể tiếp tục khi phiên chạy bị gián đoạn.
- Lưu phiên bản checkpoint, thư viện và cấu hình thực nghiệm.
- Không thay đổi cấu hình giữa quá trình thực nghiệm chính thức mà không ghi nhận thay đổi.

Có thể sử dụng Kaggle Notebook hoặc môi trường GPU khác có tài nguyên phù hợp.

Không cố định trước loại GPU, dung lượng VRAM hoặc phương pháp lượng tử hóa. Các thông số này được xác định cùng với cấu hình mô hình tại phần 3.

## 7.8 Tổng hợp nguồn lực

### Nguồn lực trực tiếp đã có thể ước tính

| Công việc | Giờ công dự kiến |
|---|---:|
| Đánh giá thử | 6 |
| Đánh giá dữ liệu tự nhiên | 106,7 |
| Tạo và kiểm tra 250 bản dịch tham chiếu | 33,3 |
| **Tổng** | **146** |

Với ba thành viên, khối lượng này tương đương khoảng 48,7 giờ công mỗi người nếu được phân bổ đều.

### Nguồn lực phụ thuộc vào kết quả thực nghiệm

| Công việc | Cơ sở xác định |
|---|---|
| Giải quyết bất đồng | Tỷ lệ bất đồng và thời gian phân xử |
| Tạo reference cho Challenge | Số câu nguồn thử thách |
| Xây dựng Challenge | Số cặp và thời gian xây dựng mỗi cặp |
| Hoàn thiện bộ tiêu chí | Kết quả đánh giá thử |
| Thu thập và xử lý dữ liệu | Số lượng tài liệu đáp ứng yêu cầu |
| Vận hành khảo sát | Khả năng huy động người tham gia |
| Chạy mô hình | Cấu hình thực nghiệm và tài nguyên GPU |
| Phân tích kết quả | Phạm vi kết luận nghiên cứu |

Tổng giờ công đối với các công việc đã có giả định định lượng:

H_total = 146 + H_adjudication + N(8 + Tc)/60

Công thức này không bao gồm những công việc chưa đủ cơ sở định lượng, do đó không được xem là tổng thời gian hoàn thành toàn bộ nghiên cứu.

## 7.9 Rủi ro và phương án đảm bảo tính khả thi

| Rủi ro | Phương án xử lý |
|---|---|
| Bộ tiêu chí quá phức tạp | Làm rõ hoặc gộp những tiêu chí khó phân biệt trong giai đoạn đánh giá thử |
| Độ đồng thuận thấp | Phân tích nguyên nhân và hoàn thiện hướng dẫn đánh giá |
| Thời gian đánh giá quá lớn | Đơn giản hóa giao diện và quy trình ghi nhận lỗi |
| Quy mô Challenge vượt quá nguồn lực | Thu hẹp phạm vi hiện tượng cần đưa ra kết luận riêng biệt |
| Dữ liệu tự nhiên thiếu loại lỗi quan trọng | Bổ sung kiểm thử có kiểm soát trong Challenge |
| Không đủ người tham gia khảo sát | Báo cáo quy mô thực tế và giới hạn kết luận |
| Phản hồi khảo sát mất cân bằng | Ưu tiên phân phối những biểu mẫu còn thiếu người hoàn thành |
| Thiếu tài nguyên GPU | Chạy mô hình tuần tự và lưu kết quả theo từng lô |
| Không đủ dữ liệu đạt chất lượng | Mở rộng nguồn ứng viên theo phân phối đã xác định |

Trong trường hợp nguồn lực hạn chế, ưu tiên duy trì:

1. Chất lượng câu nguồn và bản dịch tham chiếu.
2. Tính rõ ràng và nhất quán của bộ tiêu chí đánh giá.
3. Hai lượt đánh giá độc lập trên mỗi bản dịch tự nhiên.
4. Quy trình giải quyết bất đồng.
5. Khả năng tái lập thực nghiệm.

Sau đó mới xem xét thu hẹp phạm vi Challenge hoặc quy mô khảo sát bên ngoài.

Mọi thay đổi về thiết kế cần được ghi nhận trước khi xem kết quả thực nghiệm liên quan, không thay đổi dữ liệu hoặc phương pháp chỉ để đạt được kết luận mong muốn.