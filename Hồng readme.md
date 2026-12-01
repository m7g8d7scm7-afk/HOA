# Nghe Hoa 🌸

Web nghe tiếng Trung → hiện chữ Hán + pinyin → dịch tiếng Việt. Một file `index.html`, không cần server, không cần API key.

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub (ví dụ `nghe-hoa`), đặt public.
2. Upload `index.html` và `README.md` vào nhánh `main`.
3. Vào **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `/ (root)` → Save.
4. Chờ ~1 phút, mở `https://<tên-github>.github.io/nghe-hoa/` (HTTPS nên micro hoạt động).

## Dùng trên điện thoại

- Android: mở bằng **Chrome**. iPhone: Safari hỗ trợ nghe giọng nói hạn chế hơn; tab Video và gõ chữ vẫn dùng bình thường.
- Cho phép micro khi trình duyệt hỏi.

## Công nghệ

- Nghe: Web Speech API (`zh-CN`), tự nối lại khi bị ngắt.
- Dịch + từ điển: Google Translate endpoint công khai (`translate.googleapis.com`, không chính thức, có thể bị giới hạn nếu dùng quá nhiều).
- Pinyin: [pinyin-pro](https://github.com/zh-lx/pinyin-pro). Tách từ: `Intl.Segmenter`.
- Video → lời thoại: Whisper qua [transformers.js](https://github.com/huggingface/transformers.js), chạy hoàn toàn trong trình duyệt (tải mô hình lần đầu 40–250MB).

## Lưu ý

- Video dài/nặng (hơn ~20 phút hoặc vài trăm MB) có thể làm điện thoại hết RAM: dùng máy tính hoặc cắt nhỏ video.
- Whisper đôi khi xuất chữ Hán phồn thể; có thể sửa bằng cách nạp phụ đề .srt có sẵn.
