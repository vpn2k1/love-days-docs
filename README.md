# Yêu Legal Pages

Bộ trang tĩnh dùng cho GitHub Pages để phục vụ việc publish Zalo Mini App Yêu.

## File trong bộ này

```text
love-days-docs/
├── index.html
├── terms.html
├── privacy.html
├── data-deletion.html
├── styles.css
├── README.md
└── .nojekyll
```

## URL dùng khi publish Zalo Mini App

Sau khi tạo repo GitHub Pages, URL thường có dạng:

```text
https://<github-username>.github.io/<repo-name>/terms.html
https://<github-username>.github.io/<repo-name>/privacy.html
https://<github-username>.github.io/<repo-name>/data-deletion.html
```

Với tài khoản `vpnam2k1` và repo `love-days-docs`, URL dự kiến là:

```text
https://vpnam2k1.github.io/love-days-docs/terms.html
https://vpnam2k1.github.io/love-days-docs/privacy.html
https://vpnam2k1.github.io/love-days-docs/data-deletion.html
```

Điền vào Zalo Developer:

- Điều khoản sử dụng: `https://vpnam2k1.github.io/love-days-docs/terms.html`
- Chính sách quyền riêng tư: `https://vpnam2k1.github.io/love-days-docs/privacy.html` nếu Zalo yêu cầu.
- Trang xóa dữ liệu: `https://vpnam2k1.github.io/love-days-docs/data-deletion.html` nếu Zalo yêu cầu.

## Cách deploy lên GitHub Pages

1. Tạo repo mới trên GitHub, ví dụ: `love-days-docs`.
2. Upload toàn bộ file trong thư mục này lên repo.
3. Vào `Settings` → `Pages`.
4. Ở `Build and deployment`, chọn:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Bấm `Save`.
6. Đợi GitHub Pages build xong rồi mở URL được GitHub cung cấp.

## Cần sửa trước khi dùng chính thức

Tìm và cập nhật nếu cần:

- Email liên hệ: `vpnam2k1@gmail.com`
- Tên ứng dụng: `Yêu`
- Năm bản quyền: `2026`
- Mô tả dữ liệu thực tế nếu app bổ sung tính năng mới như tải ảnh, thông báo, phân tích, thanh toán hoặc tích hợp bên thứ ba.

## Ghi chú pháp lý

Đây là mẫu nội dung tham khảo cho Zalo Mini App nhỏ. Trước khi vận hành production, nên rà soát lại theo dữ liệu thực tế, mô hình kinh doanh và quy định pháp luật áp dụng.
