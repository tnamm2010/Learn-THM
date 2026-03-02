# Report: Tổng Quan Kiến Trúc x86; Điều Cần Thiết Và Cơ Sở Cho Assembly

*Lời nói đầu: Phần mềm độc hại thường hoạt động bằng cách lợi dụng cách thiết kế hệ thống. Do đó, để hiểu cách phần mềm độc hại hoạt động, điều cần thiết là chúng ta phải biết kiến trúc của hệ thống mà chúng đang chạy. Trong phần này chúng ta sẽ có cái nhìn tổng quan ngắn gọn về kiến trúc x86  từ quan điểm đó phân tích phần mềm độc hại.*

Mục Tiêu: 

- Tổng quan về kiến trúc CPU và thành phần của nó
- Các loại thanh ghi CPU khác nhau và cách sử dụng của chúng
- Bố cục bộ nhớ khi được chương trình xem
- Bố trí ngăn xếp và thanh ghi ngăn xếp

## Kiến trúc CPU:

Được sử dụng rộng rãi, xuất nguồn từ Von Neumann, Tổng quan sơ đồ: 

![image.png](image.png)

Dễ thấy rằng sơ đồ có 3 phần:  Đơn vị logic số học (ALU), Đơn vị điều khiển và thanh ghi. 

### Giải thích chức năng:

### Control Unit:

Control Unit nhận lệnh từ bộ nhớ chính, được mô tả ở đây bên ngoài CPU. Địa chị của lệnh tiếp theo sẽ được ghi bởi một thanh ghi gọi là IP.Trong hệ 32 bit, thanh ghi được gọi là EIP và trong 64-bit thì nó gọi là RIP;

### Arithmetic Logic Unit:

Là bộ số học, chúng sẽ thực hiện lệnh được lấy từ bộ nhớ. Kết quả của lệnh đã thực hiện sau đó được lưu trữ trong thanh ghi hoặc bộ nhớ.

### Registers:

Thanh ghi, là nơi lưu trữ của CPU. Các thanh ghi thường nhỏ hơn nhiều so với bộ nhớ chính, nằm bên ngoài CPU và giúp tiết kiệm thời gian thực thi các lệnh bằng cách đặt các dữ liệu quan trọng vào quyền truy cập trực tiếp vào CPU.

### Memory:

Được gọi quen thuộc là RAM, bao gồm tất cả các code và dữ liệu để chương trình chạy. Khi người dùng thực thi 1 chương trình , code và dữ liệu sẽ tải và bộ nhớ, từ đó CPU sẽ truy cập vào nó theo từng lệnh 1.

### I/O devices:

I/O devices được biết là thiết bị vào ra, là tất cả các thiết bị khác tương tác với máy tính. Chúng bao gồm: bàn phím, chuột, màn hình, máy in, đĩa cứng hay USB,… 

**⇒ Nói tóm, khi một chương trình đang thực thi, nó sẽ được tải vào bộ nhớ. Từ đó, CU tìm nạp từng lệnh 1 bằng cách dùng register và bộ ALU để thực thi lệnh đó. Kết quả sẽ được lưu trữ trong 1 thanh ghi khác hoặc bộ nhớ.** 

## Tổng Quan Thanh Ghi:

Các thanh ghi là phương tiện lưu trữ của CPU. CPU có thể truy cập dữ liệu từ các thanh ghi nhanh hơn bất kỳ phương tiện lưu trữ nào khác; tuy nhiên, kích thước hạn chế của nó có nghĩa là nó phải được dùng một cách hiệu quả. Với mục đích này, các thanh ghi được chia thành các loại khác nhau: 

- Instruction Pointer:
- General Purpose Registers
- Status Flag Registers
- Segment Registers

## The Instruction Pointer:

Là IP, là thanh ghi chứa địa chỉ của lệnh tiếp theo sẽ được CPU thực thi. Còn được gọi là bộ đếm chương trình. Ban đầu là thanh ghi 16-bit trong bộ xử lý Intel 8086. Và được viết tắt IP. Trong bộ xử lý 32 bit, Con trỏ lệnh trở thành thanh ghi 32 bit được gọi là EIP.

Trong hệ 64 bit được gọi là RIP ( R là viết tắt là thanh ghi (Register) )

## General-Purpose Registers:

Gọi là các thanh ghi đa năng trong hệ thống x86 đều là các thanh 32 bit, chúng được sử dụng trong quá trình thực hiện chúng các lệnh của CPU. Trong hệ 64-bit các thanh ghi được mở rộng thành thanh ghi 64 bit. Chúng được mở rộng thành các thanh sau bao gồm:

**EAX or RAX:** 

