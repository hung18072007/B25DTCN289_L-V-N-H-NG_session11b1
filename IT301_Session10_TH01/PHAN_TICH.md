# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Không có (chọn 1, chuỗi) | Tin nhắn: nội dung hoặc (trống) | Không có |
| 2. Gõ một từ | Từ (chuỗi, 1 đến 20 ký tự, không có khoảng trắng) | Tin nhắn: nội dung mới | Từ rỗng, có khoảng trắng hoặc quá 20 ký tự: Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự |
| 3. Xóa từ cuối | Không có (chọn 3, chuỗi) | Đã xóa "từ". Tin nhắn: nội dung mới | Tin nhắn rỗng: Lỗi: Tin nhắn đang trống |
| 4. Hoàn tác | Không có (chọn 4, chuỗi) | Đã hoàn tác (loại "từ"). Tin nhắn: nội dung mới | Hết thao tác hoàn tác: Lỗi: Không có thao tác để hoàn tác |
| 5. Làm lại | Không có (chọn 5, chuỗi) | Đã làm lại (loại "từ"). Tin nhắn: nội dung mới | Hết thao tác làm lại hoặc vừa gõ/xóa mới: Lỗi: Không có thao tác để làm lại |
| 6. Thoát | Không có (chọn 6, chuỗi) | Đã lưu bản nháp. Tạm biệt! | Nhập ngoài 1-6: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

Ghi chú thêm về bẫy 4: peek chỉ trả về phần tử cuối list mà không xóa nên size giữ nguyên sau hai lần gọi liên tiếp.

## 2. Luồng chương trình
1. Tạo đối tượng Draft và gõ sẵn 3 từ Chào, anh, Hùng vào tin nhắn.
2. Lặp vô hạn:
   - In menu chính gồm 6 chức năng.
   - Đọc lựa chọn của người dùng (bỏ khoảng trắng hai đầu).
   - Chọn 1: in nội dung tin nhắn hiện tại.
   - Chọn 2: đọc từ, gọi type_word; hợp lệ thì in tin nhắn mới, lỗi ValueError thì in Lỗi: kèm thông báo.
   - Chọn 3: gọi delete_word; hợp lệ thì in từ vừa xóa và tin nhắn mới, lỗi ValueError thì in Lỗi: kèm thông báo.
   - Chọn 4: gọi undo (hoàn tác gõ thì bỏ từ cuối, hoàn tác xóa thì thêm lại từ) rồi đẩy sang redo_stack; lỗi ValueError thì in Lỗi: kèm thông báo.
   - Chọn 5: gọi redo rồi đẩy lại sang undo_stack; lỗi ValueError thì in Lỗi: kèm thông báo.
   - Chọn 6: in lời tạm biệt và thoát vòng lặp.
   - Lựa chọn khác: báo không hợp lệ và quay lại menu.

## 3. Hai ngăn xếp sau từng thao tác

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo Chào anh Hùng | Chào anh Hùng | (gõ, Chào), (gõ, anh), (gõ, Hùng) | rỗng |
| Chọn 1: Xem tin nhắn | Chào anh Hùng | (gõ, Chào), (gõ, anh), (gõ, Hùng) | rỗng |
| Chọn 3: Xóa từ cuối | Chào anh | (gõ, Chào), (gõ, anh), (gõ, Hùng), (xóa, Hùng) | rỗng |
| Chọn 2: Gõ Lan | Chào anh Lan | (gõ, Chào), (gõ, anh), (gõ, Hùng), (xóa, Hùng), (gõ, Lan) | rỗng |
| Chọn 4: Hoàn tác | Chào anh | (gõ, Chào), (gõ, anh), (gõ, Hùng), (xóa, Hùng) | (gõ, Lan) |

## 4. Đỉnh ở cuối hay ở đầu list
- Nên đặt đỉnh ngăn xếp ở cuối list vì push dùng append và pop dùng pop() đều mất thời gian O(1), chỉ thao tác tại cuối list.
- Nếu đặt đỉnh ở đầu list thì push phải dùng insert(0, x) và pop phải dùng pop(0), cả hai đều mất O(n) do phải dời toàn bộ n phần tử còn lại trong list.
