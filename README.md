# Việt hóa Cross Core (交錯戰線)

Bản dịch tiếng Việt do cộng đồng làm, **không chính thức** và miễn phí. Không liên quan đến nhà phát hành game.

Dành cho máy tính Windows, client tiếng Trung phồn thể, phiên bản **1.0.25_25_0_234**. Đây là bản thử nghiệm.

> [!WARNING]
> Đây là game online. Bản này sửa một tệp của game, việc đó có thể vi phạm điều khoản và khiến **tài khoản bị khóa**. Bạn tự chịu rủi ro. Chỉ nên dùng tài khoản phụ, và gỡ bản dịch trước khi vào tài khoản chính. Game vẫn có thể nhận ra cùng một máy.

![Launcher bản Việt hóa](anh/00-launcher.jpg)

## Cài đặt

1. Vào [Releases](https://github.com/hoduc2001/daiblos-core-vh/releases/latest), tải `CrossCore-VietHoa.exe`.
2. Tắt game và Launcher của game.
3. Mở tệp vừa tải, đánh dấu ô xác nhận rồi bấm **Cài bản Việt hóa**.

Muốn gỡ thì tắt game, mở lại chương trình và bấm **Gỡ**. Tệp game trở về đúng bản gốc.

Không muốn dùng tệp `.exe`? Tải `CrossCore-VietHoa-0.9.1.zip`, giải nén rồi chạy `CAI-DAT.bat`. Gỡ bằng `GO-BO.bat`.

Tệp chưa có chữ ký số trả phí nên Windows có thể cảnh báo ứng dụng lạ. Hãy đối chiếu mã trong `SHA256.txt` trước khi chạy.

## Hình ảnh

Chụp trong game với bản dịch 0.9.1. Chữ Trung còn lại là chữ nằm trong ảnh của game.

<table>
<tr>
<td width="50%" align="center"><img src="anh/02-cot-truyen.jpg" alt="Cốt truyện"><br><sub>Cốt truyện</sub></td>
<td width="50%" align="center"><img src="anh/03-cot-truyen.jpg" alt="Cốt truyện"><br><sub>Cốt truyện</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="anh/07-chuong.jpg" alt="Chọn chương"><br><sub>Chọn chương</sub></td>
<td width="50%" align="center"><img src="anh/05-man-choi.jpg" alt="Chọn màn chơi"><br><sub>Chọn màn chơi</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="anh/01-nhan-vat.jpg" alt="Thông tin nhân vật"><br><sub>Thông tin nhân vật</sub></td>
<td width="50%" align="center"><img src="anh/09-doi-vien.jpg" alt="Danh sách đội viên"><br><sub>Danh sách đội viên</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="anh/04-ky-nang.jpg" alt="Kỹ năng"><br><sub>Kỹ năng</sub></td>
<td width="50%" align="center"><img src="anh/06-sanh.jpg" alt="Sảnh chính"><br><sub>Sảnh chính</sub></td>
</tr>
</table>

## Chương trình làm gì

- Chỉ sửa đúng một tệp: `client\DAIBLOSCORE_Data\GameHotRes\Custom\luascripts`.
- Sao lưu tệp gốc trước khi sửa, kiểm tra mã SHA-256 trước và sau khi ghi. Sai phiên bản thì dừng, không sửa gì.
- Khi mở, chương trình tìm bản dịch mới tại kho này và chỉ nhận bản có chữ ký hợp lệ. Tự động cập nhật mặc định tắt.
- Không đọc tài khoản hay mật khẩu, không gửi dữ liệu của bạn.
- Không che giấu bản dịch với game.

## Khi game cập nhật

Bản dịch cũ có thể không còn dùng được. Chương trình sẽ báo chờ bản mới. Nếu game báo lỗi tệp hoặc đứng khi tải, hãy gỡ bản dịch hoặc dùng chức năng sửa của Launcher game.

## Đã dịch

Giao diện, vật phẩm, nhiệm vụ, kỹ năng, trang phục, tên và hồ sơ nhân vật, cốt truyện, lời thoại lồng tiếng.

**Chưa dịch:** chữ trong ảnh, thông báo và thư do máy chủ gửi, 11 bài thoại ASMR, 10 gói đầu bảng cửa hàng.

Phần lớn do máy dịch, có kiểm tra tự động số liệu, thẻ và tên riêng, chưa có người đọc lại toàn bộ. Có thể còn câu gượng, xưng hô chưa hợp hoặc chữ tràn khung.

## Báo lỗi

Mở mục [Issues](https://github.com/hoduc2001/daiblos-core-vh/issues), kèm ảnh chụp màn hình và phiên bản game. Nhớ che UID và tên tài khoản.

Nội dung và hình ảnh game thuộc về chủ sở hữu của chúng. Vui lòng không bán lại bản này.
