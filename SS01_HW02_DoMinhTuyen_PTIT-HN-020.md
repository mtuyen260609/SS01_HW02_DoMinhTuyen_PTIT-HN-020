# BÀI 2

## Prompt sau khi tối ưu

Hãy giải thích ngắn gọn hàm Java `checkLevel(int points)`, tập trung vào điều kiện rẽ nhánh `if`, giá trị đầu vào `points`, và ý nghĩa của các kết quả trả về (`VIP` hoặc `Standard`). Minh họa bằng một vài ví dụ cụ thể để dễ hiểu.

## Phản hồi nhận được từ AI

Hàm `checkLevel(int points)` dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

- Nếu `points >= 1000`, điều kiện trong câu lệnh `if` đúng và hàm trả về `"VIP"`.
- Nếu `points < 1000`, điều kiện sai và hàm trả về `"Standard"`.

Ví dụ:
- `checkLevel(1200)` → `"VIP"`
- `checkLevel(1000)` → `"VIP"`
- `checkLevel(800)` → `"Standard"`

Như vậy, ngưỡng phân loại thành viên là **1000 điểm**. Khách hàng có từ 1000 điểm trở lên được xếp hạng **VIP**, ngược lại sẽ là **Standard**.