## 1.Giới thiệu hệ thống:
iShop là một trang web thương mại điện tử chuyên bán các sản phẩm của hãng Apple

Người dùng khi truy cập vào website có thể xem các mặt hàng, tìm kiếm mặt hàng theo tên. Mỗi người dùng sẽ có một tài khoản riêng (nếu chưa có thì có thể đăng ký). Các mặt hàng mà người dùng chọn đặt hàng sẽ được lưu lại theo mỗi account và chờ thanh toán.

Ngoài ra quản trị viên sẽ có tài khoản riêng để quản lý sản phẩm và tài khoản người dùng. Chức năng quản lý sẽ bao gồm: tìm kiếm, thêm, xóa, sửa thông tin về các sản phẩm, danh mục sản phẩm, ...

## 2.Thư viện cài đặt:

* CMS sử dụng: wordpress
* Cài đặt giao diện: cài đặt theme iTek, tạo theme con tuỳ chỉnh theo ý muốn
* Viết custom taxonomy, custom post type bằng plugin piklist
* Hiển thị kiểu lưới bằng plugin Post Grid
* Chỉnh kích thước hình ảnh bằng plugin Regenerate Thumbnails
* Sử dụng plugin ninja form để cài đặt form
* Popup modal bằng plugin Popup Maker



## 3.Thiết kế giao diện:

*  Trang chủ
![home-page](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/Screen%20Shot%202017-05-26%20at%2012.38.07%20AM%20(2).png)

* Đăng kí: 
![dang-ky](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/dang-ki.png)

* Đăng nhập: 
![dang-nhap](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/dang-nhap.png)

* Lọc theo danh mục: 
![taxonomy-mac](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/Screen%20Shot%202017-05-26%20at%2012.38.29%20AM%20(2).png)

* Chi tiết sản phẩm:

![chi-tiet-san-pham](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/Screen%20Shot%202017-05-26%20at%2012.38.34%20AM%20(2).png) 

* Đặt hàng:

![dat-hang](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/Screen%20Shot%202017-05-26%20at%2012.38.36%20AM%20(2).png)

* Thanh toán: 

![thanh-toan](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/thanh-toan-1.png)

![thanh-toan](https://github.com/HCMUS-OSSD/L1_devmob/blob/dev/screenshot/thanh-toan-2.png)
## 4. Đặc tả hệ thống và sơ đồ use case:
# Use case 01: Đăng kí
*Mô tả:	Đăng ký tài khoản

*Tác nhân: Khách hàng

*Use case liên quan:	Đăng Nhập

Dòng sự kiện chính:

-Nhập id

-Nhập mật khẩu

-Nhập lại mật khẩu

-Nhập email

-Bấm nút ‘Đăng ký’
## Use case 02: Đăng nhập
Mô tả:	Đăng nhập tài khoản vào hệ thống .

* Tác nhân: Khách hàng.

* Use case liên quan: Đặt Hàng, Đăng Ký.

* Tiền điều kiện: Đã có tài khoản

* Dòng sự kiện chính:

- Nhập id .

- Nhập mật khẩu.

- Bấm nút ‘Đăng nhập’.

- Kiểm tra tài khoản.

- [Hợp lệ]Đăng nhập vào hệ thống.

- Kiểm tra tình trạng thân thiết.
## Use case 03: Đặt hàng
* Mô tả: Cho khách hàng đặt hàng sản phẩm cần mua.

* Tác nhân: Khách hàng.

* Use case liên quan: Đặt hàng, thanh toán, đăng nhập.

* Tiền điều kiện: Đã có tài khoản và đăng nhập.

* Dòng sự kiện chính:

- Chọn một hoặc nhiều sản phẩm.

- Đặt hàng.

- Hệ thống đưa ra thông tin của đơn hàng trong đó có các thông tin ( tên sản phảm, mã sản phẩm,…).

- Hoàn tất việc đặt hàng

- Hệ thống gửi mail tự động để xác nhận đơn hàng
## Use case 04: Thanh toán

* Mô tả: Khách hàng điền thông tin cá nhân (số điện thoại, địa chỉ, họ tên) để giao hàng.

* Tác nhân: Khách hàng

* Use case liên quan: Đặt hàng, thanh toán, đăng nhập.

* Tiền điều kiện: Đã chọn sản phẩm và nhấn “Đặt hàng” ở Use Case Đặt Hàng.

* Dòng sự kiện chính:

- Điền thông tin cả nhân.

- Khách hàng nhấn Thanh Toán.
## Use case 05: Tìm kiếm

* Mô tả: Cho khách hàng tìm kiếm sản phẩm cần mua.

* Tác nhân: Khách hàng.

* Use case liên quan:	Không có.

* Tiền điều kiện: Không có.

* Dòng sự kiện chính:

- Khách hàng điền tên sản phẩm.

- Khách hàng bấm nút Tìm kiếm.
## Use case 06: Huỷ đơn hàng

* Mô tả: Nhân viên bán hàng hủy đơn hàng nếu không phù hợp

* Tác nhân: Nhân viên bán hàng

* Use case liên quan:	Đặt đơn hàng

* Tiền điều kiện: Có đơn hàng trong hệ thống

* Dòng sự kiện chính:

- Nhập mã đơn hàng hàng cần hủy

- Hệ thống hiển thị đơn hàng ( mã đơn hàng, tên khách hàng, địa chỉ…)

- Bấm nút ‘Hủy’

- Hủy hoàn tất hóa đơn
