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

## Regex và chữ lồng chữ

- `case.beforeWords` / `case.afterWords`: gợi ý hoa/thường chữ đầu của từ ngay trước/sau cụm.
- `case.beforeCharacters` / `case.afterCharacters`: tương tự theo dấu ký tự.
- `regexRules`: mỗi rule gồm `name`, `pattern`, `flags`, `source`, `action`; tùy chọn `group` hoặc `groups` (mặc định toàn match số 0). Các nhóm không được chồng lấn.
- `source`: `vi`, `hv`, `both` cho regex bản dịch; `raw` cho `translate` và `interleaveTranslate`.
- Actions: `uppercase`, `lowercase`, `capitalize`, `titlecase`, `replace`, `remove`, `trim`, `normalizeSpaces`, `capitalizeGroups`, `titlecaseGroups`, `translate`, `interleaveTranslate`. `replace` có `replacement` (hỗ trợ $1, $2, $&, $$ và nhóm tên). `translate` có thể thêm `lang: "vi"` hoặc `"hv"`, mặc định theo tab đang xem.

Ví dụ:

```json
{
  "name": "Hoa sau HP",
  "pattern": "(HP)\\s+(\\p{L})",
  "flags": "giu",
  "source": "both",
  "group": 2,
  "action": "capitalize"
}
```

Các regex là biểu thức JavaScript Unicode. Tool giới hạn độ dài pattern và nội dung được quét, số quy tắc, số kết quả; từ chối backreference và các nhóm lặp phức tạp dễ gây treo. Không dùng regex gây backtracking lớn.

### Chữ lồng chữ

Mặc định có rule nhận diện Raw như `理（无）所（法）当（无）然（天）`. Mở **Aa Viết hoa/thường**, mở hàng Raw tương ứng và bấm **Dịch 2 cụm**. Tool dịch riêng `理所当然`, `无法无天` qua DichNgay, đồng thời thử dịch toàn cụm cũ để dò vị trí trong bản Việt/Hán Việt hiện tại.

Nhập `đương/nhiên` vào ô **Ngoài ngoặc** và `vô pháp/vô thiên` vào ô **Trong ngoặc**. Preview là `đương (vô pháp) nhiên (vô thiên)`. Số nhóm hai bên phải bằng nhau và không trống, không bắt buộc bằng số chữ Hán. Tool tự thêm ngoặc cho nhóm trong ngoặc, không tự đưa các nhóm đó ra ngoài ngoặc. Nếu đoạn convert cũ không khớp tự động, dán đoạn cũ hoặc bôi đen đoạn ấy ở ô bản dịch rồi bấm nút dùng đoạn đang bôi đen. Mỗi vị trí trùng có một nút áp dụng riêng; không thay toàn bộ. Có thể hoàn tác lần cuối.

Mặc định còn có rule gợi ý `cố · cao lãnh chi hoa · an` → `Cố · cao lãnh chi hoa · An`.
