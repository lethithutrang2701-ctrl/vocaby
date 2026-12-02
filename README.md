# VOCABY — Website học từ vựng qua trò chơi

## Chạy website
1. Giải nén `vocaby.zip`.
2. Mở thư mục `vocaby`.
3. Nhấp đúp `index.html` để chạy bằng Chrome, Edge, Firefox hoặc Safari.
4. Kết nối Internet nếu muốn tải font Nunito từ Google Fonts. Website vẫn chạy nếu không có font này.

Không cần cài đặt phần mềm, hosting hay cơ sở dữ liệu cho bản demo.

## Chức năng đã có
- Dashboard: XP, số từ đã học, streak, huy hiệu, mục tiêu hôm nay.
- Kho 20 từ vựng mẫu theo 4 chủ đề, tìm kiếm và lọc.
- 6 trò chơi tương tác: Memory Flip, Quiz, Picture Guess, Missing Letters, Listen & Guess, Word Scramble.
- XP, cấp độ, streak, huy hiệu và nhiệm vụ.
- Linh vật Bibi, năng lượng, cấp độ và xu.
- Giao diện Bạn bè, thử thách nhóm, bảng xếp hạng minh họa.
- Lưu dữ liệu trên trình duyệt bằng localStorage.

## Lưu ý kỹ thuật
Đây là MVP frontend chạy cục bộ. Dữ liệu lưu trong trình duyệt của thiết bị hiện tại; xóa dữ liệu trình duyệt hoặc đổi thiết bị có thể làm mất tiến độ. Bạn bè và bảng xếp hạng hiện là dữ liệu minh họa. Để triển khai đa người dùng cần bổ sung backend/API, cơ sở dữ liệu, xác thực và đồng bộ dữ liệu.

## Cấu trúc
- `index.html`: cấu trúc trang
- `style.css`: giao diện responsive
- `app.js`: dữ liệu mẫu, trò chơi, XP, streak, pet và lưu tiến độ