Được gọi là thanh tích lũy, kết quả của các phép tính số học được thường được lưu vào thanh này. Trong hệ thống 32-bit 

**EBX or RBX:** 

Được gọi là Base Register, thanh thường được sử dụng để lưu trữ các địa chỉ cơ sở ( base address), tương tự như RAX nó có thể được truy cập dưới các kích thước khác nhau như 64-bit, 32-bit, 16-bit, 8-bit

ECX or RCX: 

Được gọi là Counter Register, thường được dùng trong các phép toán đếm như: Vòng lặp, …, Thanh ghi này cũng nhận nhiều kích thước.\

EDX or RDX: 

Thanh được gọi là Data register. Nó thường được dùng cho các phép toán nhân/ chia ( multiplication/ division operations) 

cũng nhận nhiều kích thước.

ESP or RSP: 

gọi là Stack pointer. Nó trỏ tới đỉnh các ngăn xếp ( top of the stack )

và được dùng sử dụng kết hợp với thanh ghi SS (Stack segment) 

32-bit thì gọi là ESP; 64-bit thì gọi là RSP;

( không có 16-bit và 8-bit) 

EBP or RBP:

Được dùng để truy cập vào các tham số được truyền qua ngăn xếp.

Cũng dùng để kết hợp với thanh SS.

32-bit thì là EBP còn 64-bit là RBP;

ESI or RSI: 

gọi là Source Index Register. Được dùng với các phép toán xử lý chuỗi hay dùng với thanh DS ( Data segment) 

32-bit gọi ESI còn 64-bit gọi là RSI; 

EDI or RDI:

cũng là xử lý chuỗi nhưng làm việc với thanh ES

32-bit là EDI còn 64-bit thì gọi là RDI;

R8-R15: 

là các thanh ghi đa dụng 64-bit, chúng không tồn tại ở 32-bit, truy cập được ở 32-16-8;

Ví dụ với thanh ghi **R8**:

- **R8D**: truy cập 32-bit thấp (lower 32-bit)
- **R8W**: truy cập 16-bit thấp (lower 16-bit)
- **R8B**: truy cập 8-bit thấp (lower 8-bit)

Trong đó:

- Hậu tố **D** = *Double-word* (32-bit)
- Hậu tố **W** = *Word* (16-bit)
- Hậu tố **B** = *Byte* (8-bit)

## **Status Flag Registers:**

Khi thực hiện việc thực thi, đôi khi cần có một số dấu hiệu về trạng thái thực thi. Đây là lúc thanh cờ trạng thái xuất hiện. Đây là một thanh ghi 32 bit duy nhất cho hệ thống 32 bit có tên EFLAGS, được mở rộng thành 64 bit cho hệ thống RFLAGS trong hệ thống 64 bit. Đơn vị 1 hoặc 0. Một số cờ cần thiết được thảo luận dưới đây: 

Zero Flag: 

Ký hiệu là ZF, Cờ Zero cho biết khi nào kết quả của lệnh được thực hiện cuối cùng bằng 0, Ví dụ: nếu 1 lệnh được thực thi trừ thanh RAX khỏi chính nó thì kết quả sẽ là 0. Trong tình huống này, ZF sẽ thành 1.

Carry Flag: 

Ký hiệu là CF, cờ nhớ cho biết khi nào lệnh được thực hiện cuối cùng dẫn đến 1 số quá lớn hoặc quá nhỏ so với đích. 

Ví dụ: ta thêm 0xFFFFFFFF và 0x00000001 và kuuw vào thanh ghi 32-bit, kết quả sẽ quá lớn đối với thanh ghi. Trong trường hợp này, CF sẽ thành 1. 

Sign Flag: 

gọi là SF cho biết kết quả của 1 phép toán có phải là số âm hay không. Cụ thể, nếu bit có trọng số cao nhất của kết quả bằng 1, thì SF được đặt là 1. Ngược lại, nếu MSB = 0, thì SF = 0

Trap Flag: 

Cờ bẫy hay gọi là TF cho biết bộ xử lý có ở chế độ gỡ lỗi hay không. Khi TF được thiết lập, CPU sẽ thực thi từng lệnh một cho mục đích gỡ lỗi. Điều này có thể được malware sử dụng để xác định xem chúng có được chạy trong trình gỡ lỗi hay không. 

Segment Registers: 

Các thanh ghi phân đoạn là các thanh ghi 16bit chuyển đổi không gian bộ nhớ phẳng thành các phân đoạn khác nhau để đánh địa chỉ dễ dàng hơn. Có sáu thanh ghi phân đoạn, như được giải thích dưới đây: 

