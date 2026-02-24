# Report OSI Model THM.

- Overall

Definition: 

OSI model: Open System Interconnection Model

⇒ Mô hình tham chiếu các kết nối hệ thống mở.

Là một khuôn khổ quy định tất cả các thiết bị kết nối mạng sẽ gửi, nhận và giải thích dữ liệu.

Function: 

các thiết bị có thể có các chức năng và thiết kế khác nhau trên mạng trong khi giao tiếp với các thiết bị khác.

Structure: 

có 7 lớp từ lớp 7 đến 1.

⇒ quy trình vận chuyển dữ liệu này ta gọi là quá trình đóng gói.

| 7.  Tầng Ứng Dụng ( Application) |
| --- |
| 6. Tầng Biểu Diễn (presentation)  |
| 5. Tầng Phiên (session)  |
| 4. Tầng Giao Vận (transport)  |
| 3. Tầng Mạng ( Network)  |
| 2. Tầng Liên Kết Dữ Liệu ( Data Link)  |
|  1. Tầng Vật Lý ( Physical)  |
|  |

# Details

Tầng 1: Tầng Vật Lý

⇒ dễ nắm bắt nhất, tham chiếu đến các thành phần vật lý của phần cứng, sử dụng tín hiệu điện để truyền dữ liệu được đánh số nhị phân 1 và 0

điều cần nhớ ( Ethernet Cables) 

Tầng 2: Tầng Liên Kết Dữ Liệu

⇒ giúp phát hiện và sửa lỗi trong quá trình truyền, đồng thời quản lý luồng dữ liệu để đảm bảo máy nhận không bị quá tải.

⇒ Nó nhận 1 gói từ lớp mạng bao gồm IP và  MAC. Bên trong mỗi máy tính có 

Network Interface Card ( NIC)  đi kèm với 1 địa chỉ MAC duy nhất tìm ra nó. 

MAC addresses là địa chỉ được nhà sản xuất đặt nên chúng không thể bị thay đổi ( có thể giả mạo ). Ngoài ra, nhiệm vụ của lớp này còn là trình bày dữ liệu ở dạng phù hợp để truyền tải. 

Tầng 3: Tầng Mạng

⇒ Định tuyến xác định đường dẫn tối ưu nhất mà các khối dữ liệu này sẽ được gửi ( nhiệm vụ của một số giao thức ở lớp này ), các protocol đó là: 

Open Shortest Path First (OSPF) và Routing Information Protocol (RIP) 

 Chúng cần đảm bảo các tiêu chí: 

- Con đường nào tin cậy nhất ⇒ các gói đã từng bị mất trước đây chưa?
- Đường dẫn nào có kết nối vật lý nhanh hơn ⇒ nó đang dùng đường dẫn bằng dây đồng ( chậm) hay Cáp quang ( nhanh hơn đáng kể ) ?

⇒ Mọi thứ được xử lí qua các địa chi IP như 192.168.1.100 ( example) . Các thiết bị như bộ định tuyến có khả năng phân phối gói bằng địa chỉ IP được gọi là lớp 3 này.

Tầng 4: Tầng Giao Vận

⇒ play an important roll in transmitting data across a network.

Khi dữ liệu được chuyển đi giữa các thiết bị, phải tuân thủ theo 2 giao thức

- **TCP: Transmission Control Protocol**

Là loại giao thức được thiết kế để đảm bảo với độ tin cây và sự đảm bảo, protocol này bảo lưu kết nối liên tục giữa 2 thiết bị trong khoảng thời gian cần thiết để gửi và nhận dữ liệu. 

thêm vào đó, TCP còn kết hợp việc kiểm tra lỗi thiết kế của nó ⇒ để đảm bảo dữ liệu. 

| Advantages of TCP | Disadvantages of TCP |
| --- | --- |
| Đảm bảo tính chính xác dữ liệu. | Yêu cầu kết nối tin cậy giữa 2 thiết bị, nếu không nhận được 1 đoạn nhỏ thì toàn bộ đoạn dlieu đó không thể sử dụng. |
| Có khả năng đồng bộ hóa hai thiết bị để tránh tình trạng bị xung đột, ngập tràn dữ liệu. | Kết nối chậm có thể làm tắc nghẽn thiết bị khác vì kết nối sẽ luôn được bảo lưu trên máy tính nhận. |
| Thực hiện nhiều quy trình để đảm bảo tin cậy. | TCP sẽ chậm hơn là UDP bởi vì chúng cần xử lý nhiều việc, thao tác hơn. |

Thường Thấy: 

- TCP từng được dùng cho các tình huống, trường hợp như chia sẻ file, trình duyệt mạng hoặc gửi 1 email.

⇒ bởi các dịch vụ này phỉa được yêu cầu các dữ liệu chính xác

- **UDP: User Datagram Protocol**

⇒ không thông dụng bằng TCP, không đảm bảo dữ liệu như TCP nhưng cũng có điểm lợi riêng của nó: 

| Advantages of UDP | Disadvantages of UDP |
| --- | --- |
| Nhanh hơn TCP | không quan tâm đến việc nhận truyền dữ liệu |
| UDP rời khỏi lớp ứng dụng để quyết định xem có bất kỳ quyền kiểm soát nào đối với tốc độ gửi gói không | hơi nhạy cảm với các nhà dev software |
| Không dành riêng kết nối liên tục như TCP | Kết nối sẽ không ổn định làm cho trải nghiệm người dùng kém đi  |
|  |  |

Tầng 5: Tầng Phiên

Sau khi dữ liệu đã được xử lí ở tầng số 6 (presentation), đến tầng Phiên sẽ thực hiện: 

- Thiết lập và duy trì kết nối giữa hai máy tính
- Tạo 1 phiên khi kết nối được thiết lập
- Đóng kết nối nếu thấy nó không hoạt động trong một thời gian hoặc đã bị mất

** điểm đặc biệt: Checkpoint ⇒ để nếu xảy ra mất dữ liệu, chỉ cần gửi lại phần dữ liệu mới nhất thay vì toàn bộ, giúp tiết kiệm băng thông. 

⇒ Mỗi Session là duy nhất, dữ liệu chỉ truyền trong phạm vi của từng session riêng biệt không thể đi qua nhau.

in short: Tầng này để đảm bảo việc truyền dữ liệu là riêng biệt, được kiểm soát và duy trì độc lập. 

Tầng 6: Tầng Trình Diễn

Được gọi là “ Các quy trình tiêu chuẩn hóa “, nghĩa là chúng được chuyển đổi định dạng và mã hóa để các hệ thống khác nhau có thể giao tiếp và hiển thị thông tin một cách chính xác và an toàn.

for exm: HTTPS 

Tầng 7: Tầng Ứng Dụng

Phổ thông nhất bởi lớp ứng dụng là lớp mà bên trong nó gồm các giao thức và các quy tắc để xác định cách người dùng nên tương tác với dữ liệu được gửi hoặc nhận.

hàng ngày các ứng dụng như email, trình duyệt hay phần mềm duyệt máy chủ như Filezilla cung cấp giao diện đồ họa cho người dùng để người dùng tương tác với dữ liệu được gửi hoặc nhận. Các giao thức bao gồm DNS ( tên miền) 

Domain Name System, thứ đó là địa chỉ trang web được dịch về IP