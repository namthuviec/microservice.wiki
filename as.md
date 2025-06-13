
  |   |   |   | QUY ĐỊNH CHUNG CHO VALIDATE CÁC   CONTROL UI |   | Monitor: HUYENNM2
-- | -- | -- | -- | -- | -- | --
  |   |   |   |   |  
STT | MÃ RULE | LOẠI RULE | TIÊU CHÍ BẮT BUỘC BÀN GIAO   TESTER | MÔ TẢ RULE | Hình ảnh mô tả |   |  
1 |   | Font | x | Font chữ chung: Inter, cỡ chữ   default là 16px |   |   |  
2 |   | Chung | x | Thiết kế màn hình chuẩn   1920x1080, trừ khoảng cách web và thanh taskbar -> Diện tích màn hình giao   diện thực tế sử dụng là 1920x945 |   |   |  
3 |   | Menu | x | Có 2 thanh menu, thanh menu đầu   (64px) thì chỉ có 1 trạng thái collapsed, thanh submenu thứ 2 (304px) thu gọn   sang trái (64px). Horizontal padding của menu là 12. Menu button khi thu gọn   size 44x44, size button khi mở 280x44, các menu button cách nhau 12.     Sub menu label là tên phân hệ đang chọn ở thanh menu bên trái, Semibold   26px |   |   |  
4 |   | Padding | x | Header 53px, Breadcrumb 20px,   khoảng cách giữa header - breadcrumb - main screen - viền ngoài cùng của hệ   thống là 16px. Còn lại là khoảng 824px cho main screen |   |   |  
5 |   | Padding |   | Các main section có rule chung:   Horizontal padding 24px, Vertical padding 16px |   |   |  
6 |   | Main section |   | Title frame (Text + Button) =   36px, với trường hợp có description text thì tổng là 52px     Cỡ text: Label main section là 24px, trường hợp có phân cấp thì chính là   24px, phụ là 20px |   |   |  
7 |   | Quy định về ô nhập dữ liệu   (input) | x | Ô nhập input có height là 36px |   |   |  
8 |   | Quy định về button | x | Button có height là 36px. Nhóm   button có gap 8px. 1 nhóm button chỉ có 1 button chính, còn lại là button   secondary, button Huỷ/Thoát là tertiary |   |   |  
9 |   | Thành phần trong main section | x | Tab có height là 36px     Breadcrumb trong 1 main section có height là 36px     Table section gom thành 1 nhóm riêng     Layout dọc. Gap giữa các thành phần là 16px |   |   |  
10 |   | Table section | x | Gồm Search section, Selection   bar (nếu có), Table, Pagination. Gap giữa các thành phần là 12px, vertical   padding là 16px, horizontal padding là 0px     - Search section: gồm Search inputs section, Search button section (gap   giữa 2 section là 16px). Search inputs section max 4 inputs, gap 16px. Search   button section gồm max 3 thành phần - Search button, Advanced search/Filter   button, Refresh button (gap giữa các button là 8px)     - Selection bar: height là 36px, padding 2 bên là 16px; các button cách   8px     - Table: height của các row là 48px     - Pagination cụ thể như trong Figma: phần tổng số bản ghi size chữ 14px,   còn lại size chữ 16px |   |   |  
  |   | Cột thao tác | x | Gồm tối đa 3 button: view, edit,   more (gap giữa các button là 8px, padding 2 bên là 12px và căn giữa) |   |   |  
