VƯỜN TỪ VỰNG – HỌC TỪ VỰNG KIỂU MEMRISE (dùng cá nhân)

Trang đầu là thư viện KHÓA HỌC: Kanji (có sẵn), và các bộ bạn import (N3, N2, N1, Oxford 3000…). Chọn một khóa để vào menu học (Học, Kiểm tra, Vườn, Từ điển, Thành tích). Nút ← Khóa học ở đầu mỗi tab để quay lại. Nút ⋯ trên mỗi khóa: mở, đổi tên, cập nhật (import lại), xuất JSON, đặt lại tiến độ, xóa. Khóa Kanji cũng xóa được (chỉ ẩn khỏi thư viện, giữ nguyên tiến độ) và khôi phục lại bằng thẻ "Khôi phục khóa học Kanji" ở cuối trang Khóa học.

CÁCH ĐƯA LÊN GITHUB: upload TẤT CẢ file (index.html, data.js, sw.js, manifest.json, icon-*.png) vào cùng một thư mục của repo. Nếu điện thoại vẫn hiện bản cũ: Cài đặt → (trang Khóa học) hoặc xóa dữ liệu trang web rồi tải lại 1-2 lần. Tiến độ cũ được giữ nguyên.

IMPORT DỮ LIỆU
- Ở trang Khóa học bấm "＋ Thêm khóa học", chọn file JSON hoặc dán nội dung JSON.
- File là danh sách (hoặc {"name":"...","lang":"en|ja","items":[...]}). Mỗi mục cần: word (từ), meaning (nghĩa). Nên có: reading (cách đọc / phiên âm), unit (nhóm/bài), no (số thứ tự). Tùy chọn: pos, definition_en, example, example_vi (nhiều ví dụ cách nhau bằng xuống dòng).
- Ngôn ngữ tự nhận (có chữ Nhật → tiếng Nhật, ngược lại → tiếng Anh) và chỉnh được trước khi import.
- Tiếng Nhật: tự đọc bằng giọng Nhật, gõ romaji. Tiếng Anh: đọc bằng giọng Anh/Mỹ của máy, gõ chính tả.
- Import trùng tên sẽ cập nhật bộ cũ và giữ tiến độ.
- Điểm và chuỗi ngày dùng chung cho mọi khóa học.

File oxford3000_import.json: bộ Oxford 3000 (1.587 từ A1–B2, có IPA, nghĩa, định nghĩa, 2 ví dụ). Không kèm file âm thanh/ảnh; app dùng giọng đọc của thiết bị.
