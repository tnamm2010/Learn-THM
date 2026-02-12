# Report Intro To Lan THM.

- Local Area Network (LAN)

Thiết bị nào được sử dụng để kết nối tập trung nhiều thiết bị trên mạng cục bộ và truyền dữ liệu đến đúng vị trí? 

- Switch:  Bộ chuyển mạch, tạo thành mạng cục bộ để các thiết bị giao tiếp được với nhau.

` + nó dùng tốt hơn là lesser counter part. 

- A Primer on Subnetting: Sơ Lược Về Mạng Con

Subnetting, còn được gọi là mạng con, là quá trình chia nhỏ 1 mạng IP thành các phần nhỏ hơn trong chính nó. Được ví dụ như việc chia 1 cái bánh nhỏ thành nhiều phần cho mọi người, người quản trị mạng là người quyết định. 

Subnet mark, Mặt nạ mạng con, là 1 thành phần quan trọng của mạng IP giúp phân chia mạng lớn hơn thành các mạng con hoặc mạng con nhỏ hơn. 

Một địa chỉ IP được cấu tạo từ 4 phần ta gọi là octet <=> điều tương tự xảy ra với Subnet mark cũng được biểu diễn dưới dạng số 4 byte ( 32 bit), từ 0-

*** Mạng con sử dụng địa chỉ IP theo 3 cách: 

 + Identify the network address ( mạng )

⇒ Xác định mạng thực tế

 + Identify the host address ( máy chủ )

 ⇒ Nhận dạng thiết bị trong mạng con

 + Identify the default gateway (mặc định) 

⇒ định dạng cho từng cổng, định dạng cho từng thiết bị..

Lý giải tại sao cần chia mạng con: 

⇒ Giúp kiểm soát hiệu quả, tăng tính bảo mật, kiểm soát hoàn toàn bởi quản trị 

- Định nghĩa ARP:
    
    Có 2 loại mã nhận dạng: MAC và IP, ta gọi là giao thức phân giải địa chỉ IP hay còn gọi là **A**ddress **R**esolution **P**rotocol (ARP) 
    
    ARP cho phép thiết bị liên kết với địa chỉ MAC của nó với địa chỉ IP trên mạng. Mỗi thiết bị trên mạng sẽ lưu giữ nhật ký địa chỉ MAC được liên kết với các thiết bị khác. 
    
    Khi thiết bị muốn liên lạc với thiết bị khác, chúng sẽ gửi 1 thông báo tới toàn bộ mạng để tìm kiếm thiết bị cụ thể.
    
- DHCP:
    
    

Dynamic Host Configuration Protocol: 

Khi một thiết bị kết nối với mạng, nếu thiết bị chưa được gán địa chỉ IP theo cách thủ công, nó sẽ gửi yêu cầu (DHCP Discover) để xem có máy chủ DHCP nào trên mạng hay không. Sau đó, máy chủ DHCP sẽ trả lời lại bằng địa chỉ IP mà thiết bị có thể sử dụng (Ưu đãi DHCP). 

Sau đó, thiết bị sẽ gửi phản hồi xác nhận rằng nó muốn Địa chỉ IP được cung cấp (Yêu cầu DHCP) và cuối cùng, máy chủ DHCP gửi phản hồi xác nhận việc này đã hoàn tất và thiết bị có thể bắt đầu sử dụng Địa chỉ IP (DHCP ACK)