11 |   | Lưu ý về table |   | Trường hợp table section là   section cuối trong màn hình, khi dữ liệu nhiều hơn độ rộng và dài của màn   hình, cấu trúc màn hình giữa nguyên như sau, Header table stick nguyên,   pagination stick ở cuối cùng của màn hình, cột thao tác (nếu có) stick ở   ngoài cùng bên phải màn hình, và bổ sung thanh scroll ngang, scroll dọc |   |   |  
12 |   | Quy định về popup |   | Hiện tại có 4 loại popup thường   dùng:     - Popup thêm mới danh mục: căn ngoài cùng bên phải màn hình     - Popup chọn đơn vị/trang bị: căn giữa màn hình     - Popup xác nhận thông tin: căn giữa màn hình     - Popup AS (advanced search): căn dưới button AS |   |   |  
13 |   | Popup thêm mới danh mục |   | Header hug content. Label text   24px. Horizontal padding 48px, vertical padding 32px. Gap 16px     Nhóm button có vertical padding 8px, gap 16px |   |   |  
14 |   | Popup chọn đơn vị/trang bị/mã   định danh |   | Header hug content. Label text   24px. Horizontal padding 32px, vertical padding 32px. Gap 16px     Nhóm button có vertical padding 8px, gap 16px |   |   |  
15 |   | Popup xác nhận thông tin |   | Header hug content. Label text   20px. Horizontal padding 32px, vertical padding 32px. Gap 16px     Nhóm button có vertical padding 0px, gap 16px |   |   |  
16 |   | Popup AS (advanced search) |   | Header hug content. Label text   20px. Horizontal padding 32px, vertical padding 32px. Gap 16px     Nhóm button có vertical padding 0px, gap 16px |   |   |  
17 |   | Input | x | Trim space đầu cuối khi lưu và   kiểm tra dữ liệu |   |   |  
18 |   | Quy định về max length | x | Không cho phép nhập quá max   length từ key board, nếu copy paste thì tự động cut luôn |   |   |  
19 |   | Quy định về trường bắt buộc | x | Label các trường bắt buộc có dấu   (*) bên cạnh. |   |   |  
20 | x | Thông báo lỗi nếu không nhập khi   ấn Lưu. |   |   |  
21 |   | Quy định về format ngày nhập và hiển thị (đối với lưu dạng   datetime) | x | - TH1: Lấy từ calendar |   |   |  
22 | x | Chỉ cho phép chọn từ datepicker.   Show calendar ngay khi NSD click vào ô nhập hoặc click vào icon. |   |   |  
23 | x | Nếu không hiển thị giờ:   dd/MM/yyyy |   |   |  
24 | x | Nếu hiển thị giờ: hh:mm   dd/MM/yyyy (hh là định dạng 24h) |   |   |  
25 | x | -TH2: Nhập dữ liệu |   |   |  
26 | x | Nhập theo định dạng: dd/MM/yyyy |   |   |  
27 | x | Bắt trường hợp ngày tháng năm   không hợp lệ: VD: 32/01/2021, 11/13/2021, 29/2/2021, yyyy<1000,   yyyy>9999...., |   |   |  
28 | x | Chặn nhập ký tự chữ, ký tự   space, ký tự đặc biệt (ngoại trừ ký tự '/') |   |   |  
29 |   | Quy định về format năm | x | Định dạng năm: yyyy |   |   |  
30 | x | Cho phép nhập 4 ký tự số |   |   |  
31 | x | Chặn nhập ký tự chữ, ký tự đặc   biệt |   |   |  
32 | x | Bắt trường hợp năm không hợp lệ:   yyyy<1000, yyyy>9999...., |   |   |  
33 |   | Quy định về format tiền | x | 1. Là VNĐ thì hiển thị: aaa.bbb |   |   |  
34 | x | 2. Không cho phép nhập âm tiền |   |   |  
35 | x | 3. Chặn nhập với ký tự chữ, ký   tự space và ký tự đặc biệt ( trừ ký tự '.', ',') |   |   |  
36 |   | Quy định về format số | x | 1. Nhập số liền nhau, ngăn cách   bởi dấu chấm (.) |   |   |  
37 | x | 2. Muốn nhập sau dấu thập phân   thì trỏ chuột vào bên phải dấu phẩy (,) để nhập thay thể hai số 00 |   |   |  
38 | x | 3. Chặn nhập với ký tự chữ, ký   tự space, ký tự đặc biệt ( trừ ký tự '.', ',') |   |   |  
39 | x | 4. Nếu nhập số 0 ở đầu thì tự   động cắt số 0 (Trừ trường hợp nhập số điện thoại) |   |   |  
40 |   | Quy định về format Email | x | Format email hợp lệ:   example@mail.com, trong đó: |   |   |  
41 | x | • Example (phần trước @) là tiền   tố |   |   |  
42 | x | • Mail.com (phần sau @) là email   domain. |   |   |  
43 | x | • Tiền tố email được phép bao   gồm: |   |   |  
44 | x | o Các ký tự: Chữ cái (a-z), số,   dấu gạch dưới, dấu chấm và dấu gạch ngang. |   |   |  
45 | x | o Sau mỗi dấu gạch dưới, dấu   chấm hoặc dấu gạch ngang phải phải có ít nhất 1 ký tự chữ hoặc số |   |   |  
46 | x | • Định dạng tên miền email được   chấp nhận: |   |   |  
47 | x | o Ký tự được phép: chữ cái, số,   dấu gạch ngang, có ít nhất 1 dấu chấm (.) |   |   |  
48 | x | o Phần cuối cùng của tên miền   phải có ít nhất hai ký tự |   |   |  
49 | x | Kiểm tra format email ngay sau   khi nhập và click chuột ra vùng ngoài ô nhập. Thông báo lỗi: Email không đúng   định dạng |   |   |  
50 |   | Quy định về hiển thị dữ liệu dạng table | x | - Tiêu đề cột: Căn theo content |   |   |  
51 | x | - Cột dữ liệu là số, ngày tháng,   text: Căn trái |   |   |  
52 | x | - Cột dữ liệu trạng thái: Căn   giữa |   |   |  
53 | x | - Cột dữ liệu tiền, phần trăm:   Căn phải |   |   |  
54 |   | Quy định về format số điện thoại | x | Chỉ nhập số, các ký hiệu: +, (   ), - và dấu cách |   |   |  
55 | x | Kiểm tra format sdt ngay sau khi   nhập và click chuột ra vùng ngoài ô nhập. Thông báo lỗi: Số điện thoại không   đúng định dạng |   |   |  
56 |   | Quy định về sắp xếp thứ tự hiển thị của danh mục & giá trị   mặc định |   | 1. Theo mô tả ở SRS. Nếu SRS   không mô tả thì sẽ theo quy tắc 2& 3 |   |   |  
57 |   | 2. Thứ tự hiển thị: theo abc |   |   |  
58 |   | 3. Giá trị mặc định: Giá trị đầu   tiên trong list |   |   |  
59 |   | Quy định về dropdown list | x | Cho phép gõ để tìm kiếm, hiển   thị giá trị trong list match với toàn bộ từ nhập vào |   |   |  
60 |   | Quy định về việc tìm kiếm dữ   liệu | x | 0. Kết quả tìm kiếm mặc định:   Hiển thị toàn bộ dữ liệu hoặc mô tả riêng ở SRS. Được phép tìm kiếm bằng   enter hoặc tìm kiếm theo icon search |   |   |  
61 |   |   | x | 1. Tại các ô nhập text: Tìm kiếm   các bản ghi có chứa từ nhập vào, không phân biệt hoa thường, phân biệt không   dấu và có dấu. Ví dụ:     Nhập họ tên: Hoàng Tâm => Tìm các kết quả có thông tin họ và tên chứa từ   Hoàng Tâm, không phân biệt hoa thường. Các kết quả thỏa mãn có thể là:     - Hoàng tâm     - Trần Hoàng Tâm     - Hoàng Tâm Thị |   |   |  
66 |   |   | x | 2. Tại các ô tham số tìm kiếm là   dropdown list: Tìm kiếm chính xác các kết quả chứa giá trị lựa chọn từ list. |   |   |  
67 |   |   |   | 3. Tìm kiếm ngày từ...đến: |   |   |  
68 |   | - Ngày từ là bắt buộc nhập |   |   |  
69 |   | - Nếu chỉ nhập ngày từ: Tìm kiếm   chính xác các kết quả chứa ngày nhập vào |   |   |  
70 |   | - Nếu nhập ngày từ đến: Tìm kiếm   chính xác các kết quả chứa ngày từ khoảng ngày từ - ngày đến (bao gồm cả 2   ngày này) |   |   |  
71 |   | - Cho phép chọn từ ngày - đến   ngày: Không giới hạn khoảng thời gian, nếu có sẽ mô tả ở SRS |   |   |  
72 |   |   |   | 4. Quy định về tìm kiếm nhanh và   tìm kiếm nâng cao: Kết quả tìm kiếm của tìm kiếm nhanh và tìm kiếm nâng cao   là độc lập, không kết hợp |   |   |  
73 |   | Quy định về ẩn/hiện button theo quyền | x | * Nếu user không có quyền thao   tác: Ẩn luôn button ở màn hình list và các màn hình chi tiết |   |   |  
74 | x | * Nếu data không được phép thao   tác nữa: Ẩn button nào không được thực hiện |   |   |  
75 |   | Quy định về icon | x | 1. Hiển thị tên các tooltip đồng   nhất tương ứng với icon gồm: Điều chỉnh, Xem chi tiết, Sửa, Xóa, Khóa/ Mở   khóa, Thêm. |   |   |  
76 | x | 2. Di chuột khỏi tooltip, thông   báo sẽ mất đi. |   |   |  
77 |   | Với button [Thêm mới] | x | Bản ghi mới nhất sẽ hiện ở dòng   đầu của grid. Và có hiệu ứng focus. Sắp xếp theo ngày tạo. Khi sửa bản ghi   thì không cần đưa bản ghi vừa sửa lên đầu. |   |   |  
78 |   | Chọn bản ghi trong table | x | Nhấn chọn bản ghi phải có hiệu   ứng focus |   |   |  
79 |   | Import file | x | Kiểm tra định dạng file import.   Chỉ cho phép import những file có đuôi: .xls, .xlsx |   |   |  
