# Arc Le-Sy — Cô Uyên AI Giao Tiếp Tiếng Anh

Gói ứng dụng web hoàn chỉnh (PWA, đơn tệp `index.html`) tích hợp đầy đủ 7 trình tự:
1. Nhân vật **Cô Uyên AI** (avatar SVG mặc định, tải ảnh nén Canvas 720px/0.78, dán URL, khôi phục mặc định) & 30 mẫu câu ngoại tuyến.
2. Giao diện Mobile-First `100dvh`, vùng chạm >= 44–48px, tương phản cao, mục thông tin pháp lý (`arc Le Sy / Arc Le-Sy`) và nhắc nhở học tập.
3. Hội thoại 2 chiều qua **Gemini API** hoặc chế độ **Offline/Demo** thông minh kèm dịch nhanh VI ⇄ EN và thẻ gợi ý trả lời.
4. Âm thanh **STT/TTS** tách luồng EN/VI, ưu tiên giọng nữ tiếng Việt miền Nam (`pitch 1.1, rate 0.96`), nghe chậm `0.75x`, ghi âm đối chiếu **MediaRecorder** và chấm điểm độ khớp từ.
5. **Sổ tay & Ôn tập ngắt quãng** (Spaced Repetition), lưu `localStorage` an toàn (`try/catch`), xuất `.txt`, `.csv` UTF-8 BOM, nhập/xuất JSON, in phiếu A4.
6. Đã tối ưu đa thiết bị và xử lý lỗi bộ nhớ cục bộ.
7. Đóng gói sẵn `manifest.json` để xuất bản HTTPS qua **GitHub Pages** và cài lên màn hình chính điện thoại.

## Cách đưa lên GitHub Pages (bắt buộc HTTPS để dùng micro)
1. Tạo repo mới trên GitHub (ví dụ: `GiaoVienAI`).
2. Tải `index.html` và `manifest.json` lên nhánh `main` (thư mục gốc `/`).
3. Vào **Settings -> Pages** -> Source: **Deploy from a branch** -> chọn `main` và `/ (root)` -> **Save**.
4. Mở link `https://<tai-khoan>.github.io/<ten-repo>/` trên điện thoại hoặc máy tính.
