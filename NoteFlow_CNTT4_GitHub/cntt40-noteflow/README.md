# NoteFlow — Ứng dụng quản lý ghi chú cá nhân (CNTT 4.0)

Website tĩnh dùng HTML, CSS và JavaScript thuần, có thể triển khai trực tiếp bằng **GitHub Pages**.

## Tính năng
- Tạo, sửa, xóa ghi chú.
- Ghim ghi chú quan trọng.
- Phân loại theo danh mục, tìm kiếm và sắp xếp.
- Chế độ lưới / danh sách và giao diện sáng / tối.
- Lưu dữ liệu trên trình duyệt bằng `localStorage`.
- Xuất dữ liệu ghi chú ra file JSON.
- Trợ lý học tập mô phỏng: tóm tắt, tạo câu hỏi ôn tập và gợi ý việc cần làm.
- Có sẵn 10 ghi chú mẫu theo 8 chủ đề slide CNTT 4.0.

> Lưu ý cho báo cáo: 10 ghi chú mẫu được thêm để minh họa dữ liệu ban đầu. Yêu cầu assignment nêu tối thiểu 10 ghi chú cá nhân có ý nghĩa và thời gian áp dụng ít nhất 5 ngày; hãy tiếp tục sử dụng, chỉnh sửa và bổ sung ghi chú trong ít nhất 5 ngày thực tế, đồng thời lưu minh chứng quá trình sử dụng. Chỉ số “5 ngày” trên giao diện là nhãn minh họa, không phải nhật ký sử dụng được xác thực.

## Chạy trên máy tính
Mở `index.html` bằng trình duyệt. Không cần cài thư viện hoặc máy chủ.

## Đưa website lên GitHub Pages
1. Đăng nhập GitHub và tạo repository mới, ví dụ `cntt40-noteflow`.
2. Chọn Public, sau đó tạo repository.
3. Trong repository, bấm **Add file → Upload files**.
4. Tải lên 3 file: `index.html`, `style.css`, `script.js` (có thể tải cả README).
5. Bấm **Commit changes**.
6. Mở **Settings → Pages**.
7. Trong **Build and deployment**, chọn **Deploy from a branch**.
8. Chọn branch `main`, folder `/ (root)`, bấm **Save**.
9. Đợi GitHub triển khai và mở đường dẫn dạng `https://TEN-GITHUB.github.io/cntt40-noteflow/`.

## Cấu trúc
```text
cntt40-noteflow/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Dữ liệu và quyền riêng tư
Ghi chú được lưu trong `localStorage` của trình duyệt hiện tại. Xóa dữ liệu trang web hoặc đổi trình duyệt/thiết bị có thể làm mất dữ liệu. Dùng nút **Xuất dữ liệu** để sao lưu JSON định kỳ. Bản demo AI xử lý nội dung bằng quy tắc JavaScript, chưa kết nối API AI bên ngoài.
