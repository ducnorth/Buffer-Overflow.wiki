Welcome to the Buffer-Overflow !

Lỗi tràn bộ đệm (Buffer Overflow) là một điều kiện bất thường khi tiến trình lưu trữ dữ liệu vượt ra ngoài biên của bộ nhớ đệm có chiều dài cố định. Kết quả là dữ liệu có thể đè lên các bộ nhớ liền kề. Dữ liệu bị ghi đè có thể bao gồm các bộ nhớ đệm khác, các biến và dữ liệu điều khiển luồng chảy của cả chương trình (program flow control).Một lỗi tràn bộ nhớ đệm xảy ra khi dữ liệu được viết vào một bộ nhớ đệm, mà do không kiểm tra biên đầy đủ nên đã ghi đè lên vùng bộ nhớ liền kề và làm hỏng các giá trị dữ liệu tại các địa chỉ bộ nhớ kề với vùng bộ nhớ đệm đó. Hiện tượng này hay xảy ra nhất khi sao chép một xâu ký tự từ một bộ nhớ đệm này sang một vùng bộ nhớ đệm khác.

![](https://user-images.githubusercontent.com/92422133/176902312-b5eb0dbb-8a25-46bd-ac8d-b3822762ffed.png)


Nguyên nhân gây ra lỗi Buffer Overflow của các chương trình, ứng dụng:
- Phương thức kiểm tra bên (boundary) không được thực hiện đầy đủ hoặc là được bỏ qua.
- Các ngôn ngữ lập trình như là ngôn ngữ C, bản thân nó đã tiền ẩn các lỗi mà hacker có thể khai thác.
- Các phương thức strcat(), strcpy(), sprintf(), bcopy(), gets(), canf() trong ngôn ngữ C có thể được khai thác vì các hàm này không kiểm tra những buffer được cấp phát trên stack có kích thước lớn hơn dữ liệu được copy vào buffer hay không.

Tác hại của lỗi Buffer Overflow.
- Lỗi tràn bộ đệm xảy ra khi một ứng dụng cố gắng ghi dữ liệu vượt khỏi phạm vi bộ đệm (giới hạn cuối hoặc cả giới hạn đầu của bộ đệm).
- Lỗi tràn bộ đệm có thể khiến ứng dụng ngừng hoạt động, gây mất dữ liệu hoặc thậm chí giúp kẻ tấn công kiểm soát hệ thống hoặc tạo cơ hội cho kẻ tấn công thực hiện nhiều thủ thuật khai thác khác nhau.

![](https://user-images.githubusercontent.com/92422133/176902827-81319ce1-294b-441f-a952-e966c0fc55d7.png)

Lỗi Buffer Overflow có thể được khai thác thông qua rất nhiều cách khác nhau, như việc khai thác qua các bộ nhớ dưới dạng stack, heap, ... hoặc thông qua các trang web có các trường dữ liệu nhưng không bị ràng buộc bởi các trường dữ liệu như password và username 
Chẳng hạn như lỗi formatstring, khi mà người dùng có thể nhập dữ liệu đầu vào hiển thị lại trên màn hình 

![](https://user-images.githubusercontent.com/92422133/176903797-067327d1-9b89-4be2-9e75-e62ed6e2868e.png)

Việc cộng chuỗi đã hoàn toàn ngăn chặn lỗi xảy ra, nhưng nếu như không sử dụng truyền giá trị %s vào mà thay bằng giá trị str, điều này hoàn toàn có thể gấy ra lỗi.

Mã nguồn C dưới đây thể hiện một lỗi lập trình thường gặp. Sau khi được biên dịch, chương trình sẽ tạo ra một lỗi tràn bộ đệm nếu nó được gọi với một tham số dòng lệnh là một xâu ký tự quá dài, vì tham số này được dùng để ghi vào một bộ nhớ đệm mà không kiểm tra độ dài của nó.

![](https://user-images.githubusercontent.com/92422133/176904990-18a82b45-bdba-4a14-9efb-75bef44472bb.png)

Các xâu ký tự độ dài không quá 9 sẽ không gây tràn bộ đệm. Các xâu ký tự gồm từ 10 ký tự trở lên sẽ gây tràn bộ đệm: hiện tượng này luôn luôn là một lỗi sai nhưng không phải lúc nào cũng gây ra việc chương trình chạy sai hay gây lỗi segmentation fault.

Chương trình trên có thể được viết lại cho an toàn bằng cách sử dụng hàm strncpy 

![](https://user-images.githubusercontent.com/92422133/176905382-4b12e9c1-9663-420a-8e46-3d58cae2cccb.png)