- Code Segment: trỏ đến phần code trong bộ nhớ
- Data Segment: Thanh ghi phân đoạn dữ liệu của chương trình trong bộ nhớ.
- Stack Segment: Thanh ghi ngăn xếp, trỏ tới ngăn xếp của chương trình trong bộ nhớ.
- Extra Segment (ES, FS and GS ) : kết hợp với thanh DS để chia làm 4 phần dữ liệu.

## Memory Overview:

1 Chương trình được tải xuống nó sẽ nhìn thấy ở dạng trừu tượng, chương trình không có quyền truy cập vào bộ nhớ; chủ yếu là xem xém cách bộ nhớ như một chương trình nhìn thấy nó. 

Memory được chia nhiều phần Stack, Date, Code và Data. Được biểu hiện như dưới đây:  

** Code: 

Chúng chứa mã chương trình. Cụ thể phần này đề cập đến phần văn bản trong tệp Thực thi, bao gồm các hướng dẫn CPU thực thi. Phần này của Bộ nhớ có quyền thực thi, nghĩa là CPU có thể thực thi dữ liệu trong phần này của bộ nhớ chương trình.

** Data: 

Vùng chứa các dữ liệu đã được khởi tạo sẵn và không thay đổi.

Nó đề cập đến phần dữ liệu trong một tệp có thể thực thi. Chứa biến toàn cục, các dữ liệu tĩnh khác, Những dữ liệu được khởi tạo trước khi chương trình chạy. 

** Heap: 

Vùng nhớ động, dùng để lưu trữ các biến và dữ liệu được cấp phát và giải phóng trong lúc ch/ trình đang chạy. Khi một biến được tạo động( malloc, new, … ) hệ thống sẽ cấp phát bộ nhớ heap cho biến đó tại thời điểm runtime. 

Tồn tại cho đến khi giải phóng hoặc kết thúc.

** Stack: 

là một trong những vùng nhớ quan trọng, đặc biệt là Ptich mã độc:

- chứa biến cục bộ ( local variables)
- Tham số ( arguments ) được truyền vào hàm/ chương trình
- Địa chỉ trả về (return address) của tiến trình/ hàm đã gọi chương trình/ hàm hiện tại

## Stack layout:

Ngăn xếp là một phần bộ nhớ của chương trình chứa các đối số được truyền cho chương trình, các biến cục bộ và luồng điều khiển của chương trình. Điều này làm cho ngăn xếp trở nên rất quan trọng đối với phân tích phần mềm độc hại và kỹ thuật đảo ngược. malware thường khai thác ngăn xếp để chiếm đoạt luồng điều khiển của chương trình. Vì vậy điều quan trọng phải hiểu ngăn xếp.

chạy theo cách thức LIFO. Điều này có nghĩa là phần tử cuối cùng được đẩy lên ngăn xếp là phần tử đầu tiên được bật ra. Ví dụ: ABC → CBA được lấy ra lần lượt. CPU dùng 2 thanh ghi để thanh ghi theo dõi ngăn xếp, là ESP hoặc RSP và cái còn lại con trỏ cơ sở (EBP or RBP )

**The Stack Pointer:** 

Con trỏ ngăn xếp trỏ đến đỉnh ngăn xếp. Khi bất kỳ phần tử mới nào được đẩy vào ngăn xếp, vị trí của con trỏ ngăn xếp sẽ thay đổi để xem xét phần tử mới được đẩy vào ngăn xếp. Tương tự, khi một phần tử được đưa ra khỏi ngăn xếp, con trỏ ngăn xếp sẽ tự điều chỉnh để phản ánh sự thay đổi đó. 

**The Base Pointer:**

Con trỏ cơ sở cho bất kỳ chương trình nào vẫn không đổi. Đây là địa chỉ tham chiếu nơi ngăn xếp chương trình hiện tại theo dõi các biến và đối số cục bộ của nó.

**Old Base Pointer and Return Address:**

bên dưới con trỏ cơ sở là con trỏ cơ sở cũ của chương trình gọi.  Và bên dưới con trỏ OBP là địa chỉ trả về. Một kỹ thuật phổ biến để chiếm quyền điều khiển luồng là tràn một biến cục bộ trên ngăn xếp sao cho nó ghi đè Địa chỉ trả về bằng địa chỉ do tác giả phần mềm độc hại lựa chọn. Kỹ thuật này được gọi là Tràn bộ đệm ngăn xếp. 

Arguments: 

Các đối số được truyền cho một hàm sẽ được đẩy vào ngăn xếp trước khi hàm bắt đầu thực thi. Cấc đối số này hiện diện ngay bên dưới địa chỉ trả về trên ngăn xếp.

Function Prologue and Epilogue: 

**Function Prologue và Epilogue** là hai phần mã quan trọng trong quá trình thực thi một hàm, liên quan trực tiếp đến việc quản lý **stack frame**