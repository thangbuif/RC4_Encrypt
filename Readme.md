RC4 - ENCRYPT
1. Giới thiệu:
- Chương trình này thực hiện thuật toán mã hoá RC4.
- Bạn chỉ cần chạy file run.bat trong VS Code rồi nhập input và nhận kết quả là bản mã cipher.
2. Cấu trúc project:
- RC4.h: Header chung: khai báo kích thước, nguyên mẫu hàm, hằng số.
- swap.c: Hàm swap() hoán đổi hai giá trị byte, dùng cho KSA và PRGA.
- init_ST.c: Hàm khởi tạo mảng trạng thái S[] và mảng T[] từ khoá.
- KSA.c: Hàm thực hiện Key Scheduling Algorithm (KSA) trộn S theo khoá.
- PRGA.c: Hàm thực hiện Pseudo-Random Generation Algorithm (PRGA) để sinh keystream.
- Encrypt.c: Hàm r4_process thực hiện quá trình encrypt gồm khởi tạo S, tạo ra T, hoán vị S (KSA) rồi thực hiện PRGA để sinh keystream và thực hiện phép XOR keystrea với plaintext P để thu được cipher C.
- main.c: Chương trình chính: nhập chuỗi plaintext và khoá, gọi hàm mã hoá, rồi in ra kết quả.
- run.bat: Script chạy trên Windows: biên dịch (nếu cần) và thực thi chương trình, sau đó nhập input từ bàn phím.
3. Cách chạy:
- Mở thư mục project RC4_Encrytion trên VS Code
- Thực hiện chạy file run.bat trong VS Code
- Nhập input gồm Plaintext (chuỗi kí tự ASCII có thể bao gồm cả dấu khoảng trắng) và Key (chuỗi kí tự ASCII)
- Output là bản mã cipher C in ra ở dạng nhị phân hoặc hex (có dấu khoảng trắng phân biệt mỗi kí tự).
4. Bộ test vector:
- Plaintext: Hanoi University of Science and Technology
- Key: cryptography123
- Cipher: 

Binary: 11110010 00000111 10011011 00101100 00001111 11100100 11100100 11011111 01001100 00011011 11111000 10101000 01001011 00110001 11001111 00001111 01101110 10101000 11011100 00010101 00000110 00100101 01001101 11111110 00001001 10011111 00011001 00110100 11010001 11110101 11100110 10010010 11001010 11011111 11001110 10001001 11110010 10001100 00100101 11011100 11101100 01111011

Hex: F2 07 9B 2C 0F E4 E4 DF 4C 1B F8 A8 4B 31 CF 0F 6E A8 DC 15 06 25 4D FE 09 9F 19 34 D1 F5 E6 92 CA DF CE 89 F2 8C 25 DC EC 7B
