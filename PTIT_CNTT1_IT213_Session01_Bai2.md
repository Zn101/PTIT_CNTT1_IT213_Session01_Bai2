## 1. Tokenization là gì? Vì sao Tiếng Việt tốn nhiều token hơn Tiếng Anh?

### Tokenization là gì

- Tokenization là quá trình chia văn bản đầu vào thành các đơn vị nhỏ gọi là "token" — có thể là một từ, một phần của từ (subword), hoặc thậm chí một ký tự — để mô hình LLM có thể xử lý dưới dạng số (token ID) thay vì chuỗi ký tự thô.
- Các LLM hiện nay (Llama, Qwen, GPT...) chủ yếu dùng thuật toán subword tokenization như BPE (Byte Pair Encoding) hoặc SentencePiece. Cơ chế này xây dựng một bộ từ điển (vocabulary) gồm các cụm ký tự xuất hiện phổ biến nhất trong dữ liệu huấn luyện, rồi ghép các cụm đó lại để biểu diễn từ.

### Vì sao Tiếng Việt tốn nhiều token hơn Tiếng Anh

- Dữ liệu huấn luyện của phần lớn tokenizer phổ biến (Llama, Qwen...) chủ yếu là Tiếng Anh, nên vocabulary được tối ưu cho các cụm ký tự Latin không dấu, phổ biến trong Tiếng Anh. Một từ Tiếng Anh thông dụng thường được biểu diễn bằng 1 token.
- Tiếng Việt có dấu thanh (dấu sắc, huyền, hỏi, ngã, nặng) và nguyên âm mở rộng (ă, â, ê, ô, ơ, ư), khi mã hóa ở cấp byte (UTF-8), mỗi ký tự có dấu chiếm nhiều byte hơn ký tự Latin thường. Vì vocabulary của tokenizer ít "học" được các cụm ký tự có dấu này thành 1 token trọn vẹn, nên một từ Tiếng Việt (ví dụ "được") thường bị tách thành 2-3 token thay vì 1.
- Tiếng Việt là ngôn ngữ đơn lập (mỗi âm tiết là một "chữ" cách nhau bằng dấu cách), nhưng về mặt ngữ nghĩa nhiều từ được ghép từ 2 âm tiết trở lên (ví dụ "học sinh" = 2 âm tiết = 1 từ có nghĩa). Tokenizer không hiểu ranh giới ngữ nghĩa này, nên xử lý tách rời từng âm tiết, làm tăng số token so với việc gộp thành 1 từ như Tiếng Anh.
- Hệ quả: cùng một nội dung, văn bản Tiếng Việt có thể tốn gấp 1.5–3 lần số token so với văn bản Tiếng Anh tương đương — đúng như đề bài mô tả (8,000 từ ≈ 12,000 token).

## 2. Hiện tượng xảy ra khi gửi request tới Ollama

### Phân tích

- Context Window (cửa sổ ngữ cảnh) là tổng số token tối đa mà mô hình có thể "nhìn thấy" trong một lượt xử lý, bao gồm **cả** token đầu vào (input prompt + tài liệu) **và** token đầu ra (phần trả lời/tóm tắt sinh ra).
- Trong trường hợp này: tài liệu đã chiếm khoảng 12,000 token, cộng thêm phần Prompt hướng dẫn tóm tắt (system prompt, instruction), trong khi Context Window của Qwen2.5-Coder:7B qua Ollama mặc định chỉ là 8,192 token.
- Vì input đã vượt quá giới hạn 8,192 token ngay từ đầu (12,000 > 8,192), nên sẽ xảy ra một trong các hiện tượng sau:
  - **Bị cắt bớt (truncation)**: Ollama/runtime sẽ tự động cắt bỏ phần đầu hoặc phần cuối của văn bản để vừa với context window, khiến mô hình không "nhìn thấy" toàn bộ tài liệu.
  - **Lỗi request**: tùy cấu hình, một số client/API có thể trả về lỗi (ví dụ context length exceeded) thay vì tự cắt.
  - Ngay cả khi không lỗi, vì không còn chỗ cho phần output, mô hình gần như không còn "ngân sách token" để sinh ra bản tóm tắt, hoặc bản tóm tắt bị cắt cụt giữa chừng.

### Hậu quả đối với chất lượng tóm tắt

- Bản tóm tắt bị thiếu thông tin nghiêm trọng vì mô hình không đọc được toàn bộ tài liệu (chỉ thấy một phần bị cắt).
- Tóm tắt có thể sai lệch ngữ cảnh, bỏ sót các phần quan trọng nằm ở đoạn bị cắt (thường là đoạn cuối tài liệu).
- Có thể xảy ra hiện tượng mô hình "bịa" nội dung (hallucination) để lấp khoảng trống thông tin bị thiếu.

## 3. Đề xuất giải pháp kỹ thuật

### Giải pháp 1: Chunking & Map-Reduce (Summarization theo từng phần)

- Chia tài liệu 12,000 token thành nhiều đoạn nhỏ (chunk), mỗi chunk có kích thước vừa đủ để nằm trong context window an toàn (ví dụ mỗi chunk ~2,000–3,000 token, chừa đủ chỗ cho prompt và output).
- **Bước Map**: gửi từng chunk riêng lẻ đến mô hình để sinh tóm tắt cho từng phần.
- **Bước Reduce**: gộp các bản tóm tắt nhỏ lại, sau đó gửi tiếp một request tóm tắt lần nữa trên tập hợp các tóm tắt đó để ra bản tóm tắt tổng hợp cuối cùng.
- Ưu điểm: không cần thay đổi hạ tầng model, tận dụng được toàn bộ nội dung tài liệu dù dài bao nhiêu.
- Nhược điểm: tốn nhiều lượt gọi API/mô hình hơn, thời gian xử lý lâu hơn, có thể mất một phần liên kết ngữ cảnh giữa các chunk nếu chia không khéo (nên chia theo ranh giới đoạn/mục, có thể overlap một phần giữa các chunk).

### Giải pháp 2: Tăng Context Window trong Modelfile của Ollama

- Ollama cho phép tùy chỉnh tham số `num_ctx` (context length) khi chạy model thông qua Modelfile hoặc khi gọi API (`options.num_ctx`).
- Ví dụ tạo Modelfile tùy chỉnh:
  ```
  FROM qwen2.5-coder:7b
  PARAMETER num_ctx 16384
  ```
  rồi build model mới bằng `ollama create qwen-longctx -f Modelfile`.
- Vì Qwen2.5-Coder hỗ trợ context window tối đa lớn hơn nhiều so với mức mặc định 8,192 mà Ollama cấu hình sẵn, việc tăng `num_ctx` lên (ví dụ 16,384 hoặc 32,768) sẽ cho phép mô hình nhận đủ 12,000 token đầu vào và vẫn còn dư chỗ cho phần output tóm tắt.
- Ưu điểm: giữ nguyên luồng xử lý một lần (single request), đơn giản, không cần chia nhỏ tài liệu.
- Nhược điểm: tăng context window đồng nghĩa tăng đáng kể lượng VRAM/RAM cần thiết để chạy model, có thể gây chậm hoặc không chạy được nếu phần cứng (đặc biệt máy local của học viên) không đủ mạnh.

### Lưu ý bổ sung

- Hai giải pháp trên có thể kết hợp với nhau: vừa tăng `num_ctx` ở mức hợp lý, vừa áp dụng chunking cho các tài liệu vượt quá cả context đã tăng, để đảm bảo giải pháp mở rộng được cho tài liệu dài hơn trong tương lai.
