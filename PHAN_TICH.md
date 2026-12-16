# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)


| Thao tác                          | _items sau thao tác | Trả về                                 |
| ---------------------------------- | -------------------- | ---------------------------------------- |
| push(TH01), push(TH02), push(TH03) | [TH01, TH02, TH03]   | None                                     |
| peek()                             | [TH01, TH02, TH03]   | TH01                                     |
| pop()                              | [TH02, TH03]         | TH01                                     |
| peek()                             | [TH02, TH03]         | TH02                                     |
| pop()                              | [TH03]               | TH02                                     |
| pop()                              | []                   | TH03                                     |
| peek()                             | []                   | Lỗi IndexError: list index out of range |

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại đặt đỉnh ở đầu list (chỉ số 0) cho pop và peek, trong khi push lại thêm phần tử vào cuối list (append).

Hai thao tác push và pop đang làm việc ở hai đầu ngược nhau (thành cơ chế hàng đợi FIFO). Để đảm bảo nguyên lý ngăn xếp "vào sau, ra trước" (LIFO), push và pop bắt buộc phải cùng thao tác tại một đầu duy nhất — cụ thể là ở cuối list (chỉ số -1).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với chồng n thùng, lệnh pop(0) ở mã hiện tại phải dồn toàn bộ n - 1 phần tử phía sau sang trái 1 vị trí. Lấy hết n thùng phải dịch tổng cộng n \* (n - 1) // 2 tham chiếu.

Big-O trước khi sửa: pop() tốn O(n), lấy hết chồng n thùng tốn O(n^2).

Big-O sau khi sửa dùng pop() lấy ở cuối list: pop() tốn O(1) vì không dịch chuyển phần tử nào, lấy hết chồng n thùng tốn O(n).

## 4. peek trên chồng rỗng

Khi chồng rỗng, \_items là danh sách trống nên truy cập phần tử đầu tiên \_items[0] vượt quá giới hạn chỉ số và ném ngoại lệ mặc định list index out of range.

Sửa theo đặc tả: kiểm tra if self.is\_empty(): raise IndexError("ngăn xếp rỗng") ở đầu hàm peek(), sau đó trả về phần tử cuối self.\_items[-1].

## 5. Các thứ tự lấy ra có thể với 3 thùng

TH01, TH02, TH03 (push TH01 -> pop -> push TH02 -> pop -> push TH03 -> pop)

TH01, TH03, TH02 (push TH01 -> pop -> push TH02 -> push TH03 -> pop -> pop)

TH02, TH01, TH03 (push TH01 -> push TH02 -> pop -> pop -> push TH03 -> pop)

TH02, TH03, TH01 (push TH01 -> push TH02 -> pop -> push TH03 -> pop -> pop)

TH03, TH02, TH01 (push TH01 -> push TH02 -> push TH03 -> pop -> pop -> pop)

Thứ tự TH01, TH02, TH03 hoàn toàn xảy ra được nếu nhân viên đặt từng thùng lên kệ rồi lấy ngay thùng đó xuống trước khi đặt thùng tiếp theo.

## 6. Bộ dữ liệu thử


| Dữ liệu                                              | Kết quả mong đợi                                    | Sau khi sửa                                            |
| ------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------- |
| Chồng rỗng gọi peek() và pop()                     | Báo lỗi IndexError với thông báo ngăn xếp rỗng  | Báo đúng IndexError: ngăn xếp rỗng                |
| Chồng 1 thùng TH01 gọi peek() rồi pop()            | peek() trả TH01, pop() trả TH01, is\_empty() là True | peek() trả TH01, pop() trả TH01, is\_empty() là True |
| Push TH01, TH02 -> pop() -> push TH03 -> pop()         | Lần pop 1 ra TH02, lần pop 2 ra TH03, còn lại TH01  | Lần pop 1 ra TH02, lần pop 2 ra TH03, còn lại TH01  |
| Chồng có TH01, TH02 gọi peek() hai lần liên tiếp | Cả hai lần đều trả TH02 và size() vẫn bằng 2    | Cả hai lần đều trả TH02 và size() vẫn bằng 2    |
