# phân tích lỗi: trò chơi mã may mắn
## 1. đảo mã ABC

Mã cũ gọi lần lượt reverse_code("ABC") → reverse_code("BC") → reverse_code("C") → reverse_code("")
-reverse_code("") trả chuỗi rỗng
-quay lên: "C" + "" ra "C"; "B" + "C" ra "BC"; "A" + "BC" ra "ABC"

Kết quả không đổi vì ký tự đầu được ghép ở đầu thay vì cuối, sửa thành reverse_code(code[1:]) + code[0]

## 2. mã 7887
gọi với "7887": hai đầu là 7 nên gọi tiếp "88"; hai đầu là 8 nên gọi tiếp chuỗi rỗng, lời gọi này gây IndexError vì mã cũ chỉ chặn độ dài 1 rồi thử lấy code[0] và code[-1]

## 3. mã lẻ
với "121", so sánh 1 và 1 rồi gọi "2" và trả True, vì vậy mã lẻ này vẫn chạy đúng, thử thêm "12345": hai đầu 1 và 5 khác nhau nên trả False

## 4. trường hợp cơ sở
Cơ sở len(code) <= 1 bao gồm chuỗi rỗng và chuỗi một ký tự, kết qủa: is_symmetric("") là True, is_symmetric("11") là True, is_symmetric("12") là False

## 5. ba câu hỏi đệ quy
-reverse_code: chuỗi rỗng trả đúng chuỗi rỗng; lấy kết quả đảo của code[1:] rồi nối code[0] vào cuối; mỗi lần bỏ một ký tự nên tới chuỗi rỗng
-is_symmetric: chuỗi dài 0 hoặc 1 là đối xứng; nếu hai đầu bằng nhau thì kiểm tra phần giữa; mỗi lần bỏ hai ký tự nên tới độ dài 0 hoặc 1

## 6. số lời gọi
với mã dài k ký tự, reverse_code gọi k + 1 lần, tính cả lời gọi chuỗi rỗng; is_symmetric gọi tối đa floor(k / 2) + 1 lần nếu đi hết mã
với 5.000 ký tự lần lượt là 5.001 và tối đa 2.501 lần, có thể vượt giới hạn đệ quy mặc định của Python và gặp RecursionError, mã trò chơi dài tối đa 20 nên không gặp vấn đề này

## 7. dữ liệu thử
| mã | trường hợp | mong đợi | sau khi sửa |
|---|---|---:|---:|
| "12321" | đối xứng, độ dài lẻ | True | True |
| "7887" | đối xứng, độ dài chẵn | True | True |
| "1321" | khác nhau ở giữa | False | False |
| "" | mã rỗng | True | True |