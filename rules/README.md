# Quy tắc dùng chung cho Upload File và Chỉnh sửa works

## Chỉnh cụm từ: name-review.txt

Mỗi dòng là một cặp tìm–thay thế. Ví dụ:

```text
liền trường=liên trưởng
```

- Có thể thêm bao nhiêu dòng tùy ý (tối đa 5.000 cặp).
- Dòng trống và dòng bắt đầu bằng `#` được bỏ qua; dấu `=` đầu tiên phân tách hai vế.
- Khoảng trắng ở hai đầu được bỏ qua; tìm nguyên cụm, không phân biệt hoa/thường.
- Nhiều dòng có cùng cụm gốc nhưng khác đích sẽ xuất hiện như nhiều lựa chọn.
- Vế phải để trống nghĩa là gợi ý xóa đúng vị trí đó.
- Không có thay thế hàng loạt tự động: chọn từng vị trí trong panel **Aa Viết hoa/thường**.

## Cấu hình nâng cao: name-review.json

Chứa quy tắc hoa/thường sau ngoặc, từ khóa, cặp ngoặc. Các cặp cần tùy chỉnh đặc biệt có thể dùng mảng `pairs`: `{"find":"ABC","rep":"abc","caseSensitive":true,"wholeWord":true}`. Các cặp thông thường chỉ cần thêm trong file TXT.

Sau khi commit, bấm **Aa Viết hoa/thường → Cập nhật từ GitHub** ở một trong hai tool. Hai file được tải công khai, không cần token. Cache dùng chung trên cùng domain Wiki. Nếu mất mạng, giữ bản hợp lệ gần nhất.
